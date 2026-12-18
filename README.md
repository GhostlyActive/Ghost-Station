# Ghost Station

A small game console built around an Arduino, with memory cards as cartridges. To play another game, you change the card and press the reset button.

<p align="center">
  <img src="Media/SD_Game_Play.gif" width="480" alt="A hand inserts a memory card and presses buttons. The display shows Flappy Bird until Game Over. Then another card is inserted, and a 3D view with blue walls appears.">
</p>

Usually, an Arduino keeps one program until you connect it to a computer and upload another one. Here it loads its program from the card, so no computer is needed to change the game. The console was built from December 2022 to May 2023.

[How it works](#how-it-works) · [The games](#the-games) · [Building it](#building-it) · [Putting a game on a card](#putting-a-game-on-a-card) · [The hardware](#the-hardware)


## How it works

<p align="center">
  <img src="Media/Changing_Games.png" alt="Four steps. 1: a card with a game is put into the card slot. 2: after a reset, the bootloader in the Arduino starts first, while the old game is still in the memory. 3: the new game is copied from the card into the Arduino. 4: the display shows the intro with the name Ghost Station.">
</p>

Every Arduino contains a bootloader, a small program that always runs first. Normally it waits for a new program from the USB cable. This console uses another one, [avr_boot](https://github.com/zevero/avr_boot). It looks for a file with the name `FIRMWARE.BIN` on the memory card and copies it into the memory of the Arduino. After that, the game starts.

The game stays in the Arduino. If there is no card in the slot, the last game starts again.


## The games

<p align="center">
  <img src="Media/Intro.gif" width="320" alt="Triangles are drawn on the display one inside the other. Then the words Ghost Station appear in front of them."><br>
  <sub>Every game begins with the same intro, inspired by the start of a PlayStation 2</sub>
</p>

| Game                                           | What it is                                                                                          | Controls                                           |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| [Flappy&nbsp;Bird](SD_FlappyBird/SD_FlappyBird.ino) | The bird falls by itself. Fly it through the gaps without touching a wall or the edge of the screen | Hold the button to rise                            |
| [Raycaster](SD_Raycasting/SD_Raycasting.ino)   | A walk through a small labyrinth in 3D. The map has 8×8 cells and is at the beginning of the code   | Joystick: turn left and right, walk back and forth |

After `Game Over!`, the reset button starts a new round. How a 3D view is made from a flat map is explained in [Ghost Engine Classic 2D](https://github.com/GhostlyActive/Ghost-Engine-Classic-2D#raycasting-one-ray-per-column).


## Building it

### Parts

| Part                                               | What for                                    |
| -------------------------------------------------- | ------------------------------------------- |
| Arduino Uno or Nano with the ATmega328P            | Runs the games                              |
| 1.5" RGB OLED, 128×128 pixels, SSD1351 driver, SPI | Display                                     |
| microSD module with SPI                            | Card slot                                   |
| microSD cards, formatted with FAT16 or FAT32       | One card per game                           |
| Push button                                        | Flappy Bird                                 |
| Analog joystick                                    | Raycaster                                   |
| A second Arduino                                   | Only needed once, to install the bootloader |

### Wiring

| Part           | Pin on the part | Pin on the Arduino                                     |
| -------------- | --------------- | ------------------------------------------------------ |
| Display        | CLK             | D13                                                    |
|                | DIN             | D11                                                    |
|                | CS              | D6                                                     |
|                | DC              | D5                                                     |
|                | RST             | D7                                                     |
| microSD module | SCK             | D13                                                    |
|                | MOSI            | D11                                                    |
|                | MISO            | D12                                                    |
|                | CS              | D4, D8 or D10, the same as selected for the bootloader |
| Push button    | one side        | D2, with the other side on GND                         |
| Joystick       | X and Y         | A0 and A1                                              |

Display and card module share D11 and D13, because both use the SPI bus. The button needs no resistor. VCC and GND depend on your modules, see their data sheets.

The constants `SCLK_PIN` and `MOSI_PIN` at the beginning of the games have no effect. The display always uses D13 and D11, the SPI pins of the Arduino. The six `BUTTON_` constants in the raycaster are not used either, because it is controlled with the joystick.

### Installing the bootloader

This is done once, with the second Arduino as a programmer:

1. Open the settings of the [Arduino IDE](https://www.arduino.cc/en/software) and add this address under *Additional boards manager URLs*: `https://zevero.github.io/avr_boot/package_zevero_avr_boot_index.json`
2. Install **avr_boot** in the boards manager.
3. Turn the second Arduino into a programmer and connect both boards. The Arduino documentation [explains how](https://docs.arduino.cc/built-in-examples/arduino-isp/ArduinoISP/).
4. Choose *Tools > Board > avr_boot > ATmega328/P*. Under *SD CS Pin*, select the pin of your card module.
5. Choose *Tools > Programmer > Arduino as ISP*, and then *Tools > Burn Bootloader*.

After this, the console only gets its programs from the card and no longer over USB. To undo it, select the normal board and burn its bootloader in the same way.


## Putting a game on a card

1. Install the libraries *Adafruit SSD1351* and *Adafruit GFX* in the library manager of the Arduino IDE.
2. Open the game, for example [`SD_FlappyBird.ino`](SD_FlappyBird/SD_FlappyBird.ino), and choose *Sketch > Export Compiled Binary*. This creates a file that ends in `.ino.hex`, in the folder `build` next to the game.
3. Open a terminal in the folder with this file and convert it. The tool for this, `avr-objcopy`, comes with the Arduino IDE, but has to be called with its full path. On a Mac it is:

   ```bash
   ~/Library/Arduino15/packages/arduino/tools/avr-gcc/*/bin/avr-objcopy -I ihex -O binary SD_FlappyBird.ino.hex FIRMWARE.BIN
   ```

   On Linux, the path begins with `~/.arduino15` instead of `~/Library/Arduino15`, and on Windows with `%LOCALAPPDATA%\Arduino15`.

4. Copy `FIRMWARE.BIN` to the top folder of the card, insert it and press reset.

It is not enough to rename the `.hex` file. It contains the program as text, but the bootloader needs the program itself.

You can put your own games on a card in the same way. Any Arduino program for the ATmega328P works, as long as it is not larger than 28 KB. The two games here have about 16 KB each.


## The hardware

<p align="center">
  <img src="Media/Baukasten.jpg" width="480" alt="The parts on a table: an Arduino Uno, a breadboard with the card module, the display, a wooden case with a blue board and yellow buttons, its transparent cover, a memory card and a battery box"><br>
  <sub>The first version with an Arduino Uno and a breadboard</sub>
</p>

<p align="center">
  <img src="Media/AlmostFinished.jpg" width="320" alt="A blue board with yellow buttons. The display, an Arduino Nano and the card module with a memory card are placed on it."><br>
  <sub>The second version, almost finished: Arduino Nano, display and card slot on one board</sub>
</p>

The buttons belong to the board of a kit for a small game console. Its own chip and display are not used.


## License

The project is released under the [MIT License](LICENSE). The triangles in the intro are based on an example from Adafruit, see [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt). The bootloader avr_boot is a separate project with its own license.
