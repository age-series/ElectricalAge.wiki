
**Block**
blockname: Tachometer
requirements: none
image: Tachometer
poweredby: Shaft Power
type: Single
stackable: Yes



The tachometer is an axle speed measurement tool. It outputs a voltage
to a [Signal Cable](Signal_Cable.md) based on the configured low and
high speed input.

## GUI

![Tachometer-gui.png](img/Tachometer-gui.png)

The top box sets the configuration of what the speed is that outputs
50v.

The bottom box sets the configuration of what the speed is that outputs
0v.

Between those points, it will automatically ramp the voltage in the
correct way. Outside of that range, it will output the extreme voltage
on that side of the bound.

## Example

### Ex 1: reversed voltage to speed ratios

Top: 400 rad/s

Bottom: 600 rad/s

| Speed (rad/s) | Voltage Output |
|---------------|----------------|
| 300           | 50             |
| 400           | 50             |
| 500           | 25             |
| 600           | 0              |
| 700           | 0              |

### Ex 2: Normal speed to voltage ratios

Top: 600 rad/s

Bottom: 400 rad/s

| Speed (rad/s) | Voltage Output |
|---------------|----------------|
| 300           | 0              |
| 400           | 0              |
| 500           | 25             |
| 600           | 50             |
| 700           | 50             |

## See Also

- [Steam turbine example](Steam_turbine_example.md)

**Category:** [Category: Shaft Power](Category_Shaft_Power.md)
