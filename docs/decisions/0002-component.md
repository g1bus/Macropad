# ADR-0002: Component choice 

- Status: Accepted 
- Date 2026-12-20

## context considered 

I only have the facilities to hand solder my design and so therefore am required to make a decision on which components I can use. 

The IC can be both a through-hole package (DIP) or surface-mount (QFN). Depending on which package is decided, the production process could be quicker to scale, or easier to debug and design. 

## options considered

### through-hole components 

#### Pros 
- easy to hand solder
- provides pins to develop firmware on breadboard before production 
- IC and other components are easy to repair if required. 
#### cons 
- requires holes to be drilled into PCB increasing complexity of manufactoring 
- component density is decreased and requires a larger PCB than surface mount components 


### surface-mount components 

#### pros
- Manufactoring is cheap and repeatable; does labour to drill holes
- much smaller and lighter packages/ components. Will therefore have greater component density 
- smaller lead and traces introduce less parasitic capacitances and inductances; Won't be a concern on this project due to being most low frequency or DC. 
#### cons 
- Incredibly difficult to hand-solder.
- debugging or replacing components is difficult 

## Decision

I have decided that all components used within the project shall be through-hole components to provide greater ease of hand-soldering and replacement and repairability.

Hand-solderability meets requirement R2. 
[docs/requirements.md](/docs/requirements.md)

## Consequences
This decision underpins the project as designing a prototype and proof of concept rather than a product that will go to the market and can be repeatably manufactored. 

The board using through-hole components will be bigger with less component density than a surface-mounted variant. 

This decision will allow me to develop firmware along-side the manufactoring of my board.

