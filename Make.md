|[Overview](./Home)|[System](System)|[Make](./Make)|[3D Printing](./3D-Printing)|[Circuits](./Circuits)|[Buying List](./Buying-List)|[Downloads](./Downloads)|[Troubleshooting](./Troubleshooting)|
|---------|---------|---------|---------|---------|---------|---------|---------|

# Make

This step by step guide will lead you to the making process of your own probatio kit.

## What to Make?

Since it is a modular open-source kit, you can make a kit the way you want. There are different sized bases, different blocks with different sensors for you to experiment new ways to make music.

## How to Make a Base

### 1x3 Base
*TODO: Colocar imagem da Base 1x3 feita*
The 1x3 Base can hold 3 blocks together. 
To make it you first need to:
- [ ] Check what components you need to make it in the [Buying List](./Buying-List#1x3-base)
- [ ] Print the [3D Models](./3D-Printing#1x3-base) needed for this base
- [ ] Solder together the [PCB Circuits](./Circuits#1x3-base)
- [ ] Mount all the parts together as instructed below

- 1) Glue the magnets in place
*TODO: Colocar imagem das PCBs soldadas entre si com os ímãs colados*
For all the Probatio kits to be compatible with each other, first you need to make sure the side with the North polarity of the magnets are glued facing the pcbs. To check that you need to make a [Magnetic polarity sensor](./Circuits#Polarity-checker). 
With the chamfered face of the sensor facing the magnet, find the North pole and then glue it to the PCB with an Epoxy Glue *TODO: Colocar outras colas que funcionam*. You can use a tape to hold the magnet in place until the glue dries out. If you can't make this sensor, just make sure all the magnets are facing the PCB with the same polarity.

- 2) Mount the probatio_base_1x3_internal_margin_v14.stl inside the probatio_base_1x3_bottom_3mm_v9.stl
Make sure the circuit boards fit well inside the internal margins and that the cables can go beneath the internal margins bridge (thinner part) and then inside the hole
*TODO: Dúvida, precisa colar a internal margin na parte de baixo da base?*

- 3) Glue the magnets to the bottom of the base.
*TODO: Colocar imagem do modelo da base montada no Fusion indicando o nome de cada arquivo .stl*
 Put Epoxy Glue in all the magnets that were glued to the PCB in the previous step and glue them to the bottom of the base, between the internal margins, with the cable facing the hole

- 4) Glue the probatio_base_1x3_top_3mm_v7.stl to the probatio_base_1x3_bottom_3mm_v9.stl.
Put just a little bit of epoxy resin in the connections of the top object and mount it together with the bottom part. Clean all the excess glue. Hold it firmly (not too strongly so the piece doesn't break) until it dries out.

### 3x3 Base
The 3x3 Base can hold 9 blocks together. 
To make it you first need to check what components you need to make it in the [Buying List](./Buying-List#1x3-base)