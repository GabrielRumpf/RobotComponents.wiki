## Description

Code Generation components are used to generate the RAPID main and base Code for a virtual or real ABB IRC5 robot controller.

## Functionality

All Action components can be plugged into the Code Generator component which generates the RAPID main and base code for the ABB IRC5 robot controller. The RAPID main and base code can be then copied manually to the controller or uploaded and run by using the [Remote Connection](https://github.com/GabrielRumpf/RobotComponents/wiki/Remote-Connection) component from [Category: Controller Utility](https://github.com/GabrielRumpf/RobotComponents/wiki/Category:-Controller-Utility).

## Components

**[Action: Set Robot Tool](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Set-Robot-Tool), 
[Action: Target](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Target), 
[Action: Movement](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Movement), 
[Action: Timer](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Timer), 
[Action: Digital Output](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Digital-Output), 
[Action: Auto Axis Configuration](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Auto-Axis-Configuration),
[Action: Code Line](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-CodeLine), 
[Action: Comment](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Comment), 
[RAPID Generator](https://github.com/GabrielRumpf/RobotComponents/wiki/RAPID-Generator)**

## Usage

**[Action: Set Robot Tool](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Set-Robot-Tool):** Defines an instruction to change the current robot tool of the ABB robot for RAPID base code generation.

**[Action: Target](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Target):** Defines a target for an [Action: Movement](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Movement) or [Inverse Kinematics](https://github.com/GabrielRumpf/RobotComponents/wiki/Inverse-Kinematics) component.

**[Action: Movement](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Movement):** Defines a linear or nonlinear movement instruction for simulation and RAPID main code generation.

**[Action: Timer](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Timer):** Defines an instruction to wait a given amount of time between two other robot instructions for RAPID main code generation.

**[Action: Digital Output](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Digital-Output):** Defines an instruction to change the state of a digital output of the robot controller for RAPID main code generation.

**[Action: Auto Axis Configuration](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Auto-Axis-Configuration):** Defines an instruction to set the axis configuration of the robot automatically for RAPID main code generation.

**[Action: Code Line](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-CodeLine):** Defines manually an instruction for RAPID main code generation.

**[Action: Comment](https://github.com/GabrielRumpf/RobotComponents/wiki/Action:-Comment):** Defines a comment for RAPID main code generation.

**[RAPID Generator](https://github.com/GabrielRumpf/RobotComponents/wiki/RAPID-Generator):** Generates the RAPID main and base code for the ABB IRC5 robot controller from all input Actions.


## Examples