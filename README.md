_**16-bit ALU in Verilog**_

**Overview**

This project implements a 16-bit Arithmetic Logic Unit (ALU) using Verilog HDL. The design follows a top-down hierarchical approach, dividing the system into modular sub-blocks.

Architecture

The top-level module Main_module selects operations using control signals and calls the appropriate submodules:

Adder – 16-bit Carry Look-Ahead (CLA) Adder

Subtractor – Built using adder-based logic

Multiplier – Behavioral modeling

Shifter – Behavioral modeling

**Design Details**

The CLA adder is constructed using gate-level modules:

cla_logic

PFAdder

Multiplier and shifter are implemented using behavioral design.

Clear separation between structural and leaf-level modules.

**Key Features**

16-bit ALU design

CLA-based fast addition

Hierarchical modular implementation

Combination of structural and behavioral modeling
