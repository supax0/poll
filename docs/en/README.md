<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# poll

**Wait on many sockets with one thread**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

A registry of non-blocking sockets that tells the program which of them can be read or written now. It is the foundation for a custom event loop; for most programs, `async` is simpler.

## Features

- Works with every standard library socket, and with raw descriptors
- Interest in reading, writing or both
- Tokens chosen by the program identify each socket in the events
- Level-triggered: a socket that is still ready is reported again

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add poll
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `poll` | `استطلاع` | The registry and its events |
| `poll.poller` | `استطلاع.مستطلع` | The poller the registry is built on, which many threads can share |

## Notes

- Available on Linux, Android, FreeBSD, macOS and Windows.
- Remove a socket from the registry before closing it.
- On FreeBSD and macOS, a socket ready for both reading and writing gives two events.

## License

[MIT](../../LICENSE)
