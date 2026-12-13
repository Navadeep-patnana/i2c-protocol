# i2c-protocol
Two fpga board wired communication using i2c protocol
# I2C Protocol on Two FPGA Boards

An I2C link between two FPGA boards, written in Verilog HDL. One board runs the I2C **master** and the other runs the I2C **slave**.

## Features

- Master and slave designed as separate finite state machines
- 7-bit addressing with a read/write bit
- START and STOP conditions, ACK checking
- Single-byte write and single-byte read paths
- Open-drain SDA (pulled low or released)

## Tools and Hardware

- Xilinx Vivado (design, simulation and programming)
- 2 × EDGE Artix-7 FPGA boards
- Jumper wires for SDA, SCL and GND
- Pull-up resistors on SDA and SCL

## Repository Structure

```
.
├── src/
│   ├── i2c_master.v    # module i2cmaster_resorce
│   └── i2c_slave.v     # module i2c_slave
├── sim/                # testbenches
├── constraints/        # .xdc pin assignments
└── README.md
```

## Modules

### Master (`i2cmaster_resorce`)

| Port | Direction | Description |
|---|---|---|
| `clk` | input | System clock (50 MHz) |
| `rst` | input | Active-high reset |
| `newd` | input | Starts a transaction |
| `addr[6:0]` | input | Slave address |
| `op` | input | 0 = write, 1 = read |
| `din[7:0]` | input | Data to write |
| `sda` | inout | Serial data |
| `scl` | output | Serial clock |
| `dout[7:0]` | output | Data read from the slave |
| `busy` | output | Transaction in progress |
| `ack_err` | output | Acknowledgement missing |
| `done` | output | Transaction complete |

**States:** `idle → start → write_addr → ack_1 → write_data → ack_2 → stop` (write), or `ack_1 → read_data → master_ack → stop` (read).

**Clock settings:** `sys_freq = 50000000`, `i2c_freq = 1` (SCL = 1 Hz).

### Slave (`i2c_slave`)

| Port | Direction | Description |
|---|---|---|
| `clk` | input | System clock |
| `rst` | input | Active-high reset |
| `scl` | input | Serial clock from master |
| `sda` | inout | Serial data |
| `reg_data[7:0]` | output | Last byte written; returned on a read |

**Parameter:** `SLAVE_ADDR = 7'h50`

**States:** `S_IDLE → S_ADDR → S_ADDR_ACK → S_WRITE → S_WACK` (write), or `S_ADDR_ACK → S_READ → S_RACK` (read).

## Wiring

| Master board | Slave board |
|---|---|
| SCL | SCL |
| SDA | SDA |
| GND | GND |

Connect a pull-up resistor (for example 4.7 kΩ) from SDA and SCL to 3.3 V.

## Getting Started

1. Clone the repository.
2. Create a Vivado project for each board and add the matching source file.
3. Add the pin constraints for your board.
4. To simulate, run your testbench with `addr = 7'h50` and `din = 8'hA5`.
5. Run synthesis and implementation, then generate the bitstream.
6. Program both boards and connect them as shown above.

## Project Status

| Item | Status |
|---|---|
| Slave simulation (address match, write `0xA5`, read back) | Observed |
| Master simulation of a complete transaction | Not yet verified |
| Board-to-board communication | Not yet verified |

## Known Issues

- With `i2c_freq = 1`, one SCL period lasts 1 second, so a short simulation shows no clock pulses. Use `100000` for 100 kHz.
- The master's `read_data` state samples SDA only when `count1 == 200` during the third clock phase. This condition is never met, so `dout` is not updated.
- The slave does not check the master's ACK/NACK after a read.

## Future Scope

- Multiple slaves
- Repeated START
- Clock stretching
- Fast-mode (400 kHz)
- Interfacing sensors, EEPROM and RTC modules
