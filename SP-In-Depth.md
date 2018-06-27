# SP In Depth

So now you hopefully have an idea of what SP is, let’s dig deeper into the core and the usages. 

The code is divided into repositories with three main parts which this chapter will go through:
1. Main SP (sp-comm, sp-domain, sp-control and sp-gui)
2. Specific usages of Main SP in projects (sp-erica, sp-core)
3. Communication between SP and robotics etc.

## Main SP
Fall 2017 we split the source code of SP into different sub-projects and published them as libraries to Sonatype. Now we can use the libraries as dependencies.

> Example: You want to have an internal domain, control and communication but use sp-gui as a dependency? No problem, just add `”com.github.sequenceplanner” %%% "sp-gui" % "0.9.10" ` as a dependency.

### SP-COMM
JVM: The JVM-side have helpers for creating AvroSchemes, publishing and subscribing messages on the Akka-bus.

Shared: API:s for the Models and the Services.

### SP-DOMAIN

**TODO: ADD WIKI**

### SP-CONTROL
Here we use services and widgets for controlling.
 
Example: The 26th of June 2018, TeknD Kristofer Bengtsson was presenting a demo at the Volvo Powertrain(?) how SP can be as an HMI in a cell with a human assembler and a collaborative robot.  

**TODO: UPDATE WIKI**

### SP-GUI
The Graphical User Interface of SP.

**TODO: UPDATE WIKI**

## Usages of Main SP
[sp-erica](https://github.com/sequenceplanner/sp-erica) depends on COMM, DOMAIN and GUI, but are utilized for Online Planning.

[sp-core](https://github.com/sequenceplanner/sp-core) depends on COMM and DOMAIN, should have a base collection of widgets that can be widely used.

## Communication between SP and frameworks
[ros_unification](https://github.com/sequenceplanner/ros_unification) is an example of helpers for communicating between SP and other framework like **ROS**. 