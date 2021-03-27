## `struct potato::packetHeader`

#### `const uint16_t c_version`
The current version of the header. Can be used to allow for backwards compatible header types

#### `uint16_t sizeInBytes`
The size of the following packet in bytes. Does not include the size of the header, only payload

#### `uint16_t packetNumber`
How many packets were sent before this one. Packets are always* sent in sequential order

\* as long as the number doesn't overflow

#### `potato::packetTypes type`
The type of this packet

#### `uint8_t packetGroup`
The group which this packet belongs to. If a packet has to be split up due to size constraints, the packet group will allow the server to know if any number of packets should be processed together

#### `static constexpr uint64_t c_headerSizeBytes`
The constant size of this header. This will never change between versions