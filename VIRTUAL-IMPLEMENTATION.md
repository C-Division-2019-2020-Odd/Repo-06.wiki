**SPRINT 1 building phase** 

a. Sub system name: **WHEEL**

b. Fabrication plan: PVC pipe of 11cm diameter cut into 4cm wide and attached to stepper motors. PVC of 11cm is fixed to stepper motor by fixing PVC pipe of 16mm and nylon rods.

c. Interaction aspects details: The wheel starts its rotation when the motor starts to run. Motor is operated by Arduino program.


d.Image:

![](https://github.com/C-Division-2019-2020-Odd/Repo-06/blob/master/Screenshot%20(2).png)

e. Program:#include<Stepper.h>

const float stepper_rev = 32;

const float gear_ratio = 64;

const float step_rev = stepper_rev * gear_ratio;

int stepsRequired;

Stepper myStepper1(stepper_rev,10,11,12,13);



void setup()
{
    myStepper1.setSpeed(100);

    myStepper2.setSpeed(100);

    myStepper3.setSpeed(100);

}


**SPRINT 1 testing phase**

a. Functionality test results: Successful.

b. Integration test results: Successful.

c. Performance test results: Successful.


![](https://github.com/C-Division-2019-2020-Odd/Repo-06/blob/master/987.png)


**SPRINT 2 building phase**

a. Subsystem name: **OUTER BODY**

b. Fabrication plan: Use of acrylic sheet of 8mm for back panel, 5mm for front panel and 4mm for side panels. Wooden plank for base and top panel.

c. Interaction aspect details: All the panels are attached using L clamps and glue. And back panel and top panel is removable for any repair purpose.


**SPRINT 2 testing phase**

a. Functionality test results: Successful.

b. Integration test results: Successful.

c. Performance test results: Successful.




d.Image


![](https://github.com/C-Division-2019-2020-Odd/Repo-06/blob/master/bnm.png)



Circuit Diagram


![](https://github.com/C-Division-2019-2020-Odd/Repo-06/blob/master/456.png)


**Assembly**


![](https://github.com/C-Division-2019-2020-Odd/Repo-06/blob/master/tyu.png)



![](https://github.com/C-Division-2019-2020-Odd/Repo-06/blob/master/ghj.png)




