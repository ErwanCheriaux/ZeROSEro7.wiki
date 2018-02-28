# Specifications

| Modules            | µProcessor   | BLE          | LoRa         | WiFi
| ------------------ | :----------: | :----------: | :----------: | :----------:
| <u>Function</u>    | USB Sniffer  | USB Sniffer + Spy Talk | Spy Talk | Stealth Drop
| <u>Reference</u>   | STM32F215RG  | nRF52832-QFAA | SX1276IMLTR | AMW106 
| <u>Datasheet</u>   | [link](http://www.st.com/content/ccc/resource/technical/document/datasheet/51/9b/66/ba/d4/a8/49/4a/CD00263874.pdf/files/CD00263874.pdf/jcr:content/translations/en.CD00263874.pdf) | [link](http://infocenter.nordicsemi.com/pdf/nRF52832_PS_v1.3.pdf) | [link](http://www.semtech.com/images/datasheet/sx1276_77_78_79.pdf) | [link](https://resources.zentri.com/documentation/datasheets/ADS-MWx06-ZentriOS-110R.pdf)
| <u>Voltage</u>     | 1.8 to 3.6   | 1.7 to 3.6   | 1.8 to 3.7   | 3.0 to 3.6
| <u>Bus</u>         | 3 I2C, 2 UART, 4 USART, 3 SPI, 2 CAN, SDIO | UART, I2S, 2 I2C, 3 SPI | SPI | 2 SPI, 2 UART
| <u>FLASH (kB)</u>  | 1024         | 512          | -            | -
| <u>RAM (kB)</u>    | 128          | 124          | -            | -
| <u>Standby conso (µA)</u> | 2      | 1.9          | 1600         | 17
| <u>Run conso (mA)</u> | 2 to 49    | 3.7          | -            | 0.77
| <u>Tx conso (mA)</u> | -           | 3.8 to 7.5   | 20 to 120    | 11.4
| <u>Rx conso (mA)</u> | -           | 5.4          | 11.5         | 5.7
| <u>Tx power (dBm)</u> | -          | -8 to 4      | 7 to 20      | 13
| <u>Sensitivity (dBm)</u> | -       | -96          | -111 to -148 | -95
| <u>Data rate (kB/s)</u> | -        | ~5           | 0.78         | ~1000
| <u>Size (mm, mm)</u> | 12, 12      | 6, 6         | 6, 6         | 20, 15
| <u>Packaging</u>   | LQFP64       | QFN48        | QFN28        | -
| <u>Price (€)</u>   | 10.14        | 4.64         | 6.85         | 15.92
