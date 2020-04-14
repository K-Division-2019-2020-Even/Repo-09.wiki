# Interface Performance Specification
## Subsystems Identified:

| Sl no. | Subsystem |
|:------:|:--------------------:|
|    1   |     Holding Unit     |
|    2   |  Motion Control Unit |
|    3   |    Processing Unit   |
|    4   |    Indication Unit   |
<br>


|     Holding Unit     | Motion Control Unit | Processing Unit | Indication Unit |
|:--------------------:|:-------------------:|:---------------:|:---------------:|
| Material Interaction |          ✓          |        ✗        |        ✗        |
|   Data Interaction   |          ✓          |        ✓        |        ✗        |
|  Spatial Interaction |          ✓          |        ✗        |        ✗        |
<br>


|  Motion Control Unit | Holding Unit | Processing Unit | Indication Unit |
|:--------------------:|:------------:|:---------------:|:---------------:|
| Material Interaction |       ✓      |        ✗        |        ✗        |
|   Data Interaction   |       ✓      |        ✓        |        ✓        |
|  Spatial Interaction |       ✓      |        ✗        |        ✗        |

<br>


|    Indication Unit   | Holding Unit | Motion Control Unit | Processing Unit |
|:--------------------:|:------------:|:-------------------:|:---------------:|
| Material Interaction |       ✗      |          ✗          |        ✗        |
|   Data Interaction   |       ✗      |          ✓          |        ✓        |
|  Spatial Interaction |       ✗      |          ✗          |        ✗        |

<br>


|    Processing Unit   | Holding Unit | Motion Control Unit | Indication Unit |
|:--------------------:|:------------:|:-------------------:|:---------------:|
| Material Interaction |       ✗      |          ✗          |        ✗        |
|   Data Interaction   |       ✓      |          ✓          |        ✓        |
|  Spatial Interaction |       ✗      |          ✗          |        ✗        |

<br>


| Holding Unit         | Motion Control Unit                                                                                                                | Processing Unit                                                                                     | Indication Unit |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------|
| Material Interaction | Specifications:<br> 1. Materials : 3-D printed Parts, rods, pen (1 dia), Copper Plates (Less than A4 size)                         |                                      ✗                                                              |       ✗         |
| Data Interaction     | Specifications:<br> 1. Receives Information about control of Servo motor from GRBL.(digital)                                       | Specifications:<br> 1. Send and receive information about the control of the Servo Motor. (digital) |       ✗         |
| Spatial Interaction  | Specifications:<br> 1. Degrees of Freedom : 3(2 for the motion of the Copper plate and 1 for the Lifting and dropping of the pen). |                                       ✗                                                             |       ✗         |

<br>

| Motion Control Unit  | Holding Unit                                                                                                                       | Processing Unit                                                                                                                                                                   | Indication Unit                                                                                           |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| Material Interaction | Specifications:<br> 1. Materials : 3-D printed Parts, rods, pen (1 dia), Copper Plates (Less than A4 size)                         |                                      ✗                                                                                                                                            |       ✗                                                                                                   |
| Data Interaction     | Specifications:<br> 1. Receives Information about control of Servo motor from GRBL.(digital)                                       | Specifications:<br> 1. Process the G-Code input and send the data to the motors. (digital)<br>  2. Send and receive information about the control of the Stepper Motor. (digital) | Specifications:<br> 1. Indication of number of tasks completed and tasks remaining on the Laptop Screen.  |
| Spatial Interaction  | Specifications:<br> 1. Degrees of Freedom : 3(2 for the motion of the Copper plate and 1 for the Lifting and dropping of the pen). |                                       ✗                                                                                                                                           |       ✗                                                                                                   |

<br>

| Processing Unit      | Holding Unit                                                                                        | Motion Control Unit                                                                                                                                                               | Indication Unit                                                                                                                                              |
|----------------------|-----------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Material Interaction | ✗                                                                                                   |                                      ✗                                                                                                                                            |       ✗                                                                                                                                                      |
| Data Interaction     | Specifications:<br> 1. Send and receive information about the control of the Servo Motor. (digital) | Specifications:<br> 1. Process the G-Code input and send the data to the motors. (digital)<br>  2. Send and receive information about the control of the Stepper Motor. (digital) | Specifications:<br> 1. Display Percentage of task completion on Screen.<br> 2. Display Process Completion On screen. 3. Display ON/OFF status using RED-LED. |
| Spatial Interaction  | ✗                                                                                                   |                                       ✗                                                                                                                                           |       ✗                                                                                                                                                      |

<br>

| Indication Unit      | Holding Unit | Motion Control Unit                                                                                      | Processing Unit                                                                                                                                              |
|----------------------|--------------|----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Material Interaction | ✗            |                                      ✗                                                                   |       ✗                                                                                                                                                      |
| Data Interaction     | ✗            | Specifications:<br> 1. Indication of number of tasks completed and tasks remaining on the Laptop Screen. | Specifications:<br> 1. Display Percentage of task completion on Screen. <br>2. Display Process Completion On screen. 3. Display ON/OFF status using RED-LED. |
| Spatial Interaction  | ✗            |                                       ✗                                                                  |       ✗                                                                                                                                                      |

<br>