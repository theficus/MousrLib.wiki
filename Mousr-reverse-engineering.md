There were several techniques used to reverse engineer Mousr that will be detailed here in the hope that it will help others with similar projects. 

# Bluetooth sniffing
Bluetooth sniffing was done with the help of the [Adafruit Bluefruit LE Sniffer](https://www.adafruit.com/product/2269) dongle. When using a copy of the Mousr app and sniffing traffic with Wireshark, it was easy to see the RX and TX packets and better understand the communications that were occurring. All communications were unencrypted. 

# App decompilation
The original Mousr app has been delisted from Google and Apple stores but is still available from various sources in ipa and apk format. The Mousr app is a Unity engine app, and as such is nearly identical in either ipa or apk form. Most analysis effort was focused on the apk going on the assumption that Java would be easier to decompile.

The app bundle also contained device firmware which allowed for additional analysis. 

Java decompilation provided information about some of the middleware libraries including some information about the DFU process, but nothing in the way of understanding the messaging. All of the interesting code for this was wrapped into the Unity engine blobs and libraries. This required deeper analysis than simple Java decompilation.

[IL2CPPDumper](https://github.com/Perfare/Il2CppDumper) was used to extract C# code stubs from the Unity libil2cpp.so library and generate further code for deeper Ghidra analysis. The initial extraction of the stubs -- specifically the enums containing the commands and more information about the data structure for the command messages sent by the app was more than adequate to build a working prototype. For deeper understanding of some of the inputs and outputs, Ghidra in combination with IL2CppDumper's Ghidra script generation feature allowed for further code inspection to understand message handling within the Mousr app.

# Firmware analysis
The device firmware is included with the app bundle conveniently allowing for some analysis.  

Simply running `strings` was adequate to get more information about the [[Mousr hardware]], viewing plaintext [[function symbols]], and plaintext debug logging entries helpful for understanding what may be sent within a [[CRASH_LOG_STRING]] response. 

Ghidra will be used to extract further information from the firmware in the future.

# Other sources
Information about the underlying software and hardware can be found by reviewing the product’s [open source notice](https://www.petronics.io/docs/oss-notices_v1.pdf). 