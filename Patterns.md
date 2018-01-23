# Patterns

## What is a pattern?

**Pattern** is the way to fill bits into slice.

![Pattern Illustration](/images/pattern-illu.png)

A pattern can have multiple parameters, depending on internal algorithm. A parameter can be a single value, or an array of values. All values should be _real_ numbers.

## Developping a pattern

In fact, you have to extend **PatternTemplate** class. There are methods you ought to implement.

### initiateConfig()

Normally, **initiateConfig()** will be run _once_ in the beginning of constructor. If your pattern have a set of parameters that can be customized by user, this method is where to initialize their default values.

Your job is to add all exposed parameters into **config**, a protected attribute of **PatternTemplate** class.

````java
config.add(new PatternParameterConfig());
````

Example of single value:

````java
config.add(new PatternParameterConfig(
        "bitsLengthSpace", // an unique name among parameters of this pattern
        "Space between bits' lengths", // title to be shown on template bar
        "The gap between two consecutive bits' lengths (in mm)", // description
        1.0, // minimum value, not smaller than Double.MIN_VALUE and not greater than maximum value (otherwise, will be swaped)
        100.0, // maximum value, not greater than Double.MAX_VALUE and not smaller than minimum value (otherwise, will be swaped)
        1.0, // default value, could be a single Double or a List<Double>
        1.0 // step, or rather, precision of parameter
    ));
````

Example of array value:

````java
ArrayList<Double> trialHeightRatios;
// Initiate values of arrays...
config.add(new PatternParameterConfig(
        "trialLengthRatioOffsets",
        "Trial length's ratios",
        "This helps us in finding the most suitable length for the first bit of a line. \nThese ratios should be distinct between 0 and 1. Otherwise values will be filtered.",
    	0.0,
        1.0,
        trialLengthRatios,
        0.001
    ));
````

See the documentation of **PatternParameterConfig** for further information. Values will be filtered before accepting.

### ready()

Sometimes, you need a look from the whole object to calculate some specific parameters. In that case, this method will help you for sure.

**ready()** is launched right before generating bits.

Example: [Classic Brick Pattern](patterns/Classic-Brick) needs to know the **skirtRadius**, which is the smallest radius of a cylinder envelopping this object, in order to determine the starting/ending point of pattern.

### createPattern()

Here, you will fill out the whole layer: defining a _set_ of bits (````bits````), calculating the layer's rotation in plan _vector_ (````rotation````), and returning a new pattern (````new Pattern(bits, rotation)````).

### optimize()

This method is run when automatical optimization is called (by layer or by object).

Its mission is to correct all _irregular bits_ automatically. Its algorithm is up to you, developpers. You can consult the [Improved Brick Pattern](patterns/Improved-Brick) to have an idea, or [Economic Pattern](patterns/Economic) to get a new way of profiting this method.

### moveBit()

Without this method, you can not move a bit around when optimizing or manipulating manullay.

There are two overcharges: one with a default distance, other with free-to-decide distance.

## List of built-in patterns
1. [Classic Brick Pattern](patterns/Classic-Brick)
1. [Diagonal Herringbone Pattern](patterns/Diagonal-Herringbone)
1. [Improved Brick Pattern](patterns/Improved-Brick)
1. [Economic Pattern](patterns/Economic)