# HTTP/2 connection engine

`http.h2.connection.Engine` is an HTTP/2 client and server state machine. It
composes the strict frame codec, transactional HPACK codec, common ordered
transport, and version-neutral service exchange. It never allocates. Stream records
and per-stream and transient buffers are borrowed from a `std.memory.buffers`
account.

## Memory and initialization

`init` receives caller storage for per-connection state:

- the connection read buffer
- bounded inbound and outbound dynamic-table entry arrays and byte arenas
- a control-frame queue
- one `StreamMemory` that decodes a refused header block
- a `std.memory.buffers.Source` and the connection's open account on it, both of
  which must outlive the engine

Everything else is borrowed from the account. `Config` sizes it:

| Memory | Size | Held | Lane |
| --- | --- | --- | --- |
| stream records and the index | `initial_streams` records at first, then doubling | from `init` until `destroy`, growing up to `max_streams` | `connection_lane` |
| stream decoder set | encoded block, fields, strings, and pending entries from `Config.hpack` | from stream allocation until `release_stream` | `stream_lane` |
| kept data | 4 KiB for a body that fits, or 16 KiB at a time | from `keep_data` until it is read, skipped, or its stream released | `data_lane` |
| write buffer | `write_bytes`, or `batch_bytes` once it has grown | while output is staged or in flight | `connection_lane` |
| frame payload | `frame_payload_bytes` | while a frame's payload is copied, and until a DATA event it backs is consumed | `connection_lane` |
| encoder output | what the block takes, up to `max_encoded_block_bytes` of `Config.outbound_hpack`, or `Config.hpack` where that is zero | from `send_headers` or `send_push_promise` until the block's last frame is staged | `connection_lane` |

`init` takes the first record chunk and its index, which is all an idle engine holds.
A refusal there fails `init`. Records live in an `http.core.streams` table, so a record
never moves once handed out. When the table grows, it takes an index of the new size.
The table never shrinks while the connection lives. The engine's own reserve stream is
found through the same index, so an engine stays in place from `init` to `destroy`.

`stream_requests(configured, out)` writes the `STREAM_BUFFERS` requests a stream's
decoder set is acquired with, the same table `acquire_stream_memory` reads.
`stream_footprint(source, configured)` measures that table against a source with
`buffers.source_measure`, so it is the bytes `account.held` grows by when a stream
opens on that pool, at the pool's own class sizes. Both return nothing useful for a
config `init` would refuse, and the footprint is 0 for a source that would refuse the
set. A host sizing lane budgets or admission limits should use the footprint, not the
sum of the requests, since a pool with size classes charges each chunk its class.

A refusal never fails the connection:

- A refused decoder set or record for a peer stream refuses that stream with
  `REFUSED_STREAM`. The reserve stream still decodes the block, so the HPACK context
  stays in step. The refusal registers nothing, since the peer retries a refused
  stream on its own.
- A refused set or record for a local stream makes `open_local` or `reserve_push`
  return 0.
- A refused write buffer makes `submit_write` return false and `offer_data` return
  `OFFER_BLOCKED` with `ERROR_MEMORY`. A refused encoder buffer makes `send_headers`
  or `send_push_promise` return the same, and the dynamic table is left untouched.
- A refused batch is not a refusal of the write. The engine goes on in the buffer of
  `write_bytes`, blocks nothing and registers nothing.
- A refused payload buffer makes `process` return `EVENT_MEMORY_BLOCKED`. The frame
  header is already consumed, so the next `process` retries the buffer first.

A transient refusal (write, payload, or encoder buffer) sets `memory_blocked`. If the
pool was exhausted, or its backing refused, the account is also registered for one
wake-up. After the source reports it ready, drive the connection again. A refusal by
the account's own budget registers nothing, since only the account's own releases
can end it. The engine's next release on the connection lane clears `memory_blocked`,
so `pending_work` reads true again for the work the refusal held back. A release on
the stream lane leaves it set, since every transient buffer is on the connection lane.
A host that raises the budget itself drives the connection again.

