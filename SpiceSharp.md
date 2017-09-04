The base framework of the Spice simulator is the project *SpiceSharp*. Its main features are:
* Basic circuit components
    * Current sources: Independent, voltage-controlled and current-controlled
    * Voltage sources: Independent, voltage-controlled and current-controlled
    * RLCM: Resistors (regular + semiconductor model), capacitors (regular + semiconductor model), inductors and mutual inductances
    * Switches: Voltage-controlled switches and current-controlled switches
    * Transistors: MOS1, MOS2, MOS3 (level 1,2,3) mosfet transistor models
    * Semiconductor devices: Diodes and bipolar transistors
    * Waveforms: pulse and sine waveforms for independent sources
* Basic simulations
    * OP: Operating point analysis
    * DC: DC sweep analysis
    * AC: Frequency-domain analysis
    * Transient: Time-domain analysis
        * Integration methods: Trapezoidal rule

Expanding your model library with custom models, devices, simulations, etc. is possible. Eg. The *SpiceSharpBSIM* library is just an extension for using the BSIM1 through BSIM4 mosfet models.

## Building a circuit
Creating a circuit programmatically is relatively simple. You create a `Circuit` object and add classes that implement the `ICircuitObject` interface. The included models and components are available in the `SpiceSharp.Components` namespace.

```C#
Circuit ckt = new Circuit();
ckt.Object.Add(new Voltagesource("V1", "in", "gnd", 1.0));
```