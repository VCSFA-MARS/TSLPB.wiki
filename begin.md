## Overview

Initializes the TSLPB, starts the I2C bus, and configures the pins needed for reading 
the TSLPB analog sensors.

``` c++
void TSLPB::begin()
```

TSLPB::begin() sets the following pin modes:

| PIN                    | MODE			|
|------------------------|----------------------|
|TSL_ADC                 | Analog Input		|
|TSL_MUX_A               | Digital Output	|
|TSL_MUX_B               | Digital Output	|
|TSL_MUX_C               | Digital Output	|
|TSL_NSL_BUS_STATUS_PIN  | Digital Input	|



## Returns

No return value

## Arguments

Takes no arguments



# Usage

``` c++
TSLPB tslpb;

void setup() {
    tslpb.begin();
}
```