A head past the `hpack` limits costs only its stream. With `report_oversized` a server
reports it as `EVENT_REQUEST_OVERSIZED` with an empty `headers`, and the host binds an
exchange to it and answers 431 as it answers any request. Otherwise the engine resets
the stream with ENHANCE_YOUR_CALM, as it does a response or trailers past the limits.
A block past `max_encoded_block_bytes` ends the connection.

The reserve is one inline stream. When the admitted-stream budget is full, or memory
refuses a peer stream, the engine still decodes one refused header block
transactionally before sending `REFUSED_STREAM`. This keeps the connection HPACK
context synchronized under saturation. If the reserve is busy because its
generation was not released, the connection fails with `ENHANCE_YOUR_CALM` instead
of continuing with a corrupt compression context.

`destroy` returns every borrowed record and buffer to the account and the engine to
the state `init` accepts, so one set of caller-owned storage can carry a succession
of connections. It refuses while the transport still
owns a read, write, or close operation, while the application still borrows an
event, and while any stream is live before the connection has closed, because each
of those is a reference into storage the caller is about to reuse. Once the close
completes, streams the host never released no longer block it, including those it
never heard of, and `destroy` releases their memory. A closed stream's header event
can be released without binding an exchange, so a failed engine can always be
destroyed. It clears every initialization guard the
engine holds by value, including both HPACK dynamic tables, the frame parser, and
the frame writer, so no consumer has to reach in and clear one. Both dynamic tables
come back empty: a surviving table would decode the next connection against entries
its peer never inserted. The connection itself is not pooled, only the storage, so
the next `init` takes a fresh transport.

HPACK storage must cover the protocol's 4096-byte initial table size even when the
advertised table size is lower. A lower local size takes effect only after its
SETTINGS bytes complete on the transport. The next peer field block must then carry
the required table-size update.

## Stream table

Every per-event path costs O(changed streams), not O(capacity).

- **Index.** `http.core.streams` finds a stream by its ID, in O(1) expected. The index
  is open-addressed and at most half full. A removal moves up what probed past it, so
  it leaves nothing behind and the index is never rebuilt but to grow.
- **Free list.** Free records form a list, extended whenever the table grows.
  Allocation and `release_stream` are O(1), apart from a growth step. A released
  record is reused first. Every allocation takes a fresh generation.
- **Stream memory.** A stream that decodes header blocks takes its decoder set when
  it is allocated and returns it at `release_stream`. A pushed stream reserved
  locally decodes nothing and takes none.
- **Long heads.** `first_header_count` and `first_header_bytes` are the room that set
  has. A head that needs more borrows fields and strings as large as the `hpack`
  limits for the rest of the stream's life, on the stream lane, which
  `wide_footprint` measures. The connection lane lends the buffer for the block
  itself until it is decoded, one per connection. When the stream lane has no room
  the stream is refused. When the connection lane has none the connection ends with
  ENHANCE_YOUR_CALM, since the block cannot be read. Zero, the default, gives every
  stream the largest buffers from the start.
- **Trailers.** The head of a request or response stays where it was decoded until
  `release_stream`, so a host may keep its views that long. Trailers get fields and
  strings of their own, on the stream lane: the pair a long head left, or another of
  the same size. Trailers past that room, or that the account has no memory for, end
  the stream with ENHANCE_YOUR_CALM.

Each stream also carries links for the engine's work sets. A stream is a member of
a set exactly when its state says it has that kind of work. Every mutation that
can change membership ends in one refresh of every predicate.

| Set | Member when | Consumed by |
| --- | --- | --- |
| retry list (FIFO) | `retry_pending` is set by GOAWAY | `process` |
| window list (FIFO) | the stream is open and owes a WINDOW_UPDATE | output preparation and write completion |
| writable set | writable, headers sent, positive send window, sendable state | `writable_stream` |
| ending list | its last frame is staged or in flight | write completion |
| exchange list | open with a bound exchange | `tick` |
| request list (by deadline) | the peer still owes its half: open, half closed locally, or reserved by a push, and for a local stream its headers are sent | `tick`, `next_deadline` |
| stall list (by deadline) | writable with headers sent, in a sendable state, and a send window at or below zero | `tick`, `next_deadline` |

