|[Overview](./Home)|[System](System)|[Make](./Make)|[3D Printing](./3D-Printing)|[Circuits](./Circuits)|[Buying List](./Buying-List)|[Downloads](./Downloads)|[Troubleshooting](./Troubleshooting)|
|---------|---------|---------|---------|---------|---------|---------|---------|

## TODOs for this page:
- [ ] Is it better to call Buying list or Bill of Materials?
- [ ] Reorganize the information in a table
- [ ] Include links to amazon, aliexpress, datasheets, etc.
- [ ] Link the 3d printed files needed for each part, estimate the amount of filament
- [ ] Prioritize the materials needed to buy from external suppliers (spring, epoxy glue, magnets, pcbs, filament, etc.) and at the end put the 3D-models to print
# Bill of Materials (BOM)

## 1x3 Base
- 3x PCB Base
- 12x [Neodymium Magnet](https://www.aliexpress.com/item/32812691029.html) N50 Round Cylinder 12mm x 1.5mm
- Ribbon Cable (x cm)
- 3D Printed Parts  *TODO: Colocar link para as partes necessárias pra imprimir essa base*


## A Generic Block (no sensors)
- 6x [Neodymium Magnet](https://www.aliexpress.com/item/32812691029.html) N50 Round Cylinder 12mm x 1.5mm
- 8x Pogo Pins - Digi-Key Part Number: [ED9000-ND](https://www.digikey.ca/products/en?keywords=ED9000-ND) - Contact Spring Surface Mount Gold, Mill-Max Manufacturing Corp. (0900-0-15-20-76-14-11-0) 
- 1x Arduino Pro Mini 5V 16MHz Atmega328
- 2x [Probatio PCB Pogo](https://github.com/probatio/probatio-pcb-pogo)
- Material for structure (MDF or Acrylic)
- Wires for soldering
## Base with N horizontal slots by M vertical slots
- Material for structure (MDF or Acrylic)
- (NxM)x [Probatio PCB Base](https://github.com/probatio/probatio-pcb-base)
- 1x RJ12 Female Connector
- Wires for soldering
## Block: Turntable, Crank
- 1x Generic Block
- 1x Rotary Encoder [KY-040](https://www.aliexpress.com/wholesale?catId=0&origin=y&SearchText=ky-040)
- Material for special structures
## Block: Bellows
- 1x Generic Block
- 1x Hall Effect Continuous Sensor
- Material for special structures
- Springs
## Block: Buttons
- 1x Generic Block
- 2x Buttons
## Block: Pots
- 1x Generic Block
- 2x Potenciometers Linear 10K
## Block: Joystick
- 1x Generic Block
- 1x Joystick
## Block: Tap, ThreeTaps
- 1x Generic Block
- Nx Piezos
## Block: Breath
- 1x Generic Block
- 1x Air Pressure Sensor