
# That Dam Project

Built by:
*  Kayla Danicki 
*  **Scrum Master: Cameron Magolan**
*  **Product Owner: Whitney Phelps** 
*  Katie Ricciardi


# Summary
The goal of this semester was to create a project that will demonstrate an innovative use of electronics, sensors, and/or controls to solve a problem. As a team, we decided that we wanted to solve the problem of water levels rising above a set level. To solve this problem, we decided that a model of a dam would suffice. The model of the dam was created with the use of the materials listed below. These materials were then constructed to result in a concrete dam located in a plastic bin. The water level of the dam was controlled via a PLA plastic floodgate that was raised and lowered based off a depth sensor which controlled a servo motor and servo wheel. When the water level rose above the desired depth of five inches, the depth sensor would communicate to the servo motor to lift the door using fishing wire and a servo wheel. The implementation of this structure and software, resulted in a functioning dam. The results were that as the water level rose above the five inch mark, the servo motor would rotate and the door would rise. Then, as the water level lowered below the five inch level, the servo motor would rotate the other direction, closing the door. This change in opening and closing the door resulted in a functioning model dam. 

# Video

[That Dam Project Video](https://www.youtube.com/watch?v=e6_z8D_Jz9A&feature=youtu.be)

# Materials
## Dam:
* Large Plastic Bin 
* Quikrete Concrete Mix 
* Straws
* Water

## Door:
* PLA Plastic 
* 3D Printer
* OnShape and Cura (applications to 3D print)
* Laptop with the above applications 

## Components: 
* Arduino Red Board 
* Micro USB Cord
* Arduino IDE
* Laptop with Arduino IDE 
* Continuous Servo Motor
* Servo Mounting Plate
* Servo Wheel
* Depth Sensor 
* Fishing Wire 
* Wires
* Mini Breadboard
* 560 Ohm Resistor 
* Hot Glue
* Hot Glue Gun
* Tape

## Total Cost: $84.51

# Assembly Procedures
## Model:
To assemble the dam, we first poured the concrete mix in the large plastic bin. We added water and mixed until the mixture was sticky. We then, to the best of our ability, shaped the concrete into the form of a dam. We placed seven straws taped together near the bottom half of the dam to make a hole for water to flow through. The depth sensor was taped to the inside wall of the tub on the upstream side. The door mount was hot glued on the downstream side of the dam. The motor was mounted on cardboard placed across the top of the tub. The full setup can be seen below. 

<a href="url"><img src="https://github.com/clma259/BAE305_THATDAMPROJECT/blob/master/IMG_6427%20(1).JPG" align="center" height="300"  ></a>

## Wiring and Schematic
Using a Redboard, depth sensor, continuous servo motor, breadboard, and resistor, the below circuit was constructed. 

<a href="url"><img src="https://github.com/clma259/BAE305_THATDAMPROJECT/blob/master/schematic.png" align="center" height="300"  ></a>

# Program Code

<a href="url"><img src="https://github.com/clma259/BAE305_THATDAMPROJECT/blob/master/codeimage1.PNG" align="center" height="500"  ></a>
<a href="url"><img src="https://github.com/clma259/BAE305_THATDAMPROJECT/blob/master/codeimage2.PNG" align="center" height="500"  ></a>

# Test Equipment  
* Arduino IDE
* Constructed Dam 
* Fluke Multimeter
* Lenovo PC
* Micro USB cord
* Water
* Vase to hold water


# Test Procedures 

We used the multimeter to measure the actual reading of our resistor. In addition, we used the multimeter to measure the resistance of our sensor at varying depths of water. The results can be seen in the next section. 

Before attaching the circuit to our dam door, we tested the circuit first while just attached to the depth sensor and our servo motor and wheel. We stood the depth sensor upright in the vase full of water and connected it to the circuit and the servo motor. We then ran our arduino code for various trials to fine tune our code to the components to be able to have our motor/ wheel turn to move the floodgate door up and down based on the sensor output. 
 
# Test Results
* Resistor actual: 546 Ohms
* Error in depth allowance: +/- 0.5"

<a href="url"><img src="https://github.com/clma259/BAE305_THATDAMPROJECT/blob/master/data.png" align="center" height="200"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_THATDAMPROJECT/blob/master/depthsensorgraph.PNG" align="center" height="300"  ></a>

# Discussion
## Design Decisions
The model dam was made out of concrete to result in the scale model we created. The concrete was molded in a plastic bin so that there was an enclosed testing area. Within the dam, straws were placed in a bunch so that the water had an exit pathway to the other side of the dam.

Once the dam model was created, we 3D printed a door and a door slide. The door slide was then glued to the bottom of the dam so that the door would be placed in front of the water exit pathway. Then the door was placed in the slide and a line of fishing wire was tied to the door. The other end of this fishing line was then connected to the servo wheel on the servo motor. This allowed the opening and closing of the door when the water level increased or decreased at the five inch mark. 

## Conclusion
(what worked and what didn't... limitations?)
-We used a Continuous Servo Motor to raise and lower our floodgate door based on a profesoral recommendation. Upon testing, we have determined that a Non-Continuous Servo Motor would be more ideal for the coding needed to optimally operate the circuit. 
- should add a button to tell when the door is actually open/closed instead of defining the door as closed from the beginning
