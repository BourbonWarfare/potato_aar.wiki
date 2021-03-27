This file defines multiple structs to allow for an easy API that exposes ARMA types and allows them to be sent across network.

## enum class potato::variableType
Supported types from ARMA. Currently, only 4 are supported
* NUMBER
* STRING
* BOOLEAN
* ARRAY

## Functions

#### `std::string_view potato::getTypeString(variableType type)`
Returns a string representation of the type

#### `constexpr variableType potato::getVariableType<T>()`
Returns the respective `variableType` for whatever C++ value is inputted.

#### `variableType potato::getTypeFromString(std::string_view data)`
Given a string, the respective `variableType` will be returned. String representation is defined by ARMA

#### `std::unique_ptr<baseARMAVariable> potato::getARMAVariableFromType(variableType wantedType)`
Returns pointer to representation of an ARMA variable. You need to take ownership of the returned pointer or else it will be deleted

## Structs

### `struct baseARMAVariable`
The base class for the implemented ARMA variables. ARMA variables are defined through template specialisations of `armaVariable<variableType>`, and through polymorphism we can store and manipulate variables of any type through this object. The API allows for any reasonable interpretation of the variable

#### `const variableType type`
The type of variable that is represented

#### `std::string toString() const`
Returns a string representation of the variable. Not formatted in the same way ARMA formats the variables

#### `void fromString(std::string_view str)`
Sets the variable to be equal to whatever value `str` equals. `str` needs to be formatted in the same way ARMA formats variables

#### `void *getDataPointer() const`
Returns the pointer to the underlying data variable

#### `std::intptr_t getDataPointerSize() const`
Returns how many bytes the variable takes up

#### `bool convert<T>(T &output)`
Converts argument to whatever the value the variable holds. Returns `true` on successful conversion, `false` on failed conversion

#### `bool set(void *data, variableType desiredType, std::size_t expectedSize)`
Sets the internal variable to whatever data is pointed to.

### `struct armaVariable<T>`
If you know the type of `armaVariable` you can safely cast `baseARMAVariable` to the specialised template type. Added functionality available for `ARRAY` type variable.

The specialisations of this variable are not documented, they are fairly easy to read and interpret.