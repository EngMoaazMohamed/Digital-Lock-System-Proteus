# Digital Lock System

## State Diagram

![State Diagram](StateDiagram.png)

## Circuit Diagram

![Circuit Diagram](CircuitDiagram.png)

## Proteus Simulation

![Simulation](Simulation.jpeg)

## Project Description

This project implements a digital lock system designed and simulated using Proteus for the Digital Systems Analysis course.

The system is based on a Finite State Machine (FSM) architecture, where the correct password is represented by the last three digits of the university ID. State transitions and output logic are stored inside EPROM memory and generated using the state table designed during the project development process.

## System Operation

The user enters digits using the input switches. The entered values are encoded, processed by the FSM, and compared against the predefined password sequence.

The system tracks the user's progress through a series of states until either the correct password is entered or the maximum number of attempts is reached.

### User Input Indicators

Three LEDs (L1, L2, and L3) provide visual feedback during password entry.

- L1 turns ON after the first digit is entered.
- L2 turns ON after the second digit is entered.
- L3 turns ON after the third digit is entered.

These LEDs indicate the number of entered digits and help the user track the password entry process.

### Self-Loops on Inputs 0 and 7

Several states contain self-loops for inputs 0 and 7. This behavior is related to the pull-up resistor configuration used in the circuit and prevents unnecessary state transitions when the inputs remain in their default condition.

### Trial Management

The system provides two authentication attempts.

- Every user starts in Trial 1.
- If an incorrect password sequence is entered during Trial 1, the FSM transitions to Trial 2.
- If another incorrect password sequence is entered during Trial 2, the system enters the Alarm state and activates the buzzer.
- If the correct password is entered during either trial, the LOCK indicator turns ON and the system returns to the initial state.

This approach gives the user a second chance before triggering the alarm.

### Successful Authentication

When the correct password sequence is entered:

- The LOCK indicator turns ON.
- The alarm remains OFF.
- The system resets to its initial state.
- The user can start a new authentication cycle.

### Alarm State

If the user fails both authentication attempts, the system enters the Alarm state.

In this state:

- The buzzer is activated.
- Access is denied.
- The system remains in the alarm condition until reset.

## Main Components

### 74HC148 Priority Encoder

Converts switch inputs into binary values that can be processed by the digital system.

### 2732 EPROM

Stores the state transition table and output logic used by the FSM.

### 74HC374 Register

Stores the current state and feeds it back into the EPROM to determine the next state.

### 74HC138 Decoder

Used for state decoding and output generation.

### 7447 BCD-to-7-Segment Decoder

Drives the seven-segment display used to indicate the current trial status.

### Logic Gates

AND, OR, and NOT gates generate the required control signals for LEDs, LOCK indication, and ALARM activation.

## Features

- Finite State Machine (FSM) implementation
- Password verification system
- Two authentication attempts
- Alarm activation after consecutive failures
- LOCK indication on successful authentication
- User input progress indication using LEDs
- Seven-segment display integration
- EPROM-based state transition logic
- Complete Proteus simulation and testing

## Files Included

- DSA Project.pdsprj (Proteus Project)
- DigitalLock.hex (Generated HEX File)
- DigitalLock_StateTable.xlsx (State Table and Design Data)
- StateDiagram.png
- CircuitDiagram.png
- Simulation.png

## Author

Moaaz Mohamed

Computer Engineering Student
