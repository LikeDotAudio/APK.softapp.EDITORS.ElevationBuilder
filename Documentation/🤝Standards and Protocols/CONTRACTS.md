# Contracts kept by EDITORS.ElevationBuilder

Line numbers are from the tree at the time of writing.

## The CAD block bridge: `cad.like.audio/host@1`

The schema is in EDITORS.CAD.Like.audio `contract/host@1/`. The client is the vendored `vendor/apk-softapp/apk-softapp.js`. It posts to `location.origin` only, and takes messages from `window.parent` only.

| Item | Value | Kept at |
|---|---|---|
| Block type | `rack_elevation` | `js/rackBlock.js:5` |
| Host link | `connectHost` | `js/elevationApp.js:66` |
| Block fields | block type `rack_elevation`: `id`, `name`, `room`, `totalRu`, `installed[]`, optional `frameWeightKg`, `loadRatingKg`, `rack`, `rig` | `js/rackBlock.js` |
| Editor sends | `editorReady`, `blockChanged`, `blockSave`, `editorClose` | `vendor/apk-softapp/apk-softapp.js:277` |
| Editor receives | `load`, `request` | `vendor/apk-softapp/apk-softapp.js:257` |

## App declaration (`describe`)

Declared with `APKSoftapp.describe()` at `js/elevationApp.js:34`. The `?` button (F1) shows these lists in the page.

### Inputs

| Name | From | Line |
|---|---|---|
| Rack elevation block | the CAD (when opened from a drawing), or via Open: the block .json or its .ifc twin (APKSoftapp.openModel) | 38 |
| Device part types | GET /api/bim/parts/<maker>/<model>.ifc: the IFC type of each installed BIM part, embedded on Save Model | 39 |
| Discovered devices | the bus: things scanners and agents found (kinds in config/discovery.json); each row shows its live state | 40 |

### Outputs

| Name | To | Line |
|---|---|---|
| Rack elevation block | the CAD on Save & Return and on every edit; standalone Save downloads a .json | 43 |
| Model + .ifc twin | 🏗 Save Model: <rack>.json and <rack>.ifc (IFC4X3_ADD2: an EquipmentRack assembly, its IfcFurniture frame, every device at its RU typed by its BIM part, the load / heat / weight roll-ups) | 44 |
| Printed elevation | the printer or a PDF (Print / PDF) | 45 |

### Controls

| Name | How | Line |
|---|---|---|
| Rack name / Total RU / Face | name the rack, set its height, show front or rear | 48 |
| Empty Frame Weight / Static Load Rating (kg) | the frame counts in the rack's weight, not its payload; the payload is checked against the rating (rack_overload) | 49 |
| Scale figure | show or hide the human figure for scale | 50 |
| 📚 Library | install a device from the BIM library (Ctrl+Shift+L, or drag a part onto the rack) at the next free slot that fits its rack units; it keeps its bimId and bimRef; edit start RU, label, W, BTU in the schedule | 51 |
| Auto-Blank Empty Slots / Clear Filler Blanks | fill every gap on this face with blanks, or remove them | 52 |
| Discovered | install what the bus found (1 RU each) that is not in this rack yet | 53 |
| Open / Save Model / Save & Return / Close / Print | header and preview buttons; Open takes the .json or the .ifc, Save Model writes both | 54 |

Problem codes from `contracts/problems/problems.json`: `bad_json`, `bad_input`, `file_unreadable`, `not_in_cad`, `bus_missing`, `save_failed`.

## Files

- `<rack>.json`: the rack block.
- `<rack>.ifc`: `IfcElementAssembly` `EquipmentRack`, its `IfcFurniture` frame, each device typed by its BIM part, and derived roll-ups.

The IFC code is `js/ifc/rackToIfc.js`. It follows ISO 16739-1:2024 (IFC4X3_ADD2) as ISO 10303-21 text.

## HTTP routes used (BIM server)

| Route | Kept at |
|---|---|
| `GET /api/bim/parts/<maker>/<model>.ifc` | `js/ifc/partTypes.js:15` |

## BIM library picker: `apk.bim.library@1`

