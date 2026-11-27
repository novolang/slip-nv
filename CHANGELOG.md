# Changelog

All notable changes to slip-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1

### Changed

- The README program says in a comment why it drops the `Result` of `push`: the five bytes fit the buffer.  No signature of the package changed.

## 0.1.0

The first release.

### Added

- **`slipwire`**, the frame of RFC 1055 with no allocation: the four byte
  values, the buffer types `SlipFrame` (1006 bytes) and `SlipWire` (2014
  bytes), `head_byte` and `tail_byte` for a sender that writes a UART a
  byte at a time, `wire_len`, and `encode`, which appends a payload to a
  wire buffer with the optional leading END and leaves the buffer as it
  was when the frame does not fit.
- **`sliprx`**, the receiver as a step: `rx_new`, `rx_byte`, `rx_take` and
  `rx_reset`. An END with nothing received is dropped. An escape error
  follows the RFC's reference code (`SLIP_ESC_KEEP`: the byte after the ESC
  is stored as it came) or drops the frame (`SLIP_ESC_DROP`, answering
  `SLIP_RX_BAD_ESCAPE`). A frame longer than the buffer is lost whole and
  answered with `SLIP_RX_OVERFLOW`. Counters for frames delivered, frames
  dropped and escape errors.
- **`tests/embedded_probe.nv`**, a firmware program for a board on a SLIP
  link over a UART, built for `--target=nrf52-qemu` and for
  `--target=nrf52840-dk --hci-uart=physical`. It prints `PASS:
  slip-embedded` under QEMU. The image for `nrf52-qemu` is 16,356 bytes of
  flash and 520 bytes of static RAM.
- Four test suites with vectors worked out by hand from the RFC, the
  RFC's `send_packet` and `recv_packet` run against the package on
  generated input, and `tests/coverage.sh`, which reports 100% line
  coverage of `src/`.

### Not included

- Compressed headers, CSLIP (RFC 1144).
- PPP, which is the package ppp-nv.
- A checksum, an IP stack and a UART.
- The SLIP variants that escape further characters.

### Known

- The reference `recv_packet` stores an END that follows an ESC as data,
  so under `SLIP_ESC_KEEP` a frame whose ESC is damaged runs into the next
  one. That is the reference behaviour and it is kept; `SLIP_ESC_DROP` is
  the receiver that does not do it.
