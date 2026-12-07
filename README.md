# Belt Size Calculator

Free belt size calculator for V-belts and PK multi-ribbed belts — no sign-up, no build step. Open `index.html` in a browser, or enable GitHub Pages and it is live.

**Live demo:** enable GitHub Pages (Settings → Pages → Deploy from branch → `/ (root)`) and share the `github.io` link.

## What it does

1. **Belt length from pulleys (open belt)**
   - Inputs: large pulley pitch diameter D, small pulley pitch diameter d, centre distance C
   - Formula: `L ≈ 2C + (π/2)(D + d) + (D − d)² / (4C)` — a geometric approximation for an open belt, not the catalogue pitch / effective length of every belt
   - Also reverse: enter a known belt length L and solve for C by numeric bisection on the same forward formula, so forward(reverse(L)) = L; wrap angle is then calculated at the solved C, not the entered C. Bisection bounds: lo = (D+d)/2 (pulleys must not overlap), hi starts at max(lo+1, L/2) and doubles at most 50 times; tolerance 1e-6 in the input unit, max 100 iterations; returns no solution when L is at/below the minimum length at lo, hi cannot be expanded far enough, or it does not converge.
   - Also shows small-pulley wrap angle: `θ = 180° − 2·arcsin((D − d) / 2C)`
   - Example (verified): D 200 mm, d 100 mm, C 500 mm → L ≈ 1476.24 mm, wrap ≈ 168.5°

2. **Decode a belt code**
   - Classical: `B52` → B profile 17 × 11 mm, inside length Li 52 in = 1320.8 mm, datum length Ld ≈ 1360.8 mm
   - PK: `6PK1880` → 6 ribs × 3.56 mm = 21.36 mm wide, effective length Le 1880 mm (under the ISO 9981 marking system — some catalogues list pitch / outside length instead, check before ordering)
   - Try also: `A55`, `C100`, `4PK1180`, `7PK1905`

3. **Li ↔ Ld conversion**
   - Typical offsets only (differ by standard and maker — e.g. A 30–34 mm, B 40–45 mm across makers in the sources checked): Z +22, A +30, B +40, C +58, D +75, E +80 mm

## Size chart (ISO 4184 / DIN 2215) — nominal reference values

All dimensions below are nominal reference values, not exact for every maker. Top width, height and datum width vary with the standard version, tolerances and the manufacturer's catalogue — check the maker's catalogue for the belt you are ordering.

| Profile | Top width × height (mm, ref.) | Datum width (mm, ref.) |
|---|---|---|
| Z | 10 × 6 | 8.5 |
| A | 13 × 8 | 11 |
| B | 17 × 11 | 14 |
| C | 22 × 14 | 19 |
| D | 32 × 19 | 27 |
| E | 38 × 23 | 32 |

PK profile: rib pitch 3.56 mm, rib angle 40°, height ~4.8–6 mm (ISO 9981 / IS 15149). Width of an nPK belt ≈ n × 3.56 mm.

Notes: D height is 19 mm in Gates catalogues and 20 mm in some ISO/DIN tables; E top width is 38 mm (Gates) / 40 mm (some DIN tables). Always confirm against the marking on the old belt before ordering.

## Why this exists

Mechanics and buyers search for belt sizes, not for suppliers. This tool answers the search, and links back to the full guides:

- [V Belt Size Chart](https://chinarealshow.com/v-belt-size-chart/)
- [PK Belt Guide](https://chinarealshow.com/pk-belt-guide/)
- [Realshow Belt — chinarealshow.com](https://chinarealshow.com/)

## For buyers

Realshow Belt (Ningbo, since 2000) — automotive & industrial belts, OEM / custom production. Tens of thousands of belt varieties across automotive and industrial belt ranges. See the guides above for the full size charts and RFQ.

## Before publishing — verify

- [ ] ISO 4184 version and classical dimensions (Z–E) against the current standard
- [ ] ISO 9981 / IS 15149 PK profile (3.56 mm pitch, 40°, height) against the current standard
- [ ] Li ↔ Ld offsets against at least two maker catalogues (Gates, Optibelt / ContiTech)
- [ ] D height 19 vs 20 mm and E top width 38 vs 40 mm — keep the note, do not pick one silently
- [ ] All chinarealshow.com links live on the day of publishing

## License

MIT — use the calculator freely, keep the attribution link.
