The TSLPB has a dedicated EEPROM memory module you can use to store data. Since it's nonvolatile, the data will persist even if your ThinSat powers down.

# Using the EEPROM

The TSLPB Library includes 4 helpful functions for using the EEPROM:

* getMemByte()
* putMemByte()
* readMemVar()
* writeMemVar()

# Accessing individual registers

The EEPROM chip stores data in slots called registers. Each register can hold one byte of data (8 individual 1s or 0s). The registers are numbered starting at 0. 

All of the EEPROM functions take the register as the first argument. If you are passing a variable as the register argument, it needs to be of type `word`, or a 2-byte unsigned integer like `uint16_t`.

## Writing to a register

If you wanted to store the value 255 in the first register, you could use the following code:

``` c++
#include "TSLPB.h"

TSLPB pb;

void setup() {
    pb.begin();
}

void loop() {
    pb.putMemByte(0, 255);
    delay(60000);
}
```

The first argument of `putMemByte()` is the register, and the second is the value you want to store. You could also use hexadecimal notation for either or both of the arguments:

``` c++
pb.putMemByte(0x00, 0xFF);
```

## Reading from a register

getMemByte() returns a `byte` (which is an unsigned 8 bit integer `uint_8`)

If you want to read the data stored in register 0, and save it to a variable called `myByte` you can use the following code:

``` c++
byte myByte = pb.getMemByte(0x00);
```

You can also use the return value directly. If you want to print the contents of register 0 to the Diagnostic port, you could use this code:

``` c++
Serial.print("Register 0 contains: ");
Serial.println(pb.getMemByte(0x00));
```

And when you run the program, you will see the following on your serial monitor:

> Register 0 contains: 255

