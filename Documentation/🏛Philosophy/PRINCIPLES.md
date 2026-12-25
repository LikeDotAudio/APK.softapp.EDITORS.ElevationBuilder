# Principles of EDITORS.ElevationBuilder

Each principle points at the code that keeps it.

## Unknown is not zero

The roll-up says when a total is partial or assumed.

Kept at `js/rackRollup.js:7`.

## Read only what the file states

Derived totals in an `.ifc` are never read back.

Kept at `js/ifc/ifcToRack.js:8`.

## One roll-up rule

The same code as the contracts computes load, heat and weight.

Kept at `js/rackRollup.js:5`.

## No metal, no rack unit

A concept part cannot go in a rack.

Kept at `js/rackBlock.js:146`.

## Points at the stored rack

A block with a bench reference names the rack and the rig.

Kept at `js/rackBlock.js:44`.

## A missing part is still a type

A stub type with the same GlobalId joins the library later.

Kept at `js/ifc/partTypes.js:6`.
