# Core Concept

There are general rules to obey, in order to use M2TP:

- All devices can both send and receive
- All devices can send in peer-to-peer mode and broadcast (a.k.a. topic) mode
- In a M2TP network, only one leader device, the rest are member devices
- Maximum 128 devices and 128 topics
- Maximum data size 253 bytes for each transmit
- For member devices, they are not storing other members' class name under the hood, so you have to handle it on your own

# Usage Principle

To use M2TP Library, there are general steps that you can easily follow:

1. Include either `m2tp-leader.h` (if you want the device be a leader) or `m2tp-member.h`
2. Tell M2TP Library which functions it can call
3. **Connect**, you'll need glue-layer library to do this a lot easier

That's it! Now you can do other stuffs like reading sensors, processing data, send data, etc.

# Where do I start?

- If you are developing on **Linux-based**, [install](https://github.com/Thor-x86/m2tp/wiki/How-to-Install-(Linux)) and go to [latest release](https://github.com/Thor-x86/m2tp/releases) then download and extract **example_for_POSIX.zip**
- If you are developing on **Arduino**, [install](https://github.com/Thor-x86/m2tp/wiki/How-to-Install-(Arduino)) and open Arduino IDE then go to `File -> Examples -> Member-side M2TP` or `File -> Examples -> Leader-side M2TP`

# How do I send data to other device?

1. Include `string.h` to compare device classes, you might want to see [this information](https://www.programiz.com/c-programming/library-function/string.h/strcmp) for `strcmp(...)` function
   ```c
   #include <string.h>
   ```
2. You need to declare a variable to store that device's address, as example:
   ```c
   m2tp_channel otherDeviceAddress = 0;
   ```
3. To get its address, you have to listen for a new member and check if that new member has device class as we expected. Assuming you are using our example from [Where do I start?](#where-do-i-start) and `"Other Device"` is your expected device class, add this:
   ```c
   // ...
   void onNewMember(char *memberClass, m2tp_channel assignedAddress) {
       // ...
       if (strcmp(memberClass, "Other Device") == 0) {
           otherDeviceAddress = assignedAddress;
       }
       // ...
   }
   // ...
   ```
4. Now let's start, write, then finish, as example:
   ```c
   // Check if the targeted address is exist
   if (otherDeviceAddress != 0) {
       // This is an example data which will be sent
       const char exampleData[] = "Hello!";
       unsigned int exampleDataSize = sizeof(exampleData);
       
       // Start send
       m2tp_startSend(otherDeviceAddress);
       
       // Stream the data
       for (unsigned int i = 0; i < exampleDataSize; i++) {
           m2tp_write(exampleData[i]);
       }
       
       // Finished!
       m2tp_writeFinish();
   }
   ```
5. Lastly, clear its address when it just disconnected
   ```c
   // ...
   void onMemberQuit(m2tp_channel assignedAddress) {
       // ...
       if (assignedAddress == otherDeviceAddress) {
           otherDeviceAddress = 0;
       }
       // ...
   }
   // ...
   ```