`Engine.stream_visits` counts the stream records the engine inspects. It is a
diagnostic for tests and does not count O(1) link fixes on neighbouring records.

## Processing and the host loop

`process` returns one event per call. A stream that GOAWAY gave back to the host is
reported first. Each call handles at most 64 inbound frames that produce no event.
When that budget runs out and input remains, `process` returns `EVENT_PENDING`:
progress was made and the host should call `process` again. `EVENT_PENDING` takes
precedence over `EVENT_NEED_READ`.

`EVENT_NEED_READ` means that nothing remains without new input. The engine never
returns `EVENT_NONE` from `process` with work still queued. `EVENT_BLOCKED` means
that input remains and is not parsed, because the answers it could need have no room
until output leaves. Submit the output and call `process` again when a write
completes. A peer that asks faster than it reads is slowed down this way, and never
loses the connection for it. `complete_io` returns
the result of `process` for a read completion, so the same rules apply to it.

```text
loop:
    event = process(engine, now)       # or the result of complete_io
    if event.kind == EVENT_PENDING:    continue
    if event.kind == EVENT_NEED_READ:  submit_read, then wait for a completion
    if event.kind == EVENT_BLOCKED:    submit_write, then wait for its completion
    otherwise:                         handle the event (release or consume it), continue
    whenever a stream is writable:     offer_data until it is blocked
    whenever output may exist:         submit_write until it returns false
    when next_deadline(engine) passes: tick(engine, now) until it returns EVENT_NONE
```

`submit_read` refuses while unparsed input remains, so a host that stops on
`EVENT_PENDING` without calling `process` again stalls the connection.

After a GOAWAY, `EVENT_STREAM_RETRY` events come out in the order the GOAWAY sweep
found the streams, one per `process` call.

### Pending work

`pending_work(engine)` answers whether the engine holds work its host must act on
now, with no new input, no transport completion and no time passing. It is O(1),
allocates nothing and changes nothing, so asking never alters what the engine does
next. A host's audit uses it to find a connection that holds work nobody will drive.
Each part is the same predicate the call that does the work gates on, so the query
and the engine cannot drift apart.

| Work | Driven by | Pending when |
| --- | --- | --- |
| output | `submit_write` | a frame is staged, or one can be framed: the client preface, a queued control frame, a header block, a stream's reset, or a connection or stream WINDOW_UPDATE owed, and no write or close is in flight |
| an event | `process` | a GOAWAY retry is queued, unparsed input remains and its answers have room, or the peer's end of stream has not been reported yet, and the engine has neither failed nor submitted its close |
| data | `writable_stream`, `offer_data` | a writable stream has window, the connection window is open, no other output waits to be framed and the write buffer has room |
| the close | `progress_close` | the engine failed, or sent its final GOAWAY with no active stream, and every output has settled |

These do not count:

- A failed engine's repeated failure event. Its drain and its close do.
- An event the host still borrows. `process` returns only that event until the host
  releases or consumes it.
- Work that needs a buffer the account refused while `memory_blocked` is set: framing
  a new frame, offering data, or retrying a refused payload buffer. The account's
  wake-up drives it, or for a budget refusal the engine's own release on the
  connection lane, which clears `memory_blocked`. A frame already staged needs no
  buffer and still counts.
- Deadlines. `next_deadline` reports them and `tick` enforces them.
- A scope cancelled elsewhere. `tick` finds it, and a host that cancels a scope it
  owns calls `cancel_stream`.
- `finish_graceful`, whose timing is the host's choice.

## Time

Every `now` the engine takes is a `std.chrono.time.Instant`, read with
`time.instant()`. `init`, `process`, `complete_io`, `tick`, `submit_write`,
`set_writable`, `offer_data` and `release_stream` take one, because each of them can
start a timed wait. The engine keeps the latest instant it has seen, and an earlier
`now` counts as that instant, so a step back in the caller's clock never moves a
deadline earlier. An invalid instant is refused. Each deadline is absolute from the
moment it is armed, and progress never refreshes it.

