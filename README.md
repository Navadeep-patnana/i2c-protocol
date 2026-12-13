# i2c-protocol
Two fpga board wired communication using i2c protocol
# FPGA-to-FPGA Communication using I2C (Verilog HDL)

![Verilog](https://img.shields.io/badge/HDL-Verilog-blue)
![FPGA](https://img.shields.io/badge/FPGA-Artix--7-orange)
![Tool](https://img.shields.io/badge/Tool-Vivado-red)
![Status](https://img.shields.io/badge/Hardware-Verified-brightgreen)

An I2C **master** and **slave** designed from scratch in Verilog, running on two separate FPGA boards and communicating over just two wires: SDA and SCL. The design has been tested on hardware, with successful board-to-board communication.

<p align="center">
  <img src="images/hardware_setup.png" alt="Two FPGA boards connected for I2C" width="320">
</p>

## Contents

- [Features](#features)
- [Architecture](#architecture)
- [How It Works](#how-it-works)
- [Modules](#modules)
- [Hardware Setup](#hardware-setup)
- [Getting Started](#getting-started)
- [Results](#results)
- [Future Scope](#future-scope)

## Features

- FSM-based master (9 states) and slave (7 states)
- 7-bit addressing with read/write control
- START and STOP conditions with ACK checking
- Open-drain SDA line
- Input synchronizers and edge detection in the slave
- Configurable slave address and SCL frequency

## Architecture

![System architecture](images/architecture.png)

## How It Works

A write transaction:

```mermaid
sequenceDiagram
    participant M as Master FPGA
    participant S as Slave FPGA
    M->>S: START
    M->>S: 7-bit address + R/W = 0
    S-->>M: ACK
    M->>S: 8-bit data
    S-->>M: ACK
    M->>S: STOP
```

For a read (R/W = 1), the slave sends the data byte after the address ACK. The master answers with NACK and then STOP.

### Master FSM

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> start: newd = 1
    start --> write_addr
    write_addr --> ack_1
    ack_1 --> write_data: ACK, write
    ack_1 --> read_data: ACK, read
    ack_1 --> stop: NACK
    write_data --> ack_2
    ack_2 --> stop
    read_data --> master_ack
    master_ack --> stop
    stop --> idle: done
```

### Slave FSM

```mermaid
stateDiagram-v2
    [*] --> S_IDLE
    S_IDLE --> S_ADDR: START
    S_ADDR --> S_ADDR_ACK: address match
    S_ADDR --> S_IDLE: no match
    S_ADDR_ACK --> S_WRITE: R/W = 0
    S_ADDR_ACK --> S_READ: R/W = 1
    S_WRITE --> S_WACK
    S_WACK --> S_IDLE
    S_READ --> S_RACK
    S_RACK --> S_IDLE
```

A START or STOP detected in any state restarts or resets the slave.

## Modules

### Master: `i2cmaster_resorce`

| Port | Direction | Description |
|---|---|---|
| `clk` | input | System clock (50 MHz) |
| `rst` | input | Active-high reset |
| `newd` | input | Starts a transaction |
| `addr[6:0]` | input | Slave address |
| `op` | input | 0 = write, 1 = read |
| `din[7:0]` | input | Data to send |
| `sda` | inout | Serial data |
| `scl` | output | Serial clock |
| `dout[7:0]` | output | Received data |
| `busy` | output | Transaction in progress |
| `ack_err` | output | Acknowledgement missing |
| `done` | output | Transaction complete |

| Parameter | Meaning |
|---|---|
| `sys_freq` | Board clock frequency in Hz |
| `i2c_freq` | SCL frequency in Hz (for example `1` to watch on LEDs, `100000` for Standard-mode) |

### Slave: `i2c_slave`

| Port | Direction | Description |
|---|---|---|
| `clk` | input | System clock |
| `rst` | input | Active-high reset |
| `scl` | input | Serial clock from the master |
| `sda` | inout | Serial data |
| `reg_data[7:0]` | output | Stored data byte |

| Parameter | Default | Meaning |
|---|---|---|
| `SLAVE_ADDR` | `7'h50` | Address the slave responds to |

## Hardware Setup

**Required:** 2 × EDGE Artix-7 boards, jumper wires, pull-up resistors (for example 4.7 kΩ to 3.3 V) or FPGA internal pull-ups, and USB cables.

| Master board | Slave board |
|---|---|
| SCL | SCL |
| SDA | SDA |
| GND | GND |

## Getting Started

1. Clone the repository.
2. Create one Vivado project for the master and one for the slave.
3. Add the Verilog source and the `.xdc` pin constraints to each project.
4. Run synthesis and implementation, then generate the bitstream.
5. Program both boards.
6. Connect SCL, SDA and GND.
7. Set the address to `0x50`, enter the data, choose write (`op = 0`) and trigger `newd`.
8. Check the received byte on the slave board.

## Results

- Communication between the two FPGA boards was verified on hardware.
- In simulation, the slave matched address `0x50`, stored `0xA5` and returned it on a read.

![Slave simulation waveform](images/slave_simulation.png)

## Future Scope

- Multiple slaves on one bus
- Repeated START
- Clock stretching
- Multi-master arbitration
- Fast-mode (400 kHz)
- Interfacing sensors, EEPROM and RTC modules
