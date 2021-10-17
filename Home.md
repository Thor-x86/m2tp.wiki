# List of Contents
- [How to Install (Linux)](https://github.com/Thor-x86/m2tp/wiki/How-to-Install-(Linux))
- [How to Install (Arduino)](https://github.com/Thor-x86/m2tp/wiki/How-to-Install-(Arduino))
- [Beginner's Guide](https://github.com/Thor-x86/m2tp/wiki/Beginner%27s-Guide)
- [API References](https://github.com/Thor-x86/m2tp/wiki/API-References)

# Why M2TP Exist?

When our team working on electrical automotive, we discovered some problems while utilizing CAN bus:
1. Predefined device ID, especially when using products from different vendor
2. Connection oriented (or stateful connection) is not available, only message oriented instead
3. Detection of connected and disconnected devices (hot-plug)
4. 8 bytes limit is not enough to transmit string data
5. Two (or more) devices send data at once can cause data corruption

There is [CANOpen](https://github.com/CANopenNode/CANopenNode#readme) to solve that problem. However, Arduino implementation [seems not maintained anymore](https://github.com/jgeisler0303/AGCON#readme) and [its alternative](https://github.com/jgeisler0303/CANFestivino) also has latest commit at 2015, 6 years from the time when our project started. On the other hand, CANOpen is not straightforward in concept.

# Design Philosophy

From that problems, we develop a protocol with design philosophy **like mainstream chat messaging**. So, each device can:
- Talk to another device privately like **private chat** (Peer-to-peer)
- or, Broadcast to a group of devices like **group chat** (Topic)

**Simple as that!** Multiple way of data transmission, depends on your need. That's why we call it Multi-Mode Transmission Protocol (M2TP)

# Modularity

Important to mention that M2TP first implementation library (this repo) is designed to be flexible, modular, and maintainable as possible. So, you can use M2TP with your Linux board, Arduino, STM32, or whatever you want.

Also, you can use data format like JSON or BSON alongside with M2TP to send multiple variables at once.