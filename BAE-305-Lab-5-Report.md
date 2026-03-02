# Labratory Report for BAE 305 Lab 5

## Lab 5 Let's Switch: Transistors as Switches

BY: Gretchen Wahoff and Jasmyne Huynh
Date: 3/2/26

## Introduction
In this lab we learned about transistors and diodes and their function in an electric circuit. This was done by using an LED, a TIP 31C transistor, a potentiometer and a motor built in four different circuits. The goal of this lab was to learn how the transistors and switches function in different applications. 

Through out the lab we took voltage measurements across each resistor, diode, LED, transistor, and motor where applicable. After this we hand calculated the voltage drop and the current going through across each point. From this data, we compared our results and found how a transistor functions when in a circuit with a switch, motor, and potentiometer.

## Methods/ Tests

For part 1 the circuit built using Figure 3 of the lab manual can be shown in image 1.

![07640154-07ce-480a-9a76-5c422ca7575c](https://github.com/user-attachments/assets/67145dd0-9653-4e0d-8c58-8ce29e5d9bd5)

## Results
# Part 1 - LED Driving Circuits

For this part, we measured the values of our resistors using a digital multimeter (DMM). The results are in Table 1 below.

_Table 1: Resistor values measured with a DMM._

| Resistor (Nominal Value) (ohm) | Actual Value (ohm) | 
| :--- | ---: |
| 270 | 268.6 | 
| 1k | 0.980 | 
| 2.2 | 2.2 | 

After we measured the values of the resistors, we built our circuit following the schematic provided in the lab document. Our constructed circuit is shown in Figure () below. 

PUT IMAGE OF FIRST CIRCUIT HERE!!

_Figure (): Completed circuit with a green LED._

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

Following this calculation we also calcumated the current through the LED using this equation:

$$
I = V/R 
$$

Where the voltage is the calculated voltage drop across R1 and the resistance is the measured value of R1. 

The results for these calculations are shown in Table 4 below.

_Table 4: The current through the LED when the switch is off and on._


| Component | Current Through (switch off) (A)  | Current Through (switch on) (A) | 
| :--- |---| ---: |
| LED 1 (Green) | 7 micro | 0.01112 |

Once these measurements were taken, we added a Transistor to the circuit following Figure 4 in our given lab document. The completed circuit is shown in Figure () below. 

INSERT IMAGE OF CIRCUIT 2!!

_Figure () : Constructed circuit with Transistor added._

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

In the next part of this lab, we added a potentiometer following the circuit in the lab document provided. The fully constructed circuit is shown in Figure () below.

INSERT CIRCUIT # W/ POTENTIOMETER BELOW!!

_Figure (): Constructed circuit with potentiometer._


Once the potentiometer was built, we took measurements of the voltage at points T2, T3, T5 (V_CE), and T6(V_BE) at different brightness levels using the DMM. The results from this measurement are shown in Table 8 below. 

_Table 8: Measuring voltage when using potentiometer in a circuit with a Transistor and LED.

| Test Point | Voltage (Dim LED) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Bright LED) |
| :--- | --- | --- | ---: |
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

## Discussion


## Conclusion