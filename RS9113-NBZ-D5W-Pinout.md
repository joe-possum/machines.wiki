### UART Mode
<pre>
                        +---+
        ULP_GPIO_0 -> 2 |o o| 1 <- UART_CTS
           RESET_N -> 4 |o o| 3 <- UART_RX
GPIO2 /HOST_WAKEUP <- 6 |o o| 5 -> UART_TX
           GPIO_15 -> 8 |o o| 7  SPI_CLK
                 GND 10 |o o| 9  GND
                 VDD 12 |o o| 11 VDD
                        +---+
</pre>