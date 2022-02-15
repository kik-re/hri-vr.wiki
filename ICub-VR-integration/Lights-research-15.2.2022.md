Starting point:
- we have informations from Eva Weise - autho of the psychology experiment article - which say the used TP-Link LB130 smart bulbs


Research
TP-Link LB130
-  it looks like it is old model, so it is not available in most eshops, there are newer models available, for example [here](https://www.alza.sk/tp-link-tapo-l530e-smart-wifi-ziarovka-plnofarebna-balenie-2-ks-d6700758.htm) which is 2 pieces for 31€

- from their [github repo](https://github.com/thedancomplex/meka-ach/blob/master/light-look-test/light_ctrl.py) it looks like they connect smart bulbs to their net and control it via its IP addresses
| ip_left = "192.168.1.191"  |
|----------------------------|
| ip_right = "192.168.1.196" |
which i think is also possible from cpp

- [there is](https://github.com/briandorey/tp-link-LB130-Smart-Wi-Fi-Bulb) a python lib for controlling model they used, so it is possible to write scripts for turning light on and off in python and then call them from cpp using system()

- is smart bulb compatible with ubuntu ?


ARDUINO + LEDs


- my backup plan is to use arduino to control some type of lights, most basic is turn on and off led diodes, it is possible using serial comunication and python, like in 
[this tutorial](https://create.arduino.cc/projecthub/ansh2919/serial-communication-between-python-and-arduino-e7cce0)

- maybe there is similar lib for cpp

- i want to try this the following week, bcs i can use arduino and leds i already have...


UPDATE:

we can run python script from cpp like this:
```
#include <iostream>
#include<stdlib.h>
#include<string.h>
using namespace std;
int main() {
   char cmd[100];
   strcpy(cmd,"python3 hello.py");
   system(cmd);
   return 0;
}
```
