# BusLink

BusLink is an STM32-based multi-bus USB bridge adapter. It provides a custom USB packet interface for forwarding data between a PC and common embedded hardware buses, including UART, CAN, SPI, I2C, and PWM output.

The USB interface is not a simple virtual COM port. Host software communicates with the device using the BusLink packet protocol, so users can build their own PC tools, scripts, or applications on top of the protocol.

<p align="center">
  <img src="docs/images/3DFront.png" alt="BusLink front render" width="49%">
  <img src="docs/images/3DBot.png" alt="BusLink bottom render" width="49%">
</p>

> The hardware design files are available now. The STM32 firmware source and PC example tools are still being organized and will be added as the project is cleaned up.

## Features

- USB to UART transparent bidirectional forwarding
- USB to CAN frame transmit and receive
- USB to SPI data forwarding, with master/slave firmware support planned by mode
- USB to I2C master-mode read and write operations
- USB-controlled PWM waveform output
- Device-to-PC forwarding for received UART, CAN, SPI, and I2C data
- Custom USB packet protocol for extensible host-side tooling
- Hardware design files and manufacturing outputs included
- STM32 firmware source and PC example tools are being organized

> PWM is output-only. BusLink does not capture PWM input signals and does not report PWM measurements back to the PC.

## Hardware Overview

The current hardware design is based on an `STM32H735RGV6` microcontroller and exposes multiple embedded bus interfaces through board connectors.

Available hardware resources include:

- USB Type-C device connection
- FDCAN1 and FDCAN2 with external CAN transceivers
- Multiple UART interfaces
- SPI2 and SPI3 signals
- I2C1 and I2C3 signals
- PWM-capable timer channels
- SWD programming/debug connector
- 3.3 V logic domain with onboard power regulation

Hardware files are provided in `hardware/`:

- `ProDoc_BusLink.epro2` - source hardware project file
- `SCH_BusLink.pdf` - schematic PDF
- `BOM_BusLink.xlsx` - bill of materials
- `Gerber_BusLink.zip` - PCB fabrication files

Additional board renders are available in `docs/images/`.

## System Architecture

```text
PC application
     |
     | BusLink custom USB packets
     v
STM32 firmware
     |
     +-- UART TX/RX transparent bridge
     +-- CAN frame TX/RX bridge
     +-- SPI data bridge
     +-- I2C master read/write bridge
     +-- PWM output command handler
```

The STM32 firmware receives structured USB packets from the PC, decodes the target bus and operation, performs the requested hardware transaction, and sends response or received data packets back to the host.

## Bus Behavior

### UART

UART channels are used as transparent bidirectional byte streams. Bytes received from USB are transmitted on the selected UART, and bytes received from UART are packed and sent back to the PC over USB.

### CAN

CAN mode supports transmitting CAN frames from the PC and forwarding received CAN bus frames back to the PC. Frame metadata such as bus channel, identifier, frame type, DLC, and payload should be represented in the USB packet protocol.

### SPI

SPI mode forwards data between the PC and SPI bus. Firmware can expose mode-specific behavior such as master transfers, slave reception, clock polarity/phase configuration, bit order, and transfer speed.

### I2C

I2C mode is intended for master-mode access to external I2C devices. The PC can request register-style writes, reads, or combined write-read transactions through BusLink packets.

### PWM

PWM mode accepts host commands that configure and start PWM output waveforms, such as frequency, duty cycle, channel, and enable state. PWM input capture is intentionally out of scope.

## USB Protocol

BusLink uses a custom packet protocol over USB. The protocol should identify at least:

- Target bus type
- Bus channel or port
- Operation code
- Payload length
- Payload bytes
- Response or event type
- Optional sequence number, status code, and checksum/CRC

The exact packet layout will be defined by the firmware headers and PC example tools. Applications should use those definitions instead of treating the USB endpoint as a text serial stream.

## Intended Repository Layout

```text
BusLink/
+-- hardware/        Hardware source, schematic, BOM, and Gerber files
+-- firmware/        STM32 firmware source
+-- pc/              PC-side protocol examples and tools
+-- docs/            Images and additional documentation
```

The current repository includes the hardware assets. Firmware and PC-side example code are still being organized; when added, they should follow the same protocol definitions so host applications and device firmware remain compatible.

## Getting Started

1. Review the schematic in `hardware/SCH_BusLink.pdf`.
2. Manufacture the PCB using `hardware/Gerber_BusLink.zip`.
3. Assemble the board using `hardware/BOM_BusLink.xlsx`.
4. Build and flash the STM32 firmware after the firmware source is published.
5. Connect BusLink to the PC over USB Type-C.
6. Use the PC example tool or your own host application to exchange BusLink protocol packets.

## Firmware Development

The firmware is responsible for:

- USB device initialization and endpoint handling
- BusLink packet parsing and response generation
- UART, CAN, SPI, I2C, and PWM peripheral drivers
- Receive buffering and USB upload scheduling
- Error reporting for invalid commands, bus faults, timeouts, and unsupported operations

Recommended implementation boundaries:

- Keep the USB packet definitions shared with the PC tools.
- Keep bus drivers independent from the USB transport layer.
- Make PWM output commands explicit and reject PWM capture requests.
- Return structured status codes for host-side diagnostics.

## PC Tool Development

PC applications should:

- Open the BusLink USB device using the selected USB backend
- Encode and decode BusLink protocol packets
- Provide bus-specific commands for UART, CAN, SPI, I2C, and PWM
- Display asynchronous receive events from UART, CAN, SPI, and I2C
- Treat PWM as command-only output control

The PC examples are intended to help developers integrate BusLink into test tools, production utilities, scripts, and embedded debugging workflows.

## License

See `LICENSE` for licensing terms.
