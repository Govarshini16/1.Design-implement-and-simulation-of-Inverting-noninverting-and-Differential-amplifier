# 1.Design-implement-and-simulation-of-Inverting-noninverting-and-Differential-amplifier

**AIM:**
To design , implement and simulate  an inverting, non- inverting and differential amplifiers

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Function Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K	2
7.	Connecting wires and probes	As required	
8.  LT SPICE software

**THEORY:**
Op-amp in open-loop configuration has a very few application because of its enormous open-loop gain. Controlled gain can be can be achieved by taking a part of output signal to the input with the help of feedback. This is called as Closed- Loop Configuration. The three basic types of closed-loop amplifier configuration are:
1.	Inverting amplifier.
2.	Non-inverting amplifier.
3.	Differential amplifier.
The entire configuration can be operated with either AC or DC input.

**INVERTING AMPLIFIER:**
This is the most widely used op-amp. Here, the output voltage Vo is feedback to the inverting input terminal through the Rf – R1 network. The negative sign in gain indicates the phase shift of 180ο.
The circuit closed-loop voltage gain is Avcl= -RF / R1

**NON - INVERTING AMPLIFIER:**
If signal is applied to the non-inverting input terminal of op-amp without inverting the input signal such a circuit is called non-inverting amplifier. Here the output is feedback to the inverting input terminal. The phase shift of input signal does not occur in non-inverting terminal.
The circuit closed-loop voltage gain is ACL = 1 + ( RF / R1)

**DIFFERENTIAL AMPLIFIER**
A circuit that amplifies that amplifies the difference between two input signals is called as differential amplifier. It is useful in instrumentation amplifier. If the two input signals are the same, the output should be zero. Differential amplifier with a single op-amp has the exact gain of an inverting amplifier and it is given as
𝐴	= 	𝑉𝑜/(V2-V1) = −𝑅𝑓/R1

**DESIGN:**

**Inverting amplifier:**
    Gain is     A = -Rf/R1
        Take  A = 10
        Rf =10 R1
        Choose R1 = 1kΩ, Rf=10kΩ
        
**Non inverting amplifier:**
    Gain is    A = 1+ Rf/R1
      Take A = 2
      Rf = R1
      Choose Rf = 10kΩ, R1=10kΩ
      
**Differential amplifier**
  Gain is 𝐴=	𝑉𝑜/(𝑉1− V2)= − 𝑅𝑓/𝑅1
Take  A = 10
 Rf =10 R1
Choose R1 = 1kΩ, Rf=10kΩ

**PROCEDURE:**
**Inverting and Non-inverting amplifier:**
1.	Select R1 as a constant value and choose a value of Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Apply the constant amplitude input voltage to the circuit.
4.	Measure the output voltage amplitude for different value of V1 from DSO.
5.	Calculate the practical Voltage for different value of V1& compare it with theoretical output.
6.	Practical gain & theoretical voltage should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
   
** Differential amplifier:**
1.	Select the value of R1, R2, R3 & Rf such that R1=R2 and R3=Rf.
2.	Connect the circuit as per as the circuit diagram.
3.	Provide constant input voltage Vin1 to Non-inverting terminal of op-amp through R1 & constant input voltage Vin2 to inverting terminal of op-amp through R2.
4.	Measure the output voltage using DSO.
5.	Calculate the theoretical Vo and compare it with practical Vo.
6.	Practical output & theoretical calculation should be approximately equal.
7.	Plot the graph of the input wave versus output wave for any one practical case.
 
**PIN DIAGRAM:**
<img width="1600" height="1200" alt="70868" src="https://github.com/user-attachments/assets/cc35f116-0a7d-4394-8ef4-eb22d9db5b21" />

**INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="1200" alt="70866" src="https://github.com/user-attachments/assets/e9b2c07f-38eb-4939-b016-411f28e36830" />



  **MODEL GRAPH:**
<img width="1600" height="1080" alt="70867" src="https://github.com/user-attachments/assets/9f66241d-05db-42f6-b18a-fe74172c387c" />


**TABULATION:**
<img width="1570" height="496" alt="TAB 1" src="https://github.com/user-attachments/assets/dbcbca3f-ab0a-4615-9971-7b494163f89d" />


**MODEL CALCULATION:**
<img width="1583" height="494" alt="70885" src="https://github.com/user-attachments/assets/1b009dfb-1fc3-4b36-9461-37eaf9344f60" />

**GRAPH**
<img width="1200" height="1600" alt="70875" src="https://github.com/user-attachments/assets/95930f22-8a92-44ad-9ed8-ca353783a71c" />

**NON INVERTING AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="1200" alt="70869" src="https://github.com/user-attachments/assets/fcb4218b-8acc-4fb7-a08e-75fc9aff6f5d" />


  **MODEL GRAPH:**
<img width="1599" height="1112" alt="70870" src="https://github.com/user-attachments/assets/526dd5e7-2356-4f61-93a6-c23f86c4d5f8" />


**TABULATION:**
<img width="1599" height="686" alt="TAB" src="https://github.com/user-attachments/assets/fba94aa8-d883-40ea-8817-c0ed3241ad01" />

**MODEL CALCULATION**
<img width="1582" height="442" alt="70886" src="https://github.com/user-attachments/assets/4df845ac-86ec-446c-857f-d92e7fb785c0" />

**GRAPH**  
<img width="1200" height="1600" alt="70874" src="https://github.com/user-attachments/assets/72fe47d8-ec8e-452d-877d-08f4dc84a543" />

  **DIFFERENTIAL AMPLIFIER:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="1200" alt="70871" src="https://github.com/user-attachments/assets/a8e1f9f4-bcc3-4461-9a4c-567821258695" />


  **MODEL GRAPH:**
<img width="1600" height="1200" alt="70872" src="https://github.com/user-attachments/assets/db3093c3-bd97-4b5f-9b2a-3b2c975a0411" />


  **TABULATION:**
<img width="1600" height="506" alt="TAB" src="https://github.com/user-attachments/assets/6be4d444-6b1c-42df-9b97-8f793e9e6088" />

  **MODEL CALCULATION**
<img width="1599" height="531" alt="70887" src="https://github.com/user-attachments/assets/849e5fcc-c640-42a4-8b0b-0834754872d5" />

  **GRAPH**
<img width="1200" height="1600" alt="70873" src="https://github.com/user-attachments/assets/cba730b6-78a0-4e1c-86ce-0cec9083e966" />

**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
  Inverting amplifier
  
  <img width="537" height="436" alt="image" src="https://github.com/user-attachments/assets/d4cf97d9-0571-4b40-a05d-e03cdd494675" />


Non inverting amplifier
<img width="555" height="562" alt="image" src="https://github.com/user-attachments/assets/ea3d7e1a-04fe-47e6-901f-efc4f482ed3d" />



Differential amplifier
<img width="537" height="357" alt="image" src="https://github.com/user-attachments/assets/104d93db-f273-494b-ba1a-d9d3b86375e3" />

**RESULT:**
Thus the Inverting, Non-Inverting and Differential Amplifiers are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 






