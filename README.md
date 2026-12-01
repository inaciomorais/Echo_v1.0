# Eco serial + comandos de LED - NUCLEO-G474RE

Valida a comunicação entre um tablet Android e o STM32G474 usando a porta serial virtual (VCP) do ST-LINK da própria Nucleo.

```
Tablet Android --USB OTG--> ST-LINK (VCP) --LPUART1 PA2/PA3--> STM32G474 --> LED PA5
```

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

O trabalho pesado fica fora da interrupção. A ISR só guarda o byte.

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

1. Compile e grave pelo STM32CubeIDE.
2. Conecte a Nucleo ao PC ou ao tablet (via adaptador OTG).
3. Abra um terminal serial (no Android: *Serial USB Terminal*) a 115200 8N1, com fim de linha CR+LF.
4. Envie `PING`, `LED ON`, `LED OFF` e confira as respostas.

## Limitações (por ser só um teste)

- Protocolo em texto, sem CRC nem confirmação de entrega.
- Sem heartbeat ou estado seguro se a comunicação cair.
- O eco aparece junto com as respostas no terminal.

Próximo passo: protocolo binário com frames (COBS + CRC16 + sequência) e heartbeat.
