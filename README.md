# IMU stabilizer  — STM32F411 (Black Pill)
A platform that holds a level position using an IMU (MPU-6050/6500), I2C, a complementary filter, a PID controller and FreeRTOS.


## Goal
Build a minimal flight-controller-style stabilizer: read the IMU over I2C, estimate the tilt angle, and keep the platform level with a PID loop, running as FreeRTOS tasks.

## Hardware and wiring
- STM32F411CEU6
- IMU MPU-6050
- Jumpers
- Breadboard

Wiring: VCC to 3.3 V, GND to GND, SCL to PB6, SDA to PB7.

## Stages
### Stage 1: I2C bring-up
  1. I2C scanner finds only 0x68 with AD0 low. With AD0 high: 0x69. 
  2. HAL needs `0x68 << 1`, otherwise there is no ACK and `HAL_ERROR`.
  3. Reading WHO_AM_I via the 0x68 address returns 0x70 (probably an MPU-6500 (to be confirmed)).
  4. After DEVICE_RESET, 0x6B = 0x01 (measured).
