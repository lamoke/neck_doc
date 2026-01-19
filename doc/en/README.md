[![Lmk logo](../media/neck_icon.svg)](../../README.md)

# Neck

## What is it for?

The goal is to provide a tool that makes learning scales and arpeggios easier.

<img src="media/whatFor1.jpg" width="1200">

> Example: Learning a 7-note scale after having learned the pentatonic scale. The additional notes can be highlighted.

## Why is this tool unique?

It allows overlapping groups of notes. As an example, let’s examine the case of a score in A minor. When moving from the fifth degree to the first (E7 chord to A minor), it is appropriate to emphasize the tension of the fifth degree and then the resolution on the first degree. One way to do this is to play the diminished arpeggio one semitone below the tone. Why does this work?

<img src="media/VI1.jpg" width="1200">

The notes of the diminished arpeggio are included in the minor scale, so it sounds right. But how does it emphasize tension? We can see that the common notes are neither the tonic, nor the fifth, nor the third of the tone. So there is no resolution, but rather an ethereal feeling. Let’s examine this in relation to the dominant seventh (E7).

<img src="media/VI2.jpg" width="1200">

The notes of the diminished arpeggio are included in the E7 chord, except for the tonic (shifted by one semitone). Using the diminished arpeggio is therefore consistent with the chord while creating strong tension with the tonic of E7.

> The tool offers a graphical visualization of the fretboard that is useful for learning note positions as well as understanding them. The example clearly explains how and why using the diminished arpeggio is an excellent way to highlight tension/resolution from the dominant seventh to the tonic.

## Features

### Instrument

- Selection among multiple instruments and tunings
- Adjustment of the number of frets
- Left-handed / Right-handed

<img src="media/instrSettings.jpg" width="600">

- `Menu/Tuning/Create` (or keyboard shortcut `Alt+T` then `Alt+C`) to create a new tuning, with the option to assign it to an existing instrument or a new one.

<img src="media/instrCreation.jpg" width="500">

- Preloaded tunings.

