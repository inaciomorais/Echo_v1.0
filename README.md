# Eco serial + comandos de LED - NUCLEO-G474RE

Valida a comunicação entre um tablet Android e o STM32G474 usando a porta serial virtual (VCP) do ST-LINK da própria Nucleo.

```
Tablet Android --USB OTG--> ST-LINK (VCP) --LPUART1 PA2/PA3--> STM32G474 --> LED PA5
```

## Por que usar o VCP do ST-LINK

A Nucleo já traz um ST-LINK que, além de gravar e depurar, aparece no computador ou no tablet como uma **porta serial virtual (VCP)**. Essa porta está ligada à **LPUART1 (PA2/PA3)** do STM32G474.

Assim, o firmware não precisa de pilha USB: basta uma UART comum. Isso permite validar o tablet, o app Android e o protocolo antes de migrar para a USB nativa do microcontrolador.

## Hardware necessário

- Placa **NUCLEO-G474RE**
- Tablet ou celular Android com suporte a **USB OTG (host)**
- Adaptador **USB OTG** (USB-C ou micro-USB para USB-A)
- Cabo USB da Nucleo

## O que o firmware faz

- Recebe bytes pela **LPUART1** a **115200 8N1**, por interrupção.
- Devolve cada caractere recebido (eco).
- Junta os caracteres em uma linha. Ao receber `\r` ou `\n`, interpreta o comando:

| Comando   | Ação             | Resposta |
|-----------|------------------|----------|
| `PING`    | nenhuma          | `PONG`   |
| `LED ON`  | acende LD2 (PA5) | `OK`     |
| `LED OFF` | apaga LD2 (PA5)  | `OK`     |
| outro     | nenhuma          | `ERR`    |

- Ao iniciar, envia: `G474 pronto. Comandos: PING, LED ON, LED OFF`.

## Como funciona

1. **Interrupção (`HAL_UART_RxCpltCallback`)**: guarda cada byte recebido em um **buffer circular** de 256 bytes e rearma a recepção. Se o buffer estiver cheio, o byte é descartado.
2. **Erro de UART (`HAL_UART_ErrorCallback`)**: se ocorrer um erro (ex.: overrun), rearma a recepção para ela não parar.
3. **Loop principal**: retira os bytes do buffer, faz o eco e monta a linha (até 63 caracteres).
4. **`process_line()`**: compara a linha com os comandos e executa a ação.

A ISR só guarda o byte.

## Organização do código

Todo o código adicionado está dentro dos blocos `USER CODE BEGIN/END` do `main.c`. Assim, o projeto pode ser regerado no STM32CubeMX sem perder as alterações.

| Bloco      | Conteúdo                                                    |
|------------|-------------------------------------------------------------|
| Includes   | `<string.h>`                                                |
| PD         | `LINK_UART` (`hlpuart1`), LED em `GPIOA`/`GPIO_PIN_5`, tamanho do buffer |
| PV         | buffer circular, índices `rx_head`/`rx_tail`, linha de comando |
| PFP        | protótipos de `send_str()` e `process_line()`               |
| 2          | arma a recepção e envia a mensagem inicial                  |
| 3          | eco e montagem da linha                                     |
| 4          | callbacks de UART, `send_str()`, `process_line()`           |

## Requisitos no CubeMX

- **LPUART1**: modo Asynchronous, 115200 8N1.
- **NVIC**: *LPUART1 global interrupt* habilitada. Confirme que `LPUART1_IRQHandler` existe em `stm32g4xx_it.c`.
- **PA5** configurado como `GPIO_Output`.

## Como testar

### 1. No computador

1. Compile e grave o firmware pelo STM32CubeIDE.
2. Abra qualquer terminal serial na porta do ST-LINK a **115200 8N1**, com fim de linha CR+LF.
3. Envie `PING`, `LED ON` e `LED OFF` e confira as respostas.

### 2. No tablet Android

1. Instale o app **Serial USB Terminal** (Kai Morich) pela Play Store. Ele usa a biblioteca `usb-serial-for-android`, a mesma indicada para um app próprio.
2. Ligue a Nucleo ao tablet pelo adaptador OTG.
3. No app, em *Devices*, deve aparecer o **ST-Link VCP**. Conecte a **115200 8N1**.
4. Envie `PING` e depois `LED ON`.

Se o LED acender a partir do tablet, a cadeia completa está validada:

```
tablet → OTG → USB serial → UART → MCU
```

## Limitações (por ser só um teste)

- Protocolo em texto, sem CRC nem confirmação de entrega.
- Sem heartbeat ou estado seguro se a comunicação cair.
- O eco aparece junto com as respostas no terminal.
