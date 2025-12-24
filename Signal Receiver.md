
**Block**
blockname: Wireless Signal Receiver
poweredby: Wireless Signal
image: Signal_Receiver
type: Single

Remote Signal Receiver is used to receive wireless
electrical signal transmitted by [Signal
Transmitter](Signal_Transmitter.md) or [Wireless
Button](Wireless_Button.md). To proper work you need to set specified
channel which the Receiver will work on.\
Signal Receiver has indicator light which determines connection status.

## Behavior

It has menu where you can set work mode. The receiver has three work
modes - biggest value, smallest value or toggle.
![Signal Receiver menu.](img/Signal_Receiver_Menu.png)\
\
\
\
\
\

### Biggest value

When you use multiple wireless signal sources which have different
signal values, the receiver set in this mode will receive only the
biggest one.\
In this example both [Signal Transmitters](Signal_Transmitter.md) are
working on the same channel.\
Receiver **A** is set in **Biggest value** mode and it\'s receiving 75%
signal.\
Receiver **B** is set in **Smallest value** mode and it\'s receiving 25%
signal. ![First example](img/Receiver_Example1.png)\
\
\
\
\
\
\
\
\
\
\

### Smallest value

When you use multiple wireless signal sources which have different
signal values, the receiver set in this mode will receive only the
smallest one.\
It works as shown in example above.

### Toggle value

In this mode the receiver will react as a switch. To switch it\'s state
you have to deliver only short pulse of signal from, for example,
[Wireless Button](Wireless_Button.md).\
You can use this mode to control one [Relay](Relay.md) by multiple
[Wireless Buttons](Wireless_Button.md).

## Crafting


**Crafting Grid**

| Slot 1 | Slot 2 | Slot 3 |
| --- | --- | --- |
|   | Signal_Antenna |   |
| Iron_Ingot | Cheap_Chip | Iron_Ingot |
|   |   |   |

- Result: Signal_Receiver
- Quantity: 1

## See also

- [Signal Cable](Signal_Cable.md)
- [Signal Repeater](Signal_Repeater.md)
- [Signal Transmitter](Signal_Transmitter.md)

**Category:** [Category: Blocks](Category_Blocks.md) [Category: Signal](Category_Signal.md)
