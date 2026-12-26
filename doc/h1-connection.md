# HTTP/1 connection engine

`http.h1.connection.Engine` is an HTTP/1 client and server state machine. It
composes strict incremental parsing and serialization with the common ordered
transport. It never allocates. Every buffer it uses is borrowed from a
`std.memory.buffers` account.

## Memory

`init` takes the pipeline slot records, a `std.memory.buffers.Source`, and the
connection's open account on that source. The source and the account must outlive
the engine. An initialized engine holds no buffer. `Config` sizes what it borrows:

| Buffer | Size | Held |
| --- | --- | --- |
| read buffer | `read_bytes` | from readability until its input is consumed |
| write buffer | `write_bytes` | while output is staged or in flight |
| slot set | `slot_storage_bytes`, header and trailer fields, `slot_scratch_bytes` | while the slot is live |
| a longer head to send | what it takes | until it is copied to the write buffer |

Slot sets and longer heads are charged to `slot_lane` and the read and write buffers to
`connection_lane`. A slot set is taken all or nothing.

A head is put together in the slot's `slot_scratch_bytes`, or in a chunk of its own when
it is longer than that. The limits of its fields say how long it may be.
`serializer.response_bytes` and `request_bytes` tell what one takes. Its fields are done
with when `prepare_response` or `enqueue_request` returns. Trailers are read once the body
has ended and written from where they are, so they have to stay as they are until the
message is written.

A line is read into the slot's storage and its parts stay there, so one field may be as
long as `max_header_bytes` allows. `slot_storage_bytes` holds the request line, the
fields and the trailers as they are on the wire, and a chunk line on its way through.
The sum of `max_target_bytes`, `max_header_bytes` and `max_trailer_bytes` is enough for
that with the default limits. A message that outgrows it is refused with
`ERROR_STORAGE_LIMIT`.

An idle connection waits with `transport.readable`, which lends the transport no
buffer. The read buffer is taken only when that wait completes, and `submit_read`
then reads into it. Once every byte has been consumed, the next `submit_read` gives
the buffer back and waits for readability again.

A refusal never fails the connection:

- A refused read buffer or server slot set returns `EVENT_MEMORY_BLOCKED`. The input
  stays unread, `submit_read` refuses, and `process` retries the same step.
- A refused client slot set, or a longer request head, makes `enqueue_request` return
  `NO_SLOT`.
- A refused longer head makes `prepare_response` return false, and registers nothing. The
  slot can be given a shorter response, which has its own room.
- A refused write buffer makes `offer` return `OFFER_BLOCKED` with `ERROR_MEMORY`.

A refusal because the pool was exhausted, or because its backing refused, registers
the account for one wake-up. After the source reports the account ready, call
`process`. A refusal against the account's own lane budget is not registered. It ends
when this connection releases memory, for example through `release`.

`destroy` returns every buffer to the account.

## Time

Every `now` the engine takes is a `std.chrono.time.Instant`, read with
`time.instant()`. The header, request, write, idle and total deadlines are
`Instant`s computed from it, and an expired one times out the engine's cancellation
scope. The type is distinct from the wall-clock `time.Time`, so a calendar reading
cannot be passed where a deadline is expected. `request_timeout_ns`,
`write_timeout_ns` and `total_timeout_ns` may be zero, which arms no such deadline,
for a host that bounds its exchanges and connections itself. The default sets no
total. The write deadline runs while a write is in flight, from the `now` given to
`submit_write`, so it bounds each write and not a whole message. The header and idle timeouts are always armed.

A server owes its peer a request within `header_timeout_ns` whenever no slot is
live. The request-wait deadline is armed at `init`, since a new connection owes its
first request. After a completed request, the idle deadline governs while the
connection is quiet. The wait is armed again as soon as the transport reports the
connection readable, or input is buffered, while no slot is live. A started slot
takes over with its own header and request deadlines. A memory refusal neither
restarts nor clears the wait. When the wait expires, `tick` fails the connection
with `ERROR_HEADER_TIMEOUT`. `Engine.refused` stays as it was at that moment, so a
host can count memory timeouts separately from slow clients. It holds one refusal for
each of the read buffer, the write buffer and the slot set, and each lasts until the
engine asks for that one again. `memory_blocked` says whether there is any. A client
has no request wait.

