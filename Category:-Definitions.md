## Description

Definition components are used to define robots and robot tools for [Code Generation](https://github.com/GabrielRumpf/RobotComponents/wiki/Category:-Code-Generation) and [Simulation](https://github.com/GabrielRumpf/RobotComponents/wiki/Category:-Simulation).

## Functionality

[ABB_IRB-1200-7-0.7](https://github.com/GabrielRumpf/RobotComponents/wiki/ABB_IRB-1200-7-0.7) or any other 
[Robot Info](https://github.com/GabrielRumpf/RobotComponents/wiki/Robot-Info) components are needed for different components from [Code Generation](https://github.com/GabrielRumpf/RobotComponents/wiki/Category:-Code-Generation) and [Simulation](https://github.com/GabrielRumpf/RobotComponents/wiki/Category:-Simulation) such as [RAPID Generator](https://github.com/GabrielRumpf/RobotComponents/wiki/RAPID-Generator) or [Inverse Kinematics](https://github.com/GabrielRumpf/RobotComponents/wiki/Inverse-Kinematics) and [Forward Kinematics](https://github.com/GabrielRumpf/RobotComponents/wiki/Forward-Kinematics). If a specific robot tool is needed it can be defined by using the [Robot Tool From Data](https://github.com/GabrielRumpf/RobotComponents/wiki/Robot-Tool-From-Data) or  [Robot Tool From Planes](https://github.com/GabrielRumpf/RobotComponents/wiki/Robot-Tool-From-Planes) component from this category. The Robot Tool output must be plugged into the [ABB_IRB-1200-7-0.7](https://github.com/GabrielRumpf/RobotComponents/wiki/ABB_IRB-1200-7-0.7) or any other [Robot Info](https://github.com/GabrielRumpf/RobotComponents/wiki/Robot-Info) component which is used for [Code Generation](https://github.com/GabrielRumpf/RobotComponents/wiki/Category:-Code-Generation) and [Simulation](https://github.com/GabrielRumpf/RobotComponents/wiki/Category:-Simulation). It will be automatically registered in the RAPID base code of any [RAPID Generator](https://github.com/GabrielRumpf/RobotComponents/wiki/RAPID-Generator) component 

## Components

**[ABB_IRB-1200-7-0.7](https://github.com/GabrielRumpf/RobotComponents/wiki/ABB_IRB-1200-7-0.7), 
[Robot Info](https://github.com/GabrielRumpf/RobotComponents/wiki/Robot-Info), 
[Robot Tool From Data](https://github.com/GabrielRumpf/RobotComponents/wiki/Robot-Tool-From-Data), 
[Robot Tool From Planes](https://github.com/GabrielRumpf/RobotComponents/wiki/Robot-Tool-From-Planes)**

## Usage

**[Robot Info](https://github.com/GabrielRumpf/RobotComponents/wiki/Robot-Info):** Defines a robot which is needed for [Code Generation](https://github.com/GabrielRumpf/RobotComponents/wiki/Category:-Code-Generation) and [Simulation](https://github.com/GabrielRumpf/RobotComponents/wiki/Category:-Simulation)

**[ABB_IRB-1200-7-0.7](https://github.com/GabrielRumpf/RobotComponents/wiki/ABB_IRB-1200-7-0.7):** An ABB IRB 1200-7/7.0 [Robot Info](https://github.com/GabrielRumpf/RobotComponents/wiki/Robot-Info) preset component.

**[Robot Tool From Data](https://github.com/GabrielRumpf/RobotComponents/wiki/Robot-Tool-From-Data):** Defines a robot tool based on translation and rotation values.

**[Robot Tool From Planes](https://github.com/GabrielRumpf/RobotComponents/wiki/Robot-Tool-From-Planes):** Generates a robot tool based on attachment and end-effector planes. 


## Examples