padme-adc collects programs to use stand-alone ADC modules from CAEN using a RaspberryPi.

Software requirements:

- Install Raspbian OS and create a directory for CAEN software
```
pi@padmerasp2:~ $ mkdir CAEN
pi@padmerasp2:~ $ cd CAEN
```
- Install kernel headers needed for USB driver
```
pi@padmerasp2:~/CAEN $ sudo apt-get install raspberrypi-kernel-headers
```
- Download Linux version of USB driver from CAEN site (file CAENUSBdrvB-1.5.2.tgz) then compile and install it
```
pi@padmerasp2:~/CAEN $ tar -xzvf CAENUSBdrvB-1.5.2.tgz
pi@padmerasp2:~/CAEN $ cd CAENUSBdrvB-1.5.2
pi@padmerasp2:~/CAEN/CAENUSBdrvB-1.5.2 $ make
pi@padmerasp2:~/CAEN/CAENUSBdrvB-1.5.2 $ sudo make install
pi@padmerasp2:~/CAEN/CAENUSBdrvB-1.5.2 $ cd ..
```
- Obtain precompiled CAENDigitizer libraries for ARM (need to ask CAEN)
```
pi@padmerasp2:~/CAEN $ ls -l lib
totale 256
lrwxrwxrwx 1 pi pi     20 apr 11 13:58 libCAENComm.so -> libCAENComm.so.1.1.0
-rwxr-xr-x 1 pi pi  19168 mag 11  2016 libCAENComm.so.1.1.0
lrwxrwxrwx 1 pi pi     25 apr 11 13:58 libCAENDigitizer.so -> libCAENDigitizer.so.2.7.4
-rwxr-xr-x 1 pi pi 179316 mag 11  2016 libCAENDigitizer.so.2.7.4
lrwxrwxrwx 1 pi pi     18 apr 11 13:58 libCAENVME.so -> libCAENVME.so.2.50
-rwxr-xr-x 1 pi pi  58812 mag 11  2016 libCAENVME.so.2.50
```
- Install header files for the CAENDigitizer libraries (download Linux version from CAEN and copy them)
```
pi@padmerasp2:~/CAEN $ ls -l include
totale 244
-rwxr-xr-x 1 pi pi 20790 nov 27  2017 CAENComm.h
-rwxr-xr-x 1 pi pi 76521 nov 27  2017 CAENDigitizer.h
-rwxr-xr-x 1 pi pi 55968 nov 27  2017 CAENDigitizerType.h
-rwxr-xr-x 1 pi pi 62594 nov 27  2017 CAENVMElib.h
-rwxr-xr-x 1 pi pi   800 nov 27  2017 CAENVMEoslib.h
-rwxr-xr-x 1 pi pi 17786 nov 27  2017 CAENVMEtypes.h

```
Once all libraries/headers are in place, edit `padme-adc-config.sh` and point `CAENDIR` to top directory containing `lib` and `include` subdirectories.

Now you can compile PadmeADC with:

```
. padme-adc-config.sh
cd PadmeADC
make
```
