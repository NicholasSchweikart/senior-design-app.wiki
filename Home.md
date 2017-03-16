# Welcome to the Gait-Pro Wiki!

## Introduction
This entire system has been designed for a [Michigan Technological University](http://www.mtu.edu/) Senior Design project. 

The goal is to reduce the time duration of walking aids progression for recovering patients of orthopedic surgery that is necessary to return to a normal, unassisted gait. Treatment for patients suffering with gait abnormalities today relies heavily upon visual assessment of gait by a medical specialist in-clinic, and a variety of physical therapy exercise regimens. As a result of infrequent physical therapy appointments in-clinic, the progressions of postoperative patients once discharged from the hospital relies heavily on unaccompanied patient practice and routine daily habits out of the clinic.

Our sponsor has identified that the issues of infrequent visual assessment and gait coaching in-clinic may be limiting the effectiveness of treating patients with gait abnormalities. Our Team will design a belt and ankle bracelet system to be worn and used by patients, unassisted, that can monitor the patient's walking gait.  The system will also provide automated corrective feedback and include data storage capabilities in order to encourage proper gait form and ultimately quicken the walking aide progression.

# System Overview
The Gait-Pro system is comprised of two main sub-systems: a back mounted Android device, and two Anklets attached to the ankles of the user. The Anklets transmit acceleration data back to the phone over a classic Bluetooth COM link. The phone then processes the data to detect gait anomalies. 

# Components
Below you will find the specific hardware used to build this system. 

## Anklets
The Anklets are comprised of a custom 3D printed housing, power switch, inertial motion unit, Li-Po battery pack, and a Bluetooth RXTX serial module. There specifics can be found at [Anklet GitHub](https://github.com/NicholasSchweikart/senior-design-anklet-software)

## Android Device
There are really no specifications as to what android device should be used for this system. Currently we use a One Plus 2, but any phone/device that has an internal Gyroscope and Bluetooth connectivity should suffice.

