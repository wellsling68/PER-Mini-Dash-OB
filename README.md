# PER Mini Dash OB

Design Challenge: retrofit PER26 car to be autonomous,  control of throttle, brakes and steering while keeping the car human-drivable.

## Requirements
- Only power source to board is the car's 24V LVBATT
- Throttle must be controlled with a 5V analog output from the MCU (not PWM)
- Brake must be controlled by a 5V, 50mA solenoid, while still allowing for manual braking
- Compressor draws 24V, 5A and must be off when the car is off and also when tank pressure signal (0–8V) is above 6V
- Steering must be controlled using CAN

## Hardware
| Component | Part ID |
|---|---|
| MCU | STM32G474CET6 |
| 24V → 5V buck | LM22675MRE-5.0 |
| 5V → 3.3V LDO | NCP164ASN330T1G |
| CAN transceiver | TJA1057GT |
| Signal buffers, throttle amp | TLV9001 |
| Comparators | TLV3201 |
| OR gates | SN74LVC1G32 |

PCB stackup: signal / GND / GND / signal + power.

## Analog Logic
- **Throttle:** the sensor signal is passed through a low pass filter, buffered through and a TLV9001, and level shifted into the input ADC as `THROTLTE_ADC` (PA8). The output of the 3.3V DAC (PA6) is amplified to 0-5V `THROTTLE_OUT`. 
- **Brake:** the sensor signal is passed through a low pass filter, buffered through and a TLV9001, and level shifted into the input ADC as `BRAKE_ADC` (PA11). `BRAKE_PRESSED` is true if the buffered signal is above about 1.5V and `BRAKE_FAIL` is true if the buffered signal is below 0.3V or above 4.7V. A low-side MOSFET  drives the solenoid.
- **Compressor:** the pressure signal is level shifted and compared against 2.4V using TLV3201 (6V at the input). A low-side MOSFET switches the compressor.
- **Steering:** commands go over FDCAN2 (PB12/13).

## Repository layout
| File | Contents |
|---|---|
| `PER_OB_P3.PrjPcb` | Altium project (open this) |
| `Top.SchDoc` | Top-level hierarchy |
| `pwr_buck`, `pwr_ldo` | Power |
| `mcu`, `rst`, `debug` | MCU, reset, programming header |
| `throttle`, `brake`, `pressure` | Sensing and logic |
| `outputs`, `can`, `connectors` | Drivers, CAN, I/O |
| `PER_OB_P3.PcbDoc` | Layout |
| `PER_OB_P3.ioc` | CubeMX pin configuration |

## CubeMX Pinout
| Pin | Configuration |
|---|---|
| PA6 | DAC2 OUT1 (throttle) |
| PA8 | ADC5 IN1 |
| PB11 | ADC1 IN14 |
| PB12 / PB13 | FDCAN2 RX / TX |
| PB2, PB10, PA10 | GPIO input |
| PA3, PA12 | GPIO output |
