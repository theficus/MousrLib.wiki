There were several techniques used to reverse engineer Mousr that will be detailed here in the hope that it will help others with similar projects. 

# Bluetooth sniffing
Bluetooth sniffing was done with the help of the [Adafruit Bluefruit LE Sniffer](https://www.adafruit.com/product/2269) dongle. When using a copy of the Mousr app and sniffing traffic with Wireshark, it was easy to see the RX and TX packets and better understand the communications that were occurring. The communication was unencrypted.

Unfortunately I had numerous issue getting this to work under MacOS but it worked well under Windows. 

# App decompilation

# Firmware analysis