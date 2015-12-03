Welcome to the IDIoT-Telstra-Challenge wiki!

URL for the Semtech 1276 LoRa Modem.
[Semtech 1276 LoRa Modem](http://www.semtech.com/images/datasheet/sx1276_77_78_79.pdf)

[LoRaWAN Specification](https://www.lora-alliance.org/portals/0/specs/LoRaWAN%20Specification%201R0.pdf)

[RisingHF](http://www.risinghf.com/) RHF76-052:
- 1.45uA sleep current in WOR mode
- 160dB. -140dBm sensitivity. 20dBm Output power
- Dual band, 434/470MHz and 868/915MHz
- SPI/USART/I2C/USB
- 2 x ADC
- 10 x GPIOs
- Size: 23mm x 28mm with 33 pin SMT package

Modem commands:
```
> AT
+AT: OK

> AT+DR
+DR: DR0

> AT+ADR
+ADR: ON

> AT+ADR=OFF
+ADR: OFF

> AT+DR=DR2
+DR: DR2

> AT+DR
+DR: DR2

> AT+PORT=1
+PORT: OK

> AT+CMSGHEX="31 30 30 2C 57 58"
+CMSGHEX: Start LoRaWAN transaction
+CMSGHEX: TX "31 30 30 2C 57 58"
+CMSGHEX: Wait ACK
+CMSGHEX: ACK Received
+CMSGHEX: RXWIN1, RSSI -53, SNR 7.5
+CMSGHEX: Done

> AT+CMSGHEX="3130302C5758"
+CMSGHEX: Start LoRaWAN transaction
+CMSGHEX: TX "31 30 30 2C 57 58"
+CMSGHEX: Wait ACK
+CMSGHEX: ACK Received
+CMSGHEX: RXWIN1, RSSI -50, SNR 7.25
+CMSGHEX: Done

> AT+HELP
+HELP: OK
         AT -- AT Ping
       HELP -- Print command list
   FDEFAULT -- Factory data reset
      RESET -- Software reset
        DFU -- Bootloader mode
   LOWPOWER -- Enter sleep mode
        VER -- Version
        MSG -- Unconfirmed
     MSGHEX -- Unconfirmed (HEX)
       CMSG -- Confirmed
    CMSGHEX -- Confirmed (HEX)
         CH -- Set channel
        ADR -- ADR ON/OFF
         DR -- Set datarate
       REPT -- MSG/MSGHEX repetition
      POWER -- TX power
     RXWIN1 -- RX window1
     RXWIN2 -- RX window2
       PORT -- TX port
       MODE -- LWABP/LWOTAA/TEST
         ID -- DevAddr/DevEui/AppEui
        KEY -- NWKSKEY/APPSKEY/APPKEY
      CLASS -- Class(A/B/C)
       JOIN -- OTAA Join request
       TEST -- Test commands
       UART -- UART configure

> AT+MODE
+MODE: LoRaWAN ABP

> AT+CH
+CH: 8; 0,916700000,DR0,DR3; 1,916900000,DR0,DR3; 2,917100000,DR0,DR3; 3,917300000,DR0,DR3; 4,917500000,DR0,DR3; 5,917700000,DR0,DR3; 6,917900000,DR0,DR3; 7,918100000,DR0,DR3; 

> AT+ID
+ID: DevAddr d0:23:70:23
+ID: DevEui 11:11:11:11:d0:23:70:23
+ID: AppEui 52:69:73:69:6e:67:48:46

> AT+CLASS
+CLASS: A

> AT+POWER
+POWER: 14dBm
```

Git cheats:

```
git remote add upstream https://github.com/feilipu/IDIoT-Telstra-Challenge.git
git fetch upstream
git checkout master
git rebase upstream/master
git push -f origin master
```