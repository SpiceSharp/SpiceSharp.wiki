Welcome to the SpiceSharp Wiki. I will try to add documentation to the project as I go along.

This project started as an interest in the original Spice simulator, which wasn't ported yet to C# or the .NET framework. I started working through all the concepts and finally arrived at the current state of the project.
This project is for a part ported from Spice 3f5, especially the models and simulations. For all else (eg. node management, circuit component management, etc.) I try to take advantage of the C# language.

## Projects
### [SpiceSharp](https://github.com/svenboulanger/SpiceSharp/wiki/SpiceSharp)
This project is the core project. It contains the framework for executing circuit simulations. It is possible to add custom models, components, etc.

### SpiceSharpParser
Input in the form of a Spice netlist is often easier to work with. Therefore I created this project to accommodate parsing netlists into the SpiceSharp framework.

### SpiceSharpBSIM
This project contains the BSIM transistor models. They are more often used in IC-design, so I included them as a separate project.

### Spice2SpiceSharpConverter
This is a tool that can aid conversion from an original Spice-model to the SpiceSharp framework. It cannot automate the whole process, but it can make the process a lot easier.