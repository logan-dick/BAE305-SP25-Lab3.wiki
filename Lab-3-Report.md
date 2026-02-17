# For Good Measure: Basic Circuits  

**By:** Lindsay Hall and Logan Dick  

**Date Submitted:** 2/16/2025  

---

## Introduction  

The goal of the lab is to familiarize ourselves with soldering and the basic principles of series and parallel circuitry. In the lab, our tasks were to solder the circuit to a protoboard, analyze a series circuit, and more heavily analyze a parallel circuit. After the completion of the lab, our understanding of soldering, dealing with errors, and navigating the use of equipment to analyze a circuit in a variety of ways was much improved.  

---

## Methods/Tests  

**Test Equipment:** DC Power Supply (DCPS), Digital Multimeter (DMM), soldering station, solder protoboard, breadboard, and resistors with the following values: 1kΩ, 2.2 kΩ, 2.2 kΩ, 5.1 kΩ, 4.7 kΩ, 6.8 kΩ, 15 kΩ, 220 kΩ  


<img alt="SolderingStation" src="https://github.com/user-attachments/assets/45239204-cd42-4106-b1e3-a334d971d791" />

*Figure 1. Soldering Station*


### Part 1: Series Circuit (Soldered)  

First, we verified all the resistor values using a DMM in resistance mode. Using 3 resistors (R1 = 1 kΩ, R2 = 2.2 kΩ, R3 = 5.1 kΩ) we created a series circuit by soldering the resistors onto a protoboard (Figure 2) following the schematic given in the lab manual (Figure 3). Two wires were soldered to the circuit to connect to the DCPS (Figure 4).  


<img alt="BoardBeingSoldered" src="https://github.com/user-attachments/assets/4219dd69-af4e-4c29-8c0d-c19f5de4b75f" />

*Figure 2. Soldering Resistors and Wires to the Protoboard*


<img alt="GivenSeriesSchematicLab3" src="https://github.com/user-attachments/assets/26ad1ce4-191e-400b-ab25-4e47eeeb5bc1" />

*Figure 3. Series Circuit Schematic Given in Lab 3 Manual*


<img alt="SolderedBoard" src="https://github.com/user-attachments/assets/ccda2dbe-f74f-4226-958c-328489788d12" />

*Figure 4. Finished Product of Series Circuit Soldered to the Protoboard*


The DCPS was set to 10V DC. The voltage drops across each resistor measured using the DMM in voltage mode. The total circuit current was then measured by placing the DMM in series with the circuit in current mode.  

### Part 2: Parallel Circuit (Breadboard)  


<img alt="ParallelCircuitSchematicLab3DC" src="https://github.com/user-attachments/assets/126b514a-7bda-41f1-b235-94d53e6a3831" />

*Figure 5. Parallel Circuit Schematic Given in Lab 3 Manual*


<img alt="BreadboardWParallelCircuit" src="https://github.com/user-attachments/assets/466d47ff-1fae-448e-b8f2-5dbfaa3baa85" />

*Figure 6. Constructed Parallel Circuit on Breadboard*


By following the schematic given in the lab manual (Figure 5), we used 5 resistors (R1 = 4.7 kΩ, R2 = 6.8 kΩ, R3 = 15 kΩ, R4 = 220 kΩ, R5=RL = 2.2 kΩ) to create a parallel circuit on the prototyping breadboard (Figure 6). The DCPS was set to 12V DC and confirmed to be within 0.1V of the target value.  

We measured the current through each branch (I1, I2/3, I4, and I5/IL) using the DMM in current mode. We then measured the voltage drops across each resistor in voltage mode and compared to the calculated values using Ohms law.  

### Thevenin And Norton Equivalent  

R5 was removed to expose the load terminals. The DMM was placed across the open terminals in DC voltage mode to measure VTH. The DMM was then switched to DC current mode and connected directly across the same terminals to measure the short-circuit current IN. Finally, the DC power supply was disconnected, the source was replaced with a wire, and the DMM in ohms mode was used across the load terminals to measure RTH.  

---

## Results  


<img alt="Table1" src="https://github.com/user-attachments/assets/822bb2d7-e5f6-48f5-b18a-9eb35fed65c3" />

