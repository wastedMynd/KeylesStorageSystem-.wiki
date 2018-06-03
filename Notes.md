# Notes

## Locking

![](https://github.com/wastedMynd/KeylesStorageSystem-/blob/master/basic_storage_lock_behaviour.gif) 

_This figure shows the basic storage unit locking and unlocking behaviour._

This SW1 can be replaced by a microcontroller IO pin, as it's the one that controls the state a of the lock (represented by the Lamp L1).

The button represents the door condition, and is a sensor for the storage unit door.

The OJ-SH-105HM is a 5VDC coil relay able to switch voltages ranging from 277VAC, 30VDC - Max.

The ULN2002A is a Darlington pair buffer for relay to pass the 12Volts DC to the Lock, it invert the voltage passed by the switch/IO pin, to cause the relay coil to collapse the magnetic field when switch is in a low state, causing the coil to switch off the relays' miniature.