# Streams
Currently, the following streams are supported:
- Serial stream

## Serial stream
A serial stream, better known as UART, can be used to transmit and receive data from other devices.
### Input
To check if there is serial data available at any time you may use the ```hwstl::cin::available()``` method.
This method will return the amount of bytes (defined as ```uint8_t```) in the receive buffer.

To read a byte from the buffer, you may use `hwstl::cin::getc()`. If there are no bytes in the buffer, this function will return zero. However, users should always check first if data is available by using the ```hwstl::cin::available()``` method.

(Example to be added)

### Output
To use the serial output stream, you may use `hwstl::cout`.
#### Strings
To output strings, just shift the string into the cout wrapper.

```cpp
hwstl::cout << "Hello World!" << hwstl::endl;
```

```hwstl::endl``` can be used to insert a newline.

#### Numbers
To output numeric (floating point) numbers, just shift the number into the cout wrapper.

Example:
```cpp
int number = 2;
float f_number = 2.43;

hwstl::cout << number << hwstl::endl;
hwstl::cout << f_number << hwstl::endl;
```
⚠️ Users should **avoid printing floating point decimals** when possible to maintain a higher performance level.

## Stream Manipulators
To change the numeric format of data to a type that differs from the defaults decimal format (base 10) you may use stream manipulators.
Currently, the following manipulators are supported:
- `hwstl::hex` to display as hexadecimal (base 16).
- `hwstl::dec` to display as decimal (base 10).
- `hwstl::oct` to display as octal (base 8).
- `hwstl::bin` to display as binary (base 2).

```cpp
int number        = 8;
uint8_t numberSec = 20;

hwstl::cout << hwstl::bin << number << hwstl::endl;
hwstl::cout << hwstl::hex << numberSec << hwstl::endl;
```

In the first print statement ```number``` is display in binary. The second statement prints ```numberSec``` as hexadecimal.