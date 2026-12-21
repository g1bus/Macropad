# ADR-0001: Microcontroller choice

- Status: Accepted
- Date 2026-12-20

## Context 
Hand soldered -> DIP package
Needs a USB HID 
Budget < 2.00 

## options considered 
### 1. Atmega328P 
#### Pros
  - Compatible microcontroller with QMK Firmware 
  - ADC for Rotary encoder  
  - allows learning experience of external circuit placement
#### cons 
  - Large package 
  - requires an external 16Mhz crystal 
  - requires V-usb for USB; necessitates external circuitry at additional cost  
  - would remove firmware practise 
### 2. PIC16F1445
#### Pros
  - smaller package 
  - cheaper than competition 
  - has  ADC for Rotary encoder
  - allows learning of firmware development
  - contains a 16Mhz crystal within package; does not require external circuitry
  - has native USB support 
#### cons 
  - Is not recognised by QMK firmware; requires firmware development
  - does not educate me on circuit placement

## Decision 

The macropad will be developed on the PIC16F1445 package. I value learning firmware over PCB component placement at this stage. Removing issues of soldering would improve the likelihood of a successful project.

Both packages support ADC (R5), USB support (R1) and are hand-solderable (R2) [docs/requirements.md](/docs/requirements.md)

## Consequences 
Using the chosen package introduces several benefits and drawbacks. In benefits: I will no longer have to use V-USB and consequently have to design circuitry or limit data rate between the macropad and computer. I will also not have to design a crystal setup up to clock the chip. 

There are a number of drawbacks; I will need to learn how to code the firmware. I will need to utilise a matrix grid for my switches.


