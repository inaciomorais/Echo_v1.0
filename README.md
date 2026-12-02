# Serial echo + LED commands - NUCLEO-G474RE

Validates communication between an Android tablet and the STM32G474 using the virtual serial port (VCP) of the Nucleo's on-board ST-LINK.

```
Android tablet --USB OTG--> ST-LINK (VCP) --LPUART1 PA2/PA3--> STM32G474 --> LED PA5
```

## ST-LINK VCP

The Nucleo comes with an on-board ST-LINK that, besides programming and debugging, shows up on a computer or tablet as a **virtual serial port (VCP)**. This port is connected to the STM32G474's **LPUART1 (PA2/PA3)**.

This way, the firmware needs no USB stack: a regular UART is enough. It allows the tablet, the Android app and the protocol to be validated before moving to the microcontroller's native USB.

## Required hardware

- **NUCLEO-G474RE** board
- Android tablet or phone with **USB OTG (host)** support
- **USB OTG** adapter (USB-C or micro-USB to USB-A)
- Nucleo USB cable

## What the firmware does

- Receives bytes on **LPUART1** at **115200 8N1**, interrupt-driven.
- Sends back every received character (echo).
- Collects the characters into a line. When it receives `\r` or `\n`, it parses the command:

| Command   | Action              | Response |
|-----------|---------------------|----------|
| `PING`    | none                | `PONG`   |
| `LED ON`  | turns LD2 on (PA5)  | `OK`     |
| `LED OFF` | turns LD2 off (PA5) | `OK`     |
| other     | none                | `ERR`    |

- On startup, it sends: `G474 pronto. Comandos: PING, LED ON, LED OFF`.

## How it works

1. **Interrupt (`HAL_UART_RxCpltCallback`)**: stores each received byte in a 256-byte **circular buffer** and re-arms reception. If the buffer is full, the byte is discarded.
2. **UART error (`HAL_UART_ErrorCallback`)**: if an error occurs (e.g. overrun), re-arms reception so it does not stop.
3. **Main loop**: takes bytes out of the buffer, echoes them and builds the line (up to 63 characters).
4. **`process_line()`**: compares the line against the commands and performs the action.

The ISR only stores the byte.

## How to test

### 1. On the computer

1. Build and flash the firmware with STM32CubeIDE.
2. Open any serial terminal on the ST-LINK port at **115200 8N1**, with CR+LF line endings.
3. Send `PING`, `LED ON` and `LED OFF` and check the responses.

### 2. On the Android tablet

1. Install the **Serial USB Terminal** app (Kai Morich) from the Play Store. It uses the `usb-serial-for-android` library, the same one recommended for a custom app.
2. Connect the Nucleo to the tablet through the OTG adapter.
3. In the app, under *Devices*, the **ST-Link VCP** should appear. Connect at **115200 8N1**.
4. Send `PING` and then `LED ON`.

If the LED turns on from the tablet, the whole chain is validated:

```
tablet → OTG → USB serial → UART → MCU
```

## Limitations (test only)

- Text protocol, with no CRC and no delivery acknowledgment.
- No heartbeat or safe state if communication is lost.
- The echo shows up mixed with the responses in the terminal.