`next_deadline` returns the earliest deadline `tick` would enforce, with `active` false
when none applies: an uninitialized engine, or a tunnel, closing, closed or failed
one. The idle and request-wait deadlines count only while no slot is live, as in `tick`. A host with a
timer wheel arms one timer at that instant, calls `tick` when it fires, and queries
again after every call that takes `now` or changes a slot. The engine scope's own
std deadline is the host's and is not included. The HTTP/2 engine keeps deadlines of its
own, described in doc/h2-connection.md. The HTTP/3 engine keeps none, and its `tick`
only settles cancelled scopes, so call it after cancelling one.

## Slots and identity

The pipeline slot records are caller-owned. Their parser, field, trailer, and
serializer storage is the slot set borrowed while the slot is live. An admitted message receives a nonzero sequence. The pair
`(Event.slot, Event.sequence)` is its identity for that connection. A physical slot
may be reused after release, so a saved slot index alone is never an ownership
token.

Server slots are allocated in wire order. Parsed message views remain stable until
their slot is released or abandoned. A body event borrows the current input until
`consume_body`, a disposition change, or teardown abandonment, and `oldest_body` finds
what is left of it.

`BODY_DRAIN` reads and drops a request's body, up to `max_drain_bytes`. Past that the
engine gives the body up as for `BODY_REJECT`: it reports `EVENT_REQUEST_COMPLETE`, or
completes the slot at once when it held the bytes, and closes after the response.

## Normal release

`release` is the normal completion path. It succeeds only after both inbound and
outbound HTTP/1 work are terminal. Released slots are reclaimed from the pipeline
head so later responses cannot overtake earlier responses.

The HTTP/1 engine does not bind `http.core.exchange.Exchange` into a slot. The
owner maps an event identity to its application exchange and retains ownership of
that exchange and its body operations.

## Bodies sent from a file

A body that is a range of an open file can leave without passing through a buffer.
It takes two offers, and either may be missing:

- The body's provider lends the range with `core.body.lend_file`. A reader that
  wraps another does not lend, so what it does to the bytes still happens.
- The transport's adapter has `submit_file`. An adapter that encrypts leaves it nil.

A host tries `offer_file` first and reads when it answers `OFFER_BODY`:

    offer_file(engine, slot, reader, most)
        OFFER_OUTPUT   submit_write, and offer again once it completes
        OFFER_BODY     body.read, and give the bytes to offer

The first call puts the head out by itself, so a short body costs less in one `offer`
with its head. Only a body framed by `Content-Length` goes out this way. A write may
send less than it was asked to, and the next offer goes on from there. The end of the
body is still told by `body.read`.

The file is borrowed while `file_pending` is true. The reader can then be neither
read nor finished, and its owner must not close the file. After a failure or a
cancellation the write settles first, and then the reader may be cancelled.

A transport may find that it cannot send this file. The write completes
`IO_UNSUPPORTED` with nothing sent, the connection goes on, and `offer_file` answers
`OFFER_BODY` from then on. A file that ends before its declared length fails the
connection, since the head has promised the rest.

## Rejected request heads

A server engine that cannot parse a request head (the request line or the header
section) does not fail the connection. It reports `EVENT_REQUEST_REJECTED` on the
slot the head arrived in, and `rejection(engine, slot)` names the status the host
owes the peer:

| Parser error | Status |
| --- | --- |
| `ERROR_START_LINE_LIMIT`, `ERROR_TARGET_LIMIT` | 414 |
| `ERROR_HEADER_LINE_LIMIT`, `ERROR_HEADER_BYTES_LIMIT`, `ERROR_HEADER_COUNT_LIMIT`, `ERROR_STORAGE_LIMIT` | 431 |
| `ERROR_BODY_LIMIT` | 413 |
| anything else | 400 |

