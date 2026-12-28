# MDRC KiCad Library

KiCad symbol, footprint, and 3D model libraries maintained by RIT MDRC
(Multidisciplinary Robotics Club) for use across team PCB projects.

## Requirements

- KiCad 10. The libraries were last saved with KiCad 10.0, so older KiCad
  versions may not load them.
- KiCad's default libraries installed and enabled. Some symbols in this repo
  point at stock KiCad footprint libraries (for example `Capacitor_SMD`,
  `Resistor_SMD`, `Diode_SMD`, `Connector`, and `Package_LGA`).

## What's in here

| Folder | Contents |
| --- | --- |
| `Boards/` | Symbols and footprints for breakout boards and modules |
| `Connectors/` | General, high-data-rate, and programming connector symbols, plus connector footprints |
| `ICs/` | Data conversion, MCU, sensor, transistor, and voltage conversion IC symbols, plus IC footprints |
| `Misc/` | Symbols and footprints that don't fit another category |
| `Passives/` | Capacitor, diode, inductor, resistor, and transformer symbols, plus passive footprints |
| `Switches/` | Switch symbols and footprints |
| `3D_Models/` | STEP models referenced by the footprints |

Symbol libraries are `.kicad_sym` files. Footprint libraries are `.pretty`
folders, with one `.kicad_mod` file per footprint.

## Loading the library in KiCad

KiCad only loads libraries listed in its library tables, so cloning this repo
is not enough by itself. Do the three steps below once per computer.

### 1. Clone the repo

```sh
git clone https://github.com/RIT-MDRC/kicad_library.git
```

Clone it somewhere permanent. KiCad stores absolute paths to the libraries,
so moving or renaming the folder later will break the links.

### 2. Set the `KICAD_CUSTOM_LIB` path variable

The footprints reference their 3D models as
`${KICAD_CUSTOM_LIB}/3D_Models/<model>.step`, so KiCad needs to know where
this repo lives:

1. Open KiCad and go to **Preferences → Configure Paths**.
2. Click **+** to add a new path variable.
3. Set the name to `KICAD_CUSTOM_LIB` and the value to the absolute path of
   the cloned repo folder (the folder that contains `3D_Models/`), for
   example `/home/you/kicad_library` or `C:\Users\you\kicad_library`.
4. Click **OK**.

Skipping this step doesn't break schematics or boards, but no 3D models from
this repo will show up in the 3D viewer.

### 3. Add the symbol libraries

1. Go to **Preferences → Manage Symbol Libraries**.
2. Pick the **Global Libraries** tab to make the parts available in every
   project (recommended), or **Project Specific Libraries** to limit them to
   the current project.
3. Use the add-existing-library (folder) button and select each
   `.kicad_sym` file below. Keep the nickname KiCad fills in, which is the
   file name without the extension.
4. Click **OK**.

| Symbol library file |
| --- |
| `Boards/Boards.kicad_sym` |
| `Connectors/General_Connectors/General Connectors.kicad_sym` |
| `Connectors/High_Data_Rate_Connectors/High_Data_Rate_Connectors.kicad_sym` |
| `Connectors/Programming_Connectors/Programming_Connectors.kicad_sym` |
| `ICs/Data_Conversion/Data_Conversion_ICs.kicad_sym` |
| `ICs/MCUs/MCUs.kicad_sym` |
| `ICs/Sensors/Sensor_ICs.kicad_sym` |
| `ICs/Transistors/IC_Transistors.kicad_sym` |
| `ICs/Voltage_Conversion/Voltage_Conversion_ICs.kicad_sym` |
| `Misc/Misc.kicad_sym` |
| `Passives/Capacitors/Capacitors.kicad_sym` |
| `Passives/Diodes/Diodes.kicad_sym` |
| `Passives/Inductors/Inductors.kicad_sym` |
| `Passives/Resistors/Resistors.kicad_sym` |
| `Passives/Transformers/Transformers.kicad_sym` |
| `Switches/Switches.kicad_sym` |

`Transformers.kicad_sym` is currently empty; adding it now means future
transformer symbols show up automatically after a `git pull`.

### 4. Add the footprint libraries

1. Go to **Preferences → Manage Footprint Libraries**.
2. Pick the same tab you used for the symbol libraries (**Global** or
   **Project Specific**).
3. Use the add-existing-library (folder) button and select each `.pretty`
   folder below.
4. Click **OK**.

