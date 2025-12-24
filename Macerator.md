
**Machine**
image: InvItem: file=Macerator50.png, bgcolor=LowVoltage
voltage: 50
power: 200




**Machine**
image: InvItem: file=Macerator200.png, bgcolor=MediumVoltage
voltage: 200
power: 400



The macerator is a [machine](machine.md) that grinds things.

# Crafting


**Crafting Grid**

| Slot 1 | Slot 2 | Slot 3 |
| --- | --- | --- |
| Iron_Ingot | Redstone | Iron_Ingot |
| Flint | Machine_Block | Flint |
| Iron_Ingot | Electrical_Motor | Iron_Ingot |

- Result: 50V_Macerator
- Quantity: 1

**Crafting Grid**

| Slot 1 | Slot 2 | Slot 3 |
| --- | --- | --- |
| Alloy_Ingot | Advanced_Chip | Alloy_Ingot |
| Diamond | Advanced_Machine_Block | Diamond |
| Alloy_Ingot | Advanced_Electrical_Motor | Alloy_Ingot |

- Result: 200V_Macerator
- Quantity: 1

# Recipes

The macerator grinds down various ores into two dust, and various ingots
into one dust, including most ores/ingots/dusts registered by other
mods. This is a form of ore duplication which can be accessed from the
very early game!

Additionally:

- Macerating sand yields one [silicon dust](Silicon_Dust.md) per block.
- Macerating coal yields two [coal dust](Coal_Dust.md) per block.
- Macerating cobblestone yields one gravel per block.
- Macerating gravel yields one flint per block.
- Macerating dirt yields one sand per block.

# Power usage

When not upgraded, the 50V/200V macerators have an internal resistance
of 12.5 Ohms and 100 Ohms respectively, drawing 4 and 2 Amperes
respectively. With the capacity of [low](Low_Voltage_Cable.md) and
[medium](Medium_Voltage_Cable.md) voltage cables, it is safe to put only
up to 5 macerators on an otherwise-unoccupied circuit.

You can use a [Machine Booster](Machine_Booster.md) to speed up the
**Macerator**, but this will come at the cost of increased power usage.
Details about power usage and machine boosters can be found in the
[Machine Booster](Machine_Booster.md) page.

**Category:** [Category: 50 Volts](Category_50_Volts.md) [Category: 200 Volts](Category_200_Volts.md)
