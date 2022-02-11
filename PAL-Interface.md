The interaction with the hardware and platform resources is abstracted from the core library by the definition of a platform abstraction interface.

For this shield, the platform resources that need to be provided are:

* **GPIOC**. Digital input and output ports.
* **Timer**. A timer for speed calculation related functionalities.
* **SPIC**. A SPI class interface related functionalities.

The PAL interfaces are implemented as C++ pure virtual classes.

### GPIOC PAL API

* init()
* deinit()
* enableInt()
* disableInt()
* intEvent()
* read()
* write()
* enable()
* disable()

Find the complete specification for each function of the GPIO PAL interface in the [PAL Interface](https://infineon.github.io/multi-half-bridge/d3/d5d/group__pal.html#d7/d53/classtle94112_1_1GPIOC) Doxygen docs section.

### Timer PAL API

* init()
* deinit()
* start()
* elapsed()
* stop()
* delay()
* delayMilli()
* delayMicro()

Find the complete specification for each function of the Timer PAL interface in the [PAL Interface](https://infineon.github.io/multi-half-bridge/d3/d5d/group__pal.html#df/d67/classtle94112_1_1Timer) Doxygen docs section.

### SPIC PAL API

* init()
* deinit()
* transfer()
* transfer16()

Find the complete specification for each function of the SPI interface in the [PAL Interface](https://infineon.github.io/multi-half-bridge/d3/d5d/group__pal.html#de/d2f/classtle94112_1_1SPIC) Doxygen docs section.

