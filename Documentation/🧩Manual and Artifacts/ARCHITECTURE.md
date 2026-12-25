# Architecture of EDITORS.ElevationBuilder

Plain ES modules and one HTML page. No build step. No server of its own.

## Flow

```text
index.html
  vendor scripts: APKContracts, APKBus (from the portal), APKSoftapp, APKTable
  js/elevationApp.js  (the page)
    -> js/rackBlock.js  (model)
    -> js/ifc/rackToIfc.js  (IFC twin)
  parent window (CAD)  <-- cad.like.audio/host@1: rack_elevation -->  this page
```

## Modules

| File | Lines | First line of its own description |
|---|---:|---|
| `js/autoBlank.js` | 39 | Auto-blank generator: fills unoccupied rack units on a face with 1U blanking panels. |
| `js/bimLibrary.js` | 138 | 📚 THE BIM LIBRARY, CALLED UP HERE (ROAD-3572). The owner, 2026-11-06: "anytime there |
| `js/elevationApp.js` | 383 | No header comment |
| `js/elevationSvg.js` | 122 | No header comment |
| `js/ifc/ifcToRack.js` | 137 | OPEN .IFC — a rack written by rackToIfc.js (or by DATABASE.server.BIM for a rack on the bench: the same |
| `js/ifc/partTypes.js` | 124 | THE DEVICES' PART TYPES — every device installed from the BIM library is an occurrence of its part, and the |
| `js/ifc/rackToIfc.js` | 328 | SAVE .IFC — the rack as one IFC4X3_ADD2 model (IFC-CORE-DELTAS racks-1/2, power-3; ROAD-3582/3583), the shape |
| `js/rackBlock.js` | 185 | The rack_elevation block, in and out — no DOM, no bus, so the tests drive it. |
| `js/rackRollup.js` | 66 | THE RACK'S LOAD, HEAT AND WEIGHT (IFC-CORE-DELTAS power-3, ROAD-3582), by the |

## State and tests

The page holds the model in memory. It writes nothing to `localStorage`. Tests run under Node with `npm test`; they drive the model, the IFC writer and the host link without a browser.
