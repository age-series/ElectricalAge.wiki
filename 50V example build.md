This is the first and simplest setup, a player can start with in
survival mode.

It\'s required for obtaining advanced elements, which are needed in
order to progress ingame.

## Setup

A [50V Heat Turbine](50V_Heat_Turbine.md) generates power by exploiting
the temperature difference between a hot and a cold side. The hot side
is marked with a red square and the cold side with a blue one.

We can use a [Stone Heat Furnace](Stone_Heat_Furnace.md) to apply heat
to one side and a few [Small Thermal Dissipators](Thermal_Dissipator.md)
to cool the other one down.

![Example_50V_1.png](img/Example_50V_1.png)

![Stone Heat Furnace interface](img/Stone_Heat_Furnace_Interface.png)
Up to two [Combustion Chamber](Combustion_Chamber.md) upgrades can be
placed inside a [50V Heat Turbine](50V_Heat_Turbine.md), to improve
it\'s efficiency. Valid fuels are the same as for the vanilla furnace.

In this example we\'ll use charcoal, since it\'s a very common solid
fuel.

After setting the furnace up, we connect a [50V
Macerator](50V_Macerator.md) using [Low Voltage
Cable](Low_Voltage_Cable.md) to the [50V Heat
Turbine](50V_Heat_Turbine.md).

![Example_50V_3.png](img/Example_50V_3.png)

## Using machines

![Macerator Interface\|right](img/Macerator-Interface.png) To reach
optimal performance of a consumer device, keep the voltage supply bar in
the green area, by using a control gauge next to the heat furnace.\
If you do this by hand, then it can take quite some work! Move to the
next section for the automatic way.

For this example, we will use a [50V Macerator](50V_Macerator.md), but
the process is the same for all other machines.

Since the voltage drops, when the Macerator is under a load, you\'ll
need to increase the heat production of the [50V Heat
Turbine](50V_Heat_Turbine.md), to counteract it.\
After you remove the load, the furnace will generate too much heat and
it might explode.\
So, you will need to decrease the heat.

You can also know if the macerator is in the optimal voltage by
listening to the sound it makes.\
The volume and pitch can tell you, if the macerator is running at it\'s
optimal rate.

## Analogic control

![Stone Heat Furnace with analogic control](img/Stone-Heat-Furnace-with-Analogic-Control.png)

Instead of controlling the temperature by hand, you can use an [Analogic
Regulator](Analogic_Regulator.md) to keep it steady.

Use the Temperature gauge to set what temperature you want. 250-300
degrees corresponds to roughly 50V in our case. The Analogic regulator
will use the Control gauge to try to keep the temperature as close as
possible to the desired temperature (called \"set point\").

## External control

![Electrical Probe example for 50V build](img/Electrical-Probe-50V-Example.png)
Alternately, we can control the furnace by directly measuring the
voltage on the line and adjusting temperature automatically.

1.  Right click on the [Electrical Probe](Electrical_Probe.md) and set
    measurement to **Voltage** (default)
2.  In the first input field (100% output) set the value to `50`
3.  In the second input field (0% output) set the value to `55`
4.  Place a single [Low Voltage Cable](Low_Voltage_Cable.md) in the
    bottom right corner of the probe interface (so that it connects with
    the rest of the wire)
5.  Connect the probe to the furnace using a [Signal
    Cable](Signal_Cable.md)
6.  Set the Heat furnace to accept External Control (click once on the
    button labeled Internal Control)

Image of your build after this step is completed:

![Example_50V_7.png](img/Example_50V_7.png)

This should keep wire voltage neatly at \~50V. Use of External control
is important in more complex builds.

## Finish

We can expand out our heat furnaces and heat turbines, so that there are
3 in a row. This is the maximum that can safely be put on a single 50V
wire without over-powering it.

(It can sometimes make sense to add more, but that may need more
sophisticated control)

- Heat turbines allow electricity to pass between them (so no separate
  cables are required)
- Heat furnaces allow a signal to pass between them too (so no extra
  signal wires are needed).

![Example_50V_9.png](img/Example_50V_9.png)

Finally, we add the other machines needed to continue with next
tutorials.

![Example_50V_10.png](img/Example_50V_10.png)

These are, from left to right:

- [50V Magnetizer](50V_Magnetizer.md)
- [50V Compressor](50V_Compressor.md)
- [50V Plate Machine](50V_Plate_Machine.md)
- [50V Macerator](50V_Macerator.md)

You can consider adding [Machine Boosters](Machine_Booster.md) to make
your machines faster, but be careful not to draw too much power though!

## Where to go next

In theory, you should be able to make parts for any of the other
**[Examples](Examples.md)**. At 50V that is going to take some time
though.

After you make enough [Alloy Plates](Alloy_Plates.md), [Advanced
Motors](Advanced_Motors.md) and [Advanced Machine
Blocks](Advanced_Machine_Blocks.md), you can move on to **[200V example
build](200V_example_build.md)**.

**Category:** [Category: Example](Category_Example.md)
