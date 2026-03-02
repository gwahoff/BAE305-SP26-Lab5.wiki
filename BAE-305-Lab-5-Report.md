# Labratory Report for BAE 305 Lab 5

## Lab 5 Let's Switch: Transistors as Switches

BY: Gretchen Wahoff and Jasmyne Huynh
Date: 3/2/26

## Introduction
In this lab we learned about transistors and diodes and their function in an electric circuit. This was done by using an LED, a TIP 31C transistor, a potentiometer and a motor built in four different circuits. The goal of this lab was to learn how the transistors and switches function in different applications. 

Through out the lab we took voltage measurements across each resistor, diode, LED, transistor, and motor where applicable. After this we hand calculated the voltage drop and the current going through across each point. From this data, we compared our results and found how a transistor functions when in a circuit with a switch, motor, and potentiometer. 

## Methods/ Tests

To begin, three resistors were given and the actual value of each was recorded in Table 1. 

For part 1 the circuit built using Figure 3 of the lab manual and the constructed circuit can be seen in Image 1 in Results. The ground (black probe) of the multimeter was connected to a wire attached to the negative terminal of the breadboard. Then with the switch on and with the switch off the voltage was read across different test points, all shown in the Figure 3 of the lab manual. Using the voltages measured, the voltage across different components were able to be calculated by taking the difference in voltage at their surrounding test points. Next, current was calculated through a green LED with the switch on and the switch off. This was done using Ohms Law and knowing the current through resistor 1 would be the same as the current though the LED since components in series will have the same current. Results for Part 1 can be seen in Tables 2, 3, and 4.

For example, the voltage across R1 might be calculated using the following formula:

$$
R_1 = T_1 - T_2
$$

Next, a transistor was added to the circuit. The schematic for this circuit can be seen in Figure 4 of the lab manual and the constructed circuit can be seen in Image 2 in Results. A similar process was followed with this circuit as followed for the first circuit. Voltages were measured across different test points, shown in Figure 4 of the lab manual. Then, voltages and current across components were calculated. Calculating voltages across components followed the same procedure of taking the difference between its surrounding test points. Current of the green LED was calculated the same was as circuit one. Current through resistor 2 was calculated using Ohms Law, we now knew the voltage across the resistor and the actual resistance. Voltage and current were measured and calculated with both the switch on and the switch off. 

Next, a potentiometer was added to the circuit. The schematic for this circuit can be seen in Figure 5 of the lab manual and the constructed circuit can be seen in Image 3 in Results. The potentiometer is able to increase or decrease the amount of resistance going through to the LED. Using this knowledge, the LED was able vary in brightness. For the data collected with this circuit, we took data with the LED as dim as possible, slightly brighter for Midpoint 1, slightly dimmer than the brightest possible for Midpoint 2, and as bright as possible. Similarly to the first two circuits, voltage was measured across different test points, seen in Figure 5 of the Lab Manual. Voltages across different components were calculated following the same procedure using surrounding test points. Lastly, currents were calculated for the LED, resistor 2, then using those to calculate gain. The same principles follow from the second circuit as to how current was calculated. Gain was calculated calling the LED to be Ic and resistor 2 to be Ib. 

For part 2 of the lab a motor was then connected to the circuit. The schematic for this circuit can be seen in Figure 6 of the lab manual and the constructed circuit can be seen in Image 4 in Results. Similar to the test points for the LED, the motor had test points of as slow as possible, slightly faster for Midpoint 1, slightly slower than as fast as possible for Midpoint 2, and as fast as possible. The speed was similarly controlled using the potentiometer. Voltage was again measured at test points, shown in Figure 6 of the Lab Manual. Again, using surrounding test points, voltage was calculated at different components. Then current was calculated through the motor and resistor 2. Although the motor appears to be in parallel since there is the diode, current cannot pass through the "other side," so current though the motor can be calculated as if it was in series with resistor 1. Gain was calculated calling the motor to be Ic and resistor 2 to be Ib. 

## Results
# Part 1 - LED Driving Circuits

For this part, we measured the values of our resistors using a digital multimeter (DMM). The results are in Table 1 below.

_Table 1: Resistor values measured with a DMM._

| Resistor (Nominal Value) (ohm) | Actual Value (ohm) | 
| :--- | ---: |
| 270 | 268.6 | 
| 1k | 0.980 | 
| 2.2 | 2.2 | 

