## Start with a 200V power unit

From the **[200V example build](200V_example_build.md)**, we know how to
make a 200V power unit.

For this example, you could hook up to an existing 200V line, or make a
new power unit specially for the [Autominer](Autominer.md).

There are even better ways to get power to an autominer, but those are
outside the scope of this example.

![Example_autominer_1.png](img/Example_autominer_1.png)

## Transform up to 800V

We can use a transformer to transform 200V up to 800V.

keep an eye on where the green square and yellow square are in the world
in our case yellow is on the 200V side, and green on the 800V side.

- Place 4 [High Voltage Cables](High_Voltage_Cable.md) in the green
  side.
- Place 1 [Medium Voltage Cable](Medium_Voltage_Cable.md) in the yellow
  side.
- Place a [Ferromagnetic Core](Ferromagnetic_Core.md) of any kind in the
  middle slot.

Now the transformer will transform at a ratio of 1:4 . (and 200\*4=800)

![Example_autominer_2.png](img/Example_autominer_2.png)
![Example_autominer_3.png](img/Example_autominer_3.png)

## Set up autominer

Place the Autominer where you want to mine. Use high voltage cables to
connect it to the Transformer.

- The Autominer will mine down to bedrock in a 10 block radius circle.
- The Autominer will dig an open shaft in the middle, but otherwise
  replaces everything it digs with cobblestone.

*(If you happen to be familiar with the [mekanism digital
miner](https://wiki.aidancbrady.com/wiki/Digital_Miner); the autominer
is quite comparable. In comparison: it comes pre-configured for the most
common use case; it\'s cheaper; and it is typically somewhat slower.)*
![Example_autominer_4.png](img/Example_autominer_4.png)

- Place an [Electrical Drill](Electrical_Drill.md) (any kind) in the
  left slot (top right)
- Place a stack of [Mining Pipe](Mining_Pipe.md) in the right slot (top
  right)
- Leave silk touch off. In this configuration you may not have enough
  power to use that.

![Example_autominer_5.png](img/Example_autominer_5.png)

- Place a chest (or some other inventory block) at the rear of the
  autominer.

![Example_autominer_6.png](img/Example_autominer_6.png)

## Breaker (Optional)

Use [Breakers](Breaker.md) early and often. They will check for overvolt
and overheat conditions and hopefully switch off the line before
anything really bad happens.

In this case the breaker is also a convenient way to turn the autominer
on and off

- Set max voltage to 250V (you can go a little bit over line max voltage
  without too bad things happening)

![Example_autominer_7.png](img/Example_autominer_7.png)
![Example_autominer_8.png](img/Example_autominer_8.png)

## Finally

- Feed your 200V powerunit some form of fuel (like charcoal)
- Switch on the breaker
- watch as the autominer slowly, but surely, digs up ore for you!

![Example_autominer_9.png](img/Example_autominer_9.png)

Overhead view:

![Example_autominer_10.png](img/Example_autominer_10.png)

- With an operational autominer, life at a survival base can be more
  relaxed
- You will still need to occasionally move the autominer, it\'s no
  silver bullet.

## Where to next?

See **[Examples](Examples.md)** for other ideas on what to do

**Category:** [Category: Example](Category_Example.md)
