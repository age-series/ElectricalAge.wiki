
**Block**
blockname: Low/Medium/High Power Transmitter Antenna
image: Transmitter
type: Single
poweredby: Varied Voltages
requirements: None



**Transmitter** antennas allow you to beam power across the air, to be
collected at a reverse-facing **receiver** antenna. They have a limited
range, and become less efficient the further the distance. Typical
ranges are 200m-300m.

## Crafting

50v Transmitter 
**Crafting Grid**

| Slot 1 | Slot 2 | Slot 3 |
| --- | --- | --- |
| Redstone |   | Iron_Ingot |
| Cheap_Chip | Iron_Plate |   |
| Redstone |   | Iron_Ingot |

- Result: 
- Quantity: 1

200v Transmitter 
**Crafting Grid**

| Slot 1 | Slot 2 | Slot 3 |
| --- | --- | --- |
| Cheap_Chip |   | Iron_Plate |
| Advanced_Chip | Iron_Plate |   |
| Cheap_Chip |   | Iron_Plate |

- Result: 
- Quantity: 1

800v Transmitter 
**Crafting Grid**

| Slot 1 | Slot 2 | Slot 3 |
| --- | --- | --- |
| Advanced_Chip |   | Iron_Plate |
| Advanced_Chip | Iron_Plate |   |
| Advanced_Chip |   | Iron_Plate |

- Result: 
- Quantity: 1

\"\"TODO\"\": Finish

50v Receiver \|1=Iron_Ingot \|3=Iron_Ingot \|5=Cheap_Chip \|6=Iron_Plate
\|7=Redstone \|9=Iron_Ingot \|result= }}

## Ranges

| Type         | Voltage | Max Range |
|--------------|---------|-----------|
| Low Power    | 50V     | 200m      |
| Medium Power | 200V    | 250m      |
| High Power   | 800V    | 300m      |

- Power drops over distance.

## input/output

You can send a signal from the receiver to the transmitter. Typically
you\'d use this to control the throttle on the transmitter end. This can
be especially useful if the receiving end no longer requires power or
otherwise gets disconnected from the network as an overloaded receiver
will fail.

### Receiver Antenna

![float\|right\|thumb\|A receiver antenna with S and P visible.](img/Receiver_connections.png)

- **S**ignal: You can set a signal here and it will be sent to the
  transmitter.
- **P**ower: Power comes from here. The component will fail if it
  receives more power than it can handle.


---



### Transmitter Antenna

![float\|right\|thumb\|A transmitter antenna with S,C,P visible.](img/Transmitter_connections.png)

- **S**ignal: A received signal from the receiver. Can be used to
  control the throttle, to prevent the receiver from receiving more
  power than it can handle.
- **C**ontrol: Throttle to determine how much power to transmit. Shuts
  off at 0v.
- **P**ower: Power goes into this, and is transmitted in the direction
  of the dish, hopefully to be caught by a receiver!

Higher power transmitters can set things on fire.


---



**Category:** [Category: Blocks](Category_Blocks.md) [Category: 50 Volts](Category_50_Volts.md)
Category:200 Volts **Category:** [Category: 800 Volts](Category_800_Volts.md)