`window.APKLibrary.pick({filter, multiple})` returns `[{bim, ref}]`. A cancel rejects with `AbortError`. A placed element keeps `bimId` and `bimRef` `{part, url, rev}`. Kept at `js/bimLibrary.js:21` (script address), `js/bimLibrary.js:26` (drag type `application/x-apk-bim`) and `js/bimLibrary.js:27` (Ctrl+Shift+L).

## Bus

`APKSoftapp.discovered()` with `config/discovery.json`; each row shows its live state.

## Configuration files

| File | Keys |
|---|---|
| `config/discovery.json` | `kinds` |

## Shared web files (vendored)

| File | What it gives |
|---|---|
| `vendor/apk-contracts/` | `window.APKContracts`: topic builders, presence rule, problem catalogue, design tokens |
| `vendor/apk-softapp/apk-softapp.js` | `window.APKSoftapp`: host bridge, `describe`, problem cards, `saveModel`, `openModel`, `discovered` |
| `vendor/apk-table/` | `window.APKTable`: every table on the page |
| `/FrontEnd/shared/apk-bus.js` | `window.APKBus`, from the portal, not vendored |

The copies are generated. Do not edit them here. The source is `shared/` in the APK.audio monorepo.

## Exported functions and classes

| Name | Kind | Kept at | What the source says |
|---|---|---|---|
| `autoBlankFace(rack, face = 'front')` | function | `js/autoBlank.js:7` | Auto-blank generator: fills unoccupied rack units on a face with 1U blanking panels. |
| `PICKER_URLS` | const | `js/bimLibrary.js:21` |  |
| `setPickerUrls(urls)` | function | `js/bimLibrary.js:25` | Where this page loads the picker from, in order (a host's config point). |
| `BIM_MIME` | const | `js/bimLibrary.js:26` |  |
| `SHORTCUT` | const | `js/bimLibrary.js:27` |  |
| `loadLibrary({ doc = globalThis.document, urls = pickerUrls } = {})` | function | `js/bimLibrary.js:44` | window.APKLibrary, loading the picker the first time. |
| `bimRefOf(item)` | function | `js/bimLibrary.js:54` | The BIM reference as an element keeps it: {part, url, rev}, plus globalId once ROAD-3579 fills it. |
| `bimFields(item)` | function | `js/bimLibrary.js:63` | {bimId, bimRef} for an element made from a pick or a drop. |
| `pickFromLibrary(opts = {})` | function | `js/bimLibrary.js:69` | Open the library; |
| `isLibraryShortcut(e)` | function | `js/bimLibrary.js:80` | Is this the library shortcut (Ctrl/⌘+Shift+L)? |
| `libraryButton` | function | `js/bimLibrary.js:88` | The 📚 Library button: a click — or Ctrl/⌘+Shift+L anywhere on the page — opens the library and hands each picked {bim, ref} to onItems(items). |
| `readLibraryDrop(e)` | function | `js/bimLibrary.js:121` | {bim, ref} carried by a drop of the picker's drag source, or null. |
| `acceptLibraryDrops(el, onItem)` | function | `js/bimLibrary.js:131` | Let `el` take parts dragged from the library: onItem({bim, ref}, event). |
| `ElevationApp` | class | `js/elevationApp.js:17` |  |
| `buildElevationSvg(rack, options = {})` | function | `js/elevationSvg.js:23` |  |
| `ownSets(file, entity)` | function | `js/ifc/ifcToRack.js:26` | {setName: {prop: value}} of the sets an object carries ITSELF (IfcRelDefinesByProperties), quantities too. |
| `ifcToRack(text)` | function | `js/ifc/ifcToRack.js:65` | The IFC text (or a parsed file) → {rack, rackEntity} / throws a TypeError when it holds no EquipmentRack. |
| `bimApi` | const | `js/ifc/partTypes.js:12` |  |
| `partIfcUrl(pid, base = bimApi())` | function | `js/ifc/partTypes.js:15` | The URL of a part's .ifc type (ids are <maker>/<model>). |
| `partIdsOf(rack)` | function | `js/ifc/partTypes.js:21` | Every part id the rack's devices name. |
| `partTypeEntity(file, partId)` | function | `js/ifc/partTypes.js:26` | The part's type entity in its own .ifc (Tag = the part id, else the only type). |
| `loadPartTypes(rack, cache, { fetchFn = globalThis.fetch, base = bimApi() } = {})` | function | `js/ifc/partTypes.js:36` | Fetch the .ifc types the rack's devices need (cached: pid → text / null). |
| `copyType(W, file, t, { ctx, bodyCtx, unitByKey, contextUnits })` | function | `js/ifc/partTypes.js:59` | Copy one part's type object out of its own .ifc into the writer W: the type, its sets, its nested ports and their sets, keeping their GlobalIds. |
| `readPartType(text, pid)` | function | `js/ifc/partTypes.js:117` | Parse a part's .ifc text and find its type: {file, t} or null. |
| `IFC_SCHEMA` | const | `js/ifc/rackToIfc.js:37` |  |
| `NATIVE_SCHEMA` | const | `js/ifc/rackToIfc.js:38` |  |
| `RU_MM` | const | `js/ifc/rackToIfc.js:39` |  |
| `CATEGORY_TYPE` | const | `js/ifc/rackToIfc.js:43` | A device type by rack category when its part is not in hand (contracts ifc/mapping.json `categories`). |
| `WEIGHT_QTO` | const | `js/ifc/rackToIfc.js:57` | The weight Qto ISO 16739 gives each occurrence entity (EDITORS.PowerChain's table); |
| `NOT_DISTRIBUTION` | const | `js/ifc/rackToIfc.js:70` | Occurrence entities that are not IfcDistributionElement (Pset_ElectricalDeviceCommon does not apply). |
| `ownHeatW(d)` | function | `js/ifc/rackToIfc.js:83` | The heat (W) a row states of its own: BTU/hr ÷ 3.412, unless that is just its power × 3.412 (derived). |
| `rackTag` | const | `js/ifc/rackToIfc.js:106` | The rack's reference and bench ref: what its assembly's Tag and every APK_RackPosition.Rack say. |
| `rackToIfc(rack, { types = {}, fileName = null } = {})` | function | `js/ifc/rackToIfc.js:112` | The rack (the editor's rack: {id, name, room, totalRu, frameWeightKg?, loadRatingKg?, ref?, rig?, installed}) as IFC4X3_ADD2 STEP text. |
| `BLOCK_TYPE` | const | `js/rackBlock.js:5` |  |
| `CATEGORIES` | const | `js/rackBlock.js:6` |  |
| `rackFromBlock(block, rack = {})` | function | `js/rackBlock.js:9` | A rack from a block (the CAD's toEditor.load, or an opened .json); |
| `rackToBlock(rack, now = new Date())` | function | `js/rackBlock.js:46` | The block this rack saves as (toCad.blockSave / blockChanged). |
| `rackMeta(rack)` | function | `js/rackBlock.js:63` |  |
| `nextFreeRu(rack, face, height = 1)` | function | `js/rackBlock.js:72` | The lowest free RU on `face` that fits `height`, or 0 when the face is full. |
| `thingIdentity(t)` | function | `js/rackBlock.js:87` | A discovered thing's identity: MAC, else serial, else the agent — never an IP. |
| `installDiscovered(rack, things, face)` | function | `js/rackBlock.js:97` | Install every discovered thing (APKSoftapp.discovered().things()) that is not in the rack yet, matched by identity, in the next free RU of `face`. |
| `categoryOfPart(bim = {})` | function | `js/rackBlock.js:124` | The rack category a BIM part is shown under (CATEGORIES). |
| `LIBRARY_FILTER` | const | `js/rackBlock.js:141` | What the 📚 Library picker is asked for (ROAD-3604): physical parts only — the library leaves out every category whose IFC mapping is no physical type (Concepts) |
| `notRackable(part = {})` | function | `js/rackBlock.js:148` | Why a BIM part cannot go in a rack unit, or '' when it can (ROAD-3601). |
| `installFromLibrary(rack, item, face, full = null)` | function | `js/rackBlock.js:161` | 📚 A part picked from the BIM library (ROAD-3572: {bim, ref}, `full` the part the ref resolves to when it was read) installed in the next free RU of `face` that  |
| `BTU_PER_W` | const | `js/rackRollup.js:20` |  |
| `deviceNode(d)` | function | `js/rackRollup.js:28` | The row's own figures, as a roll-up node. |
| `rackNode(rack)` | function | `js/rackRollup.js:39` | The rack as a roll-up node: its frame (when it states a weight) and every installed row, both faces. |
| `rackRollup(rack)` | function | `js/rackRollup.js:48` | The rack's roll-up (contracts rollup()): watts, heatW, weightKg, va, partial / unknown counts, overload. |
| `metricText(r)` | function | `js/rackRollup.js:55` | The three metric lines the panel shows: W, BTU/hr (display of heat W) and kg, each saying when it is partial or assumed. |

## Launcher entry and tests

`display.json` names the launcher entry. `npm test` runs `node --test` (`package.json`).

## Audit additions

| Item | Content | Kept at |
|---|---|---|
| Block fields not listed above | `firstUnitMm`, `usableDepthMm`, `widthMm`, `timestamp` (ISO, set on each save) | `js/rackBlock.js:46` |
| `installed[]` row | `id`, `name`, `startRu`, `ru`, `face` (`front`/`rear`), `category`, `powerW`, `btuHr`, `weightKg?`, `identity?`, `isFiller?`, `bimId?`, `bimRef? {part, url, rev}` | `js/rackBlock.js:170` |
| Accepted input forms | `heightU` for `totalRu`; `devices[]` with `label`, `uPosition`, `uHeight` when there is no `installed[]`; `ref` as bench reference when there is no `rack` | `js/rackBlock.js:15` |
| Categories | `Audio, Video, Network, Control, Test & Measurement, Power, Compute, Infrastructure, Filler, Discovered` | `js/rackBlock.js:6` |
| Block file name | `elevation_<name lower case, other than a-z 0-9 becomes _>` | `js/rackBlock.js:67` |
| Ids made | discovered `disc_<identity>`; library `bim_<part>_<n>`; blank `blk_<ms>_<ru>` | `js/rackBlock.js:106`, `js/rackBlock.js:171`, `js/autoBlank.js:25` |
| Table id | `elevation-installed` | `js/elevationApp.js:312` |
| Page global | `window.elevationApp` | `js/elevationApp.js:381` |
| API base override | `window.APK_BIM_API` (default `/api/bim`); request `Accept: model/step, application/x-step` | `js/ifc/partTypes.js:12` |
| SVG hook | each device is `<g class="device-group" data-id="<id>">` | `js/elevationSvg.js:85` |
| Native schema id | `apk.rack_elevation/1`, in `APK_RackElevation.Schema` | `js/ifc/rackToIfc.js:38` |
| IFC sets written | `APK_RackElevation {Schema, RackId, RackRef, Rig}`; `APK_Rack {RackUnits, StaticLoadRating, FirstUnitHeight, UsableDepth, RailStandard}`; `APK_RackPosition {Rack, StartUnit, RackUnits, Face}`; `APK_RackDevice {Category, Part, PartUrl, PartRevision, PartRef, Filler, Identity, DeclaredPower, DeclaredHeatDissipation}`; `APK_Identity {MacAddress}`; `APK_Part {PartId, Category, Stage}` (stub type); `APK_PowerRollup`; `APK_RackQuantities`; `Pset_ElectricalDeviceCommon`; `Pset_SpaceThermalLoad`; `Pset_FurnitureTypeCommon` | `js/ifc/rackToIfc.js:167` |
| Identity rule | an identity that looks like an IP address is not written | `js/ifc/rackToIfc.js:258` |
| Read error | `TypeError` when there is no `IfcElementAssembly` with ObjectType `EquipmentRack` | `js/ifc/ifcToRack.js:68` |

## Audit coverage

Read in full: `js/elevationApp.js`, `js/rackBlock.js`, `js/rackRollup.js`, `js/autoBlank.js`, `js/ifc/rackToIfc.js`, `js/ifc/ifcToRack.js`, `js/ifc/partTypes.js`, `js/elevationSvg.js`, `js/bimLibrary.js` (same bytes, read in EDITORS.BOM), `config/discovery.json`, `display.json`.
Read in part: `index.html` (buttons and script tags), `scripts/` (searched for arguments and environment variables only).
Not read: `css/`, `package.json`, `README.md`, `tests/`, `vendor/`.
