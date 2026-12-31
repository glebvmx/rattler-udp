# rattler-udp handoff

**Starting point** — planning only. Target 0.1.0 is provisional until version and artifact history have been checked.

## First change

Define the borrowed datagram view and a checked encoder over complete IP payloads. Document which length the decoder accepts and how callers distinguish malformed, unsupported and unchecked input.

## First acceptance test

Use a datagram with UDP Length 9 and three surplus bytes. Exactly one byte belongs to the application. Test truncation to eight bytes, then restore the full datagram, zero the checksum and compare the IPv4 and IPv6 policies.

Keep the first PR small. Link its exact revision, proof report and differential test output from the [roadmap](ROADMAP.md) before checking off any item. Record the pinned dependency versions and the limits of the evidence.
