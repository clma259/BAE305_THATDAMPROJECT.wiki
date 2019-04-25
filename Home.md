
# That Dam Project

Built by:
*  Kayla Danicki 
*  **Scrum Master: Cameron Magolan**
*  **Product Owner: Whitney Phelps** 
*  Katie Ricciardi


# Summary
The goal of this semester was to create a project that demonstrates an innovative use of electronics, sensors, and/or controls to solve a problem. As a team, we decided that we wanted to solve the problem of water levels rising above a set level. To solve this problem, we decided that a scale model of a dam would suffice. The model of the dam was created with the use of the materials listed below. The water level of the dam was controlled via a PLA plastic floodgate that was raised and lowered based off a depth sensor which controlled a servo motor and servo wheel. When the water level rose above the desired depth of five inches, the depth sensor would communicate to the servo motor to lift the door using fishing wire and a servo wheel. The implementation of this structure and software resulted in a functioning dam. The results were that as the water level rose above the five inch mark, the servo motor would rotate and the door would rise. Then, as the water level lowered below the five inch level, the servo motor would rotate the other direction, closing the door. This change in opening and closing the door resulted in a functioning model dam. 

# Design Constraints
* Fits in a bin
* Circuit opens a gate if the depth sensor reading is above the marked level
* Circuit continues reading depth sensor
* Circuit closes gate once the marked depth level is reached
* Gallons of water used > 1 && <15: **Used = 3 gal**
* Target depth = 5” +/- 0.5”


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

We used the multimeter to measure the actual reading of our resistor. In addition, we used the multimeter to measure the resistance of our sensor at varying depths of water. The results can be seen in the Test Results section. 

To test the working capability of the depth sensor, we used the following sample code: 

<a href="url"><img src="https://github.com/clma259/BAE305_THATDAMPROJECT/blob/master/sensorreading.PNG" align="center" height="400"  ></a>

To begin testing the servo motor, we used the code below. After multiple test runs, we realized the code was not suitable for a continuous motor, but for a non-continuous motor. It was then altered to accommodate for the servo motor we had chosen for this project. 

<a href="url"><img src="https://github.com/clma259/BAE305_THATDAMPROJECT/blob/master/servosample.PNG" align="center" height="400"  ></a>

Before attaching the circuit to our dam door, we tested the full circuit(all components connected). We stood the depth sensor upright in a vase full of water and connected it to the rest of the circuit. We would compile and upload the arduino code to the redboard throughout the testing as we made changes. We would manually lift and lower the depth sensor to simulate the water depth rising and lowering. The arduino IDE would print out the sensor reading for us to check along the way. We would also make changes to the delays that the servos ran to optimize how far the door needed to open or close. We repeated this process until we had a fully optimized circuit. 
 
# Test Results
* Resistor actual: 546 Ohms
* Error in depth allowance: +/- 0.5"

<a href="url"><img src="https://github.com/clma259/BAE305_THATDAMPROJECT/blob/master/data.png" align="center" height="200"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_THATDAMPROJECT/blob/master/depthsensorgraph.PNG" align="center" height="300"  ></a>

# Discussion and Conclusions

We designed the dam with the materials listed above because we wanted to minimize our personal costs. We had free access to 3D printing, and we had many of the materials in our homes. 

The dam would have performed better if it was constructed with a mold or cement to get a more flat surface for mounting the door. In addition, the straws in the dam would have been better suited to be a metal or pvc pipe. Lastly, we should have sealed the edges of the dam to prevent water leakage. 

We used a Continuous Servo Motor to raise and lower our floodgate door based on a profesoral recommendation. Upon testing, we have determined that a Non-Continuous Servo Motor would be more ideal for the coding needed to optimally operate the circuit. 

Because we did not have a waterproof sensor, we defined the door as closed at the start of the code. This means, when setting up the testing, the water level needs to be 5" or below. If this project was continued, we would recommend adding a button to tell when the door is actually open/closed, so you don't have to start only in the "closed" state. 
