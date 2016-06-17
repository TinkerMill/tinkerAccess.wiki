The TinkerAccess RFID system is constructed using off-the-shelf hardware.

TinkerMill has a great relationship with Sparkfun and they're only about 15 minutes away, so we try to purchase our components from them whenever possible.

Sparkfun
* [Raspberry Pi 3 - (DEV-13825)](https://www.sparkfun.com/products/13825)
* [SparkFun RFID Starter Kit (KIT-13198)](https://www.sparkfun.com/products/13198)
* [Basic 16x2 Character LCD - Black on Green 3.3V (LCD-09053)](https://www.sparkfun.com/products/9053)
* [Wall Adapter Power Supply - 5V DC 2A (USB Micro-B) (TOL-12890)](https://www.sparkfun.com/products/12890)
* [Solid State Relay - 40A (3-32V DC Input) (COM-13015)](https://www.sparkfun.com/products/13015)
* [SparkFun RedBot Buzzer (ROB-12567)](https://www.sparkfun.com/products/12567)
* [Mini Pushbutton Switch (COM-00097)](https://www.sparkfun.com/products/97)
* [Raspberry Pi GPIO Ribbon Cable - 40-pin, 6" (RPi2, B+) (CAB-13028)](https://www.sparkfun.com/products/13028)

Amazon
* [8 GB microSD Card](http://smile.amazon.com/gp/product/B00DYQYLQQ)
* [125kHz RFID Keychain Fobs](http://smile.amazon.com/gp/product/B00H1HGPH2)

**RFID Data Output Format**  
The ID-Innovations ID-20LA and ID-12LA readers push a 48-bit hexadecimal string over serial when an RFID chip is scanned. Reviewing the [datasheet for the reader](http://cdn.sparkfun.com/datasheets/Sensors/ID/ID-2LA,%20ID-12LA,%20ID-20LA2013-4-10.pdf) and the [EM4100 specification](http://www.emmicroelectronic.com/sites/default/files/public/products/datasheets/em4200_ds.pdf) we've determined that the first 8 bits (2 hex characters) of the string are the customer ID of the chip supplier, the middle 32 bits (8 hex characters) are the serial number of the chip itself, and the final 8 bits (2 hex characters) is a bitwise XOR checksum of the first 40 bits of data.

By reviewing physical RFID key fobs and cards from a variety of sources, we have discovered that the printed or engraved number on the fob or card is most typically the chip's serial number presented in a decimal format.