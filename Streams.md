# Streams
Currently, the following streams are supported:
- Serial stream

## Serial stream
### Input
To use the serial output stream, you may use `hwstl::cin`.

...

### Output
To use the serial output stream, you may use `hwstl::cout`.

#### Strings
To output strings, just shift the string into the cout wrapper.

Example:
```cpp
hwstl::cout << "Hello World!" << hwstl::endl;
```
Note that `hwstl::endl` is used to send a end line character.

#### Numbers
To output numeric (floating point) numbers, just shift the number into the cout wrapper.

Example:
```cpp
int number = 2;
float f_number = 2.43;

hwstl::cout << number << hwstl::endl;
hwstl::cout << f_number << hwstl::endl;
```

## Stream Manipulators
To change the numeric format of data to a type that differs from the defaults decimal format (base 10) you may use stream manipulators.
Currently, the following manipulators are supported:
- `hwstl::hex`: to display as hexadecimal (base 16).
- `hwstl::dec`: to display as decimal (base 10).
- `hwstl::oct`: to display as octal (base 8).
- `hwstl::bin`: to display as binary (base 2).