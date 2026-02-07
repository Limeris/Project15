# MuseScore to Arduino LED Converter

A tool that converts MuseScore music files (`.mscx`) into Arduino sketches that control an LED matrix to display finger positions for learning songs on a 4-string instrument.

## What It Does

1. Reads a MuseScore XML file (`.mscx`)
2. Parses tempo, BPM, note pitches, and durations
3. Maps each note to a string (1-4) and fret position (0-7)
4. Generates an Arduino `.ino` file that lights up corresponding LEDs in time with the music

## Hardware Setup

The system expects an LED matrix with:
- **4 strings** (columns) - pins 1-4
- **7 fret positions** (rows) - pins 5-11
- Total: 28 addressable LED positions

LEDs use a matrix addressing scheme where setting a string pin HIGH and a position pin LOW activates that LED.

## Pitch Mapping

Notes are mapped relative to C2 (MIDI pitch 36):

| Pitch Range | String | Position |
|-------------|--------|----------|
| 0-6         | 1      | 0-6      |
| 7-13        | 2      | 0-6      |
| 14-20       | 3      | 0-6      |
| 21+         | 4      | 0+       |

Position 0 indicates an open string (all position LEDs light up for that string).

## Usage

1. Build the Visual Studio project (`Project15.sln`)
2. Run the executable
3. Enter the MuseScore filename when prompted (e.g., `Angel_With_a_Shotgun.mscx`)
4. The program generates an `.ino` file with the same base name
5. Upload the generated sketch to your Arduino

## Files

- `Source.cpp` - Main parser and code generator
- `Note.h` / `Note.cpp` - Note class (pitch, duration, string, position)
- `*.mscx` - MuseScore source files
- `*.ino` - Generated Arduino sketches

## Sample Songs

- Angel With A Shotgun
- test, test1 (test files)

## Build Requirements

- Visual Studio 2015+ (uses `vc140` toolchain)
- Arduino IDE (for uploading generated sketches)
# MuseScore to Arduino LED Converter

A tool that converts MuseScore music files (`.mscx`) into Arduino sketches that control an LED matrix to display finger positions for learning songs on a 4-string instrument.

## What It Does

1. Reads a MuseScore XML file (`.mscx`)
2. Parses tempo, BPM, note pitches, and durations
3. Maps each note to a string (1-4) and fret position (0-7)
4. Generates an Arduino `.ino` file that lights up corresponding LEDs in time with the music

## Hardware Setup

The system expects an LED matrix with:
- **4 strings** (columns) - pins 1-4
- **7 fret positions** (rows) - pins 5-11
- Total: 28 addressable LED positions

LEDs use a matrix addressing scheme where setting a string pin HIGH and a position pin LOW activates that LED.

## Pitch Mapping

Notes are mapped relative to C2 (MIDI pitch 36):

| Pitch Range | String | Position |
|-------------|--------|----------|
| 0-6         | 1      | 0-6      |
| 7-13        | 2      | 0-6      |
| 14-20       | 3      | 0-6      |
| 21+         | 4      | 0+       |

Position 0 indicates an open string (all position LEDs light up for that string).

## Usage

1. Build the Visual Studio project (`Project15.sln`)
2. Run the executable
3. Enter the MuseScore filename when prompted (e.g., `Angel_With_a_Shotgun.mscx`)
4. The program generates an `.ino` file with the same base name
5. Upload the generated sketch to your Arduino

## Files

- `Source.cpp` - Main parser and code generator
- `Note.h` / `Note.cpp` - Note class (pitch, duration, string, position)
- `*.mscx` - MuseScore source files
- `*.ino` - Generated Arduino sketches

## Sample Songs

- Angel With A Shotgun
- test, test1 (test files)

## Build Requirements

- Visual Studio 2015+ (uses `vc140` toolchain)
- Arduino IDE (for uploading generated sketches)
