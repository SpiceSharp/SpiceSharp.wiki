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

## Simulating a circuit

### Transient simulations
Circuit simulations are part of the namespace `SpiceSharp.Simulations`. Let's simulate a lowpass RC filter:
For transient simulations, the same parameters apply as in most Spice simulators. A maximum timestep and a delta-timestep is required.
```C#
// Build the circuit
Circuit ckt = new Circuit();
ckt.Objects.Add(
    new Voltagesource("V1", "IN", "GND", new Pulse(0, 5, 1e-3, 1e-5, 1e-5, 1e-3, 2e-3)),
    new Resistor("R1", "IN", "OUT", 1e3),
    new Capacitor("C1", "OUT", "GND", 1e-6)
    );

// Simulation
Transient tran = new Transient("Tran 1", 1e-6, 20e-3);
tran.OnExportSimulationData += (object sender, SimulationData data) =>
    {
        double time = data.GetTime();
        double output = data.GetVoltage("OUT");
    };
ckt.Simulate(tran);
```

_Note_:
SpiceSharp uses a slightly modified version of the transient simulation. Accuracy should not be affected!

### DC simulations
Let's find the transfer function of a single wave rectifier now. A diode has a model, so we need to specify it! We create a default model and assign it using `SetModel()`.

```C#
// Build the circuit
Circuit ckt = new Circuit();
Diode d = new Diode("D1");
d.Connect("OUT", "GND");
d.SetModel(new DiodeModel("DiodeModel"));
ckt.Objects.Add(
    new Voltagesource("V1", "IN", "GND", 0.0),
    new Resistor("R1", "IN", "OUT", 1e3),
    d
);

// Simulation
DC dc = new DC("DC 1");
dc.Sweeps.Add(new DC.Sweep("V1", -5.0, 5.0, 10e-3));
dc.OnExportSimulationData += (object sender, SimulationData data) =>
    {
        double sweepvalue = dc.Sweeps[0].CurrentValue;
        double output = data.GetVoltage("OUT");
    };
ckt.Simulate(dc);
```

### AC Simulation
Let's go back to our RC-filter and find out the transfer function.

```C#
// Build the circuit
Circuit ckt = new Circuit();
ckt.Objects.Add(
    new Voltagesource("V1", "IN", "GND", 0.0),
    new Resistor("R1", "IN", "OUT", 1e3),
    new Capacitor("C1", "OUT", "GND", 1e-6)
    );
(ckt.Objects["V1"] as IParameterized).Set("acmag", 1.0);

// Simulation
AC ac = new AC("AC 1", "dec", 100, 1.0, 1e6);
ac.OnExportSimulationData += (object sender, SimulationData data) =>
{
    output.Points.AddXY(data.GetFrequency(), data.GetDb("OUT"));
};
ckt.Simulate(ac);
```

## Parameters
Berkeley Spice stores names and descriptions for all accessible parameters. This is done in _SpiceSharp_ using the attributes `SpiceName()` and `SpiceInfo()`. If the object is derived from `Parameterized<T>`, then these parameters can be accessed using the `Ask()` and `Set()` methods as it also implements the `IParameterized` interface. For example:

```C#
// Possible because Resistor extends the abstract class Parameterized<Resistor> which in turn implements IParameterized
Resistor res = new Resistor("R1");
res.Set("resistance", 500);
double resistance =  res.Ask("resistance");
```

Parameters can only be accessed like this for:
- Properties/fields of the type `Parameter` (ie. optional parameters), `double` or `string`
- Methods of type `double Method(Circuit ckt)`

## Circuit objects
A class that implements the `ICircuitObject` interface can be added to circuits to participate in simulations. The way in which these objects interact with the simulation is very similar to Spice 3f5. There is only one significant different, and that is the property `Priority`. Before running simulations, all circuit objects will be ordered by descending priority.

### Circuit Components and Models
The class `CircuitComponent<T>` and `CircuitModel<T>` both implement the `ICircuitObject` interface, and also make it a little bit easier to implement the typical Model-Device design. Most significant features:
- `CircuitModel<T>` has a priority of 1, whereas `CircuitComponent<T>` has a priority of 0. This means model code will always be executed first.
- `CircuitComponent<T>` also can have attributes:
    - `SpicePins()`: A list of pins for the component. This automates part of the process for mapping/connecting the component: `Connect()`, `GetNode()`, `GetNodeIndex()`
    - `ConnectedPins()`: A list of pin indices that are resistively connected in DC. This can be used to check for floating nodes (eg. floating capacitor pin).
    - `VoltageDriver()`: Pin indices that have their voltage driven by this component. This can be used to check for voltage loops.
    - `IndependentSource()`: Signifies that this component is an independent source. This can be used to check for at least one independent source in the circuit.

Note that both classes also implement `Parameterized<T>`.