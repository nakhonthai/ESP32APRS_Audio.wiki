How to add external GPS Connection
1. Add GPS module directly to ESP32DR GND,GPIO16,3.3V pin
2. Configuration [UARTx Modify] table Enable, RX GPIO: 16, TX GPIO: if not use set to -1 and press Apply.
3. Configuration [GNSS Modify] table Enable, PORT:x UART same select by No.2 and press Apply.
4. RESET by hardware or off/on power plug
5. Recheck config and monitor GPS dashboard.

![GPS_ESP32DR_Simple](https://github.com/nakhonthai/ESP32IGate/blob/master/image/ESP32IGate_gnss_connection.png?raw=true)
![GPS_ESP32DR_SA868](https://github.com/nakhonthai/ESP32IGate/assets/16043758/9bf6c198-2b17-4c67-8e0f-ebea0b0a1c78)

You can see monitor GNSS by Clik [View] on the GNSS Info at dashboard.
![GNSS_View](https://github.com/nakhonthai/ESP32IGate/blob/master/image/ESP32IGate_GNSS.jpg?raw=true)