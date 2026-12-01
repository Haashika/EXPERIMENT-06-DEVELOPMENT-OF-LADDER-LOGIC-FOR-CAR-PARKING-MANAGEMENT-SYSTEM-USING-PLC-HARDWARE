# EXPERIMENT-05-DEVELOPMENT-OF-LADDER-LOGIC-FOR-CAR-PARKING-MANAGEMENT-SYSTEM-USING-PLC-HARDWARE

### AIM

To develop and implement a Car Parking Management System using Delta
DVP-12SA2 PLC to count the number of vehicles entering and leaving a
parking area and indicate parking slot availability for a maximum
capacity of five vehicles.

### Software Required:

 PLC Software        Delta ISPSoft
 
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

### Parking Capacity:

Maximum parking capacity = 5 vehicles.

Initial vehicle count = 0.

### Arithmetic Instructions Used:

D0 = Updated vehicle count

Each valid vehicle entry increases the count by one.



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

### LADDER LOGIC

The ladder logic consists of five networks:

-   Network 1 -- Start/Stop Latching.
-   Network 2 -- Vehicle Entry Counting using ADD instruction.
-   Network 3 -- Vehicle Exit Counting using SUB instruction.
-   Network 4 -- Parking Full Detection using comparison instruction.
-   Network 5 -- Parking Available Detection using comparison
    instruction.

### Simulations:
<img width="1190" height="807" alt="image" src="https://github.com/user-attachments/assets/ce79dcf1-dd91-4e01-9325-a916109da75b" />

<img width="1252" height="526" alt="image" src="https://github.com/user-attachments/assets/d782e08f-29e4-4eaa-af5e-ad6b380b3fcd" />

### Result:

The Car Parking Management System was successfully implemented using Delta ISPsoft


