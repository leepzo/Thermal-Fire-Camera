# Thermal camera buy list (checked 2026-12-06)

Prices are US list prices on the day I checked. Stock changes fast, so check before you pay.

## Brain
| Part | Why | Price | Link |
|---|---|---|---|
| Raspberry Pi 5 **2GB** (council pick) | Runs Python, reads the sensor, drives the motors; desktop usable during setup | $77.50 (in stock at CanaKit) | [CanaKit](https://canakit.com/raspberry-pi-5-2gb.html) |
| *or* Raspberry Pi 5 1GB | Enough for the project if you work from the laptop only | $45 | [PiShop](https://www.pishop.us/product-category/raspberry-pi/raspberry-pi-5/raspberry-pi-5-boards/) |
| *or* Raspberry Pi 5 4GB | Same board, more memory. $110 now and out of stock at PiShop | $110 | [CanaKit](https://www.canakit.com/raspberry-pi-5-4gb.html), [stock tracker](https://rpilocator.com/?cat=PI5) |
| Official 27W USB-C power supply | The Pi 5 needs 5V at 5A; phone chargers cause random crashes | ~$12 | [raspberrypi.com](https://www.raspberrypi.com/products/27w-power-supply/) |
| Pi 5 Active Cooler | Keeps the Pi from throttling inside a closed case | ~$5 | buy from the same Pi reseller |
| microSD 32GB (A1/A2, SanDisk or Samsung) | The Pi's "hard drive" | ~$10 | any store |

## Sensor
| Part | Why | Price | Link |
|---|---|---|---|
| Adafruit MLX90640 **55°** | The thermal camera (32x24 pixels) | $74.95 (in stock) | [Adafruit 4407](https://www.adafruit.com/product/4407) |
| STEMMA QT / Qwiic to female-header cable | Not included with the sensor; plugs it into the Pi's pins | ~$1-2 | same Adafruit order |

## Motion
| Part | Why | Price | Link |
|---|---|---|---|
| NEMA 17 stepper, 12V 350mA | Endless pan rotation | ~$14 | [Adafruit 324](https://www.adafruit.com/products/324) |
| TMC2209 driver breakout | Turns Pi signals into motor current, runs quietly | $11.65 | [Adafruit TMC2209 (Jameco)](https://www.jameco.com/z/6121-Adafruit-Industries-Adafruit-TMC2209-Stepper-Motor-Driver-Breakout-Board_2883471.html) |
| 12V 1-2A DC power supply (barrel jack) + barrel-jack adapter | Separate power for the motor | ~$10 | Adafruit or Amazon |
| MG90S metal-gear micro servo | Tilt (about 90°) | ~$6 | Amazon / friend |
| Slip ring, 12 wires, 22mm with flange | Lets wires pass through the endless spin | $19.95 (in stock) | [Adafruit 1196](https://www.adafruit.com/products/1196) |
| Hall sensor (US5881 or A3144) + small magnets | "Home" position so the Pi knows where 0° is | ~$3 | Adafruit / Amazon |
| *Optional:* PCA9685 16-channel PWM/servo board | Rock-steady servo signal if hardware PWM pins give trouble | ~$7 | Adafruit / Amazon |
| Lazy-susan bearing, 3-4 in | Carries the spinning head smoothly | ~$6-8 | hardware store / Amazon |

## Extras
| Part | Price |
|---|---|
| LED, buzzer, jumper wires, breadboard (ask your friend first) | ~$10-15 |
| 40 mm 5V case fan (goes in the base, runs off Pi 5V) | ~$3-8 |

## Totals
- With Pi 5 **2GB**: about **$280-285** + shipping incl. fan (recommended)
- With Pi 5 1GB: about $240 + shipping
- With Pi 5 **4GB**: about **$305** + shipping (over budget)

## Ordering tip
Put the sensor, slip ring, stepper, cable and TMC2209 in **one Adafruit order** to pay shipping once. Get the Pi, PSU and cooler from one Pi reseller.

## Smoothness notes
- Run the TMC2209 over UART in velocity mode (VACTUAL) so the driver makes the step pulses, not Python.
- Drive the tilt servo from a hardware PWM pin (GPIO 12/13/18/19) or the PCA9685.
- Pi 5 needs newer GPIO libraries (gpiozero / lgpio); older pigpio / RPi.GPIO tutorials don't work on it.
- Raise the I2C bus speed in /boot/firmware/config.txt so the MLX90640 can reach 4-8 fps.
