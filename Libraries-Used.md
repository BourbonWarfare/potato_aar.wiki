There are two external libraries that are used to facilitate networking and logging. A third library is present that is developed by us that defines shared data between the extension and external program

## asio
The networking solution. Allows us to set up a connection quickly and without much fuss. Implemented in Boost but we opted for the non-boost version to reduce compile time and dependencies

## spdlog
Allows to log data to console or file

## bw_common
This contains headers that contain information shared between the extension and external program.

### `packetTypes.hpp`
An enum that defines the various packets that may be sent by ARMA for further processing. Allows up to 254 different packet types
* `DEBUG_MESSAGE` Sends data to external program to be printed directly to console.

### [`packetHeader.hpp`](na)

### [`armaTypes.hpp`](na)