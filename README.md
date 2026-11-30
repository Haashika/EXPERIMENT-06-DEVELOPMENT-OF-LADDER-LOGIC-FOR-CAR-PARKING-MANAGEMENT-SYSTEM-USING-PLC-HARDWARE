# EXPERIMENT-07-DEVELOPMENT-OF-LADDER-LOGIC-FOR-CAR-PARKING-MANAGEMENT-SYSTEM-USING-PLC-HARDWARE

### AIM

To develop and implement a Car Parking Management System using Delta
DVP-12SA2 PLC to count the number of vehicles entering and leaving a
parking area and indicate parking slot availability for a maximum
capacity of five vehicles.

### Hardware & Software Required:

  Component           Specification
  ------------------- -----------------------------------------------------
  PLC                 Delta DVP-12SA2 (SA2 Series)
  Programming Cable   Compatible USB to RS232 Programming Cable
  PLC Software        Delta ISPSoft
  Input Devices       Four Push Buttons (NO)
  Output Devices      Red LED Indicator and Green LED Indicator
  Power Supply        24V DC for I/O and PLC supply as per specifications
  Connecting Wires    Suitable connecting wires

### Theory:

A Car Parking Management System using PLC is designed to monitor the
number of vehicles entering and leaving a parking area.

The system uses push buttons to simulate vehicle entry and exit
operations. The PLC maintains the vehicle count using arithmetic
instructions.

-   When a vehicle enters, the vehicle count increases by one.
-   When a vehicle exits, the vehicle count decreases by one.
-   When the parking capacity reaches five vehicles, the Red LED turns
    ON.
-   When parking slots are available, the Green LED turns ON.
-   The system prevents the vehicle count from exceeding five or
    becoming negative.

An internal relay (M0) is used for system enable control, and a data
register (D0) stores the current number of vehicles.

### PLC Input/Output Assignment:

  PLC Address   Description
  ------------- --------------------------------
  X0            Start Push Button
  X1            Stop Push Button
  X2            Vehicle Entry Push Button
  X3            Vehicle Exit Push Button
  M0            Internal Relay / System Memory
  D0            Vehicle Count Register
  Y0            Red LED -- Parking Full
  Y1            Green LED -- Parking Available

### Parking Capacity:

Maximum parking capacity = 5 vehicles.

Initial vehicle count = 0.

### Arithmetic Instructions Used:

**1. ADD Instruction -- Vehicle Entry**

``` text
ADD D0 K1 D0
```

-   D0 = Current vehicle count
-   K1 = Increment value (1)
-   D0 = Updated vehicle count

Each valid vehicle entry increases the count by one.

**2. SUB Instruction -- Vehicle Exit**

``` text
SUB D0 K1 D0
```

-   D0 = Current vehicle count
-   K1 = Decrement value (1)
-   D0 = Updated vehicle count

Each valid vehicle exit decreases the count by one.

**3. Comparison Instructions**

-   D0 = K5: Detects full parking condition.
-   D0 \< K5: Detects available parking spaces.
-   D0 \< K5: Entry permission condition.
-   D0 \> K0: Exit permission condition.

### Wiring Diagram (Example):

  PLC Input/Output   Description
  ------------------ --------------------------------
  X0                 Start Push Button (NO)
  X1                 Stop Push Button (NO)
  X2                 Vehicle Entry Push Button (NO)
  X3                 Vehicle Exit Push Button (NO)
  Y0                 Red LED Indicator
  Y1                 Green LED Indicator

### Ladder Logic Description:

**Network 1 -- Start and Stop Control**

-   X0 is used as the Start push button.
-   X1 is used as the Stop push button.
-   M0 acts as the internal memory relay.
-   The latching arrangement maintains the system in the ON state after
    releasing the Start button.
-   Pressing Stop switches OFF the system.

**Network 2 -- Vehicle Entry Counting**

-   M0 enables the vehicle counting operation.
-   X2 detects vehicle entry.
-   ADD instruction increments the vehicle count by one.
-   Entry is permitted only when D0 is less than five.
-   Rising-edge detection ensures that each button press is counted only
    once.

**Network 3 -- Vehicle Exit Counting**

-   M0 enables the vehicle exit operation.
-   X3 detects vehicle exit.
-   SUB instruction decrements the vehicle count by one.
-   Exit is permitted only when D0 is greater than zero.
-   Rising-edge detection ensures that each button press is counted only
    once.

