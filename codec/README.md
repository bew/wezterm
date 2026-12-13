# codec

`codec` defines the wire format for WezTerm's mux protocol.
It encodes and decodes length-prefixed PDU frames and owns the `Pdu` message enum.

## Purpose & scope

The crate owns the mux wire format: framing, the protocol messages, and payload serialization.
The transport is the caller's: encode and decode operate on a caller-supplied reader or writer.
The `mux` and `config` crates own the domain, pane, and tab identifier types that appear inside payloads.

## Responsibilities

- Frame codec: encode and decode a single PDU frame, with synchronous and async entry points.
- Protocol messages: the `Pdu` enum spanning mux requests, responses, and notifications.
- PDU introspection: name a decoded PDU, tell whether it carries user input, and extract its pane id.
- Forward compatibility: tolerate messages from peers that add or remove PDU types.
- Streaming decode: decode a PDU from a buffer that may hold a partial frame.
- Serial correlation: report the serial of each decoded PDU.
- Version negotiation: expose `CODEC_VERSION` and the messages used to detect an incompatible peer.
- Scrollback payloads: carry terminal lines with hyperlinks and image cells factored out of the line data.
- Input sequencing: carry an input serial, assigned by the caller, so input events can be ordered against rendered output.

## Architecture

**Frame format**: Each frame is a leb128 length, then a leb128 serial, then a leb128 ident tag, then the payload bytes.
The length covers the serial, ident, and payload, so a decoder can size the payload from the header alone.
The high bit of the length is a compressed flag: when set, the payload is zstd-compressed.
Compression is transparent: the codec attempts zstd only above an internal size threshold.

**PDU encoding and forward compatibility**: `Pdu` is a tag-to-struct enum.
A macro assigns each variant a hand-written ident number.
Payloads are serialized with varbincode, independent of the ident tag that selects their type.
An ident the decoder does not know yields `Pdu::Invalid { ident }`, which lets an unknown message from a newer peer pass through a mixed-version session.

**Serial correlation**: The codec treats the serial as an opaque number and leaves its meaning to the session protocols.
The client assigns each request a non-zero, monotonically increasing serial, which the server echoes in its response.
A serial of `0` marks a message the server sends on its own, with no request to match.

**Version negotiation**: `CODEC_VERSION` is the overall protocol version.
The handshake sends it via `GetCodecVersion` and requires the peer's version to equal the local one.

## Failure behaviour

- `Pdu::stream_decode` returns `Ok(None)` for a partial frame and leaves the buffer intact.
- `Pdu::try_read_and_decode` reads more data until a complete PDU is buffered.
- `Pdu::try_read_and_decode` fails at end of file.
- Encoding `Pdu::Invalid` fails with an error.
- The async decoder rejects an implausibly large serial as `CorruptResponse`, when the caller supplies a bound.
- The async decoder rejects a length inconsistent with the encoded header size as `CorruptResponse`.
- The sync decoder rejects an inconsistent size with an `anyhow` error.
- The sync decoder surfaces a short read through `read_exact`.

## Protocol versioning

- `CODEC_VERSION` must be bumped for any backwards-incompatible change to the types or the protocol.
- Ident tags are hand-assigned and stable.
  A new variant takes a new tag, and removing a variant retires its tag without reassignment.
