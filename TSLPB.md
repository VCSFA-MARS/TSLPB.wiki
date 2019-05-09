## Overview

`TSLPB` is the controller class for the Twiggs Space Lab Primary Board (also called the Payload Board). It includes a control object sending data to the NSL "mothership" and several functions for reading the built-in sensors on the TSLPB.

When using the TSLPB Library, you will need to create a TSLPB object and then start it in your `setup()` function by using the `TSLPB::begin()` function.

``` c++
TSLPB::TSLPB() : NSLbus (TSL_NSL_BUS_RX_PIN, TSL_NSL_BUS_TX_PIN)
```

# Usage

There are 4 basic things you need to do to use the TSLPB Library.

1. include the `TSLPB.h` header file
2. create your `TSLPB` controller object
3. set up the `TSLPB` controller object with the `begin()` function
4. use or customize the payload data structure (optional, but recommended)

## Including the Library Header File

There are several ways to include the library header files.

You can do this with the Arduino IDE by clicking `Sketch > Include Library` scrolling down to `Contributed libraries` and selecting `ThinSat Program TSLPB Library`

You can also use one of the example programs as a starting point. We suggest the `template` example, found under:

> File > Example > ThinSat Program TSLPB Library > template

If you're old-school, just add the following lines to the top of your main sketch.

``` c++
#include "TSLPB.h"
#include "ThinSat_DataPacket_generic.h"
```

## Create the TSLPB Controller Object

For this example, we will create a controller object and name it `pb` (for Payload Board)

``` c++
#include "TSLPB.h"
#include <ThinSat_DataPacket_generic.h>

TSLPB pb;

void setup(){
}

void loop(){
}
```

## set up the `TSLPB` controller object with the `begin()` function

Now that you have your controller object named `pb`, you will need to use the [[begin]] function
inside the `setup()` function. This starts the serial communications objects and sets up all the
pin modes on the Payload Board.

``` c++
#include "TSLPB.h"
#include <ThinSat_DataPacket_generic.h>

TSLPB pb;

void setup(){
    pb.begin();
}

void loop(){
}
```

## use or customize the payload data structure (optional, but recommended)

More on this later
