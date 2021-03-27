The ARMA extension has little features. It should just take data provided and send it across the network for the external program to manage. In MSVC you must build in `release` in order for ARMA not to crash when calling the extension

# File Structure
There are 3 main files (and their associated cpp files) that control everything.

## aar_extension.cpp
This is the main file that defines the extension
### `namespace globals`
These are the global variables that are needed to make the processor work.
* `auto versionString` current version of extension
* `std::unique_ptr<dataSender> dataProcessor` The global instance of the data sender. Created when SQF calls the extension to start-up

### `namespace potato`
These are helper functions that don't really fit into the global namespace or the `globals` namespace.
* `bool isNumber(std::string_view string)` Returns whether or not the string, provided by ARMA, is a number.
* `void formatMessage(char *output, int outputSize, std::string_view message)` formats the extension return message.
* `void copyDataToBuffer(void *data, int dataSize, std::vector<std::uint8_t> &buffer)` copies binary data from `data` pointer into `buffer` vector
* `constexpr std::uint64_t hash(const char *input)` hashes the input into a number. Implements DJB2 hash

### Implemented functions
Implemented functions that are able to be called by SQF. More information in [Running extension in ARMA](https://github.com/BourbonWarfare/potato_aar/wiki/Running-extension-in-ARMA)
* `version` returns the version of the extension
* `startup` starts up the network connection and readies program to be able to send data
* `shutdown` shuts down the network connection
* `processData [packetType, placeholder, Args...]` Sends `Args...` across the network to be processed by external program

## connection.hpp
A wrapper for ASIO UDP functionality. Starts a network connection
### `class connection`
The main class defined in the file. Simple network connection
* `connection()` Starts the network connection. Set up to loopback
* `void send(void *data, uint64_t sizeInBytes)` Sends binary data across the connection

## dataSender.hpp
Packages binary data into packets and queues them to be sent across the network. This implements a double-buffered data vector which has a dedicated thread that sends one buffer across the network while the other is being written to.
### class dataSender
* `dataSender()` Starts the network connection and starts up a thread to send data across network without blocking
* `~dataSender()` Shuts down thread and network connection
* `void sendData(potato::packetTypes type, void *data, uint64_t size)` Uploads data to a buffer to be sent later. Does not guarantee an immediate send
* `bool running() const` Returns whether or not the thread is running