The rest of the input cannot be framed, so the engine stops reading, discards what
it holds, and drains: the slot's inbound side is complete and abandoned, and no
later request is parsed. Nothing in `parsed` for that slot is trustworthy.

The host answers with `prepare_response` and `offer` as for any slot, and in wire
order behind any request before it. The answer must be a final status of 400 or
above whose framing does not keep the connection alive, such as one carrying
`Connection: close` or a close-delimited body. A response the peer would read as
persistent, a success, or an informational is refused. It is serialized in the
version the head named, or HTTP/1.1 when the version did not parse, and framed for
the method the head named, or GET when it did not parse, so the answer to a HEAD
carries no body. After `release`, `progress_close` closes the connection as in a
graceful shutdown.

A parse failure after the head was reported, in the body or the trailers, still
fails the connection with `ERROR_PARSER`. A client engine fails on any parse error.

## Teardown abandonment

After connection failure or physical close begins teardown, an application exchange
may still have a pending body cancellation even though no more HTTP/1 progress is
possible. `abandon(engine, slot, sequence)` retires that exact protocol slot without
waiting for normal inbound or outbound completion.

Abandonment has these preconditions and effects:

- the connection state must be `FAILED` or `CLOSED`
- the slot must still be live and its sequence must match exactly
- the same slot identity can be abandoned only once
- any borrowed HTTP/1 input for that slot ends at the call
- stale sequences cannot retire a physically reused slot
- application exchange and body state are not accessed

The caller continues to own every pending application body token and its stable
buffer. It must deliver the matching body completion and settle the exchange before
reusing that application storage.

Transport ownership is independent. A pending read, write, shutdown, or abortive
close completion must still be passed to `complete_io`. `destroy` continues to
refuse while any transport operation is pending or any protocol slot has not been
released or abandoned. This ordering lets the owner retire dead protocol state
without losing either application body ownership or transport completion ownership.

## Close ordering

Graceful shutdown uses `begin_graceful` and `progress_close` after admitted messages
finish. Failure shutdown uses `cancel_connection`, drains exact transport
completions, abandons any nonterminal slot identities, then calls `destroy` only
after all independent owners have settled.

`progress_close` first shuts down the write side. A server engine then lingers
before it closes, as RFC 9112 section 9.6 asks: it keeps reading and discards
whatever the peer still sends, such as the rest of a refused request body or
pipelined requests after a close. Closing with that input unread would make the
peer's stack reset the connection, and the peer could lose the response it has not
read yet. Input the engine held when the write side shut is discarded too.

The linger ends at the first of the peer's end of stream, `max_linger_bytes`
discarded, or `linger_timeout_ns` without anything from the peer. A peer that keeps
sending is let go after `idle_timeout_ns` at the latest. A
`linger_timeout_ns` of zero closes right after the shutdown, and a client engine
never lingers. While lingering, `progress_close` submits the reads, `complete_io`
discards what they return, and `process` reports nothing. `next_deadline` includes
the linger deadline, and `tick` at it ends the linger, so the next `progress_close`
closes with any wait still pending. A refused read buffer is retried when the
account is ready, and the linger deadline still applies meanwhile. The total
deadline and cancellation fail the engine as usual.

## Tunnels

After a 101, or a 2xx to a CONNECT, has been written and its request read, the
engine enters `TUNNEL` and `process` reports `EVENT_TUNNEL` once, with the bytes it
had read past the request as the event body. Those bytes stay in the engine's read
buffer, which it keeps, and the engine submits nothing more. The host runs the
tunnel over the same transport, and completions of its own operations never go to
`complete_io`. When the host is done with the tunnel, `end_tunnel` drops what input
the engine held and turns it into a draining engine, so `progress_close` shuts the
connection down gracefully. `cancel_connection` closes it abortively instead.
