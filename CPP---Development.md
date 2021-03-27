# File Structure
The files within the external program are setup such that any headers are placed in `include` and any source files are placed in `source`.

# Implemented Files
* [dataServer.hpp](https://github.com/BourbonWarfare/potato_aar/wiki/dataServer.hpp)
* [eventSubscriber.hpp](https://github.com/BourbonWarfare/potato_aar/wiki/eventSubscriber.hpp)

# Implementing new functionality
In `main.cpp` you can see an example of how to subscribe to packets. For any function that is subscribed, it will be called in an external thread when signalled and will block the server until it returns.

To implement a new packet, add the packet type to `external_libraries/bw_common/bw/packetTypes.hpp` and subscribe to it from the `server` object in `main`. From here, whenever the packet that you subscribed to comes across the network it will call the function you bound with all the variables that ARMA provided. The variables provided are deleted after all functions are signalled, so you must copy them if you want to maintain the reference