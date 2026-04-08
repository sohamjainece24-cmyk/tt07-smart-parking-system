# Smart Parking System (FSM-Based) — Tiny Tapeout Project

## Overview
This project implements a Finite State Machine (FSM)-based Smart Parking Control System in Verilog, designed for Tiny Tapeout chip fabrication. The system manages vehicle entry and exit, monitors parking capacity, and controls gate operations using sensor inputs and card validation.

## Features
- FSM-based control logic with one-hot state encoding
- Automatic vehicle entry and exit handling
- Parking slot management with occupancy tracking
- Full and empty lot detection
- Gate control with timed opening mechanism
- LED indicators for system status (green/red)
- Buzzer alert for invalid entry or full capacity
- Display enable and slot count output support

## Inputs (ui_in)
- `ui_in[0]` : Car entry sensor
- `ui_in[1]` : Car exit sensor
- `ui_in[2]` : Card validation signal
- `ui_in[3]` : Reset (active-low)
- `ui_in[7:4]` : Unused

## Outputs (uo_out)
- `uo_out[0]` : Entry gate control
- `uo_out[1]` : Exit gate control
- `uo_out[2]` : Parking full indicator
- `uo_out[3]` : Parking empty indicator
- `uo_out[4]` : Green LED (entry allowed)
- `uo_out[5]` : Red LED (entry denied)
- `uo_out[6]` : Buzzer alert
- `uo_out[7]` : Display enable

## Bidirectional IO (uio)
- Lower 4 bits used to output current occupied slot count

## Design Details
- FSM states: IDLE, ENTRY_CHECK, ENTRY_OPEN, EXIT_OPEN, FULL_ALERT
- One-hot encoding used for reliability
- Configurable parking capacity (default: 8 slots)
- Gate open duration controlled by internal timer
- Moore-type output logic (outputs depend only on state)

## Applications
- Smart parking systems
- Automated toll gates
- Access control systems

## Target Platform
Tiny Tapeout ASIC implementation

## Author
Exploration Lab Project