| Deadline | Armed | Cleared | Expiry |
| --- | --- | --- | --- |
| total | `init`, at `total_timeout_ns` | never | the connection fails with `ERROR_TOTAL_TIMEOUT` |
| request wait, server only | `init`, at `header_timeout_ns` | a stream opens | `ERROR_HEADER_TIMEOUT` |
| idle | `init` for a client, and `release_stream` of the last live stream, at `idle_timeout_ns` | a stream opens | `ERROR_IDLE_TIMEOUT` |
| header block | a HEADERS or PUSH_PROMISE frame header, at `header_timeout_ns` | the block's last frame is handled | `ERROR_HEADER_TIMEOUT` |
| write | `submit_write`, at `write_timeout_ns` | the write completes | `ERROR_WRITE_TIMEOUT` |
| connection window | the connection send window is at or below zero while a stream could otherwise send, at `write_timeout_ns` | the window reopens or no stream waits | `ERROR_WRITE_TIMEOUT` |
| stream request | the stream joins the request list, at `request_timeout_ns` | it leaves the list, or becomes a tunnel | the stream alone is reset |
| stream stall | the stream joins the stall list, at `write_timeout_ns` | it leaves the list, or becomes a tunnel | the stream alone is reset |

`request_timeout_ns`, `write_timeout_ns` and `total_timeout_ns` may be zero, which arms
no such deadline, for a host that bounds its exchanges and connections itself. The
default sets no total. The header and idle timeouts are always armed.

PING, SETTINGS, WINDOW_UPDATE and PRIORITY frames refresh nothing, so a peer that
only pings is still idle, or still owes its first request. Buffered bytes do not arm
the request wait, because an HTTP/2 frame cannot be told apart from a request until
its header is parsed, and a HEADERS frame arms the header-block deadline instead.
When a stream opens, the request wait and the idle deadline stop in the same call
and the stream's own deadline takes over, so the connection is never counted by
two timers or by none. A stream that stays live after the peer finished its half,
while the host still holds it, is bounded only by the total deadline.

A stream stays on a timed list with the deadline it joined with, and leaving the
list ends the timer. A stall that ends and later starts again is a new stall. Each
timed list is kept in deadline order: a stream is inserted behind every member due
no later, walking back from the tail. Every member of a list is armed with one
duration from the non-decreasing clock, so the walk stops at once, and a member
armed with a different duration is still placed correctly. `tick` and
`next_deadline` read only the list heads, so they never scan the streams.

`next_deadline` returns the earliest deadline `tick` would enforce, with `active`
false when none applies: an uninitialized engine, or one that is closing or closed.
A failed engine reports only its write deadline. A host with a timer wheel arms one
timer at that instant, calls `tick` until it returns `EVENT_NONE` or a connection
event, and queries again after every call that takes `now`. A failed engine never
returns `EVENT_NONE`: every `tick` and `process` repeats its failure event, so a host
that loops on `EVENT_NONE` alone would never leave it. The engine scope's own std deadline is the host's
and is not included, but when it fires `tick` fails the connection with
`ERROR_TOTAL_TIMEOUT`.

`tick` reports one expiry per call:

- An expired stream deadline queues RST_STREAM(CANCEL), times out the bound
  exchange, closes the stream, and returns `EVENT_STREAM_RESET` with `code`
  `H2_CANCEL` and `error` naming the timeout. The connection carries on.
- An expired connection deadline fails the connection and returns the new
  `EVENT_TIMED_OUT`. `process` and `tick` keep returning it. The connection scope is
  timed out when the close is submitted, and the close reports
  `lifecycle.DEADLINE`.
- Every connection timeout but a write timeout queues GOAWAY(NO_ERROR) with the last
  admitted stream, and the host drains it as after any failure. Each drain write has
  its own write deadline, and `tick` still enforces it on the failed engine. A drain
  the peer does not read drops the unsent output and closes at once.
- The drain runs only while the connection scope lives. A host may end the scope at
  any point after the failure, for example on its own stop path. The next `tick`,
  `submit_write` or write completion then drops the unsent output and submits the
  close, so the engine still reaches `CLOSED`. A host that cancels the scope should
  call `tick` afterwards, since the engine learns of the change no other way.
