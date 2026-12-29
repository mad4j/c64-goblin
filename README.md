Goblin RELOADED
===============

**[▶ Play in your browser](https://mad4j.github.io/c64-goblin/)** (`O`/`P` keys or on-screen touch buttons to move)

C64 remake of Compute! Goblin (by Dan Goff) using:

* Emulator: [Vice](http://vice-emu.sourceforge.net/)
* IDE: [CBM prg Studio](http://www.ajordison.co.uk/)


Game-play example

![reloaded gameply](assets/images/goblin.gif)


Original source from [Compute! Magazine](http://www.atarimagazines.com/compute/issue38/023_1_GOBLIN.php)

![original screenshot](assets/images/original-c64.jpg)


### Reduced startup time
Only the chars in use are copied from ROM map (768 instead of 2048 bytes)

### Improved code readabilty
* Code identation
* Subroutines
* List Zones

### Faster game loop
* Game loop at the beginning of the program, its variables defined first
* Constant speed based on the `TI` clock (`DT` jiffies per step: lower it for a faster game)
* Eating sound fades out without pausing the game

### Build
`Goblin/goblin.prg` is built from `Goblin/goblin.bas` (CBM prg Studio); copy it to `emulator/games/` to update the online version.

### Goals
- [ ] more readable code
  - [ ] comment usage
  - [ ] constant name
  - [ ] loop indentation
- [ ] better performances
  - [ ] better startup time
- [ ] enhanched graphics
  - [ ] add colors to gamefield
  - [ ] add graphic titles
  - [ ] modified goblin sprite
- [ ] improved game experience
  - [ ] allow more side steps 
  - [ ] penalities