| **Guitar**              | **Mandolin**        | **Ukulele**       | **Banjo**           | **Bouzouki**    | **Sitar**      |
|-------------------------|---------------------|-------------------|---------------------|-----------------|----------------|
|  std (EADGBE)           |  std (GDAE)         |  sopranino (DGBE) |  std (GDGBD)        |  std (CFAD)     |  std (CCGCGCF) |
|  std 4 (EADG)           |  cajun (FCGD)       |  soprano (ADF#B)  |  std (CGDA)         |  irish (GDAE)   |                |
|  std 5 (BEADG)          |  open D (DDAD)      |  concert (GCEA)   |  double C (GCGCD)   |  irish 2 (GDAD) |                |
|  std 7 (BEADGBE)        |  open G (GDGB)      |  tenor (GDEA)     |  Drop C (GCGBD)     |  irish 3 (ADAD) |                |
|  -1/2 (EbAbDbGbBbEb)    |  open A (AEAC#)     |  tenor 2 (EAC#F#) |  D (F#DF#AD)        |                 |                |
|  -1 (DGCFAD)            |  cross A (AEAE)     |  baryton (DGBE)   |  G modal (GDGCD)    |                 |                |
|  open C (CGCGCE)        |  cross G (GDGD)     |  bass (EADG)      |  open C (GCGCE)     |                 |                |
|  open D (DADF#AD)       |  Gee-dad (GDAD)     |                   |  irish tenor (GDAE) |                 |                |
|  open Dm (DADFAD)       |  old-timey D (ADAE) |                   |  Chicago (DGBE)     |                 |                |
|  open Dm (EBEG#BE)      |                     |                   |                     |                 |                |
|  open G (DGDGBD)        |                     |                   |                     |                 |                |
|  open G (DGCGCD)        |                     |                   |                     |                 |                |
|  open A (EAEAC#E)       |                     |                   |                     |                 |                |
|  drop C (CGCFAD)        |                     |                   |                     |                 |                |
|  drop D (DADGBE)        |                     |                   |                     |                 |                |
|  drop 2D (DADGBD)       |                     |                   |                     |                 |                |
|  celtic (DADGAD)        |                     |                   |                     |                 |                |
|  Nick Drake (CGCFCE)    |                     |                   |                     |                 |                |
|  Teen Age Riot (GABDEG) |                     |                   |                     |                 |                |

- Menus to import/export/delete tunings (non-preloaded only).

### Harmony

- Tone selection.
- Selection of the fingerprint text mode.

<img src="media/harmonySettings.jpg" width="400">

- Selection of the [text color](#neck-colors). *If the selected color is `None`, no text is displayed inside the fingerprints.*
- Selection among multiple scales and arpeggios.

<img src="media/selectPanel.jpg" width="1200">

- `Menu/Note Group/Create` (or keyboard shortcut `Alt+N` then `Alt+C`) to create a new scale or arpeggio, with the option to assign it to an existing or a new category.

<img src="media/intervalCreation.jpg" width="700">

- Preloaded arpeggios and scales.

| **Scale**           | **Greek mode**      | **Major arpeggio** | **Minor arpeggio** | **Suspended arpeggio** | **Extended major arpeggio** | **Extended minor arpeggio** | **Symmetric scale** | **Misc**  |
|---------------------|---------------------|--------------------|--------------------|------------------------|-----------------------------|-----------------------------|---------------------|-----------|
| Pentatonic major    | Ionian (C mode)     | M                  | m                  | sus2                   |  7b5                        |  Diminished                 |  Chromatic          | Blue note |
| Pentatonic minor    | Dorian (D mode)     | M7                 | M7                 | sus4                   |  7#5                        |  7b5(Half diminished)       |  Tone               |           |
| Major               | Phrygian (E mode)   | 7                  | 7                  |                        |  7b9                        |  7#5                        |  Minor in thirds    |           |
| Minor               | Lydian (F mode)     | 6                  | 6                  |                        |  7#9                        |  7b9                        |  Major in thirds    |           |
| Harmonic minor      | Mixolydian (G mode) | 9                  | 9                  |                        |  add4                       |  7#9                        |  Triton             |           |
| Melodic minor       | Aeolian (A mode)    |                    |                    |                        |  add#4                      |  add4                       |                     |           |
| Blues               | Locrian (B mode)    |                    |                    |                        |  b6                         |  add#4                      |                     |           |
| Diminished          |                     |                    |                    |                        |  add9                       |  b6                         |                     |           |
| Dominant diminished |                     |                    |                    |                        |  addb9                      |  add9                       |                     |           |
| Half diminished     |                     |                    |                    |                        |  add#9                      |  addb9                      |                     |           |
|                     |                     |                    |                    |                        |  b9                         |  add#9                      |                     |           |
|                     |                     |                    |                    |                        |  #9                         |  b9                         |                     |           |
|                     |                     |                    |                    |                        |  6/9                        |  #9                         |                     |           |
|                     |                     |                    |                    |                        |  maj11                      |  6/9                        |                     |           |
|                     |                     |                    |                    |                        |  11                         |  11                         |                     |           |
|                     |                     |                    |                    |                        |  maj13                      |  13                         |                     |           |
|                     |                     |                    |                    |                        |  13                         |                             |                     |           |

- Menus to import/export/delete arpeggios and scales (non-preloaded only).

### Appearance

#### Color picker

<img src="media/colorPicker.jpg" width="600">

#### Neck colors

<img src="media/neckColors.jpg" width="400"> *Each of these buttons opens the [color picker](#color-picker).*

#### 3D-style fingerprint

<img src="media/3d.jpg" width="600">

#### Diagram

- `Edit Diagram`, then select/deselect frets by clicking on them. You can hold the mouse button while moving.
- `Apply` to filter the selected frets.
- Uncheck `Edit Diagram` to stop displaying the filter.
- `Reset` to remove the filter.

![diagram](media/diagram.gif)


#### Formatting

When the mouse pointer is over the neck image:
- Change zoom: `mouse wheel`
- Change height/width ratio: `Ctrl + mouse wheel`

#### Output

- Save image: `Ctrl + s`
- Copy image to the clipboard: `Ctrl + c`


### Preferences

To avoid reconfiguring everything on each launch, some settings can be saved in preferences.

- `Menu/Preferences` (or keyboard shortcut `Alt+P`).

<img src="media/preferences.jpg" width="600">

### Languages

- `Menu/Languages` (or keyboard shortcut `Alt+L` then `Alt+first letter of the language`).
- English and French are available natively.
- Ability to import other languages. *In 2025, German and Spanish are available [here](https://github.com/lamoke/neck/tree/OM/dev/Extra_languages).*