- A write timeout, from the write deadline or the connection window, queues nothing.
  A peer that does not take data will not read a GOAWAY either. Pending output is
  dropped and the close is submitted at once. The transport cancels a write still in
  flight, and `complete_io` still takes that completion.

## Cancelling exchanges

A host that cancels an exchange scope it owns must call `cancel_stream` for that
stream. The call is O(1). It queues RST_STREAM, cancels the bound exchange, and
closes the stream. The engine cannot learn about a scope change any other way.

A server that has sent a complete response while its client still sends the body
calls `stop_receiving` with `H2_NO_ERROR`. The client is told to stop, what had
arrived unread is dropped, and the exchange is left as it is.

`tick` is only the fallback for scopes cancelled elsewhere. It walks the exchange
list, which costs O(open exchange-bound streams), and it reports the first
cancelled one, after any expired deadline. Call it from a timer, not once per event.

## Exchange closure

Every exchange the engine closes records why on `Completion.closure`
(`http.core.exchange.Closure`), so the holder of the exchange learns its fate
without correlating connection events. `code` is the HTTP/2 error code that went
on the wire or came from it. Whoever ends the scope owns the cause: an exchange
whose scope the caller ended first keeps `CAUSE_CALLER` however the engine later
closes its stream.

| Path | Cause | `code` |
| --- | --- | --- |
| connection failure, other than below | `CAUSE_CONNECTION` | the GOAWAY error |
| connection failure with `ERROR_TRANSPORT` | `CAUSE_TRANSPORT` | the GOAWAY error, `detail` 0 |
| connection timeout (`ERROR_*_TIMEOUT`) | `CAUSE_TIMEOUT` | the GOAWAY error |
| connection scope cancelled (`ERROR_CANCELLED`) | `CAUSE_CALLER` | `H2_CANCEL` |
| peer RST_STREAM | `CAUSE_PEER_RESET` | the peer's code |
| stream error, `cancel_stream`, `abandon_exchange` | `CAUSE_LOCAL_RESET` | the RST_STREAM code |
| request or stall deadline | `CAUSE_TIMEOUT` | `H2_CANCEL` |

A GOAWAY retry detaches the exchange intact, so it carries no closure.

## Complexity

| Path | Cost |
| --- | --- |
| stream lookup, allocation, release | O(1) expected |
| `process`, per call | O(bytes parsed), capped at 64 frames |
| window flush, per output or completion | O(1) |
| `writable_stream` | O(writable set) |
| `tick` | O(1) for deadlines, then O(open exchange-bound streams) |
| `next_deadline` | O(1) |
| `pending_work` | O(1) |
| joining a timed list | O(1) while every member shares one duration |
| PRIORITY frame or HEADERS priority block, exclusive or not | O(1) |

These passes still cover the whole table. None of them runs on a routine path:

- `fail_connection`, once per connection
- a received GOAWAY, once per GOAWAY
- a peer SETTINGS change to `INITIAL_WINDOW_SIZE`, once per such frame
- the acknowledgement of a local SETTINGS frame, once per `send_settings`
- `init`
- table growth, which fills a larger index once per doubling of the table

## Preface and settings

Clients write the 24-byte connection preface before their initial SETTINGS. Servers
do not emit HTTP/2 frames until that preface is validated byte for byte. In both
roles, the peer's first frame must be a non-acknowledgement SETTINGS frame.

`send_settings` permits one outstanding local settings transaction. Header-table,
initial-window, frame-size, concurrency, header-list, push, and extended-CONNECT
values are validated before queuing. Peer initial-window changes are applied to every
live stream using signed windows and fail before exceeding the protocol range.

`Config.connection_window_size` expands the connection receive window with an
initial WINDOW_UPDATE. It and every stream receive window are hard budgets. Incoming
DATA charges both windows including padding. Only bytes returned through
`consume_data`, `read_data` or `skip_data`, plus padding consumed by the engine,
become eligible for a later WINDOW_UPDATE.

