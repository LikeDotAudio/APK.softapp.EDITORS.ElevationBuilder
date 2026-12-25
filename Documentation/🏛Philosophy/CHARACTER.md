# Character of EDITORS.ElevationBuilder

The quotes are lines from this repository.

## Voice

### The units are real

> Rack geometry in mm (1U = 44.45mm, 19" width = 482.6mm, usable width = 450mm)
>
> `js/elevationSvg.js:27`

### It refuses the abstract

> Why a BIM part cannot go in a rack unit, or '' when it can (ROAD-3601). A Concepts part — a flow block, a schematic symbol, an adapter idea: BIM's non-physical category, which IFC maps to no element type — has no metal to occupy a rack unit, so it is refused rather than racked as Audio.
>
> `js/rackBlock.js:144`

### A button that said nothing

> installFromDiscovered() { if (!this.discovery) { the button did nothing before: say why, and Retry reads the bus again S().showProblem(this.discoveryProblem || 'bus_missing', { subject: 'Discovered devices', onRetry: () => this.startDiscovery().then(() => { if (this.discovery) this.installFromDiscovered(); }),
>
> `js/elevationApp.js:226`

### The device height is not guessed

> Install every discovered thing (APKSoftapp.discovered().things()) that is not in the rack yet, matched by identity, in the next free RU of `face`. Its height is not known from the network, so it goes in as 1 RU for the user to set.
>
> `js/rackBlock.js:92`

## Odd choices and why

- A rear device is turned 180 degrees about the vertical axis in the IFC file.
- Heat falls back to power. The result says that it is assumed.

## Scars shared with the family

- The editor uses the one softapp client. It replaced a private block bridge in each editor (see the header of `vendor/apk-softapp/apk-softapp.js`).
- The client shows a problem as a card with a code, a cause, steps and Retry (`showProblem`).
