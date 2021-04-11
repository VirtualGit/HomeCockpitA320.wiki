# Electronic
Because of the few space available arround the display, the FCU electronic card has been splited into two boards : 
* Motherboard : Manage all stuff except display 
* Display : support digits, leds and Pad leds for symbols and texts

[<img src="https://raw.githubusercontent.com/VirtualGit/HomeCockpitA320/master/Images/fcu/pcb-mb.png" width="50%">](https://raw.githubusercontent.com/VirtualGit/HomeCockpitA320/master/Images/fcu/pcb-mb.png)
[<img src="https://raw.githubusercontent.com/VirtualGit/HomeCockpitA320/master/Images/fcu/pcb-display.png" width="50%">](https://raw.githubusercontent.com/VirtualGit/HomeCockpitA320/master/Images/fcu/pcb-display.png)

# Status
* PCB design [95%] : draft v2
* Arduino program [80%] : draft
* Common libraries and Arduino-Jeehell bridge [50%] : draft
* Buy parts [50%] : partial, to test and validate PCB design
* Prototype build [20%] : -
* Tests [10%] : -
* Mechanical design [5%] : -
* Final build and assembly [0%] : -

## Parts
### Motherboard
|Name|Quantity|Reference|Brand|
|----|--------|---------|-----|
|Arduino Micro|1||Arduino
|7-segment driver|2|[MAX7219](https://datasheets.maximintegrated.com/en/ds/MAX7219-MAX7221.pdf)|Maxim Integrated
|Led driver|3|[TLC5917IN](https://www.ti.com/lit/ds/symlink/tlc5917.pdf?ts=1618129952798)|Texas Instrument
|Resistor 100 kΩ|2
|Resistor 53 kΩ|2
|Resistor 8,2 kΩ|2
|Resistor 15 kΩ|2
|Resistor 22 kΩ|2
|Resistor 33 kΩ|2
|Resistor 47 kΩ|2
|Resistor 68 kΩ|2
|Resistor 91 kΩ|2
|Resistor 120 kΩ|2
|Resistor 150 kΩ|1
|Capacitor 100 µF|1
|Capacitor 10 µF|1
|Capacitor 1 µF|3
|Capacitor 0,1 µF|2
|JST Connector male header + wired female 2 pins|12|[JST XH](https://www.jst.fr/core/file.get?path=doc/jst/family/pdf/exh1.pdf)|JST
|JST Connector male header + wired female 4 pins|4|[JST XH](https://www.jst.fr/core/file.get?path=doc/jst/family/pdf/exh1.pdf)|JST
|JST Connector male header + wired female 6 pins|6|[JST XH](https://www.jst.fr/core/file.get?path=doc/jst/family/pdf/exh1.pdf)|JST
|Backlight MOSFET|1|[BS170](http://www.farnell.com/datasheets/2304244.pdf)|ON SEMICONDUCTOR
|Voltage Regulator|1|[L7805](http://www.farnell.com/datasheets/2307057.pdf)|STMICROELECTRONICS

### Display board
|Name|Quantity|Reference|Brand|
|----|--------|---------|-----|
|7-segment digits|16|[SA36-11SYKWA](http://www.farnell.com/datasheets/2308678.pdf)|KingBright
|Pad Led|14|[DE-2YD](http://www.farnell.com/datasheets/1563676.pdf)|KingBright
|Led|3|[L-424YDT](http://www.electronique-diffusion.fr/dl/OPKBL424xxx.pdf)|KingBright

### Link betweek Motherboard and Display board
|Name|Quantity|Reference|Brand|
|----|--------|---------|-----|
|ZIF FPC flat-cable connector|2|[ZIF FPC](https://asset.conrad.com/media10/add/160267/c1/-/en/000709143DS01/fiche-technique-709143-barrette-femelle-standard-serie-zif-fpc-wuerth-elektronik-68715014522-nbr-total-de-poles-50-pas-050-mm-1-pcs.pdf)|Würth Elektronik
|Flat cable WR-FFC (50 pins 0.5mm)|1|[WR-FFC](https://asset.conrad.com/media10/add/160267/c1/-/en/000709217DS01/fiche-technique-709217-cable-plat-flexible-wr-ffc-50-poles-longueur-200-mm-wuerth-elektronik-687650200002.pdf)|Würth Elektronik

### Control components
|Name|Quantity|Reference|Brand|
|----|--------|---------|-----|
|Rotary encoder|4|[EN11-HSB1AQ20](https://www.ttelectronics.com/TTElectronics/media/ProductFiles/Encoders/Datasheets/EN11.pdf)|BI TECHNOLOGIES
|Push black round buttons|3
|Push buttons (push/pull on rotary encoders)|8
|Korry buttons|3|[Korry](../Korry)|Home made
|Korry slim buttons|3| [KorrySlim](../Korry)|Home made

## Electronic boards

Available [here](https://github.com/VirtualGit/HomeCockpitA320/tree/master/Electronic/fcu)

# Software
Coming later...