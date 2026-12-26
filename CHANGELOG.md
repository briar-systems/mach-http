# Changelog

## [Unreleased]

## [0.35.0] - 2026-12-26

### Changed

- **Breaking:** `submit_write` of the HTTP/1.1 engine takes the time, as the HTTP/2 engine's does. #340
- `moved_stream` of the HTTP/2 engine names every stream of which a write took something, and not only the ones that closed. That of the HTTP/3 engine also names a stream when the transport took only a part of its output. A host can tell from it which of its requests move. #340

### Fixed

- **`write_timeout_ns` of the HTTP/1.1 engine is the time of one write, as it says.** It ran from the head of a response to its last byte, so a response that took longer was cut though its client was still taking it, and so was one whose host had nothing to send for that long. The same went for a client's request. #340
- An empty DATA frame that ends an HTTP/2 stream no longer waits for the send window, which it does not count against. The peer waited for the end until it granted more. #341
- A PUSH_PROMISE on a call that the client has given up is refused, and its header block read for the field table. It failed the connection with `PROTOCOL_ERROR`, and every other call on it. #341

## [0.34.0] - 2026-12-26

### Added

- `method.EXTENDED_CONNECT` is the CONNECT that names a protocol (RFC 8441 and RFC 9220), and `Method.protocol` is that protocol. It has a target with a path, the router takes it where it takes a GET, and its 2xx has no content. It was a plain CONNECT before, whose target may only be an authority, so a request could not hold one. #334
- `open_tunnel` on the HTTP/2 and HTTP/3 engines leaves a stream to a tunnel once its exchange has ended. The request and stall timeouts and the body limits of a message no longer apply to it. #334
- A `transport.Adapter` may have no runtime, for a byte stream that is not a socket's. #334

### Changed

- HTTP/3 output that the transport took only in part, saying it is blocked, waits until the stream is writable. It was offered again at once. #332
- `negotiation.server` takes an extended CONNECT by the request's own method and refuses one that asked for a protocol other than `websocket`. #334

### Fixed

- A header block that arrives for an HTTP/2 stream that is over reaches the field table the two sides share, and the stream alone is reset. An answer still on its way when a client had given its call up and released the stream failed the connection with `PROTOCOL_ERROR`, and every other call on it. Trailers for a request a server was done with were skipped unread, as was a second head that did not end its stream, so a later block could fail the connection with `COMPRESSION_ERROR`. A server reads one such block for each request the client made, which is all its trailers can come to, and ends the connection with `ENHANCE_YOUR_CALM` on more. #336
- `release_stream` in the middle of one of the stream's header blocks reads the rest of it without the stream. It went on reading into memory that had been given back. #336
- **`init` of the HTTP/2 engine refuses an inbound table with fewer entries than one for every 32 bytes of `hpack.max_dynamic_table_bytes`.** With fewer, entries the peer still referred to were dropped, and the connection failed with `COMPRESSION_ERROR` once enough short fields had come. A host with 4096 bytes needs 128. #336
- An extended CONNECT whose `:path` does not begin with a slash is malformed, as it is for any other request. #334

## [0.33.3] - 2026-12-26

### Changed

- An HTTP/1.1 engine lets go of its read buffer when its connection becomes a tunnel and the peer sent nothing past the upgrade. It held the buffer until the tunnel ended. #329

## [0.33.2] - 2026-12-25

### Fixed

- An engine starts the same whatever its record held before. `init` left some fields as the last connection had them, so over HTTP/1.1 one connection that could not send a file straight from disk kept every later one on the same record from doing so. #326

## [0.33.1] - 2026-12-25

### Fixed

- `begin_graceful` works at any time before an HTTP/2 or HTTP/3 connection has failed or closed. It was refused once the peer had sent a GOAWAY, and before the peer had sent its preface or settings, which left a host no orderly way to close. A server that closes before the preface now sends its settings and its GOAWAY. #319
- An HTTP/2 server that closes in order lingers like an HTTP/1.1 one, so a peer that still sends WINDOW_UPDATE frames gets the end of what it is reading. It lost everything still on its way when the connection was reset. `linger_timeout_ns` and `max_linger_bytes` in the engine's configuration set the bounds, and 0 turns it off. #321
- A linger is over when the peer has been quiet for `linger_timeout_ns`, over HTTP/1.1 too. It was over after that time whatever the peer sent, which cut off a slow one. A peer that keeps sending is let go after `idle_timeout_ns`. #321
- An orderly HTTP/3 close waits until the peer has acknowledged the streams this side is done with. The QUIC close discarded what was still on its way, so a peer lost the end of the last responses. `close_ready` says that only the close is left, and `forgo_linger` closes without the wait. #323
- An HTTP/3 connection whose close the transport refused for now is closed later. A failed one was no longer taken as failed, so nothing asked again. #323
- A SETTINGS frame no longer moves a draining connection back to `OPEN`. #319

### Changed

- `http.server` reads its time from `std.chrono.monotonic`, so a test that stops that clock holds the server's deadlines and decides when they pass. Needs std 11.11. #217

## [0.33.0] - 2026-12-25

### Added

- `http.core.streams` is the table of a multiplexed connection's streams and the lists they are on, and `http.core.content` counts a message's content against what its head said. The HTTP/2 and HTTP/3 engines each had their own of both. #292

### Changed

- **Breaking.** `h2.connection` and `h3.connection` lose `NO_SLOT`, `StreamIndexEntry` and, in HTTP/2, `StreamLink` and `StreamList`, and the fields of `Stream` and `Engine` that held them. An engine stays in place from `init` to `destroy`. #292
- **Breaking.** `h1.connection` and `h2.connection` no longer end a connection for its age unless `total_timeout_ns` says so. Both defaulted to 300 seconds, however busy the connection. #174
- `h2.connection` takes 0 for `request_timeout_ns`, `write_timeout_ns` and `total_timeout_ns` as no limit, as `h1.connection` does. #174
- **Breaking.** `h1.connection.Engine.memory_blocked` is `Engine.refused`, which keeps the refusals of the read buffer, the write buffer and the slot set apart, and the function `memory_blocked` says whether there is any. One flag for all three was cleared by whichever was granted last, so a request that waited for memory could count as a slow client. #164

### Fixed

- The HTTP/2 client takes the answer to a `HEAD` that states a length and ends with an empty DATA frame, where it reset the stream. Both engines let a server send one. #292

## [0.32.5] - 2026-12-25

### Added

- `h1.connection.oldest_body`, `h2.connection.oldest_data` and `h3.connection.oldest_data` name the oldest bytes an engine holds for a stream without copying them, for a host that lends them to a reader. #311

### Changed

- `h2.connection.consume_data` takes the oldest bytes a stream has received, kept ones first, where it refused a stream that had kept any. #311

## [0.32.4] - 2026-12-25

### Added

- `http.core.date` reads and writes the dates that fields carry, and `http.core.retry_after` reads how long a response asks to wait. #306

### Fixed

- A successful response to CONNECT is read whatever it says of a body, where one with `content-length` or `transfer-encoding` was refused. #308

## [0.32.3] - 2026-12-25

### Added

- `h3.connection.keep_data`, `arrived_data` and `read_data`, which the HTTP/2 engine already has. A host whose reader is slow keeps that stream's data and the engine goes on with the others, where it reported the same `EVENT_DATA` on every call until it was read. #303

## [0.32.2] - 2026-12-25

### Fixed

- The response to a client's `HEAD` over HTTP/2 or HTTP/3 may state a `content-length` where no exchange is bound to its stream. The engines take the method from the head of the request, where they asked the bound exchange, so a client without one had the response refused. HTTP/3 refused it either way, and a 304 that states one. #301

## [0.32.1] - 2026-12-25

### Added

- `h1.parser.Limits.header_fields` holds a message's header block to field limits of the caller's, which the parsed block then carries. A field past them is reported as a limit. Left zeroed, a name and a value may each be as long as a line, as before. #298