| Footprint library folder | Nickname (must match exactly) |
| --- | --- |
| `Boards/Boards.pretty` | `Boards` |
| `Connectors/Connector_footprints.pretty` | `Connector_footprints` |
| `ICs/ICs_footprints.pretty` | `ICs_footprints` |
| `Misc/Misc.pretty` | `Misc` |
| `Passives/Passives_footprints.pretty` | `Passives_footprints` |
| `Switches/Switches_footprints.pretty` | `Switches_footprints` |

Do not rename these nicknames. The symbols' Footprint fields refer to
footprints as `<Nickname>:<FootprintName>` (for example
`ICs_footprints:BMI323_BOS`), so a different nickname means KiCad can't find
the footprint when you update the PCB from the schematic.

### 5. Check that it worked

1. In the Schematic Editor, press **A** to add a symbol and search for a part
   from this repo, such as `BMI323`. It should appear under the `Sensor_ICs`
   library with its footprint already filled in.
2. Assign footprints / update the PCB from the schematic. No footprint should
   report as not found.
3. Open the 3D viewer on a board using one of these parts and confirm the
   model renders. If the board is fine but models are missing, re-check the
   `KICAD_CUSTOM_LIB` path from step 2.

## Updating

Pull the latest changes in your clone:

```sh
cd kicad_library
git pull
```

New symbols and footprints in libraries you already added show up
automatically. If a new library file or `.pretty` folder is added to the
repo, add it once using steps 3–4 above.

Parts already placed in a schematic or board keep their own copies and do not
change on their own. To pick up a library fix in an existing project, use
**Update Symbol from Library** in the Schematic Editor and **Update Footprint
from Library** in the PCB Editor.

## Recommended alternative component libraries

If a part isn't in this repo, these well-maintained sources are the best
places to get it. Treat them as sourcing, not dependencies: verify the part
(pin numbers against footprint pads and the datasheet), then commit the
vetted copy into this repo so boards still build even if the upstream source
changes or disappears.

Libraries you install whole:

1. [Official KiCad libraries](https://www.kicad.org/libraries/download/) —
   the best-maintained option. Community-contributed, hosted on GitLab
   (`kicad-symbols`, `kicad-footprints`, `kicad-packages3d`), actively
   maintained for the current KiCad version, and already shipped with your
   KiCad install. Start here for standard packages.
2. [SparkFun KiCad Libraries](https://github.com/sparkfun/SparkFun-KiCad-Libraries) —
   parts SparkFun uses on its own boards, installable through KiCad's Plugin
   and Content Manager (PCM).
3. [Espressif KiCad Library](https://documentation.espressif.com/kicad-libraries/main/README.md) —
   official symbols, footprints, and 3D models for ESP32 SoCs and modules,
   targeted at KiCad 10 and installed via PCM.
4. [Würth Elektronik KiCad Library](https://github.com/WurthElektronik/KiCad-Library) —
   maintained by Würth's own EDA team; covers their connectors, passives,
   magnetics, and LEDs.

Per-part download services (search by manufacturer part number, download the
symbol, footprint, and 3D model):

5. [SnapMagic Search (formerly SnapEDA)](https://www.snapeda.com/) — free
   downloads for millions of parts, with KiCad export.
6. [Ultra Librarian](https://www.ultralibrarian.com/2025/03/20/best-snapeda-alternatives-for-cad-library-management-ulc/)
   and [SamacSys Component Search Engine](https://componentsearchengine.com/learn-more) —
   similarly large catalogs, free with registration. SamacSys is the source
   behind Mouser's CAD models and takes free build requests for parts that
   aren't modeled yet.
7. LCSC/EasyEDA via
   [easyeda2kicad](https://github.com/uPesy/easyeda2kicad.py) —
   the best route when ordering assembly from JLCPCB, since it converts the
   exact LCSC part's symbol, footprint, and 3D model to KiCad format.

One to avoid building on: the DigiKey KiCad library. Older guides recommend
it, but the repository now explicitly labels itself unmaintained.

## Adding parts

1. Put the symbol in the `.kicad_sym` file for its category, and the
   footprint in the matching `.pretty` folder. Create a new category folder
   only if nothing existing fits.
2. Put the STEP model in `3D_Models/` and reference it from the footprint as
   `${KICAD_CUSTOM_LIB}/3D_Models/<model>.step` — never an absolute path from
   your own machine.
3. Set the symbol's Footprint field to `<Nickname>:<FootprintName>` using the
   nicknames in the table above, so the footprint is assigned automatically.
4. Before committing, check the symbol pin numbers against the footprint pad
   numbers and the part datasheet, and confirm the 3D model sits correctly on
   the footprint in the 3D viewer.
5. Don't rename existing libraries, nicknames, symbols, or footprints.
   Projects reference them by name, so renaming breaks every board that uses
   the part.
