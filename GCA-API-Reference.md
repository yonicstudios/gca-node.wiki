# GameCube Adapter API
GCA-Node and [GCA+](https://github.com/yonicstudios/gca-plus) share the same **GCA API**, although they have some minor differences.

## Setup()
Detects all Nintendo&reg; Wii U GameCube&trade; Adapter connected in your computer, and selects the first one detected.

* Returns the number of adapters detected. [1.0 - 2.x]
* Returns an array of length the number of adapters detected. [2.x]

## Load()
Claims the interface of the Adapter to be used on the NodeJS application.

**To become obsolete in gca-node 2.x**

* Returns 0 if an interface has been succesfully claimed.
* Returns any other value associated with the libusb API referring to interface claiming otherwise.


## Claim(Adapter)
Claims the interface of the selected Adapter to be used on your NodeJS application.

**Upcoming in gca-node 2.x and gca+ 2.x**

* Returns 0 if an interface has been succesfully claimed.
* Returns an InterfaceClaimError code value otherwise.

## RawData()
Returns a list of 37 bytes in binary format about the adapter's current state (9 status bytes * 4 ports + 1 header byte = 37 bytes) The list contains the following information (using LSB 0 bit numbering). Multiply the byte number by the port number you want to use to get the element of the list that contains the same information for said port):

* Byte 0: GameCube Adapter header
* Byte 1: Port connection status.
  * High nibble: Least significant bit is 1 when a controller is connected to said port, 0 when nothing is connected.
  * Low nibble: Not used.
* Byte 2: Main buttons and D-Pad status.
  * High nibble:
    * Bit 7: D-Pad Left
    * Bit 6: D-Pad Right
    * Bit 5: D-Pad Down
    * Bit 4: D-Pad Up
  * Low nibble:
    * Bit 3: Y button
    * Bit 2: X button
    * Bit 1: B button
    * Bit 0: A button
* Byte 3: Auxiliar buttons
  * High nibble: Not used
  * Low nibble:
    * Bit 3: Start button
    * Bit 2: Z button
    * Bit 1: R trigger button
    * Bit 0: L trigger button
* Byte 4: Main stick horizontal axis (left-right)
* Byte 5: Main stick vertical axis (up-down)
* Byte 6: C-Stick horizontal axis (left-right)
* Byte 7: C-Stick vertical axis (left-right)
* Byte 8: L trigger axis
* Byte 9: R trigger axis

## Request()
Gets debug information about the status of the adapter.
**To become obsolete in gca-node 2.x**
* Returns debug information about the current status of the GameCube controllers.

## Process()
Gets formatted information about the status of the adapter.
* Returns an array of 4 objects with the current status of each port of the adapter. Each object contains a status for each port, whether if there is a GameCube&trade; Controller connected or not.

## Unload()
Releases the interface so that it can be used by other applications.
**To become obsolete in gca-node 2.x**
* Returns 0 if successful.
* Returns any other value associated with the libusb API referring to interface releasing otherwise.

## Release(Adapter)
Releases the interface of the selected Adapter so that it can be used by other applications.
**Upcoming in gca-node 2.x**
* Returns 0 if successful.
* Returns an InterfaceReleaseError code value otherwise.

## Stop()
Closes the Nintendo&reg; Wii U GameCube&trade; Adapter so that it can be safely unplugged. Returns 0 if succesful.
**To become obsolete in gca-node 2.x**
* Returns 0 if successful.
* Returns any other value associated with the libusb API referring to closing a device otherwise.

## Close(Adapter)
Closes a selected Nintendo&reg; Wii U GameCube&trade; Adapter so that it can be safely unplugged.
**Upcoming in gca-node 2.x**
* Returns 0 if successful.
* Returns an AdapterCloseError code value otherwise.

## CloseAll(Adapters)
Closes all the Nintendo&reg; Wii U GameCube&trade; Adapter within the `Adapters` array so that they can be safely unplugged.
**Upcoming in gca-node 2.x**
* Returns an array of 0s if successful.
* Returns an array with AdapterCloseError code values otherwise.