
**Block**
blockname: DC-DC Converter
image: Transformer
type: Single
requirements: Voltage

The DC-DC Converter (previously known as the
\"Transfomer\") is a device that can step voltage up and therefore lower
amperage and vice versa. It is used everytime you need to connect
devices or generators with a difference between their voltage to each
other.

In Electrical Age the transformer works with DC voltage but in real life
it works only with AC.

## Behavior and usage

To use the DC-DC converter correctly you have to put a specified amount
of wires on each winding and the [Ferromagnetic
Core](Ferromagnetic_Core.md).

There is primary and secondary winding but you can swap it. Each winding
is marked with a green or yellow rectangle.

Transformer can multiply or divide voltage according to this formula :\
*V~sec~ = (V~pri~ · n~sec~) / n~pri~* V~sec~ = Voltage at secondary
winding\
V~pri~ = Voltage at primary winding\
n~sec~ = Amount of wires in secondary winding\
n~pri~ = Amount of wires in primary winding

### Example

![Example of windings.](img/Transformer_example.png)\
\
\
\
\
\
\
\
\
In this example the green winding has 1 [Low Voltage
Cable](Electrical_Cables.md) and voltage on it is **50V**.\
The yellow winding have 4 [Medium Voltage Cables](Electrical_Cables.md)
and according to above formula, the voltage will be **200V**.\
*V~sec~ = (50V · 4) / 1*

*`V`~`sec`~` = 200V`*` `

## Crafting


**Crafting Grid**

| Slot 1 | Slot 2 | Slot 3 |
| --- | --- | --- |
| Copper_Cable |   | Copper_Cable |
| Iron_Ingot | Iron_Ingot | Iron_Ingot |
|   |   |   |

- Result: Transformer
- Quantity: 1

## See also

- [Electrical Cables](Electrical_Cables.md)
- [Ferromagnetic Core](Ferromagnetic_Core.md)

**Category:** [Category: Blocks](Category_Blocks.md)
