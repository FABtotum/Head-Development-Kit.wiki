
Developing Smart Heads
======================

_Caveat: the information contained here refers to features under 
development. The exposed g-code usage and the features themselves may 
vary widely from one commit to another._


Introduction
------------

With new versions of FABlin, and possibily with the aid of the [Head 
Development Board](http://www.fabtotum.com/head-development-board/), 
you can easily develop custom toolheads for the FABtotum Personal 
Fabricator that can accept input and give feedback from and to the user 
in the form of simple lines of text, similarily to how g-code is 
handled for the usual machine's operations. We call these kind of heads 
_Smart Heads_, in contrast to normal heads (...dumb heads?), in which 
the equipment inside the head is directly controlled with dedicated 
lines from the FABlin or other firmware running on the FABtotum's 
controller board.

Newer versions of FABlin make a bunch of new g-codes available to the 
user to flexibly set-up and use communication functions with smart 
heads.


General advice
--------------

When developing a custom head it is best to set a head ID different 
from those of the factory ones. You can use any value equal or greater 
than 100. You can do this by entering the following command inside the 
MDI frame of FAB-UI's Jog page:

    M793 S100

This is helpful in that it can disable some default and hardcoded 
behaviours that are going to be configured manually for the custom 
head.


Tool definition
---------------

First and foremost, developing a smart head requires enabling serial 
communication between TOTUMduino and the head.

Newer and upcoming versions of FABlin are going to support the ability 
to define different tool configurations and switch them on the fly with 
a few commands. A particular configuration can then be recalled with 
the _T_ command.

At present this feature can be used to enable or disable serial 
communication for the installed head.

Tools are numbered starting from 0, which is the default at the 
machine's startup. Supposing you want to use the default tool, to 
enable serial communication for it you can enter the following command:

    M563 P0 S1

You can ensure the tool configuration #0 is active by issuing a

    T0

(When modifying the currently active tool's configuration, the new 
settings are automatically applied, upon successful execution of the 
`M563` command.)


Serial communication
--------------------

To ease communication with new peripherals and toolheads, new version 
of FABlin make available multiple communication interfaces and supports 
configuring of communication parameters at run-time. You can fiddle 
with configuration while developing a custom head without the need to 
hack through FABlin's source code, recompile or reflash it. 


### Internal interfaces

Interfaces **0 to 3** are reserved for TOTUMduino onboard hardware 
serial interfaces, 0 being the main serial interface through which 
TOTUMduino and the system board (Raspberry PI 1/3) exchange data. At 
present this inteface has a hard-wired configuration and cannot be 
changed by the user.


### Head interface

Interface **4** is reserved for the carriage-mounted head. At present 
it is implemented as a serial channel for which the user can configure 
receiving and transmitting pins, and baudrate. These values can be set 
on the fly even when the interface is already active, in which case it 
will be reinitialized.

Interface 4 can use the following pins on the TOTUMduino as 
transmitting and receiving pins:

 - Receiving: 11, 67

 - Transmitting: 11, 20, 21, 67

You can se how these pins are mapped on the Head Development Board in 
the [HDB Cheatsheet](hdb_cheatsheet.pdf). In general, the best 
performance will be given by choosing the couples 11/20 or 11/21.

Recognized baudrates for the interface are:

300, 600, 1200, 2400, 4800, 9600, 14400, 19200, 28800, 31250, 38400, 57600

however, you'll get the best result with values comprised between 9600 
and 38400. Moreover, due to the particular implementation of this 
serial interface, the higher the baudrate the better, so to minimize 
delays in firmware operation. Again, refer to the cheatsheet and keep 
it at hand when experimenting with smart heads.


Communicating with the head
---------------------------

When all is set you can send lines of text to the head, where they will 
be read and parsed by the firmware you have flashed onto it. The head 
firmware, in turn, can respond with some output which will be reported 
back to the user inside FABlin's output.

Text can be sent one line at a time with a dedicated g-code command you 
can mix freely with orthe commands sent to the machine. Alternatively, 
with a variant of the same command, you can enable a text _forwarding_ 
mode in which normal FABlin parsing of input is bypassed altogether and 
everything you enter is transmitted as-is to the smart head, again, on 
a line-wise base.

By choosing the first option, to send a line of text to the head, you 
may, for instance, enter the following command:

    M790 P0 "my_cmd"

If you want to enable text-forwarding mode, you just specify the 
interface number with no text after it, eg.: `M790 P0`. To exit 
text-forwarding, a line containing only a dot must be present in 
the input (sounds too much like SMTP...?). Namely:

    M790 P0
    first line sent
    second line sent
    next line will stop forwarding
    .

More details for this and the other commands involved in development and
use of smart heads are given in the next section.

Happy making!


G-code commands
---------------

A summary of new g-code commands and commands relevant to the 
development of custom heads are given.


### M563: Define tool configuration

This command let you define up to three different configurations for 
the peripherals available on the FABtotum.

__Parameters__

 - `Pnnn` Tool configuration number (0-2)
 - `Snnn` Enable (1) or disable (0) serial communication

__Outpout__

 - When a configuration is gigen, a _ok_ is returned for confirmation.
 - When no configration is given the current configurations are
   returned.

Each configuration defines a logical _tool_. A tool configuration can 
be activated issuing a `Tnnn` command. Installing a factory head 
through FAB-UI automatically configures the FABtotum for that head, 
possibly overriding any manual setup.

Serial communication parameters can be configured separately for each 
serial interface available with the command _M575_. Toolheads are 
linked to communication interface 4.


### M575: Set serial communication parameters

This command let you set communication parameters for one of the 
communication interfaces available on the FABtotum.

__Parameters__

 - `Pnnn` Interface number
 - `Rnnn` Set receiving pin number on TOTUMduino
 - `Tnnn` Set trasmitting pin number on TOTUMduino
 - `Bnnn` Set interface baud rate

__Output__

 - _ok_ for confirmation

Interface indexes 0-3 are reserved. Interface 4 is linked to the 
toolhead.


### M790: Send text to head

This command can either send a single line of text to the head, or 
activate a text _forwarding mode_.

__Parameters__

 - `Pnnn` The interface number
 - `"..."` String of text to send

__Output__

 - Any output read from the interface

Parameter `P` selects the communication interface where to send the 
text. Interface number for heads is 4.

When a string enclosed in double quotes is specified, the content of 
the string are sent on the selected interface. Double quotes inside the 
string cannot be neither identified nor escaped, so the string must not 
contain any instance of double quotes.

If no string is given, the firmware enters in _relay mode_ wherein any 
subsequent line of text received on input is sent as-is the the head. 
To exit from relay-mode the user must send a line containing only a 
dot.

Whatever the mode, any output read from the head (interface 4) is 
repeated on the main serial interface.


### M793: Read or set the installed head id

With this command you manually set the ID for the installed
head, or read its current value.

__Parameters__

 - `Snnn` Set installed head ID

__Ouput__

 - The presently or newly set id
 
IDs from 0 to 99 are reserved. IDs from 100 upwards are free to use for 
third-party and custom applications.

**Warning**: the manually set value is overridden by FAB-UI when
rebooting the machine or after resetting the controller.