The engine reads nothing more while a DATA event is held. A host whose service
is not ready for the bytes calls `keep_data`, which moves them into a buffer of
their stream, and the engine reads on for the other streams. `read_data` copies
out what a stream has received, kept bytes first, `arrived_data` counts it, and
`skip_data` drops it. `oldest_data` names the first run of those bytes in place, for a
host that lends them out and tells `consume_data` afterwards how many were read. A stream never keeps more than its window, and releasing it
gives the connection's window back what nobody read, a held DATA event with it. Where the account has no
room, `keep_data` answers false and the rest of the event stays held.

## Streams and exchanges

Stream IDs are role-correct, monotonic, and bounded to 31 bits. The engine implements
idle, reserved-local, reserved-remote, open, half-closed-local,
half-closed-remote, and closed states. Closed slots keep their generation until
`release_stream` succeeds, so stale application references cannot address a reused
stream.

An inbound request header event exposes decoded pseudo-fields and the offset of the
first regular field. Before releasing that event, initialize a common
`http.core.exchange.Exchange` with the event generation and stream ID, then call
`bind_exchange`. `dispatch` begins that exact exchange and invokes a common service.
The protocol engine never owns application request or response objects.

If GOAWAY rejects an unprocessed local stream, `EVENT_STREAM_RETRY` preserves its
generation. `detach_exchange` transfers the bound exchange back to the caller before
the closed stream slot is released. Other reset and connection-failure paths cancel
the bound exchange. During owner teardown, `abandon_exchange` transfers a bound
exchange from an exact closed stream generation after initiating cancellation when
needed. The caller then owns any pending body completion. The engine cannot address
the detached exchange, and the stream slot can be released without waiting for that
completion.

A host that answered a CONNECT with a 2xx ends its exchange and calls `open_tunnel`. The
engine lets go of the exchange and the stream goes on, with DATA as what the tunnel
carries. No deadline of a message applies to it from then on, so the host bounds how
long it may be silent. Flow control applies as before, and `offer_data`, `consume_data`,
`cancel_stream` and `release_stream` serve the stream as they do any other.

## Headers and bodies

`send_response` takes a response's status and the fields an HTTP/1 response is written
from, and leaves out the ones only HTTP/1 has. `send_headers` takes a list with the
pseudo-fields in front, for a request, trailers, or a response that has one. How long a
block may be is for `Config.outbound_hpack` to say. The memory for it follows its own
length.

Header blocks may span any number of HEADERS, PUSH_PROMISE, and CONTINUATION frames.
No control frame can interleave with an outbound continuation sequence. Incoming
blocks, those of a promise on a call that is over among them, commit their shared
HPACK table before HTTP semantic validation, as required
to keep compression synchronized even when one stream is reset.

The semantic validator is `http.core.section`, shared with the HTTP/3 engine since
the two protocols carry the same field-section rules. It enforces:

- required, unique, ordered request and response pseudo-fields
- ordinary CONNECT and negotiated extended CONNECT shapes
- valid methods, schemes, paths, authorities, and three-digit statuses
- valid field names and values. A received name must be lowercase, since an uppercase
  name is malformed on the wire. A caller's name may use any case, because field
  names are case-insensitive: the HPACK encoder writes it lowercase, and the
  pseudo-field and connection-specific checks below compare it without case
- rejection of connection-specific fields and TE values other than `trailers`
- matching Host and `:authority` values
- trailer field restrictions
- identical numeric content lengths, exact body byte counts, and bodyless response
  rules

Inbound DATA events borrow the frame-payload buffer and block another read until all
bytes are consumed. Outbound DATA is copied into the engine write buffer before the
call returns. The application pointer is never retained across a transport
submission.

## Flow control and prioritization

`set_writable` marks streams with application DATA available. `writable_stream` uses
smooth weighted round robin over the writable set. A stream is in the set when it
is marked writable, has sent its initial headers, has a positive send window, and
is open or half-closed (remote). The connection window gates the whole scheduler.
Streams outside the set are never visited and their credit does not change.

Each selection adds every member's weight to its credit and picks the highest
credit, taking the lowest stream ID on a tie. The winner is then charged the set's
total weight. This is the same algorithm the engine used when it scanned the whole
table, so the order is the same. While the set stays unchanged, each period of
`sum(weights)` selections gives every member exactly `weight` turns, and no
member waits more than one period.

