<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qedran-dark.svg">
  <img src="assets/qedran-light.svg" width="360" alt="QEDRAN — Quod Erat Demonstrandum.">
</picture>

# UDP datagrams for IPv4 and IPv6

[Qedran](https://github.com/glebvmx/rattler) · **Designed for AI. Verified by mathematics.**

Design only. No properties of this library have been proved yet. Full compiler correctness remains open.

[Русский](README.ru.md) · [Roadmap](ROADMAP.md) · [Handoff](HANDOFF.md)

An independent UDP codec for IPv4 and IPv6. The initial API will validate one complete datagram, expose the ports and payload, and encode a reply from an explicit IP context.

**Planning stage.** This repository contains design and acceptance criteria. No executable, verified library or release is available yet.

Share address types and checksum arithmetic with [rattler-ip](https://github.com/glebvmx/rattler-ip). This project has its own test and release cycle. [Qedran NOS](https://github.com/glebvmx/rattler-nos) 0.2.0 will forward UDP as IP transit traffic without a local UDP socket.
