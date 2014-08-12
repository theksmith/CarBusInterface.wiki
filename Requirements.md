# App Requirements

* An **Android device with Bluetooth** capability, running Android 4.1 or newer. Most of the code could be ported to earlier versions of Android without much work. Root access is not required for the basic functionality, but is helpful for some advanced features.

* An inexpensive **ELM327 based Bluetooth OBDII scantool**. Note that many of the cheapest eBay clones do not implement every protocol correctly. [This one](http://amzn.to/1oCmW0X) seems to work well.

* A **compatible vehicle**. As it sits, the app will work on many Jeep/Chrysler/Dodge vehicles from the late 90's through mid 2000's - specifically those with a SAE J1850 VPW base PCI Bus. It could also work with nearly any modern vehicle but will require adjustments to the [configuration](https://github.com/theksmith/CarBusInterface/wiki/Configuration-Help).