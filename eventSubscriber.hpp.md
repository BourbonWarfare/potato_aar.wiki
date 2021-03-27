Allows the user to subscribe to network events

### `class eventSubscriber`
Any class which wants to be able to signal functions on a packet must inherit from this class.

#### `eventSubscriber::eventSignature` (private)
This is an aliased variable that expands to `std::function<void(const std::vector<std::unique_ptr<potato::baseARMAVariable>>&)>`
The function arguments are of type `const std::vector<std::unique_ptr<potato::baseARMAVariable>> &`

#### `void eventSubscriber::signal(potato::packetTypes packetType, variableType dataFromPacket) const` (protected)
Signals all functions subscribed to `packetType` with variables `dataFromPacket`

#### `void eventSubscriber::subscribe(potato::packetTypes packetType, eventSignature function)` (public)
Subscribes a function to be called when `packetType` comes across the network. Blocks the server thread until it is finished executing. Called in server thread