## [0.32.0] - 2026-12-25

### Added

- `send_response` of `h2.connection` and `h3.connection` takes a response's status and the same `field.Fields` that `h1.connection.prepare_response` takes, and leaves out the fields only HTTP/1 has. A host no longer builds a list with a `:status` in front. `section.response_bytes` and `encoded_bytes` tell how large the outbound HPACK and QPACK limits have to be for what a response's own limits allow.
- `http.core.head` keeps track of where a head is put together. The three connection engines share it.

### Changed

- **Breaking:** a head that is sent takes the memory it needs and no more, over every version. An engine keeps room for a short one and borrows a chunk for a longer one until it has left, so how long it may be is for the limits of its fields alone. HTTP/1 no longer refuses one past `slot_scratch_bytes`, and HTTP/3 takes `outbound_qpack` limits past `output_bytes`. HTTP/2 borrows what each block takes, where it borrowed what the longest could, and no pending entries. `h1.connection.SlotMemory` and `h3.connection.StreamMemory` hold a `head.Room`, and `h2.connection.Engine` has `header_room` for its five fields.
- An HTTP/3 request borrows no references where `outbound_qpack.max_table_capacity` is 0.
- `h3.connection.wide_footprint` counts the output of a long head beside what one that is read borrows.
- HTTP/1 trailers are written from their fields and take no scratch. They have to stay as they are from the end of the body until the message is written.
- HPACK and QPACK strings are Huffman coded only where that is no longer than the string.

## [0.31.0] - 2026-12-25

### Removed

