## Starting up the network
`"potato_aar_extension" callExtension "startup";`

Connects the network to the external program and allows data to be pushed.

## Shutting down the network
`"potato_aar_extension" callExtension "shutdown"`

Shuts down network connection

## Sending data across network
`"potato_aar_extension" callExtension ["processData", [packetType, placeholder, Arguments...]]`

Sends data to external program. Can only be used when the extension is started up.

### `packetType`
`packetType` is an integer which denotes the packet type that gets sent. The integers which define the packet are defined in `external_libraries/bw_common/bw/packetTypes.hpp`
### `placeholder`
A placeholder argument. Can be anything, it isn't processed
### `Arguments...`
The rest of the arguments are data that gets sent to the external program. Supported types are `NUMBER`, `BOOLEAN`, `STRING`, `ARRAY`. Supported sub-types within an array are the same.