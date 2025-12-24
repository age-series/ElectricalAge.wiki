
**Machine**
image: InvItem: file=Magnetizer50.png, bgcolor=LowVoltage
voltage: 50
power: 200




**Machine**
image: InvItem: file=Magnetizer200.png, bgcolor=MediumVoltage
voltage: 200
power: 400



The [magnetizer](magnetizer.md) is a [machine](machine.md) that turns
ferrous items into [magnets](magnet.md).

# Crafting


**Crafting Grid**
Slot 1: Iron_Ingot
Slot 2: Redstone
Slot 3: Iron_Ingot
Slot 4: Electrical_Motor
Slot 5: Machine_Block
Slot 6: Electrical_Motor
Slot 7: Iron_Ingot
Slot 8: Iron_Ingot
Slot 9: Iron_Ingot
result: 50V_Magnetizer




**Crafting Grid**
Slot 1: Alloy_Ingot
Slot 2: Advanced_Chip
Slot 3: Alloy_Ingot
Slot 4: Advanced_Electrical_Motor
Slot 5: Advanced_Machine_Block
Slot 6: Advanced_Electrical_Motor
Slot 7: Alloy_Ingot
Slot 8: Alloy_Ingot
Slot 9: Alloy_Ingot
result: 200V_Magnetizer



# Recipes

The magnetizer can:

- Turn two iron ingots into a [Basic Magnet](Basic_Magnet.md) with 5kJ
  of energy; and
- Turn two [Alloy Ingots](Alloy_Ingot.md) into an [Advanced
  Magnet](Advanced_Magnet.md) with 15kJ.

The [Basic Magnet](Basic_Magnet.md) is presently unused.

# Power usage

When not upgraded, the 50V/200V magnetizers have an internal resistance
of 12.5 Ohms and 100 Ohms respectively, drawing 4 and 2 Amperes
respectively. With the capacity of [low](Low_Voltage_Cable.md) and
[medium](Medium_Voltage_Cable.md) voltage cables, it is safe to put only
up to 5 magnetizers on an otherwise-unoccupied circuit.

Note that [Machine Boosters](Machine_Booster.md) will affect the current
draw. 
> TODO: Describe the effect of machine boosters on power.


