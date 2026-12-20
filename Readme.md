
# UART Frame Parser

## Project Information
- Project Name: Embed Kit - Embedded C Utility Library
- Module: UART Frame Parser
- Language: C
- Standard: C99
- Compiler: GCC
- Developer: Vishakha Bhor

## Description
This project implements a UART Frame Parser using a state machine.

The parser receives UART data one byte at a time and identifies the different fields of a frame.

It supports:
- Start of Frame (SOF) detection
- Command ID and payload length
- Payload data reception
- XOR checksum verification
- Inter-byte timeout handling
- Parser reset and recovery
- Multiple back-to-back frames

## UART Frame Format

| Field | Description |
|---|---|
| SOF | Start of Frame (0xAA) |
| CMD | Command ID |
| LEN | Payload Length (0-16) |
| PAYLOAD | Data bytes |
| CHECKSUM | XOR checksum |

## Project Files
- uart_parser.c : Main UART parser implementation and test cases.
- README.md : Project documentation.

## Requirements
- GCC Compiler
- C99 Standard
- Windows / Linux / macOS

## Compilation

Open the terminal in the project folder and execute:

gcc -Wall -std=c99 uart_parser.c -o uart_parser

## Execution

On Windows:

uart_parser.exe

## Test Cases
1. Clean Valid Frame
2. Timeout Mid-Frame and Recovery
3. Two Valid Frames Back-to-Back
4. Timeout Disabled

## Expected Result
The parser should correctly identify valid frames, detect checksum errors, handle timeout conditions, and recover from incomplete frames.

## Author
Vishakha Bhor
