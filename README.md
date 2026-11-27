# slip-nv

SLIP, the Serial Line Internet Protocol, is the smallest way to carry IP
packets over a serial cable. It adds no header, no length and no checksum:
one byte, END, marks the end of a packet, and the two bytes that would be
mistaken for framing, END itself and ESC, are sent as two-byte sequences.
This package brings [RFC 1055](https://www.rfc-editor.org/rfc/rfc1055) to
novo-lang: the framing of a packet, and a receiver that takes the bytes of
the line one at a time.

## What it is

A board with a UART and no network hardware can still be on a network if
a host at the other end of the cable runs SLIP. The board needs two
things from a library: to turn an IP packet into the bytes that go on the
line, and to turn the bytes that arrive back into packets, one byte at a
time, from a receive interrupt or a polling loop. This package is those
two things and nothing around them.

The package has no UART. A program that uses it reads and writes the
bytes. **Nothing is allocated.** A packet is a `Vec[u8; 1006]` in the
caller's frame, the bytes of a framed packet are a `Vec[u8; 2014]`, and
the receiver is a `@value` that holds its own packet buffer and a few
counters. The whole package builds for a Cortex-M with no heap.

**A sender needs no buffer.** `head_byte` and `tail_byte` say what a
payload byte becomes on the wire: the first byte to send, and a second
when there is one. A transmitter that feeds a UART a byte at a time sends
the two bytes as they are decided, and holds nothing. `encode` is the same
rule applied to a whole packet when a buffer is wanted.

**A receiver is a step.** `rx_byte` takes one byte and answers whether a
packet is complete. The packet is in `rx.buf` until the next byte arrives.

## Install

```
novo pkg add slip-nv
```

## Example

A packet with both of the bytes that need escaping, framed and received
again. The five bytes `01 C0 02 DB 03` go out as nine, and come back as
five.

```novo
use sliprx
use slipwire

fn main() [io]
    // The five bytes fit the buffer.
    var packet: slipwire.SlipFrame = Vec.new()
    for b in [0x01, 0xC0, 0x02, 0xDB, 0x03]
        let _ = packet.push(b as u8)

    var wire: slipwire.SlipWire = Vec.new()
    let fitted = slipwire.encode(var packet, var wire, true)
    println("${fitted} ${wire.len()}")   // true 9
    // C0 01 DB DC 02 DB DD 03 C0

    var rx = sliprx.rx_new(sliprx.SLIP_ESC_KEEP)
    var event = sliprx.SLIP_RX_NONE
    for i in 0..wire.len()
        event = sliprx.rx_byte(var rx, wire[i] as Int)
    println("${event} ${rx.buf.len()} ${rx.buf[1]}")   // 1 5 192
```

Build and test with `novo pkg build` and `novo test tests`.

## What the package contains

| Module | Contents |
| --- | --- |
| `slipwire` | The four byte values of RFC 1055 (`SLIP_END`, `SLIP_ESC`, `SLIP_ESC_END`, `SLIP_ESC_ESC`), the buffer types `SlipFrame` and `SlipWire`, the rule for one byte (`head_byte`, `tail_byte`), and `wire_len` and `encode` for a whole packet. |
| `sliprx` | The receiver `SlipRx`: `rx_new`, `rx_byte`, `rx_take` and `rx_reset`, the events a byte can complete, and the two policies for an escape error. |

Every `pub` declaration is documented where it is declared, and
[the package's page](https://novo-lang.org/packages/slip-nv) is that
reference.

## The rules a user needs

1. **A packet is at most 1006 bytes.** RFC 1055 sets no maximum. The
   driver it describes used 1006, counting the IP and TCP headers, and
   that is `SLIP_FRAME_MAX`. A framed packet is at most `SLIP_WIRE_MAX`,
   2014 bytes: every byte escaped, and an END at each end. A larger packet
   is a change to the two constants.
2. **The leading END is optional and cheap.** `encode` writes it when its
   `lead` argument is true. RFC 1055 recommends it: a receiver that has
   noise in its buffer ends it as a short packet of its own, and then
   reads the packet that follows from a clean start. The receiver ignores
   an END that follows an END, so the byte never produces an empty packet.
3. **An empty packet is not a packet.** An END with nothing received is
   dropped, as in the RFC's `recv_packet`. A sender that frames a payload
   of no bytes sends END and nothing arrives.
4. **A frame that does not fit is lost whole.** The RFC's reference code
   stops storing at the size of its buffer and returns the first bytes,
   which is a truncated IP packet. Here the bytes past 1006 are counted in
   `seen` and thrown away, and at the packet's END the receiver answers
   `SLIP_RX_OVERFLOW` and delivers nothing. The next packet starts clean.
5. **An escape error follows the reference code, or drops the frame.** An
   ESC followed by a byte that is neither `SLIP_ESC_END` nor `SLIP_ESC_ESC`
   is a protocol violation. The RFC's code says "the best bet seems to be
   to leave the byte alone and just stuff it into the packet", and
   `SLIP_ESC_KEEP` does that: the ESC is dropped and the byte is stored as
   it came. That includes an END, which then does not end the packet. A
   receiver that would rather lose the packet than pass a damaged one
   chooses `SLIP_ESC_DROP`: the violation marks the packet bad, an END
   always ends it, and the answer is `SLIP_RX_BAD_ESCAPE`, as in the Linux
   driver. `esc_errors` counts the violations either way.
6. **The packet stays until the next byte.** After `SLIP_RX_FRAME` the
   payload is in `rx.buf`. The next call of `rx_byte` starts the next
   packet, so the caller reads or copies the payload first. `rx_take`
   empties the buffer sooner, and `rx_reset` forgets a packet and an escape
   in progress, as after a framing error on the UART. The counters
   (`frames`, `dropped`, `esc_errors`) stay across both.
7. **Only the low eight bits of a byte are read.** A UART read that
   answers -1 for no byte is checked before the byte is given to
   `rx_byte`, as the program below does.

## Running on a microcontroller

Both modules are `@tier(embedded)` throughout and allocate nothing, and
the package declares no effects. `tests/embedded_probe.nv` is a firmware
program for a board on a SLIP link. It checks the framing against byte
strings worked out from the RFC (the five-byte example above, an escape
error under each policy, a packet of 1007 bytes that is lost and the one
after it that is not, and all 256 byte values), prints
`PASS: slip-embedded`, and then serves the link: it reads the UART with
`hal.uart.try_read_byte`, gives each byte to the receiver, and sends every
packet it receives back, framed again, a byte at a time with no wire
buffer. It is compiled for a Cortex-M as part of this package's checks, so
the claim is built rather than asserted. It builds for `nrf52-qemu`, where
it prints the verdict under QEMU, and for `nrf52840-dk` with
`--hci-uart=physical`, where the link is the board's UART.

The image for `nrf52-qemu` is 16,356 bytes of flash and 520 bytes of
static RAM, including the runtime and the board's startup code; the
program's own code is 4,450 bytes of that flash. For `nrf52840-dk` it is
17,192 bytes of flash. The probe's frame holds a packet of 1,016 bytes,
a wire buffer of 2,024 and a receiver of 1,064. The receiver is the one
that stays alive: a program that sends with `head_byte` and `tail_byte`
and receives into the receiver's own buffer needs 1,064 bytes in all.

The verdict goes out on the same UART as the link. It ends with an END,
so a host that is already listening reads the text as a short packet of
its own and drops it, which is what the leading END is for.

## What is not included

- **Compressed headers, CSLIP, RFC 1144.** The Van Jacobson compression
  changes the packets, not the framing. A CSLIP link frames its packets
  with this package and compresses them before.
- **PPP.** A link that needs authentication, address negotiation or a
  checksum is [ppp-nv](https://novo-lang.org/packages/ppp-nv).
- **A checksum.** SLIP has none. A damaged packet is the IP layer's to
  find.
- **An IP stack,** and the choice of which packets to send.
- **A UART.** The bytes are the caller's to read and write.
- **Other framings that look alike.** The SLIP variants that escape
  further characters (XON and XOFF, for example) are a change to the two
  functions that decide a byte, `head_byte` and `tail_byte`; none is
  provided.

## Related packages

- [ppp-nv](https://novo-lang.org/packages/ppp-nv) is the link for the
  case where SLIP is too little: a cellular modem, or a peer that
  authenticates.
- [cobs-nv](https://novo-lang.org/packages/cobs-nv) frames a stream
  another way, with a fixed overhead and no escape, for a link that is
  not carrying IP.

## Tests

The suite is four files under `tests/`. What they assert comes from
RFC 1055 rather than from an implementation.

`tests/slipwire_tests.nv` holds the frame to byte strings worked out by
hand, the five-byte example with and without the leading END, a payload
of nothing but END, a payload of nothing but ESC, and the edge of the
wire buffer, where a frame of 1006 bytes of END takes exactly 2014 bytes.
It ends by running the RFC's own `send_packet` against `encode` for a
thousand generated payloads.

`tests/sliprx_tests.nv` holds the receiver: the leading END, doubled ENDs,
the escape cases under each policy, the frame at 1006 and at 1007 bytes,
and the counters. It ends by running the RFC's own `recv_packet` against
the receiver, under `SLIP_ESC_KEEP`, on 400 generated streams in which
escape errors, empty frames and doubled ENDs are common.

`tests/sliplink_tests.nv` sends payloads through `encode` and `rx_byte`
and requires the same payload to come out: 600 generated ones, every
edge length, every byte value, and a payload of nothing but END and ESC.

`tests/embedded_probe.nv` is the microcontroller program described above.

`tests/coverage.sh` merges the line coverage of the suites over `src/` and
prints it; it reads 100%.

## Licence

Apache-2.0. See `LICENSE`.