**Network 4 -- Parking Full Indication**

-   The PLC compares the vehicle count D0 with the preset capacity of
    five.
-   When D0 = 5, the Red LED (Y0) turns ON.
-   This indicates that all parking slots are occupied.

**Network 5 -- Parking Available Indication**

-   The PLC checks whether D0 is less than five.
-   When D0 \< 5, the Green LED (Y1) turns ON.
-   This indicates that parking spaces are available.

### Steps to Program in ISPSoft:

1.  Open ISPSoft and create a new project.
2.  Select PLC Model: Delta DVP-SA2.
3.  Open the ladder logic programming window.
4.  Create Network 1 using X0, X1 and internal relay M0 for Start/Stop
    control.
5.  Create Network 2 using the ADD instruction for vehicle entry
    counting.
6.  Create Network 3 using the SUB instruction for vehicle exit
    counting.
7.  Create Network 4 using a comparison instruction to activate the Red
    LED (Y0) when D0 = 5.
8.  Create Network 5 using a comparison instruction to activate the
    Green LED (Y1) when D0 \< 5.
9.  Add entry and exit interlocks to prevent the count from exceeding
    five or falling below zero.
10. Compile the ladder logic and check for errors.
11. Connect the PLC to the computer using the programming cable.
12. Download the program to the Delta DVP-12SA2 PLC.
13. Set the PLC to RUN mode.

### Procedure:

-   Connect the Start push button to X0 and Stop push button to X1.
-   Connect the Entry push button to X2 and Exit push button to X3.
-   Connect the Red LED to Y0 and Green LED to Y1.
-   Switch ON the PLC power supply.
-   Download the ladder program using ISPSoft.
-   Set the PLC to RUN mode.
-   Press the Start push button to enable the parking system.
-   Press the Entry push button to simulate vehicle entry.
-   Observe the vehicle count increasing by one for every entry.
-   Repeat the entry operation until the count reaches five.
-   Observe the Red LED turning ON when the parking area becomes full.
-   Press the Exit push button to simulate vehicle departure.
-   Observe the vehicle count decreasing by one.
-   Observe the Green LED turning ON when a parking slot becomes
    available.

### Observation Table:

Maximum parking capacity = 5 vehicles.

  -------------------------------------------------------------------------
  S.No.         Operation         Vehicle Count Red LED (Y0)  Green LED
                                           (D0)               (Y1)
  ------------- ------------- ----------------- ------------- -------------
  1             Initial                       0 OFF           ON
                Condition                                     

  2             First Vehicle                 1 OFF           ON
                Entry                                         

  3             Second                        2 OFF           ON
                Vehicle Entry                                 

  4             Third Vehicle                 3 OFF           ON
                Entry                                         

  5             Fourth                        4 OFF           ON
                Vehicle Entry                                 

  6             Fifth Vehicle                 5 ON            OFF
                Entry                                         

  7             One Vehicle                   4 OFF           ON
                Exit                                          

  8             Second                        3 OFF           ON
                Vehicle Exit                                  
  -------------------------------------------------------------------------

### HARDWARE SETUP

Connect the Delta DVP-12SA2 PLC with four push buttons and two LED
indicators. Use a 24V DC supply for the input and output connections,
following the PLC terminal specifications.

### LADDER LOGIC

The ladder logic consists of five networks:

-   Network 1 -- Start/Stop Latching.
-   Network 2 -- Vehicle Entry Counting using ADD instruction.
-   Network 3 -- Vehicle Exit Counting using SUB instruction.
-   Network 4 -- Parking Full Detection using comparison instruction.
-   Network 5 -- Parking Available Detection using comparison
    instruction.

### Conclusion:

The Car Parking Management System was successfully developed using Delta
DVP-12SA2 PLC. The system counted the number of vehicles entering and
leaving the parking area, indicated parking availability using Red and
Green LED indicators, and maintained the maximum parking capacity of
five vehicles.

### Implementation Notes:

-   Use rising-edge detection for X2 and X3 so that one push-button
    press produces only one count.
-   Permit vehicle entry only when D0 is less than 5.
-   Permit vehicle exit only when D0 is greater than 0.
-   Initialize D0 to zero before a new test, if the parking count is
    intended to start empty.
-   Decide whether the vehicle count should be retained or reset after a
    system stop or power cycle. For a real parking system, retaining the
    count is generally safer.