- `http.client` and its modules `client`, `dns`, `memory`, `policy`, `pool` and `url` (#291). The engines' client role stays. Programs that make requests use mach-fetch, which speaks HTTP/1.1 today and does not follow redirects or use a proxy (briar-systems/mach-fetch#16).

## [0.30.4] - 2026-12-24

### Added

- `field.bounded` tells whether a block of fields agrees with its storage and is within a bound, without reading a field (#288).

### Changed

- A block of fields is read once as it is built and once as it is sent, and the layers between check its counts and limits alone (#288). `append` and the parsers read every byte that comes in, and the HTTP/1, HTTP/2 and HTTP/3 encoders read every byte that goes out, as before. Only a host that writes `Fields.items` itself can tell: `validate_request`, `commit_response`, `validate_committed_response`, `append_informational` and `framing` no longer report a byte that may not be sent, and the encoder refuses the message instead.

## [0.30.3] - 2026-12-24

### Changed

- Field names and values are checked eight bytes at a time where the target loads a word at any address (#285). What is accepted does not change. An HTTP/1 serializer checks the fields it was given once less.

### Fixed

- `h2` refuses a header block whose first table size update is above the smallest limit it was given (#273). Only a host that lowers `SETTINGS_HEADER_TABLE_SIZE` and raises it again on a live connection could meet one.

## [0.30.2] - 2026-12-24

### Fixed

- An `h1` server names 431 and not 400 for a request of more than `parser.max_headers` fields (#281). The parser reports it as `ERROR_HEADER_COUNT_LIMIT`, where it was `ERROR_INVALID_FIELD`.

## [0.30.1] - 2026-12-24

### Added

- `outbound_hpack` in the `h2` config bounds the header blocks a connection sends apart from the ones it receives (#278). Left zero, `hpack` bounds both as before.

## [0.30.0] - 2026-12-24

### Added

- `report_oversized` in the `h2` and `h3` server configs reports a request whose head is past the limits as `EVENT_REQUEST_OVERSIZED`, so a host can answer 431 (#271). It is off by default, and the engine then resets the stream.
- `first_header_count` and `first_header_bytes` for `h2`, and `first_field_count` and `first_section_bytes` for `h3`, set the room a stream's decoder has at first (#271). A longer head borrows buffers as large as the limits, so a host can allow large heads without holding memory for them on each stream. `wide_footprint` is what they are charged at. Zero, the default, keeps the largest buffers on every stream.

### Changed

- **Breaking:** `h1.parser.init_request` and `init_response` take no line buffer (#275). A line is read into the storage and its parts stay there, so `max_header_line` can be as large as `max_header_bytes` and a slot of `h1.connection` borrows one buffer less. The storage holds the lines as they are on the wire, and `slot_storage_bytes` now defaults to 49152.
- **Breaking:** `h3.qpack.field_decoder_init` takes no scratch buffer (#271). Strings are decoded where they stay, so an `h3` request set is one buffer smaller and `REQUEST_BUFFERS` is 7.
- **Breaking:** `h2.hpack.decoder_feed` and `h3.qpack.field_decoder_feed` answer `DECODE_DROPPED`, and not `DECODE_ERROR`, for a block past a field, string or list limit, and `DECODE_NEED_ROOM` for one that outgrew buffers smaller than the limits (#271).

### Fixed

- Trailers no longer overwrite the head of their request or response. `h2` and `h3` decoded both into the same storage, so a host that kept a request's views while its body arrived saw them change. A head now stays as it was until `release_stream`, and trailers get as much room as a head has at first.
- A head past a limit no longer ends the whole `h2` or `h3` connection (#271). The block is read to its end, so the shared table stays in step, and only its stream is reset or answered. A block past the encoded limit still ends an `h2` connection.
- An `h3` head whose string is over `max_field_bytes` was reported as a decompression failure (#271).

## [0.29.5] - 2026-12-24

### Fixed

- An `h3` server reports a request whose body is over `messages.request_body.max_bytes`, declared or received, as `h2` does (#268). It reset the stream, so a host could never answer 413. The host's body reader enforces the limit. A response a client receives is still bounded by the engine.
- An `h1` server names 413 and not 400 for a request that declares more than `parser.max_body_bytes` (#268).
- An `h1` server that drains more than `max_drain_bytes` of an unread body gives the body up and closes after the response (#268). It failed the connection, and a response that had not left was lost.

## [0.29.4] - 2026-12-24

### Added

- `h2.connection.keep_data` moves a DATA event the host cannot use yet into a buffer of its stream, so one slow reader no longer stops the connection's other streams (#264). `arrived_data`, `read_data` and `skip_data` tell, read and drop what a stream has received. `Config.data_lane` is the budget lane the buffers are charged on, 0 by default.
- `h2.connection.stop_receiving` asks a client to stop a request body nobody reads, once the response has left (#265). It sends RST_STREAM with NO_ERROR and leaves the exchange alone.

## [0.29.3] - 2026-12-24

### Added

- `h1.connection.offer_file` sends a body straight from its file, where the transport can (#261). A body's provider offers its file with `core.body.lend_file`, and an adapter takes one with the optional `submit_file`. A provider or an adapter without them works as before.
- `core.transport.IO_UNSUPPORTED` completes a write from a file that cannot be sent that way. Nothing was sent, and the write side stays open.

## [0.29.2] - 2026-12-24

### Added

- `h2.connection.Config.batch_bytes` is what the HTTP/2 write buffer grows to for a stream that sends full frames (#258). It is 0 by default, which keeps the buffer at `write_bytes`. An account with no room for it goes on in the smaller buffer.

### Changed

- The HTTP/2 engine sends as many frames as fit in one write, from any streams (#258). It sent one. `offer_data` is taken while output is staged and there is room, so a host that offers until it is blocked and then calls `submit_write` sends a whole response at once.
- The header encoder's buffers go back once the block is staged. They were held until it was written.

## [0.29.1] - 2026-12-24

### Fixed

- `h2.send_headers` sends a server's 1xx head (#255). It goes out as HEADERS that doesn't end the stream, and the stream still owes its final head. It used to be refused as a malformed response, so HTTP/2 had no `100 Continue` and no `103 Early Hints`. One that would end the stream is refused.

## [0.29.0] - 2026-12-24

### Added

- `h2.moved_stream` and `h3.moved_stream` name the streams an engine moved without an event, once each: a response whose last frame left, and over HTTP/3 also output that reached the transport (#242). A host can act on them instead of polling every stream, and an HTTP/3 host must ask after `process` to send a response as fast as the transport takes it: nothing else says that a stream can take more until a write is blocked. `has_moved` in both says whether one waits to be named.
- `h2.connection_footprint` measures the most a connection borrows on `connection_lane`, like its HTTP/3 counterpart (#242).
- `h3.stop_receiving` ends the receive side of a request stream alone (#246). A server that answered before it had the whole request says H3_NO_ERROR with it, as RFC 9114 section 4.1 has it.

### Changed

- `h3.release_stream` no longer fails while the peer has not acknowledged the stream (#242). The buffers go back at once, and the record when `process` finds the transport done with it.
- **Breaking:** `h3.Config.max_pending_release` and the `pending_release` fields of `h3.Storage` are gone (#244). A stream that waits for the peer's acknowledgment keeps its own record, and rejected ones have eight places in the engine, so an idle connection pays nothing for the streams it could have. A burst of rejections no longer fails the connection.
- **Breaking:** `h2.process` can return the new `EVENT_BLOCKED`: input waits because its answers have no room until a write completes (#244). Submit the output and call it again on the completion.

### Fixed

- A peer that asks for no more of one HTTP/3 stream no longer loses the connection (#252). A write or a finish the transport answers `TRANSPORT_CANCELLED` ends that stream with `EVENT_STREAM_RESET` on a server. A client drops the rest of its request and reads the response. On a critical stream it is H3_CLOSED_CRITICAL_STREAM, where it was H3_INTERNAL_ERROR.
- `body.drain` and `body.reject` take over a read that is still open, as `cancel_reader` does (#250). A service that answers while it waits for more of the body leaves one.
- An HTTP/1 client whose write fails goes on reading, and fails only when no response comes (#247). A server that refuses an upload, answers and closes used to have its answer lost.
- Any number of HTTP/2 streams can be refused, cancelled or time out at once (#244). Their resets shared the control queue, so more than it held failed the connection with ENHANCE_YOUR_CALM. Each now waits in its stream's record.
- DATA on a refused or unknown HTTP/2 stream is credited back to the connection's window (#244). It used to shrink the window for the rest of the connection.

## [0.28.0] - 2026-12-24

### Changed

- **Breaking:** the HTTP/3 engine borrows the peer's critical stream buffers, both QPACK dynamic tables with their sections, and the instruction queues from `h3.Storage.source` on `connection_lane`, and gives them back when they hold nothing (#239). `h3.Storage` keeps `source`, `account` and `pending_release`, and `CriticalMemory` is gone. An idle connection with empty tables holds only its stream records and index. A refused buffer is back pressure: the stream waits unread and `process` returns `EVENT_MEMORY_BLOCKED`.
- **Breaking:** `h3.Config` has `critical_bytes`, `encoder_queue_bytes` and `decoder_queue_bytes`, which size what `Storage` used to (#239).
- An HTTP/3 stream record is 1,000 bytes instead of 1,536 (#239). A request's field decoder and held headers live in its request set, so `REQUEST_BUFFERS` is 8.

### Added

- `h3.connection_footprint` measures the most a connection borrows on `connection_lane`, for sizing its budget (#239).
- A QPACK dynamic table and its outstanding sections can be opened without memory: `qpack.table_open`, `table_bind`, `table_unbind`, `table_entries`, `sections_open`, `sections_bind` and `sections_unbind`. `encoder_stream_inserts` and `field_decoder_dynamic` tell when they need it (#239).

## [0.27.1] - 2026-12-23

### Changed

- Huffman coding and static table lookups in HPACK and QPACK read constant tables (#232).
- A frame's payload is inspected once and copied as a block, in the http/2 reader and writer (#233).
- Field names and values are judged by a constant byte set (#234).

## [0.27.0] - 2026-12-22

### Changed

- **Breaking:** the std dependency moves to `^11.0.0`, so a project that also depends on std moves with it. Building needs mach 8.23.0 or later.
- encoding `^0.2.0` is required.
- The `test/h3-quic` integration project stays on std 10 until mach-quic moves to std 11.

## [0.26.2] - 2026-12-11

### Changed

- The compiler range is `^8`, and dependencies are pinned in `mach.toml` (mach#5311).

## [0.26.1] - 2026-12-11

### Changed

- The compiler range admits mach 8: `mach = ">=7.17.0, <9"`, and dependencies move to releases that admit it.
- The `test/h3-quic` integration project stays on mach-quic 0.27 until mach-quic moves to mach 8.

## [0.26.0] - 2026-11-23

### Changed

- **Breaking:** Migrated to Mach 7 (`mach = "^7"`).
- **Breaking:** Updated dependencies to `mach-std` `^10.0.0` (v10.0.0) and `mach-encoding` `^0.1.0` (v0.1.0).


## [0.25.1] - 2026-09-28

### Added

- A fuzz lane in `test/fuzz`, on the same driver as mach-tls's, with a boundary per untrusted-input entry point: the h1 parser, h2 frames, hpack blocks, huffman and integers, h3 varints, frames and stream prefaces, the qpack encoder and decoder streams and field sections, `section.validate`, websocket frames and handshakes, router dispatch and capture decoding, and `client.url.parse`, with a checked-in corpus. `mach build test/fuzz` runs on every pull request and the replay runs on the heavy tier (#185).

### Changed

- Requires mach 6.5 (`mach = "^6.5"`). `VERSION` is `$mach.project.version`, so `mach.toml` is the only place the version lives, and CI seeds mach v6.5.0 (#215).
- Dependencies: requires mach-std 9.4, selected by `version = "^9.4"` with the gitlink at v9.4.1, which maps a guard page below every linux thread stack. `test/fuzz` and `test/load` follow, and `test/h3-quic` moves to mach-quic 0.25.0 (`version = "^0.25"`), with crypto 0.26.0 and tls 0.16.0 under it. The public API is unchanged.

### Fixed

- `qpack.sections_init` clears every reference slot. It did not reset its index before clearing them, so the first slots kept whatever the storage held (#185).
- A CANCEL_PUSH, GOAWAY or MAX_PUSH_ID frame with a payload byte after its integer fails with `ERROR_FRAME`, where it answered `ERROR_STATE` (#219).

## [0.25.0] - 2026-09-27

### Added

- `h1.connection.Config.linger_timeout_ns` (default 5s, zero for no linger) and `h1.connection.Config.max_linger_bytes` (default 1 MiB), which bound how long and how much a closing server connection reads and discards (#180).

### Changed

- Breaking: `h1.connection.Config` has the two linger fields, so a `Config` literal must name them. A host that starts from `config_default` picks up the defaults with no change (#180).
- A server engine lingers before it closes: after its write side is shut it reads and discards what the peer still sends until the peer's end of stream, `max_linger_bytes`, or `linger_timeout_ns`, then closes. Client engines close right after the shutdown as before. The idle and request-wait deadlines are off while lingering, and the total deadline and cancellation still fail the engine (#180).
- Dependencies: requires mach-std 9.3.0, selected by `version = "^9.3"` in the root, `test/h3-quic` and `test/load` (#211).

### Fixed

- A server connection closed with client input still unread, so the client's stack could reset the connection under a response it had not read yet (RFC 9112 section 9.6) (#180).
- A non-graceful draining connection holding input it will never parse (a refused body, pipelined requests after a close) waited for the header timeout and closed abortively. It now goes on to a lingering close. A connection lingering when the drain deadline cuts it is not counted in `abandoned_connections`, since its responses were delivered (#180).
- An HTTP/1.0 request with a second Host field or an invalid Host value passed the parser. Both versions now refuse them with `ERROR_INVALID_HOST`, answered with 400, and only HTTP/1.1 requires Host to be present (RFC 9112 section 3.2). The serializer refuses the same client requests on the way out (#188).

## [0.24.0] - 2026-09-27

### Added

- `server.Handler.tunnel`: after a 101 (such as a WebSocket upgrade) or a 2xx to a CONNECT is written and the exchange settles, the runner hands the connection to this `TunnelOwner` as a raw duplex `server.Tunnel` instead of closing it. The tunnel carries the transport, a scope to submit under, the bytes the client sent past the request, the upgrading exchange's scratch, a waker and `wake_at`. `drive` returns `TUNNEL_PENDING`, `TUNNEL_DONE` (graceful close) or `TUNNEL_FAILED` (abortive close), and `abandon` is called once when the server cuts a running tunnel (#191).
- `server.Config.tunnel_timeout_ns` (default 60s), rearmed by each tunnel read or write that moves bytes. At the drain deadline a live tunnel is cut (#191).
- `server.Report.tunnels` counts handoffs, and `server.Report.abandoned_tunnels` counts tunnels cut at the drain deadline (#191).
- `server.Config.response_timeout_ns` (default 30s): a response is bounded by its progress, armed once the request is in and rearmed by each response write the client accepts (#193).
- `h1.end_tunnel`, so a host ends a tunnel it ran over the engine and the engine closes gracefully (#191).
- `deadline.optional_valid` and `deadline.after_optional`, for durations where zero is no deadline (#193).

### Changed

- Breaking: `server.Handler` has a `tunnel` field, so a `Handler` literal must name it (`TunnelOwner{ctx: nil, drive: nil, abandon: nil}` for none, which aborts an upgraded or tunnelled connection) (#191).
- The h1 engine accepts a zero `request_timeout_ns`, `write_timeout_ns` or `total_timeout_ns` as no such deadline. `server.config_default` turns all three off, so a streamed response lives until it ends, stalls past `response_timeout_ns`, or the drain deadline. `connection.request_timeout_ns` remains available as an absolute cap (#193).

### Fixed

- A streamed server response was cut by the whole-exchange request deadline however much progress it made (#193).

## [0.23.0] - 2026-09-27

### Added

- `server.Handler.settle`, called exactly once for every exchange `serve` was entered for, once the exchange is terminal: its response written and request body settled, or its cancellation settled. `call.exchange.completion` is final and the scratch still valid, so a framework releases per-request state and records the outcome there (#198).
- `server.Call.wake_at`: a handler that sets it before returning `SERVICE_PENDING` is entered again at that monotonic instant if nothing woke it first, so a framework enforces its own per-request deadline without a timer of its own. It is cleared before every entry (#198).

### Changed

- Breaking: `server.Handler` has a `settle` field, so a `Handler` literal must name it (`settle: nil` for none) (#198).

### Fixed

- A handler response with neither `Content-Length` nor `Transfer-Encoding` was close-delimited, ending the keep-alive connection. The runner now frames it as it adds `Date`: the reader's declared length, `Transfer-Encoding: chunked` for an unsized body to an HTTP/1.1 client, or `Content-Length: 0` with no body. Framing the handler set is kept (#200).

## [0.22.0] - 2026-09-27

### Added

- `http.server.server`, a framework-neutral HTTP/1.1 runner that serves one handler over the service exchange. `make`, `serve` on the calling thread, `shutdown` from any thread, `wake` and `destroy`. Each accepted socket drives `http.h1.connection` (keep-alive, pipelining, wire-ordered responses) over `std.net.async`. A `Handler` serves and abandons calls, and each `Call` carries the exchange, per-exchange scratch and a thread-safe `Waker`. It bounds connections (the listen backlog holds the rest), in-flight exchanges (FIFO across connections) and buffer memory, answers parser limits with 414 and 431 and the body limit with 413, and enforces header, body, idle, write, request and total timeouts. Drain closes the listener, lets responses in flight finish and at the deadline abandons exchanges and aborts connections, and a `Report` counts both. `Hooks` run at start, ready (with the bound address), drain (with the deadline) and stop (with the report). Every final response carries `Date` unless the handler set one. Plaintext only, no upgrades, CONNECT tunnels or h2c. See `doc/server.md` (#189).
- `h1.config_valid` is public, so a host can refuse a configuration before it serves a connection (#189).
- A `test/load` subproject, run in CI, holds a sustained keep-alive load against the server runner and asserts every request is served and memory stays bounded (#189).

### Fixed

- `h1.process` on a CLOSING engine no longer parses held input, so an end of stream seen while closing cannot move the engine back to DRAINING and strand its close completion (#189).

## [0.21.0] - 2026-09-26

http builds on mach 6 and mach-std 9.0.0 (#183). Its protocol surface is unchanged.

### Changed

- Breaking: requires mach 6 (`mach = "^6"`), with `[dep.std] version = "^9.0"` realized at v9.0.0 and committed as a gitlink. Resolution is flat, so a consumer of http moves to mach 6 and std 9 with it. The `test/h3-quic` subproject moves to `[dep.quic] version = "^0.21"`, which brings tls 0.13.0 and crypto 0.24.0, and CI seeds mach v6.0.0 (#183).
- Every test is named by identifier (`test subject__case`), as mach 6 requires. Test-only helpers and fixtures are `#[testing]`, so ordinary builds omit them, including the `test/h3-quic` harness fixtures (#183).
- The suite is pruned to mach's test policy, from 307 tests to 268 (the library from 294 to 259, `test/h3-quic` from 13 to 9). One case per protocol rule and known attack shape (smuggling, limits, malformed framing) stays. Tests that restated constants or defaults, the exported version format (CI checks it against the manifest), the HPACK and QPACK static-table round trips, the idle `process` cost check and four h3-quic tests that repeated other coverage are gone, and near-duplicate deadline, scheduling, method, target, field, transport and websocket tests fold into one test per rule. The h1 smuggling corpus keeps one case per rule, 22 of its 24 entries (#183).

## [0.20.0] - 2026-09-25

### Added
- `core.target.component_valid` and `core.target.well_formed` hold the RFC 3986 grammar of a request target's path and query: unreserved characters, sub-delims, `:`, `@`, `/`, `?` in a query, and complete percent escapes. The h1 parser now checks request lines with it instead of a private copy, and a host that builds a target from an HTTP/2 or HTTP/3 `:path` can check it the same way (#178).
- `h1.parser.ERROR_TARGET_LIMIT` reports a request target longer than `max_target_bytes`, which used to be reported as `ERROR_INVALID_TARGET` (#178).
- `router.DISPATCH_TARGET` reports a target whose path routes but whose query is not well formed (#178).

### Fixed
- **Breaking.** A server `h1.connection` engine that cannot parse a request head no longer aborts the connection without a response. It reports the new `EVENT_REQUEST_REJECTED` on the head's slot, `rejection(engine, slot)` names the status owed (414 for a request line or target past its limit, 431 for a header section past its limits, 400 otherwise), and the host answers it with `prepare_response` before the engine closes. The answer must be a final 4xx or 5xx whose framing closes the connection. A host that does not handle the event leaves the slot unanswered until its request deadline, so every server host must answer it (#178).
- `router.dispatch` refuses a query with a broken percent escape, such as `?q=%ZZ`, as `DISPATCH_TARGET`. It used to check only the path, so an HTTP/2 or HTTP/3 request with a malformed query was routed as a normal one (#178).

## [0.19.2] - 2026-09-25

### Changed

- The library entry moved from `src/lib.mach` to `src/lib/http.mach`, the family layout for artifact entries (briar-systems/.github#107). Every module path is unchanged except the entry module itself, now `http.lib.http`, so `VERSION` is `http.lib.http.VERSION` where it was `http.lib.VERSION`. The version check in `.github/ci/verify.sh` reads the new path (#173).

## [0.19.1] - 2026-09-25

### Changed
- `test/h3-quic` selects std `^8.0` and quic `^0.20` by version range, with its gitlinks at std v8.0.0, quic v0.20.0, tls v0.12.0 and crypto v0.22.0, and its loopback core answers the `pending_output` quic 0.19.0 added. The library itself is unchanged (#169).

## [0.19.0] - 2026-09-23

### Changed
- **Breaking.** Dependencies: mach-std `^8.0` pinned at v8.0.0 (was `^7.0` at v7.0.2), and mach `^5.12` (was `^5.9`), which std 8 requires. A consumer must move to std 8.x and mach 5.12 with it. Nothing in http's own source or public surface changes beyond the layout mach 5.12's formatter requires (#165).

### Fixed
- `h2.connection.process` on an engine whose close is submitted (`CLOSING`) returns `EVENT_NONE` and parses nothing. It used to resume parsing input left in the buffer, so a failed engine could fail a second time and overwrite its first error and code, and the host reported the wrong cause. `complete_io` on a `CLOSING` engine no longer fails it again either: a stale or refused completion, a failed read and an empty read each leave the first error and code in place and report that failure (#157).
- An HTTP/2 engine refused a transient buffer by its account's own budget no longer stalls. The refusal registers no wake-up, and `memory_blocked` used to stay set until the next buffer request, so once the engine released memory on the connection lane `pending_work` still read false and nothing would drive it again. That release now clears `memory_blocked`. A refusal by an exhausted pool or a refused backing still waits for the source's wake-up (#158).

## [0.18.0] - 2026-09-23

### Added
- `h2.connection.pending_work(engine)` answers, without changing anything, whether the engine holds work its host must act on now: output `submit_write` would send, an event `process` has not reported, a stream `writable_stream` would name, or a close `progress_close` would submit. Work that needs a buffer reads false while `memory_blocked` is set, since the account's wake drives it, and deadlines stay with `next_deadline`. Each part is the predicate its own call gates on (#155).

### Fixed
- An HTTP/2 frame whose last byte arrives with the peer's end of stream is handled. `process` used to drop it and report `EVENT_PEER_CLOSED` straight away, so the frame was lost whatever its type (#155).

## [0.17.0] - 2026-09-22

### Changed
- **Breaking.** Dependencies: mach-std `^7.0` pinned at v7.0.2 (was `^6.0` at v6.0.0). A consumer must be on std 7.x as well. Nothing in http's own public surface changes: `io.runtime.make` now takes the allocator the runtime draws from, and http only builds runtimes in its transport tests, which now hand the fixture a page allocator that outlives the runtime (#151).

## [0.16.0] - 2026-09-19

### Added
- `core.exchange.Completion` and `Exchange` carry a `closure` (`Closure{cause, code, detail}`) recording why the engine closed the exchange: `CAUSE_CONNECTION`, `CAUSE_TRANSPORT` (with the transport error in `detail`), `CAUSE_PEER_RESET`, `CAUSE_LOCAL_RESET`, `CAUSE_TIMEOUT`, or `CAUSE_CALLER` when the exchange's own scope ended first. `code` is the wire's error code. Engines close exchanges through the new `close_exchange(exchange, closure)`; `cancel_exchange` and `timeout_exchange` remain as caller-cause wrappers. The HTTP/2 and HTTP/3 engines fill it on every path that closes a bound exchange, so a host no longer walks its own table against `EVENT_ERROR` to learn which requests a connection failure took (#141).
- `client.policy.failure_from_closure` derives the `Failure` an engine's closure amounts to: a peer refusal (`REFUSED_STREAM`, `H3_REQUEST_REJECTED`) or an HTTP/3 GOAWAY rejection is a definitely unprocessed `RETRY_REFUSED_STREAM` or `RETRY_GOAWAY`, any other engine close is an ambiguous `RETRY_TRANSPORT`, and a caller-made closure is not a failure (#141).
- `h3.connection.Event` and `Engine` carry `transport_error`, the `error` value of the transport result that failed the connection, so a host can report the adapter's own reason (#139).

### Changed
- The h3-quic subproject qualifies the h3 engine against mach-quic `^0.16` (v0.16.0, on std 6.1.0), whose `begin_close` on an already-closed driver answers closed instead of a buffer error. The abortive-close case now asserts the engine's own close is satisfied by the settled driver: `close_started` on both engines, `progress_close` reaches `CLOSED` with no second transport call (#145).
- An HTTP/3 transport that reports `TRANSPORT_CLOSED` under live work now fails the connection as `ERROR_TRANSPORT_CLOSED` with code `H3_NO_ERROR`, distinct from an adapter fault, which stays `ERROR_TRANSPORT` with `H3_INTERNAL_ERROR`. `Error` gains `ERROR_TRANSPORT_CLOSED` (#139).

### Fixed
- A failed HTTP/3 engine reports the same failure on every later `process` and `tick`: `EVENT_ERROR`, or `EVENT_CANCELLED` for a cancellation, carrying the engine's error and HTTP/3 code. Repeat `process` calls used to report code 0 and lose the cancelled kind, and `tick` on a failed engine returned `EVENT_NONE` (#140). `tick` on a closed engine now returns `EVENT_CLOSED` like `process`.

## [0.15.0] - 2026-09-19

### Changed
- **Breaking.** Dependencies: mach-std `^6.0` pinned at v6.0.0 (was v5.7.0), and `mach.toml` now requires mach `^5.9`. A consumer must be on std 6.x as well. The only std 6 change that reaches http is `buffers.source_open_account` taking a `buffers.Budgets` value that carries its lane count, which the fixtures and tests now build; http's own public surface is unchanged (#135).
- The h3-quic subproject qualifies the h3 engine against mach-quic `^0.15` (v0.15.0, on std 6, crypto 0.18 and tls 0.9). Its dependency pins are committed gitlinks under `test/h3-quic/dep`, and CI asks the family workflow for `dit: required` because crypto now reaches the tests through quic (#135).

## [0.14.0] - 2026-09-18

### Added
- `h2.connection.stream_requests` and `h3.connection.request_requests` expose the chunk table one stream or request set is acquired with, the same table the engines read (#131).
- `h2.connection.stream_footprint` and `h3.connection.request_footprint` measure that table against a `buffers.Source` with `source_measure`, so a host learns the bytes `account.held` grows by per stream or request at its pool's own class sizes (#131).

### Changed
- The `std` dependency is `v5.7.0`, which adds `buffers.measure` and `fn_measure` on `Source`. `Source` grew a word, so rebuild dependents fully.

## [0.13.2] - 2026-09-18

### Changed
- `http.core.section` holds the field-section validator that the HTTP/2 and HTTP/3 engines used to carry as separate copies, with its own tests for both directions. `h2.connection.HeaderBlock` and `h3.connection.HeaderBlock` are the same type as `section.Block` (#119).
- The HTTP/2 connection doc no longer says to call `tick` until it returns `EVENT_NONE`, which a failed engine never does. It returns its failure event on every call.

### Fixed
- A failed HTTP/2 engine whose connection scope ends during its GOAWAY drain now closes instead of staying `FAILED` forever with `progress_close` and `destroy` refusing (#123). `tick`, `submit_write` and a cancelled write completion each drop the unsent output and submit the close once the scope is inactive, and a drain write the transport refuses is abandoned the same way. A host that cancels the scope after a failure should call `tick`.

## [0.13.1] - 2026-09-17

### Fixed
- HTTP/2 and HTTP/3 `send_headers` and `send_push_promise` accept caller field names in any case, as HTTP field names are case-insensitive (RFC 9110). `Content-Type` used to be refused with `OFFER_ERROR`, so a version-neutral caller worked over HTTP/1 and failed over HTTP/2 and HTTP/3 (#112).
  - The HPACK and QPACK encoders write every literal name lowercase, raw or Huffman, and never modify the caller's view.
  - The encoders match static and dynamic table names in any case, so `Content-Type` still indexes.
  - An inserted name is stored lowercase in the encoder's table.
  - Outbound validation compares pseudo-field names and the connection-specific, `te`, `host` and `content-length` names without case.
  - Received names stay strict, and an uppercase name is still a malformed message.
- `h2.hpack` gains `huffman_encode_lower` and `huffman_encoded_size_lower`, and `core.field` gains `lower` (#112).

## [0.13.0] - 2026-09-17

### Added
- HTTP/2 connection and stream timeouts (#110). `h2.connection.Config` gains `header_timeout_ns`, `request_timeout_ns`, `idle_timeout_ns`, `write_timeout_ns` and `total_timeout_ns`, with the HTTP/1 defaults. `next_deadline` reports the earliest deadline in O(1), and `tick(engine, now)` enforces them:
  - A server that has no request within the header timeout of `init` fails with `ERROR_HEADER_TIMEOUT`. This covers a peer that is silent after the handshake, or sends only the preface and SETTINGS. Pings never extend it.
  - A connection with no live stream fails at the idle timeout with `ERROR_IDLE_TIMEOUT`. For a client it runs from `init`, and for both roles from `release_stream` of the last stream.
  - A header block that does not end within the header timeout of its first frame fails with `ERROR_HEADER_TIMEOUT`. This covers a truncated HEADERS frame and one without END_HEADERS.
  - A transport write, or a connection send window that stays closed, fails at the write timeout with `ERROR_WRITE_TIMEOUT`. The connection closes at once, with no GOAWAY.
  - Every connection fails at the total timeout with `ERROR_TOTAL_TIMEOUT`.
  - A stream whose peer has not finished its half within the request timeout, or whose send window stays closed past the write timeout, is reset alone with RST_STREAM(CANCEL). Its exchange is timed out, and `EVENT_STREAM_RESET` carries the timeout in `error`.
  - A connection timeout returns the new `EVENT_TIMED_OUT`, queues GOAWAY(NO_ERROR) except after a write timeout, and times out the connection scope when the close is submitted. The close reports `lifecycle.DEADLINE`. The GOAWAY drain is bounded by the write deadline, which `tick` still enforces after the failure.
- `http.core.deadline` holds the absolute `Deadline` type and its helpers. `h1.connection.Deadline` is the same type.

### Changed
- **Breaking.** `h2.connection` `init`, `process`, `complete_io`, `tick`, `submit_write`, `set_writable`, `offer_data` and `release_stream` take a `time.Instant`. An invalid instant is refused, and an earlier one counts as the latest seen. `process` on a failed engine returns the same event `tick` does, `EVENT_TIMED_OUT` or `EVENT_CANCELLED` where they apply, and no longer always `EVENT_ERROR` (#110).
- **Behaviour change.** An HTTP/1 server connection with no live slot now closes at `header_timeout_ns` with `ERROR_HEADER_TIMEOUT` (`EVENT_TIMED_OUT`), where it used to wait for `idle_timeout_ns` (#110). This covers two states:
  - A client that completes the handshake, for example TLS, and then sends nothing.
  - A memory-blocked connection, whose read buffer or slot set was refused while its request waits unread. `memory_blocked` stays set when the deadline fires, so a host can count memory timeouts separately.

  The wait starts at `init`, or when a quiet keep-alive connection becomes readable. Memory refusals never restart it, and a started slot takes it over. An idle keep-alive connection with nothing to read is still bounded by `idle_timeout_ns`.

### Fixed
- A failed HTTP/2 or HTTP/3 connection can always be destroyed. Before, `destroy` refused forever in three cases, and a failed h2 engine kept its stream records and buffers on the account (#110):
  - streams the host never saw, such as one still decoding a header block
  - releases the peer never acknowledged
  - a header event held without an exchange

  Now, once the close completes:
  - live streams and owed releases no longer block `destroy`, and h2 releases their memory
  - a closed stream's header event can be released without an exchange
  - held HTTP/3 data can be consumed without granting the transport more credit
- A failed HTTP/2 connection no longer waits forever for output it can never write. A server that fails before the client preface, and a connection whose scope was cancelled, used to keep a queued frame that `progress_close` waited on. That output is now dropped at the failure (#110).

## [0.12.0] - 2026-09-17

### Added
- `http.core.records` holds address-stable record chunks borrowed from a `std.memory.buffers.Source`. Each chunk doubles the capacity, and a record never moves once handed out (#104).
- `transport.readable` waits for readability without lending a buffer. Its completion has kind `READABLE` and count 0 (#104).

### Changed
- The license is attributed to Briar Systems LLC (#108).
- **Breaking.** Dependencies: mach-std v5.3.0 (was v4.0.1), and `mach.toml` now requires mach `^5.3`. A consumer must be on std 5.x as well. Error completions from std 5.3 carry the bytes transferred before a cancellation or timeout. Every engine treats such a completion as fatal to its connection, never as an empty success (#104).
- **Breaking, and stops compilation.** Every transport adapter must implement the new `submit_readable`: `transport.Adapter` and `transport.RuntimeStream` have the callback. It maps to a runtime readiness wait such as `net.async.submit_readable`. A read and a readable wait are never pending together (#104).
- Dependencies (tests only): the h3-quic tests use mach-quic v0.12.1, and their adapter reports readiness through `transport.ready_stream` (#104).
- **Breaking.** Every caller-supplied `now` and every deadline is a `std.chrono.time.Instant`, read with `time.instant()`, instead of a `time.Time`. This covers:
  - `h1.connection`: `init`, `tick`, `process`, `complete_io`, `enqueue_request`, `prepare_informational`, `prepare_response`, `release`, `Deadline.at` and `next_deadline`.
  - The client: `next`, maintenance, `expire_request`, retry and readiness instants, and their timer actions.
  - The DNS cache: lookups, TTL and retry instants, and resolver scope deadlines.
  - The connection pool: `take_close`, idle deadlines and last-use ordering.

  A wall-clock value no longer compiles where a deadline is expected. This replaces the 0.11.0 note that such a value was accepted but never fired.
- **Breaking.** `message.Metadata` replaces `has_deadline` and `deadline` with one `deadline: opt[time.Instant]`. `received_at` stays a wall-clock `time.Time`, since it is a timestamp for records and nothing orders requests by it.
- **Breaking.** The engines borrow their memory from a `std.memory.buffers` account, and an idle connection holds only per-connection state (#104). Each `init` takes the source and the connection's open account, and both must outlive the engine. `destroy` returns everything to the account. A refusal never fails the connection. It refuses the step or the stream that needed the memory, and an exhausted or memory refusal registers the account for one wake-up. Sizes below are at each `config_default`, measured on x86_64.
  - HTTP/1: `init` no longer takes slot memory or read and write buffers. `Config` gains `read_bytes`, `write_bytes`, `slot_storage_bytes`, `slot_scratch_bytes`, `slot_lane` and `connection_lane`. An idle engine holds no buffer: it waits with `transport.readable`, and the 8,192-byte read buffer is held from readability until its input is consumed. A slot borrows its 70,816-byte set while it is live, and the 8,192-byte write buffer is held while output is staged. A refused slot leaves the request unread and returns `EVENT_MEMORY_BLOCKED`. A refused client slot fails `enqueue_request`, and a refused write buffer returns `OFFER_BLOCKED` with `ERROR_MEMORY`.
  - HTTP/2: `init` takes the source, the account, the read buffer and the connection tables, plus one caller `StreamMemory` that decodes a refused header block. The stream array, per-stream memory, the index, and the write, frame-payload, header-output and encoder-pending buffers are no longer parameters. `Config` gains `write_bytes`, `frame_payload_bytes`, `initial_streams`, `stream_lane` and `connection_lane`. An idle engine holds 2,880 bytes: its first four 656-byte stream records and their index. Records grow in place up to `max_streams`. A stream that decodes headers borrows a 139,872-byte set until `release_stream`. Transient buffers are held only while in use. A refused stream set is refused with `REFUSED_STREAM`, and the block is still decoded so HPACK stays in step. A refused local stream fails `open_local`. A refused transient buffer returns `EVENT_MEMORY_BLOCKED` or `OFFER_BLOCKED` with `ERROR_MEMORY`.
  - HTTP/3: `Storage` loses `streams`, `memories`, `stream_capacity`, `stream_index` and `stream_index_capacity`. It gains `source`, `account`, and a `CriticalMemory` that the peer's control, QPACK encoder and QPACK decoder streams read through. Each of those uses only the buffers its kind needs. `Config` gains `read_bytes`, `output_bytes`, `initial_streams`, `stream_lane` and `connection_lane`. An idle engine holds 12,544 bytes: its first eight 1,536-byte stream records and their index. A request stream borrows a 217,808-byte set until `release_stream`, or until `destroy` if it was never released. An unclassified peer stream reads its type one byte at a time into its own record, and an ignored one is drained through a 64-byte buffer inside the engine.
  - HTTP/3 refusals: a refused request set rejects the request with `H3_REQUEST_REJECTED`. A refused client request fails `open_request` before any transport stream is opened. A refused record for a peer unidirectional stream, which may be critical, parks that stream unread in the transport. `process` then returns the new `EVENT_MEMORY_BLOCKED` until the account wakes or a stream is released. A live request holds its set until it is released, so `open_request` and request admission also stop at `max_requests` held sets.
- **Breaking.** `h3.connection.Transport[T]` has a new `ready` callback that returns a `TransportReady` for the next stream whose readable, writable or reset state changed, or `TRANSPORT_EMPTY`. The engine only reads and writes streams it has work for, so every adapter must report each such change. Duplicate and spurious reports are harmless, and dropped ones are not. `process` also returns the new `EVENT_PENDING` when progress was made but work remains, and the host must call it again rather than wait. `EVENT_NONE` now means the transport, the accept queue and the engine have nothing left. See doc/h3-connection.md (#103).
- HTTP/3 `process` now costs O(streams with news) instead of three passes over the stream capacity. Stream lookup, allocation and release are O(1), and `tick` walks only the requests bound to an exchange. A host that cancels an exchange scope should call `cancel_stream`, with `tick` as the fallback. Queued streams are serviced round-robin, so events come out in readiness order rather than slot order (#103).
- **Breaking.** `h2.connection.process` (and `complete_io` for reads) can return the new `EVENT_PENDING`. It means the call used up its per-call budget of 64 units and work remains, so the host should call `process` again. It takes precedence over `EVENT_NEED_READ` (#103).
- **Breaking.** `h2.connection.Stream` no longer has `dependency` or `exclusive`, and PRIORITY dependencies are ignored (RFC 9113). Only the weight is kept. `refused_pending` is replaced by `pending_reset`, which holds the code of a reset deferred until a header block is decoded (#103).
- **Breaking.** A self-dependent PRIORITY frame or HEADERS priority block is now a stream error of type PROTOCOL_ERROR, as RFC 9113 requires. It was a connection error. `h2.frame` parses such a frame and leaves the error to the engine. The writer still refuses to encode one (#103).
- Performance: HTTP/2 routine paths no longer scan the stream table, so their cost is O(changed streams) (#103).
  - Stream lookup, allocation and release are O(1).
  - GOAWAY retries, owed WINDOW_UPDATEs, writable streams and exchange-bound streams each have their own set.
  - `tick` costs O(open exchange-bound streams). A host that cancels an exchange scope should call `cancel_stream`.
  - Weighted scheduling keeps the same order over the writable set only.
  - A PRIORITY signal costs O(1), exclusive or not.

## [0.11.0] - 2026-09-17

### Added
- `h1.connection.next_deadline` returns the earliest deadline `tick` would enforce, so a host can arm one timer per connection instead of polling `tick` (#101).

### Changed
- Documented that every `now` and deadline the client, DNS cache, pool and HTTP/1 engine take is `std.chrono.time.monotonic()` time. A wall-clock value is accepted but yields deadlines that never fire (#99).
- Dependencies (tests only): the h3-quic tests use mach-quic v0.10.1, which brings mach-crypto v0.12.0 and mach-tls v0.5.1.

## [0.10.0] - 2026-09-17

### Changed
- **Breaking.** Dependencies: mach-std v4.0.1 (was v3.2.0), which requires mach 5.2 or later (#93). A consumer must be on std 4.x as well.
- **Breaking.** `transport` builds its own errors with `io.error.make` and an explicit kind, so their `code` is now 0 (#93). An adapter that breaks its contract (reports more bytes than it was given, or completes with a retryable error) is reported as `IO` instead of `OTHER`. Refused and closed work is still `INVALID`, `BUSY` or `CLOSED`, and a cancel reason is still `TIMEOUT`, `CANCELLED` or `CLOSED`.
- Dependencies (tests only): the h3-quic tests use mach-quic v0.10.0, which brings mach-crypto v0.11.0 and mach-tls v0.5.0 (#93).

## [0.9.0] - 2026-09-16

### Changed
- Dependencies: mach-std v3.2.0 (was v2.0.0). No source changes were needed (#89).
- Dependencies (tests only): the h3-quic tests use mach-quic v0.9.0, which brings mach-crypto v0.10.1 and mach-tls v0.4.1 (#89).

## [0.8.2] - 2026-09-15

### Fixed
- mach-quic, mach-tls and mach-crypto are no longer dependencies of mach-http. The h3-quic tests are back in their own `test/h3-quic` project, so a consumer of mach-http no longer has to realize them (#82). v0.8.1 should not be used.

## [0.8.1] - 2026-09-15

### Changed
- Dependencies (tests only): mach-quic v0.6.1, which brings mach-crypto v0.9.1 and mach-tls v0.3.1.
- The h3-quic tests are part of the root test set (#79).

## [0.8.0] - 2026-09-13

### Changed
- Migrated to mach 5.0 and mach-std 2.0.0.
- Cancel reasons are tested as tag cases, and deadline queries read the std 2.0 `DeadlineQuery`. The `router.Handler` result type stays `res[u8, str]` for now.
- Dependencies (test/h3-quic only): mach-quic v0.6.0.

## [0.7.6] - 2026-09-05

### Added

- GitHub Actions CI: every pull request builds the library, runs the suite in both profiles and the HTTP/3 reference against the real QUIC driver, checks the release version constant, and verifies IR across all six targets.
- The HTTP/3 transport qualification project drives the QUIC driver close
  contract. Its protocol core releases the stream manager and the datagram
  queue as its half of `finish_close`, which the driver requires and the core
  never did, and it records the close mode and application error the driver
  hands it. Every test now ends its connection through `begin_close` and
  `finish_close` on both drivers instead of abandoning them, and two tests
  assert the post-conditions directly: a graceful close ends the six critical
  streams the connection carries for its whole life, and an abortive close
  settles with a request still live on both ends. `close_endpoint`, which
  nothing called, is replaced by the driven close path.

### Removed

- `tools/check-version.sh`. The manifest-against-constant comparison it did now
  runs inline in CI, which is the only place it was ever run.

### Fixed

- A drained request body no longer fails the declared-length check. The
  adapter consumes the remainder without delivering it through `read`, so
  `transferred` was compared against the declared length and every drained
  body with a Content-Length or HTTP/2 or HTTP/3 declared length ended with
  `body ended at a different declared length`. The check still applies to a
  body whose bytes all passed through the reader.

### Changed

- Dependencies: mach-quic v0.5.8.

## [0.7.5] - 2026-09-02

### Fixed

- HTTP/3 DATA frames are no longer bounded by their declared length: the
  frame parser exempts them from `max_frame_payload` and the request stream no
  longer fails a frame longer than `max_chunk_bytes`, since the payload streams
  through reads the body reader bounds itself. The frame count policy and the
  cap on frames buffered whole are unchanged.

## [0.7.4] - 2026-09-02

### Fixed

- `h3.progress_close` treats a transport that reports CLOSED as having
  satisfied the close, so an engine cancelled by the peer's connection close
  reaches CLOSED instead of failing on every call and leaving its session
  pending forever.

## [0.7.3] - 2026-09-01

### Changed

- Pinned `mach-std` to `v0.34.0` so HTTP composes with the typed secret-storage
  dependency graph used by QUIC and Hedge.
- The HTTP/3 transport qualification project pins `mach-quic` `v0.5.1`, whose
  split connection storage and released `mach-crypto` `v0.8.1` and `mach-tls`
  `v0.2.2` graph form one coherent dependency stack.

## [0.7.2] - 2026-09-01

### Added

- `http.h1.connection.abandon` retires an exact nonterminal slot identity after
  connection failure or close while application body completions remain owned by
  the caller.

## [0.7.1] - 2026-08-31

### Added

- `http.h2.connection.abandon_exchange` detaches an exact closed stream
  generation during teardown while caller-owned body completions remain live.

### Fixed

- The manifest and exported library version now agree after the v0.7.1 release.

## [0.7.0] - 2026-08-31

### Changed

- **Breaking.** `http.h3.connection.Transport[T]` now carries a typed `*T`
  context, and every callback, `Engine[T]`, and engine operation carries the same
  type argument. Real QUIC adapters can retain secret-welded connection state
  without erasing it to `ptr`.

## [0.6.0] - 2026-08-28

### Added

- `destroy` on the HTTP/1, HTTP/2, and HTTP/3 connection engines. Each returns its engine to the state `init` accepts, so one set of caller-owned storage can carry a succession of connections, and each refuses while the transport, the application, or a live stream still references that storage.

### Fixed

- A connection engine was usable exactly once. `init` and the guards on the HPACK and QPACK tables, the frame parser and writer, the QPACK section sets, and the critical-stream record all refuse to run twice, so pooled storage could not be re-initialised and consumers cleared those flags from outside. Both dynamic tables now come back empty, because a surviving table would decode the next connection against entries its peer never inserted.
- `src/lib.mach` reported version `0.4.0` while the manifest had moved to `0.5.0`, so `tools/check-version.sh` failed on `main` and `dev`.

## [0.5.0] - 2026-08-28

### Changed

- **Breaking.** `http.h3.connection.Storage` requires a caller-owned pending-release array and `Config` requires its `max_pending_release` bound. Every caller of `http.h3.connection.init` must supply both.

### Fixed

- A rejected HTTP/3 request no longer fails the connection. `release` means the stream is settled on the wire, which a stream this side has just reset cannot be until the peer acknowledges it, so blocked releases are now retried from `process` instead of being treated as transport failures. Exhausting the pending-release bound is a defined excessive-load failure.
- A QPACK Stream Cancellation naming a stream with no outstanding section is a no-op rather than a decoder-stream connection error, matching RFC 9204, which defines that error only for Section Acknowledgment. A peer rejecting a request always cancels, whether or not the field section used the dynamic table.
- The in-file HTTP/3 transport fake models the real release precondition instead of accepting any live stream, so its results cannot disagree with the driver again.

## [0.4.0] - 2026-08-28

### Added

- Strict incremental HTTP/2 frame parsing and serialization with continuation sequencing and typed payload validation.
- Transactional HPACK decoding and encoding with the complete static table, dynamic table eviction, canonical integers, and RFC Huffman coding.
- Allocation-free HTTP/2 client and server connection engines with preface and settings negotiation, stream state, push, ping, reset, GOAWAY, and two-phase graceful drain.
- Completion-driven HTTP/2 reads and writes with partial I/O, copied outbound DATA, borrowed inbound events, generation-safe exchange binding, and retry handoff.
- Independent connection and stream flow control with consumption-driven window replenishment and bounded weighted DATA scheduling.
- HTTP/1 WebSocket upgrade and HTTP/2 or HTTP/3 extended CONNECT negotiation through the common service exchange.
- Allocation-free incremental WebSocket decoding and encoding with masking, fragmentation, streaming UTF-8, control frames, and close validation.
- Completion-driven WebSocket connections with exact borrowed-input release, copied-output ownership, partial I/O, backpressure, cancellation, timeout, and close outcomes.
- Incremental HTTP/3 frame, SETTINGS, control-stream, and unidirectional stream codecs with exact borrowed payload ownership.
- Complete QPACK static and dynamic tables, encoder and decoder instruction streams, all field-line representations, Huffman strings, blocked-section retry, and protected reference lifetimes.
- Bounded client protocol selection, DNS resolution, connection pooling, retry classification, cancellation scopes, and complete exchange lifecycle management.
- Allocation-free HTTP/3 client and server engines with critical streams, request multiplexing, common exchange binding, cancellation, GOAWAY, and two-stage graceful close.
- Split-delivery QUIC stream adapter contract with copied partial writes, explicit receive credit, generation-safe handles, and exact final-size validation.
- Qualification of the HTTP/3 engine against the real `mach-quic` connection driver over a loopback protocol, covering bodies in both directions, sustained multiplexing, QPACK-blocked credit retention, reset, cancellation, GOAWAY, datagram loss, and partial I/O.

### Security

- Bounded HPACK encoded input, Huffman expansion, strings, field count, decompressed field-list size, dynamic memory, entries, indices, and table updates independently.
- Rejected oversized, truncated, mis-scoped, self-dependent, invalidly padded, duplicate-setting, and zero-window HTTP/2 frames.
- Preserved HPACK state while refusing saturated streams and rejected invalid pseudo-fields, uppercase or connection-specific fields, hostile authorities, priority cycles, content-length mismatches, and DATA on bodyless responses.
- Enforced mask direction, reserved bits and opcodes, minimally encoded lengths, independent frame and message limits, fragment limits, valid close codes, and protocol-correct 1002, 1007, 1009, and 1006 outcomes.
- Rejected misplaced and reserved HTTP/3 frames, duplicate or reserved settings, duplicate critical streams, client push streams, malformed typed payloads, and truncated variable-length integers.
- Bounded QPACK table bytes, physical entries, wire instructions, encoded sections, blocked streams, outstanding sections, references, field count, decompressed field-list size, individual strings, and Huffman expansion independently.
- Required terminal request and response bodies before exchange completion, forbade reuse after upgrades and tunnels, and rejected overlapping ownership descriptors before dereference.
- Enforced independent HTTP/3 request, response, informational, trailer, target, body byte, DATA frame, and stream admission limits.
- Rejected duplicate or closed critical streams, invalid frame sequences, hostile final sizes, blocked-stream saturation, QPACK cancellation abuse, nonmonotonic GOAWAY, and stale transport outcomes.

## [0.3.0] - 2026-08-28

### Added

- Bounded compile-once routing with caller-owned route and segment storage.
- Exact, wildcard, port-specific, and host-independent authority matching.
- Literal, parameter, terminal catch-all, root, trailing-slash, asterisk-form, and authority-form routing.
- Deterministic host, path, and method precedence independent of registration order.
- Generation-bound captures, handler invocation, and caller-buffer percent decoding.
- Actionable conflict and capacity diagnostics with zero dispatch allocation.

### Security

- Rejected malformed encodings, encoded separators, backslashes, controls, dot segments, hostile authorities, duplicate Host fields, invalid methods, and invalid target forms before dispatch.

## [0.2.1] - 2026-08-28

### Fixed

- Synchronized the exported library version with the package release version.

### Added

- Added a release check that rejects manifest and exported version drift.

## [0.2.0] - 2026-08-28

### Added

- Version-neutral bounded request, response, informational, trailer, and streaming body exchange.
- Completion-driven plaintext and secured ordered-byte transport adapters.
- Strict incremental HTTP/1.0 and HTTP/1.1 request and response parsing.
- Bounded HTTP/1 serialization, framing, trailers, and close-delimited bodies.
- Bounded HTTP/1 client and server pipeline engines with backpressure and exact slot ownership.
- Upgrade and CONNECT tunnel handoff with exact unread-byte preservation.
- Absolute connection deadlines, cancellation, graceful drain, and close sequencing.

### Changed

- Pinned `mach-std` to `v0.29.0` for hierarchical cancellation and completion-based I/O.

## [0.1.0] - 2026-08-27

### Added

- Initial HTTP protocol, transport, routing, client, server, and WebSocket contracts.