`offer_data` accepts only the selected stream, copies no more than all negotiated
and configured frame and window limits, and reports partial consumption. An offer of
nothing but the end of the body needs no window and no turn, so any stream may make it
once what was staged before has left it room.

### One write, many frames

Frames gather in the write buffer until `submit_write` hands it to the transport, in
the order they were staged and from any number of streams. A host that offers data
until it is blocked, and then submits, sends whole responses in one write.
`submit_write`, `send_headers` and `writable_stream` first stage whatever waits ahead
of data: resets, control frames and the header block being sent.

The buffer starts at `write_bytes`. It grows to `batch_bytes` when a stream offers a
full frame, or when the frames outgrow it, so an exchange of small messages never
asks for the larger one. A DATA frame that would not fit is cut to fill the buffer
unless the room left is less than 256 bytes. Over TLS, a `batch_bytes` that is a
multiple of the record size fills every record.

Window, state and HPACK effects take hold as each frame is staged. A stream's own half
closes only when the write that carries its last frame completes.

`moved_stream` names each stream with a frame in a write of which the transport took
something, once until it takes more. A host learns from it that a response has left,
and which of its responses still move. What a write took is not split by stream, so a
partial write names every stream it carries.

RFC 9113 deprecates the PRIORITY dependency signal and lets an endpoint ignore it.
The engine therefore keeps no dependency tree. PRIORITY frames and HEADERS priority
blocks are parsed and validated, and their dependency and exclusive bits are then
ignored. Only the weight is stored, and only weights affect scheduling. The
weighted scheduler gives bounded fairness with no starvation and allocates no idle
priority nodes. Handling a priority signal is O(1), exclusive or not.

A stream that depends on itself is a stream error of type PROTOCOL_ERROR (RFC 9113
section 5.3.1). When the signal arrives in a HEADERS frame, the engine still decodes
the rest of the header block, so the shared HPACK context stays in step. The stream
is reset after that. `set_priority` refuses a self dependency or a weight outside
1..256. `send_priority` writes the caller's dependency and exclusive bits to the
wire unchanged, as the caller's signal to the peer, and stores only the weight.

## Shutdown and ownership

PING acknowledgements, SETTINGS acknowledgements, window updates, and GOAWAY frames
use the bounded control queue, as does the reset that answers a frame on a stream the
engine no longer has. The reset of a stream it has waits in the stream's own record,
so any number of streams can end at once. `release_stream` still succeeds at once,
and the record is free again when the reset is framed. Partial writes retain the stable engine
buffer until the matching transport completion. Stale or mismatched completion
tokens fail the connection.

`begin_graceful` queues the first GOAWAY with the maximum stream ID. A host may call it
at any time before the connection has failed or closed, also when the peer has sent a
GOAWAY of its own or has not sent its preface yet.
`finish_graceful` queues the final GOAWAY with the highest admitted remote stream.
Existing streams may finish between those frames. `progress_close` begins to close
only after the final GOAWAY, all admitted streams, all header continuations, and all
queued output have settled.

A server engine then shuts its write side and lingers, as the HTTP/1.1 engine does. A
peer that is reading a body sends WINDOW_UPDATE frames all the time, and one that meets
a closed socket resets the connection before the peer has read the rest. So the engine
reads on and discards until the peer closes, `max_linger_bytes` have come, or the peer
has sent nothing for `linger_timeout_ns`. A peer that keeps sending is let go after
`idle_timeout_ns` at the latest. The host calls `progress_close` until the close is
submitted: it submits the shutdown, each read, and the close. `next_deadline` and `tick`
include the linger. A shutdown that a peer holds back has `write_timeout_ns`. A
`linger_timeout_ns` of zero closes at once, as does a client engine, or one whose host
calls `forgo_linger`.

A protocol failure does not linger. It flushes one error GOAWAY when possible, cancels
every bound exchange, and closes after that output completes. Output that can never be
written is dropped at the failure, so the close is not held for it: a server that has
not received the client preface writes nothing unless it has begun a graceful close, and
nothing is written once the connection scope has ended, for example after the host
cancels it.