*Table 1. Verification of Resistor Values using a DMM*

The equivalent resistance of the series circuit was expected to be 8.3 kOhms and ended up being measured at 8.41 kOhms. 

<img alt="Table2" src="https://github.com/user-attachments/assets/38a999b8-14b6-4288-a2a3-3bc05c0749d8" />

*Table 2. Voltage Drop Measured Across Each Resistor in the Series Circuit Using a DMM*
The equivalent current measured for the circuit was 1.22 mA.

<img alt="Table3" src="https://github.com/user-attachments/assets/d84a18ca-0793-409d-b3d0-3fb4f2cd6d1f" />

*Table 3. Current Measured Through all Resistors in the Circuit*

<img alt="Table4" src="https://github.com/user-attachments/assets/8d3f4d96-9079-4f7f-8cb2-f727069fe969" />

*Table 4. Measured and Calculated Voltage Drops for all Resistors in the Circuit*

<img alt="Table5" src="https://github.com/user-attachments/assets/b06ffeac-d863-4828-913c-26d64c87cf7e" />

*Table 5. Measured and Calculated Thevenin Voltage, Norton Current, and Equivalent Resistance*

---

## Discussion  

### Discussion Question 1: Are the measured currents in agreement with Kirchhoff’s Current Law?  

No, our measured currents are not in agreement with KCL. To figure this out, we can look at one node and apply KCL to it. For the node directly after R1, I1 is going in, and all the other currents are going out. Because of this I1 must equal I2/3 + I4 + I5. However, the difference between the in and out current at that node is 1.56365 A. This is much too large to fall within the error allowed for KCL, as this value is supposed to be very close to 0. This large discrepancy is likely due to measurement error from incorrect placement of leads from the DMM or incorrect settings on the DCPS.  

### Discussion Question 2: Compare the measured values and the calculated values. Are these in agreement with Kirchhoff’s Voltage Law?  

Yes, our measured values generally align with KVL. If we look at the outside loop for the whole circuit, the resistors we pass through are R1 and R5, as well as the voltage source. The voltages found for those were 8.6 V and 3.38 V respectively. Following KVL, the voltage in should equal V1 + V5. Since Vin is 12 V and V1 + V5 is 11.98, the voltages are within reasonable error to be in agreement with KVL.  

### Discussion Question 3: Calculate the power delivered by the power supply and the power dissipated by every resistor. Is the power delivered by the power supply equal to the total power dissipated?  

Using P = IV, the power delivered by the power supply is 11.98*0.00175 = 20.97 mW. Using P = IV for each resistor using the values in the tables above, P1 = 15.05 mW, P2/3 = 0.388 mW, P4 = 0.0163 mW, and P5 = 0.00524 mW, for a total of 15.46 mW. For our measurements and calculations, the power delivered by the power supply is not equal to the total power dissipated. This is likely due to similar errors that affected the agreement with KCL as well.  

### Discussion Question 4: Using circuit analysis, calculate RTH, IN, and VTH, and compare them with the measured values. Are the calculated values in agreement with the measured values?  

As seen in the final table above, the Thevenin voltage as calculated compared to measured was similar. However, the Norton current and equivalent resistance values were staggeringly different when comparing calculated to measured values. Due to such a large difference and the chronological order of steps completed, it is safe to assume that an error was made in wiring the disconnected end of R1 to the disconnected ends of R3 and R4.  

---

## Conclusion  

Through this lab on basic circuits, we learned how to safely solder a circuit to a protoboard, as well as how to analyze that circuit using basic circuitry principles and rules. Included in this analysis was measuring voltage drops, resistances, currents throughout the circuit, Thevenin voltage, Norton current, equivalent resistance, Kirchoff’s Voltage/Current Law and calculation methods for all the above. We learned about the possible errors that can affect the observed validity of many circuitry laws. These laws and principles stay consistent, and issues in measuring, analyzing, or building a circuit are the main causes for any significant errors in the results. For our circuit, errors arose in most of our comparisons from measurement to calculations. From the discussion, it was found that the most accurate parts of our comparative analysis were the Thevenin voltage and KVL sections. Overall, this lab covered a large variety of the basics involved in analyzing circuits to determine their validity within the laws of circuitry.  
