# LED String Modes

Eight LED animation modes on an 8-LED string, selected by a DIP switch. Each
switch position runs a different pattern: flash, shift left, shift right,
converge, diverge, ping-pong, snake and converge/diverge.

## Hardware

| Signal | Pin |
| --- | --- |
| 8 LEDs | PORTA |
| DIP switch (4 bits used) | PORTB, internal pull-ups (active low) |

Switch values and the mode they select are the `case` labels in `Main.c`
(`0b11111111` = all off, flashing through `0b11111000` = converge/diverge).

## Structure

- `Main.c` — the mode table plus one function per animation; each function keeps
  running while its switch position is held and returns as soon as it changes.
- `STD_Types.h` — fixed-width typedefs.
- `.cproject`, `.project`, `.settings/` — Eclipse AVR project files.
- `Test.mp4` — demo video.

## Build and run

Target is an AVR ATmega32 at 8 MHz.

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -o main.elf Main.c
avr-objcopy -O ihex main.elf main.hex
avrdude -c usbasp -p m32 -U flash:w:main.hex
```

Or open the folder as an existing project in Microchip Studio 7 / AVR Eclipse.

## License

MIT, see [LICENSE](LICENSE).
