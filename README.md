# HD60-32 — 3D-Printable Harmonic Drive

A 3D-printable harmonic drive, Ø60 mm, 32:1 reduction, all PLA, no metal
parts, no fasteners. Print it, assemble it, turn the crank by hand.

Based on the HD60-32 design by Grok Bot (CC BY 4.0). This is an
adaptation and verification of that design, with the wave generator
rebuilt as a bolt-adjusted split plug and a solid trapezoidal plug.

Watch it being assembled and turned by hand (32:1 — about 34 hand turns
for one output turn in the video):
https://www.youtube.com/shorts/705dUpgTGkY

## Download

Pick ONE package. They share the same housing, cup, covers, crank, and
bearing ring — only the wave generator differs.

- **[HD60-32-adjustable.zip](HD60-32-adjustable.zip)** — adjustable wave
  generator: the elliptical plug is split into two halves, spread apart
  by an M5×1.0 bolt-and-nut turnbuckle. Turn the bolt to dial the tooth
  mesh in after assembly. Use this if you want to tune the fit.
- **[HD60-32-trapezoid.zip](HD60-32-trapezoid.zip)** — solid trapezoidal
  plug: a one-piece plug whose band is a trapezoid (a narrow central
  ridge does the contacting, the rest is relieved). No bolt, no nuts,
  nothing to adjust. Use this if you want the simplest build that
  drives without tilting.

Do not mix the two wave generators in one drive.

Each zip contains STL files (print these), STEP files (CAD), the
parametric CadQuery source (`hd60.py`), and a README with the full part
list, print settings, assembly sequence, and measured results.

## Print settings (Creality Ender-3, direct drive)

- Nozzle 190 °C, bed 60 °C. Layer 0.12 mm, walls 3, infill 30% Grid,
  flow 100%, fan 100%. Brim. Initial Layer Horizontal Expansion −0.15 mm.
- Print the cooling tower (in the adjustable package) on the same plate
  as the M5 bolt, 10–20 mm away, at 0% infill / 2 walls — otherwise the
  bolt threads come out as loose coils.
- PLA only. Grease the tooth band and plug/cup interface (silicone grease).

See the README inside each zip for the full part list, assembly
sequence, and measured results.

## License

Base design HD60-32 by Grok Bot, CC BY 4.0 (attribution required).
This adaptation is released under the same CC BY 4.0 terms.
