# Equipment Rack Elevation Builder: user manual

This manual uses ASD-STE100 Simplified Technical English.

## Purpose

This editor shows one 19-inch rack, front or rear. It records what is installed at each rack unit (RU). It adds power in watts, heat in BTU/hr and weight in kg.

## Before you start

- A web browser.
- The repository served over HTTP. The page uses ES modules, so a `file://` address does not work.

## Start the editor

1. In the APK.audio OS, open **Design → Racks & Infrastructure → Equipment Rack Elevation Builder**.
2. On the portal, open `http://<host>:8080/Softapps/EDITORS/EDITORS.ElevationBuilder/`.
3. Alone, serve this folder over HTTP and open `index.html`.

The portal serves the copy that is in its image. Rebuild `WEB.Frontend-Assets` after you change this repository.

Without the portal, the page has no bus. File functions still work.

## Screen

![Equipment Rack Elevation Builder](../%F0%9F%93%B8Shots/elevation-builder.png)

*Standalone page with the sample rack block of `tests/blockRoundTrip.test.mjs` loaded.*

- The left panel holds the rack fields and the thermal and power totals.
- The center shows the rack, with an optional 1.83 m figure for scale.
- The bottom table is the equipment schedule.
- A total shows `unknown` when no device states a value.
- The **?** button at the bottom left (or F1) lists inputs, outputs and controls.

## Operate

### Set the rack

1. Type the rack name.
2. Select the total rack units.
3. Type the empty frame weight and the static load rating.
4. Select the front face or the rear face.

### Install equipment

1. Press **📚 Library** and pick a part. It goes to the next free slot that fits.
2. Or drag a part from the library onto the rack.
3. Press **Discovered** to install devices that the bus found.
4. Edit start RU, label, watts and BTU in the schedule.

### Fill and clean

1. Press **Auto-Blank Empty Slots** to fill the free units with 1 U blanks.
2. Press **Clear Filler Blanks** to remove them.

### Save and print

1. Press **Save Model** to write `<rack>.json` and `<rack>.ifc`.
2. Press **Save & Return** to send the block to the CAD.
3. Press **Print / PDF** to print the elevation.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| A part is not installed | The face has no room, or the part is not physical | Free rack units, or pick a physical part |
| The total is partial | Some rows state no value | Type the values, or accept the partial total |
| A rack overload is reported | The payload is over the static load rating | Move equipment to another rack |
| Open shows "holds no rack" | The `.ifc` has no `EquipmentRack` assembly | Open a rack file |

## Limits

- A discovered device goes in as 1 RU. Set its real height.
- Watts, BTU and weight that nobody states stay unknown. They are never zero.
