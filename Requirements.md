# Mechanical
- mostly 3d printable
- use of max m3 bolts and heat-set inserts
- use of 6mm balls for "display" (airsoft bbs)
- pixelated 7 segment "display" in hh:mm format
> - 3 collumns, 5 balls each, 4 digits total
- black and white balls
- ball catch/release at the bottom of column 
> - solenoid for each column to allow custom release patterns
- mixed ball receiver for balls dumped from display
- ball elevator
> - airsoft spin magazine loader
- ball sorting
- sorted ball magazine - one for each colour, above each other?
> - slanted from one side, once first channel is full the next one fills, overflow tube back to main magazine, once both colours overflowing signal full, maximum of five balls of each colour in one column is needed
- column loading (sorted balls)
> - solenoid for each colour magazine
- heat management for solenoids

# Electrical
- wall power
- solenoid power control
- current measurement for limiting
- voltage regulation
- STM32 dev board integration
- RTC clock batery backup
- power switch

# Software
- RTC clock
- solenoid control
- time provider
- time adjustment (two buttons? Hour,Minute)
- display reset
- system reset
- ball sorter control
> - probably IR black/white ball recognition
- ball elevator control
> - sensing full sorted magazine? colour recognition on overflow, once both colour overflowing its full

# General
- silly
- fun to look at
- impractical

