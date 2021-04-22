# Modus Toolbox library installation
As this library is yet not in the official modus toolbox example flow, you have to install this lib manually. Therefore you have to do the following steps:
- download the library from github
- move (this is important) the */multi-half-bridge/src/framework/psoc6/example directory to you modus toolbox working directory
- name this directory *mtb-example-psoc6-multi-half-bridge*

If you did this, than start an new modus toolbox project for any PSoc6 variant and include the moved directory into this step.
The modus toolbox should now include this directory and all needed github repos for the selected MCU.

# PSoc6 compatibility
The multi-half-bridge library is designed for the PSoc6 family and ist only tested for them, but as it uses only the Cypress HAL driver,
there might be a good chance that other MCUs are working without or with only a minimal change. Therefore the maybe most interesting file
is the *tle94112-platf-psoc6hal.hpp* header, where the pin port numbers for the SPI interface are set.
The file can be found in the wrapper. If you don't want to change something here, than you also use the constructor functions with different
pin settings.