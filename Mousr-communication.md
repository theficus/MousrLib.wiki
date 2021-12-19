Mousr communication occurs over Bluetooth LE using Nordic’s [UART interface](https://infocenter.nordicsemi.com/index.jsp?topic=%2Fcom.nordic.infocenter.sdk5.v15.3.0%2Fble_sdk_app_nus_eval.html)

The following characteristics are utilized:
* RX: 6e400002-b5a3-f393-e0a9-e50e24dcca9e
* TX: 6e400003-b5a3-f393-e0a9-e50e24dcca9e

RX communication is typically 15 byte message packets. 
TX packets are typically 20 bytes in length. Messages are described in more depth in [[Mousr messages]]. 