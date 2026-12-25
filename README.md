# EDITORS.ElevationBuilder — Equipment Rack Elevation Builder

**Read:** [User manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) · [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md) · [Character](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md) · [Design ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

**Wiki:** [Documentation/README.md](Documentation/README.md) — principles, architecture, delivery.

Equipment Rack Elevation Builder: design 19-inch 42U equipment racks, snap equipment modules to rack units (RU), inspect RU clearance, calculate power consumption and thermal BTU heat loads, view front/rear elevations, and export rack schedules.

| | |
|---|---|
| **Opens** | the OS shell (Design → Racks & Infrastructure), or `index.html` standalone |
| **Build** | none — plain web files; `npm test` |
| **Ships** | baked into WEB.Frontend-Assets (`up-stack.sh WEB.Frontend-Assets`), served at `:8080/Softapps/EDITORS/EDITORS.ElevationBuilder/` |

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 3/3 since 2026-11-12 00:27 EST — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
