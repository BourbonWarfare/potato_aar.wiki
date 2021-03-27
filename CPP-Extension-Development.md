The ARMA extension has little features. It should just take data provided and send it across the network for the external program to manage.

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