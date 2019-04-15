padme-adc collects programs to use stand-alone ADC modules from CAEN using a RaspberryPi.

Software requirements:

- Install Raspbian OS
- Install kernel headers with `sudo apt-get install raspberrypi-kernel-headers`
- Download Linux version of USB driver from CAEN site (file CAENUSBdrvB-1.5.2.tgz) then compile and install it
- Obtain precompiled CAENDigitizer libraries for ARM (need to ask CAEN)
- Install header files for the CAENDigitizer libraries (download Linux version from CAEN and copy them)

Once all libraries/headers are in place, edit `padme-adc-config.sh` and point `CAENDIR` to top directory containing `lib` and `include` subdirectories.

Now you can compile PadmeADC with:

```
. padme-adc-config.sh
cd PadmeADC
make
```