After we measured the values of the resistors, we built our circuit following the schematic provided in the lab document. Our constructed circuit is shown in Image 1 below. 

![07640154-07ce-480a-9a76-5c422ca7575c](https://github.com/user-attachments/assets/67145dd0-9653-4e0d-8c58-8ce29e5d9bd5)

_Image 1. Completed circuit with a green LED._

Using the DMM, we measured the voltages with the switch off and on at points T1, T2, T3, and T4 corresponding with the lab document. These values were recorded in Table 2 below. 


_Table 2: Measured voltage with switch off and on._

| Test Point | Measured Voltage (switch off) (V) | Measured Voltage (switch on) (V) | 
| :--- |---| ---: |
| T1 |  5.002 | 4.996 |
| T2 | 5.000 | 2.019 |
| T3 | 3.495 | 0.001 |
| T4 | 0 | 0 |

Using the values in the table above we calculated the voltage across R1, LED1 , and S1 when the switch is off and on. This voltage was calculated using the measured voltage at the test points and these equations: 

$$
R_1 = T_1 - T_2
$$

$$
LED_1 = T_2 - T_3
$$

$$
S_1 = T_3 - T_4
$$

The results are displayed in Table 3 below.

_Table 3: Calculating the Voltage across._

| Component | Voltage Across (switch off) (V) | Voltage Across (switch on) (V) | 
| :--- |---| ---: |
| R1 |  0.002 | 2.997 |
| LED 1 (Green) | 1.505 | 2.018 |
| S1 | 3.495 | 0.001 |

Following this calculation we also calculated the current through the LED using this equation:

$$
I = V/R 
$$

Where the voltage is the calculated voltage drop across R1 and the resistance is the measured value of R1. 

The results for these calculations are shown in Table 4 below.

_Table 4: The current through the LED when the switch is off and on._


| Component | Current Through (switch off) (A)  | Current Through (switch on) (A) | 
| :--- |---| ---: |
| LED 1 (Green) | 7 micro | 0.01112 |

Once these measurements were taken, we added a Transistor to the circuit following Figure 4 in our given lab document. The completed circuit is shown in Image 2 below. 

![da7acea5-9186-4eda-a453-77f2c520588f](https://github.com/user-attachments/assets/a0a5f560-83d9-46cf-b820-e52e19c63627)

_Image 2. Constructed circuit with Transistor added._

With the transistor connected in the circuit, we then measured the voltage at test points T1, T2, T3, T4, T5, T6, and T7, following the points shown in the lab document. The results of this measurement are shown in Table 5 below.

_Table 5: Measured voltage on a circuit with an LED connected through a transistor.

| Test Point | Measured Voltage (switch off) (V) | Measured Voltage (switch on) (V) | 
| :--- |---| ---: |
| T1 |  4.990 | 4.986 |
| T2 | 4.988 | 2.029 |
| T3 (Vce) | 3.489 | 0.014 |
| T4 | 0 | 0 |
| T5 (Vbe) | 0 | 0.684 |
| T6 | 0 | 4.986 |
| T7 | 4.987 | 4.986 |

Once the voltage was measured, then the voltage drop across R1, LED 1, R2, and S1 were calculated using the following equations:

$$
R_1 = T_1 - T_2
$$

$$
LED_1 = T_2 - T_3
$$

$$ 
R_2 = T_5 - T_6
$$

$$
S_1 = T_7 - T_6
$$

The results of this calculation are shown in Table 6 below.

_Table 6: Voltage drop across component calculation._

| Component | Voltage Across (switch off) (V) | Voltage Across (switch on) (V) | 
| :--- |---| ---: |
| R1 |  0.002 | 2.957 |
| LED 1 (Green) | 1.509 | 2.015 |
| R2 | 0 | 4.302 |
| S1 | 4.987 | 0 |

Then we calculated the current through the LED and R2 with the switch off and on following this equation:

$$
I = V/R
$$

For the LED the voltage was the calculated voltage for R1 and the resistance was the measured resistance of R1. For R2, the voltage was the voltage across R2 and the resistance of R2. The results are displayed in Table 7 below.

_Table 7: The calculated current._

| Component | Current Through (switch off) (A)  | Current Through (switch on) (A) | 
| :--- |---| ---: |
| LED 1 (Green) | 7.45 micro | 0.011 |
| R2 | 0A | 4.390 A |

In the next part of this lab, we added a potentiometer following the circuit in the lab document provided. The fully constructed circuit is shown in Image 3 below.

![dba18489-2701-4162-a779-56b4b667acac](https://github.com/user-attachments/assets/3aca2ff1-7e8e-4f56-ae10-c947f5b20dee)

_Image 3: Constructed circuit with potentiometer._


Once the potentiometer was built, we took measurements of the voltage at points T2, T3, T5 (V_CE), and T6(V_BE) at different brightness levels using the DMM. The results from this measurement are shown in Table 8 below. 

_Table 8: Measuring voltage when using potentiometer in a circuit with a Transistor and LED._

| Test Point | Voltage (Dim LED) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Bright LED) |
| :--- | --- | --- | --- | ---: |
| T2 | 4.672  | 4.341 | 3.657 | 2.029 |
| T3 (V_CE) | 2.781 | 2.413 | 1.693 | 0.014 |
| T5 (V_BE)  | 0.553 | 0.571 | 0.590 | 0.677 |
| T6 | 0.566 | 0.597 | 0.639 | 0.609 |

The results of this table show how the voltage changes when the LED changes brightness.

With the results above, the voltage across R1, LED1, and R2 were calculated using these equations:

$$
R_1 = T_1 - T_2
$$

$$
LED_1 = T_2 - T_3
$$

$$
R_2 = T_5 - T_6
$$

The results of these calculations are shown in Table 9 below. 

_Table 9: Calculated voltage across an LED._

| Component | Voltage Across (Dim LED) (V) | Voltage Across (Midpoint 1) (V) | Voltage Across (Midpoint 2) (V) | Voltage Across (Bright LED) (V) | 
| :--- |---|---| ---: |
| R1 |  0.317 | 0.647 | 1.331 | 2.881 |
| LED 1 (Green) | 1.891 | 1.928 | 1.964 | 2.015 |
| R2 | 0.033 | 0.026 | 0.049 | 0.068 |

Then we calculated the current through R2 and the Gain using the following equations: 

$$
I = V/R
$$

V is the calculated voltage drop and R is the measured voltage of the resistor.

$$
Gain = Ic/Ib
$$
Ic is the current of the LED and Ib is the measured resistance of the resistor.

The results of this calculation are in table 10 below.

_Table 10: Current calculations for an LED with varying brightness._

| Component | Voltage Across (Dim LED) (mA) | Voltage Across (Midpoint 1) (mA) | Voltage Across (Midpoint 2) (mA) | Voltage Across (Bright LED) (mA) | 
| :--- |---|---| --- | ---: |
| LED 1 (Green) | 7.04 | 7.178 | 7.312 | 7.5 |
| R2 | 33.67 | 26.53 | 50.00 | 69.39 |
| Gain (Ic/Ib) (Unitless) | 0.209 | 0.271 | 0.146 | 0.108 |

Finally, we attached a motor to our circuit following Figure 6 in the lab document. The constructed circuit is shown in Image 4 below. 

![5a489764-5245-4e13-871e-733939a8fd77](https://github.com/user-attachments/assets/46d2125f-9da1-45d6-b271-6dc3f354b5e7)

_Image 4. Constructed circuit with Motor added._



## Discussion

During part 1 of the lab, current through the LED does not change between circuits 1 and 2 because the resistance and voltage prior to the LED doe not change. 

On circuit 2, the voltage drop across the transistor when the LED is on is 0.684V. This value is a about half of the saturation value of 1.2V, but is much larger than the voltage drop of 0.001V across the switch in circuit 1. Since the voltage is significantly less than the saturation value, we assume the transistor is not operating in the saturation region. If the voltage drop were closer to 1, we would think it is safer to assume in the saturation region.

During part 2 of the lab the voltage drop across the transistor in the fastest setting is calculated to be 0.701V. This is slightly higher than the circuit that drove the LED, but it stays consistent to be about the assumed 0.7V. The current going through the motor was calculated to be 70.9mA. Compared to the LED, the motor has a lot more current going through it. The LED consistently had about 10mA going through it. If a switch can handle 200mA and 30V, considering is about 3x more than the current going through the motor, it should be safe to directly connect them.

## Conclusion