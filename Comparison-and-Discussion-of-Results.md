# Comparisons

## Comparison and Discussion of Results

_Practical and Simulation outcome_

![](https://github.com/wastedMynd/KeylesStorageSystem-/blob/master/prictical_and_simulation_outcome_table.png)

This result reflects the desired outcome because if both baud rates and not the same then serial communication will not work. The raspberry pi will only work with baud rate greater then or equal to 9600bps.

-----------------------------------------------------------------------------------------------------------------------
## Analysis of results

![](https://github.com/wastedMynd/KeylesStorageSystem-/blob/master/analysis_of_results.png)

_Serial communication_

The figure above shows the successful serial communication between the microcontroller and the serial communication. The oscilloscope shows the communication from the raspberry pi with the frequency of 1.0582 microseconds and the baud rate between the microcontroller and raspberry pi is set to 9600 so that the communication is successful.

The graph and the bottom show the two signals of the TXD and RXD between the two devices, when raspberry pi sends the information serially to the microcontroller using TXD, it also receives the feedback of results using RXD. Or it might be the instruction to the microcontroller to perform. This also proves that other devices connected to the microcontroller are cooperating and functioning as expected.

With this result it is evident that the relay connected to locks and the sensor with its interface are all responding to the microcontroller, as the microcontroller can respond back to the raspberry pi using RXD. 

The LED’s on the schematic are turned on, they are monitoring the functionality between the Microcontroller and the relay that connects to the magnetic locks. as they are turned on, this proves that the serial communication is success and is fully in control of the locking or unlocking mechanism of the storage units using the raspberry pi so that the user and store or retrieve the parcels.

Also, the pull-down switch will monitor the storage units, if they are pressed the lights goes off. This will be used in case of user opening the storage door, and they will be physically mounted on the storage door. This analysis show success operation of storing or retrieving mechanism of our system.