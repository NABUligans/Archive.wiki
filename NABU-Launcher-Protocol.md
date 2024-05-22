> ! This protocol will be replaced in an upcoming release of NABU Launcher !

# What is it for?

This protocol allows a program running on the NABU, like the NABU Launcher, to obtain lists of possible program menus and items from a NABU adaptor, like NABU NetSim, and select a program to launch on restart of the NABU. Where menu list 0 is the list of top-level menus and selecting one of those items selects menus starting from 1 and above.
 
The communication between the adaptor and the launcher is all done via frames (like NHACP). 
```
[COMMAND (0x30) | LENGTH (ushort) | DATA (LENGTH bytes)]
```
All commands sent to the adaptor will start with the command 0x30, followed by the frame length and then the frame data.

# Program Lists

## Response

All list operations return the same response:
```
[LENGTH (ushort) | PAGE COUNT (1 byte) | [CHAR COUNT (1 byte) | CHARS (COUNT bytes)]...]
```
A single byte page count, followed by any number of length prefixed ASCII strings until the frame has been completely read.


## List Menu Items (0x00)
```
[COMMAND (0x30) | LENGTH (0x0003) | OP (0x00) | MENU (1 byte) | PAGE (1 byte)]
```
This will retrieve the specified menu page from the adaptor. Menu 0 is the main menu, which in NNS is the source list.

## Select Menu Item (0x01)
```
[COMMAND (0x30) | LENGTH (0x0004) | OP (0x01) | MENU (1 byte) | PAGE (1 byte) | ITEM (1 byte)]
```
This will send the current selection to the adaptor. this returns one of these result codes:

- 0x00 - Do Nothing
- 0xFF - Restart
- 0xFE - Cold Boot

The receiving program either restarts the NABU or does nothing depending on the result code.