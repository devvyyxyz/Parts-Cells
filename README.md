# Parts-Cells

Adds the 12 cell-derived parts used by the game's Cell-to-Creature palette to
the Creature Editor in a separate **Cells** pack tab. The parts appear in the
existing Mouths, Feet, Weapons, and Eyes & Senses categories.

The mod references parts and the tab icon already supplied by Spore: Galactic
Adventures; it does not bundle game models or textures. The game stores the
individual cell-part thumbnails in a different icon group from the Creature
Editor, so their thumbnails may be missing in the new pages.

## Requirements

- Spore with Galactic Adventures
- Universal Property Enhancer (UPE), with its
  [**Palette Icons** feature](https://zarklord.github.io/UniversalPropertyEnhancer/legacy-palette-icons.html)
  enabled

## Build

Open this project in SporeModder FX and choose **File > Pack mod**. The package
name is `Parts-Cells.package`; the project config writes it to
`C:\users\steamuser\Downloads`.

## Test

Launch Spore and choose **Create > Creature**. In the Creature Editor, open
Mouths, Feet, Weapons, then Eyes & Senses, and select the **Cells** pack tab
in each category. Each category should contain three cell-derived parts. Try
attaching parts, then save and reopen the creature to check that the parts
persist.
