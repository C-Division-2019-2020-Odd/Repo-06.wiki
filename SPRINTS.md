**SPRINT 1 building phase** 

a. Sub system name: **WHEEL**

b. Fabrication plan:

c. Interaction aspects details:

d.Image:

![](https://github.com/C-Division-2019-2020-Odd/Repo-06/blob/master/Screenshot%20(2).png)

d. Program:#include<Stepper.h>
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

e. Image:

**SPRINT 1 testing phase**

a. Functionality test report:

b. Integration test results:

c. Performance test results: