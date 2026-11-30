# Load-test-on-single-phase-transformer
Determination of Transformer equivalent circuit from Open Circuit and Short Circuit Test.
# Aim
To determine the transformer equivalent circuit from open circuit and short circuit test.
# Introduction
The open circuit and short circuit tests are performed for determining the parameter of the transformer like their efficiency, voltage regulation, circuit constant etc. These tests are performed without the actual loading and because of this reason very less power is required for the test. The open circuit and the short circuit test gives a very accurate result as compared to the full load test.

Open Circuit Test
The purpose of the open-circuit test is to determine the no-load current and losses of the transformer because of which their no-load parameter is determined. This test is performed on the primary winding of the transformer. The wattmeter, ammeter, and the voltage are connected to their primary winding. The nominal rated voltage is supplied to their primary winding with the help of the ac source.
The secondary winding of the transformer is kept open and the voltmeter is connected to their terminal. This voltmeter measures the secondary induced voltage. As the secondary of the transformer is open, no-load current flows through the primary winding. The value of no-load current is very small as compared to the full rated current. The copper loss occurs only on the primary winding of the transformer because the secondary winding is open. The reading of the wattmeter only represents the core and iron losses. The core loss of the transformer is same for all types of loads.

<img width="508" height="184" alt="image" src="https://github.com/user-attachments/assets/b5f85d32-26ae-47f4-9961-007ec6469bf4" />

Fig. 1 Equivalent circuit diagram for open circuit test on transformer

Calculation of Open Circuit Test:
Let,

W0 – wattmeter reading
V1 – voltmeter reading
I0 – ammeter reading
Then the iron loss of the transformer Pi = W0 and

W0 = V1I0cosФ ............................(1)
The no-load power factor is

cosФ = W0/(V1I0)

Working component Iw is

Iw = W0/V0 ............................. (2)

Putting the value of W0 from the equation (1) in equation (2) you will get the value of working component as

Iw = I0cosФ

Magnetizing component is

Im = (I02 - Iw2)1/2

No load parameters are given below:

Equivalent exciting resistance is

R0 = V1/I1

Equivalent exciting reactance is

X0 = V1/Im

Short Circuit Test:
The short circuit test is performed for determining the below mention parameter of the transformer.

It determines the copper loss occurs on the full load. The copper loss is used for finding the efficiency of the transformer.
The equivalent resistance, impedance, and leakage reactance are known by the short circuit test.
The short circuit test is performed on the secondary or high voltage winding of the transformer. The measuring instrument like wattmeter, voltmeter, and ammeter are connected to the high voltage winding of the transformer. Their primary winding is short circuited by the help of thick strip or ammeter which is connected to their terminal. The low voltage source is connected across the secondary winding because of which the full load current flows from both the secondary and the primary winding of the transformer. The full load current is measured by the ammeter connected across their secondary winding.

The low voltage source is applied across the secondary winding which is approximately 5 to 10% of the normal rated voltage. The flux is set up in the core of the transformer. The magnitude of the flux is small as compared to the normal flux. The iron loss of the transformer depends on the flux. It is less occur in the short circuit test because of the low value of flux. The reading of the wattmeter only determines the copper loss occur on their windings. The voltmeter measures the voltage applied to their high voltage winding. The secondary current induces in the transformer because of the applied voltage.

<img width="413" height="193" alt="image" src="https://github.com/user-attachments/assets/14033eec-3a4d-4470-bd7d-9f858e83c7b3" />

Fig. 2 Equivalent circuit diagram for short circuit test on transformer
Calculation of Short Circuit Test:
Let,

Wc – Wattmeter reading
Vsc – Voltmeter reading
Isc – Ammeter reading

Then the full load copper loss of the transformer is given by

Pc = [Ifl/Isc]2.Wc

Isc2.Rs = Wc

Equivalent resistance referred to secondary side is

Rs = Wc.Isc2

Equivalent impedance referred to the secondary side is given by

Zs = Vsc/Isc

The Equivalent reactance referred to the secondary side is given by

Xs = [Zs2 - Rs2]1/2
# PROCEDURE
# STEP 1: 
Make the proper connection by clicking the node as instructed below. If the wire is wrongly connected, Click on the node number to detach the wire.


<img width="572" height="383" alt="image" src="https://github.com/user-attachments/assets/97e11dd1-cbc4-4464-b626-c6a16ff695a2" />


# STEP 2: 
Click on "Check Connection" button for checking the connections.

If connection is correct, an alert appears. Click ok.
Now, go to step 4.
If connection is wrong, an alert appears. Click ok.
Now, go to step 3.

# STEP 3: 
Check the connection and either detach the incorrect wire connection or Click on "Reset" button and start from step 1.

# STEP 4: 
Switch on the MCB.

# STEP 5: 
Click on the Autotransformer knob.

# STEP 6: 
Click on "Add to Table" button to add the readings to the observation table.

# STEP 7: 
Click on "Short Circuit Test" button to perform the SC Test.

# STEP 8: 
Make the proper connection by clicking the node as instructed below. If the wire is wrongly connected, Click on the node number to detach the wire.


<img width="566" height="386" alt="image" src="https://github.com/user-attachments/assets/9095d928-9437-49fb-b5a8-30b96e4e1898" />



# STEP 9: 
Repeat steps 2 to 6.

# STEP 10: 
Click on "Submit" button to get an equivalent circuit diagram of transformer.

# STEP 11: 
Click on "Print" button to print the webpage.
# RESULT
