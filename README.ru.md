<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qedran-dark.svg">
  <img src="assets/qedran-light.svg" width="360" alt="QEDRAN — Quod Erat Demonstrandum.">
</picture>

# Датаграммы UDP для IPv4 и IPv6

[Qedran](https://github.com/glebvmx/rattler) · **Designed for AI. Verified by mathematics.**

План проекта. Доказательств для этой библиотеки пока нет. Полная корректность компилятора остаётся открытым вопросом.

[English](README.md) · [Дорожная карта](ROADMAP.md) · [Передача работы](HANDOFF.md)

Самостоятельная библиотека UDP для IPv4 и IPv6. Сначала реализуем разбор и сборку датаграмм, проверку длин и контрольных сумм. В Qedran NOS 0.2.0 локальных UDP-сокетов не будет.

Сейчас опубликован план. Реализации, доказательств и релиза пока нет. Первая цель — библиотека Qedran с проверкой свойств в AnTT, независимым эталоном на Go и тестами на изолированном стенде.
