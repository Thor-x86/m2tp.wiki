# Functions

## m2tp_startSend

Prepare to send data in peer-to-peer mode

### Parameters:
- **targetAddress**: Audience device's address

### Returns:
[Error code](#error-codes)

### Usage:
```c
// Start send to leader device
m2tp_startSend(0);

// Start send to member device with address 15
m2tp_startSend(15);
```

## m2tp_startBroadcast

Prepare to send data in broadcast mode

### Parameters:
- **topicID**: From success callback of `m2tp_createTopic(...)`

### Returns:
[Error code](#error-codes)

### Usage:
```c
// Start send to topic ID 130
m2tp_startBroadcast(130);
```

## m2tp_write

Stream data byte-by-byte.

> **WARNING**: Must after m2tp_startSend(...) or m2tp_startBroadcast(...) and before m2tp_writeFinish() or m2tp_writeFinishAsync(...)

### Parameters:
- **eachByte**: from data

### Returns:
[Error code](#error-codes)

### Usage:
```c
// This is an example data which will be sent
const char exampleData[] = "Hello!";
unsigned int exampleDataSize = sizeof(exampleData);

// Start send to leader device
m2tp_startSend(0);

// Stream the data
for (unsigned int i = 0; i < exampleDataSize; i++) {
    m2tp_write(exampleData[i]);
}

// Finished!
m2tp_writeFinish();
```

## m2tp_writeFinish

Send written bytes of data

### Parameters:
(nothing)

### Returns:
[Error code](#error-codes)

### Usage:
```c
m2tp_writeFinish();
```

## m2tp_writeFinishAsync

Send written bytes of data

### Parameters:
- **successCallback**: Pointer to the next function
- **errorCallback**: Pointer to a function, has a byte paramater represents error code

### Returns:
(nothing)

### Usage:
```c
void yourNextFunction() {
    // Do something...
}

void yourErrorFunction(m2tp_error errorCode) {
    // Do something...
}

m2tp_writeFinishAsync(&yourNextFunction, &yourErrorFunction);
```

## m2tp_createTopic

Creates a topic for the network, use this before broadcast

### Parameters:
- **topicName**: An identity that meant to be shared among other programmers
- **successCallback**: Pointer to a function, you will get topic ID from here
- **failedCallback**: Pointer to a function, will be called on failed

### Returns:
(Nothing)

### Usage:
```c
// Global variable
m2tp_channel myTopicID = 0;

void onMyTopicCreated(m2tp_channel topicID) {
    myTopicID = topicID;
}

void onMyTopicFailed(m2tp_error errorCode) {
    // Do something...
}

// Put this line below anywhere
m2tp_createTopic("My Topic", &onMyTopicCreated, &onMyTopicFailed);
```

## m2tp_subscribe

Listen to data coming from a topic

### Parameters:
- **topicName**: An identity that meant to be shared among other programmers
- **listener**: Pointer to a function, ill be called everytime received data

### Returns:
(Nothing)

### Usage:
```c
void myTopicListener(m2tp_byte dataSize, const m2tp_bytes data) {
    // Do something...
}

m2tp_subscribe("My Topic", &myTopicListener);
```

## m2tp_getAddress

Get currently assigned address

### Parameters:
(Nothing)

### Returns:
Device address, 0 if either not connected or this device is a leader

### Usage:
```c
m2tp_channel myAddress = m2tp_getAddress();
```

## m2tp_isConnected

Check if currently connected or not

### Parameters:
(Nothing)

### Returns:
1 means connected, 0 means disconnected

### Usage:
```c
if (m2tp_isConnected()) {
    // Do something while connected...
} else {
    // Do something while disconnected...
}
```

## m2tp_getDeviceBrand

Get current device brand, from driver interface

### Parameters:
(Nothing)

### Returns:
Constant string

### Usage:
```c
const char *deviceBrand = m2tp_getDeviceBrand();
```

## m2tp_getDeviceVendor

Get current device vendor, from driver interface

### Parameters:
(Nothing)

### Returns:
Constant string

### Usage:
```c
const char *deviceVendor = m2tp_getDeviceVendor();
```

## m2tp_getDeviceClass

Get current device role, from driver interface

### Parameters:
(Nothing)

### Returns:
Constant string

### Usage:
```c
const char *deviceClass = m2tp_getDeviceClass();
```

# Listeners, _a.k.a. pointer to a function_

## m2tp_receivedListener

Will be called when receiving something in peer-to-peer

### Parameters:
- **sourceAddress**: Identity of the sender
- **dataSize**: In bytes, at most 253 bytes
- **data**: Received raw bytes of data

### Usage:
```c
void yourFunctionName(m2tp_channel sourceAddress, m2tp_byte dataSize, const m2tp_bytes data) {
    // Do something...
}

// Inside main function, before connect
m2tp_receivedListener = &yourFunctionName;
```

## m2tp_onNewMemberListener

Will be called when a new member just registered

### Parameters:
- **memberClass**: Role of that device
- **assignedAddress**: New member's address

### Usage:
```c
void yourFunctionName(char *memberClass, m2tp_channel assignedAddress) {
    // Do something...
}

// Inside main function, before connect
m2tp_onNewMemberListener = &yourFunctionName;
```

## m2tp_onAnotherMemberQuitListener

Will be called when another member left the network

### Parameters:
- **assignedAddress**: That member's address

### Usage:
```c
void yourFunctionName(m2tp_channel assignedAddress) {
    // Do something...
}

// Inside main function, before connect
m2tp_onAnotherMemberQuitListener = &yourFunctionName;
```

# Error Codes

| Code | Constant Name                    | Description                                                          |
| :--: | :------------------------------- | :------------------------------------------------------------------- |
|   1  | M2TP_ERROR_NOT_CONNECTED         | Thrown when currently not connected to network                       |
|   2  | M2TP_ERROR_TRANSMISSION_ABORT    | Intentional transmit failure                                         |
|   3  | M2TP_ERROR_ADDRESS_NOT_EXIST     | Targeted address not exist, thrown from leader                       |
|   4  | M2TP_ERROR_TOPIC_NOT_EXIST       | Targeted topic not exist, thrown from leader                         |
|   5  | M2TP_ERROR_PACKET_SIZE_MISMATCH  | Data loss happened                                                   |
|   6  | M2TP_ERROR_DATA_SIZE_MISMATCH    | When app gives incorrect data size (Deprecated)                      |
|   7  | M2TP_ERROR_DATA_CORRUPT          | CRC/MD5 failure, if driver supports CRC or MD5 check                 |
|   8  | M2TP_ERROR_DATA_SIZE_TOO_BIG     | Thrown if data size bigger than 253 bytes                            |
|   9  | M2TP_ERROR_TOO_MUCH_ADDRESS      | One network can only holds 1 leader and 128 members                  |
|  10  | M2TP_ERROR_TOO_MUCH_TOPIC        | One network can only holds 128 topics                                |
|  11  | M2TP_ERROR_UNINITIALIZED         | Thrown when forgot to call `m2tp_startSend` or `m2tp_startBroadcast` |
|  12  | M2TP_ERROR_GLUE                  | Thrown when error happened on glue-layer                             |
|  13  | M2TP_ERROR_INTERNAL              | Usually thrown when there is a known bug waiting for fix             |

> **WARNING**: Always use Constant Name on your source code, the error code can change from version to version.