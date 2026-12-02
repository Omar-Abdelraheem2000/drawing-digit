# Edu. Tech Drawing Digits – 8×8 LED Matrix with 64 Toggle Switches

An interactive electronics board where you **draw on an 8×8 LED matrix by flipping toggle switches**.
The board has 64 toggle switches arranged in an 8×8 grid, one for each LED pixel. Switch positions are read by
eight daisy-chained **74HC165** shift registers and an **Arduino Nano**, which then shows the pattern (for example a digit
or a shape) on the LED matrix.

Designed in **EasyEDA** (December 2025) by *omarabdelrahim* – **Ant TechWorks**.


## Features

- 8×8 LED matrix display
- 64 SPDT toggle switches, laid out to match the 8×8 pixel grid
- 8 × 74HC165 shift registers in a daisy chain – 64 inputs using only 3 Arduino pins
- Arduino Nano as the controller (USB programmable)
- DC barrel jack power input
- Reset push button
- Single large PCB (about 126 × 214 mm), with mounting holes in the corners

## How It Works

1. Each toggle switch sets one input high or low.
2. The 64 inputs are wired to eight 74HC165 parallel-in / serial-out shift registers connected one after another.
3. The Arduino Nano pulses the **Load** and **Clock** lines and reads the serial **Data** line, which gives it all 64
   switch states.
4. The Arduino multiplexes the 8×8 LED matrix so that each lit pixel matches a switch that is turned on.

```
64 toggle switches -> 8x 74HC165 (daisy chain) -> Arduino Nano -> 8x8 LED matrix
                                    ^ Load / CLK / Data
```

## Schematic

The schematic is split into blocks: LED matrix, Arduino Nano connections, DC input jack, reset button, the cascaded
shift registers, and the 64 toggle switches.


## PCB Layout

| Top + bottom copper | Top layer |



## Author

**omarabdelrahim** – Ant TechWorks, 2025.
