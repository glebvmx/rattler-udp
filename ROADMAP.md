# rattler-udp roadmap

[Overview](README.md) · [Next task](HANDOFF.md)

## 0.1.0 · Packet library

- [ ] **Lengths.** Require the eight-byte header. Validate UDP Length against the IP payload before slicing. Report bytes after the declared datagram separately. Exclude Ethernet padding and never deliver surplus bytes as application data. Treat IPv6 jumbograms as unsupported initially.
- [ ] **Fields.** Expose ports, declared length, checksum status and payload. Preserve source port zero. Encode in network byte order and reject unrepresentable lengths.
- [ ] **Checksums.** Use the matching family pseudo-header. Handle odd payload lengths and encode a computed zero as 0xffff. Distinguish omitted IPv4 checksums from verified checksums. Reject absent IPv6 checksums in the ordinary profile.
- [ ] **Differential tests.** Exercise lengths 0, 7, 8, 9, 65535, truncation, extra bytes and address substitutions. Include an IPv6 fixture with a valid nonzero checksum. Run identical vectors through Rattler and Go.
- [ ] **Proof targets.** Show payload bounds, encode/decode agreement for supported datagrams and preservation of the input on rejection.

## Later

Specify UDP Options separately before interpreting the surplus area. Keep port ownership, receive queues, socket APIs and timers in a later endpoint milestone.

## Specifications

[UDP](https://www.rfc-editor.org/rfc/rfc768) · [IPv6 checksums](https://www.rfc-editor.org/rfc/rfc8200#section-8.1) · [UDP Options](https://www.rfc-editor.org/rfc/rfc9868)

## Acceptance for the first library release

- [ ] Publish a Bazel module named `rattler_udp` with an external consumer example. Pin every dependency by version, source revision and digest. Keep clocks, sockets and operating system calls outside the protocol library.
- [ ] Specify public input limits and errors. Check contracts with AnTT and retain at least one deliberately false contract that fails at its stated goal. Document assumptions and unproved properties.
- [ ] Run the same valid and rejected inputs through Rattler and an independent Go reference. Compare bytes, outcomes and state changes where applicable. Keep deterministic vectors, fuzz regressions and benchmark inputs.
- [ ] Run portable checks on GitHub and proof checks in an isolated test environment after independent review of the exact revision. Record revision, logs, one versioned archive and its SHA-256. Verify the archived consumer before claiming compatibility.
