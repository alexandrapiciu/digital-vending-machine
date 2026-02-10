# Digital Vending Machine Controller (Logisim)

## Project Overview
A digital vending machine controller designed and simulated in Logisim, using combinational and sequential logic to manage product selection, payment processing, and inventory tracking.

## Features
- Accepts RON1 and RON5 currency inputs
- Allows selection of 4 products
- Checks balance and stock before purchase
- Updates balance and inventory automatically
- Displays price, balance, and stock using 7-segment displays(converting from hexadecimal into base 10)

## System Architecture
- Input interface with priority encoders for currency and product selection
- ROM for fixed product pricing
- RAM for dynamic inventory management
- ALU for balance updates and purchase operations
- Control logic for validating transactions

## Files
- `proiect_ca.circ` – Logisim circuit implementation
- `docs/vending_machine_architecture.md` – Detailed system description

## How to Run
Open `circuit.circ` using Logisim and simulate the circuit.

