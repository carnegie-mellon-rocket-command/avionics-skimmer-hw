# Layout constraints

| Item | Constraint |
|---|---|
| Stackup | Use JLCPCB JLC04161H-7628. The layers are RF and signals, unbroken ground, power, then signals. |
| RF traces | Make them 50 Ω, about 0.35 mm on layer 1. Confirm the width in JLCPCB's impedance calculator. |
| `FL801` low pass filter | Keep it away from `Q801` and its heatsink copper. It handles 10 W at 25 °C but only 3.5 W at 100 °C. |
| `Q801` heat | Its center pad is the source and sheds about 11 W. Add a via array to ground and a path to a heatsink. |
| `Q801` matching | Keep `R809`, `C814` and `C815` tight to the gate. Keep `L811`, `C825` and `C826` tight to the drain. |
| Tuning parts | Leave room to probe and solder `R803` to `R808`, `C812` to `C835` and `RV801`. |
