# FAN-project

- Pomodoro Breeze
- A timer-based STM32 fan for short focus sessions. It runs only when needed and stops automatically after a set time.

## Operation

| Button | Function |
|---|---|
| 1 | Stop |
| 2 | Fan 50% |
| 3 | Fan 100% |
| 4 | Rotate (servo) |

- Fan stops automatically after 10 seconds
- LEDs show the current state (running / stopped)

## System

- **MCU**: STM32 (STM32CubeIDE)
- **I/O**: Button input, LED output, PWM fan/servo control, timer, UART (DMA)

## Source (`Core/Src`)

| File | Role |
|---|---|
| `main.c` | Main state control |
| `button.c` | Button debouncing and events |
| `led.c` | LED status display |
| `servo.c` | Servo control |
| `fnd.c` | Timer-based FND display |
| `usart.c` | UART with DMA |

## Authors

Park Doyoung, Kim Sooyeon, Lee Dongjun
