# UVM for beginners
Table of contents:  
EDA playground  
Introduction
UVM Testbench hierarchy

## EDA playground
What is EDA playground ?  
> It is a free web application that allows you to run HDL simulations.

Why use EDA playground ?  
> It is free and easy to use

How to use EDA playground ?  
>  Link: [EDA playground](https://www.edaplayground.com/)
  
>  [![Refer the steps in this tutorial](https://img.youtube.com/vi/https://www.youtube.com/watch?v=5q6LyCBo5Os/0.jpg)](https://www.youtube.com/watch?v=5q6LyCBo5Os)  

## Introduction 
What is UVM ?  
> Universal Verification Methodology, specifies methodology for creating verification of testbenches.  

Why use UVM ?  
> Drivers, scoreboard, monitor and stimulus generator are the key components to a testbench, UVM provides base class for these components from which you can build more complex classes to build the testbench environment.

> There are three main types of UVM base classes :
> * #### UVM_object
> operational methods, instance identification fields and random seeding are defined in it.  
> * #### UVM_transaction (derived from UVM object) 
> Used in stimulus generation and analysis.  
> * #### UVM_components (derived from UVM object)  
> consists of all the components used in verification.  

#### class heirarchy 
```mermaid
graph TD;
    UVM_transaction-->UVM_object;
    UVM_component-->UVM_object;
```

| UVM_components | Use |
|---|---|
|`UVM_driver`| drives signal to DUT|
|`UVM_monitor`| displays output of DUT|
|`UVM_sequencer`| creates sequences for testing|
|`UVM_agent`| contains UVM_driver, UVM_monitor and UVM_sequencer|
|`UVM_scoreboard`| compares output and expected output |
|`UVM_env`| contains all other components|
|`UVM_subscriber`| subscribes to activities of other components|

 

