# Layout constraints

| Item | Constraint |
|---|---|
| Stackup | JLCPCB JLC04161H-7628: RF and signals / unbroken ground / power / signals |
| RF traces | 50 Ω, about 0.35 mm on layer 1 (confirm with JLCPCB's impedance calculator) |
| FL901 low-pass (LFCN-1000+) | Rated 10 W at 25 °C, 3.5 W at 100 °C. Place away from Q901 and its heatsink copper |
| Q901 (PD55015-E) | Center pad is the source and sheds about 11 W: via array to ground and a heatsink path |
| Q901 matching | Keep R909, C914, C915 at the gate and L911, C925, C926 at the drain, as short as possible |
| Tuning parts | Leave probe and soldering access around R903–R908, C912–C935 and RV901 |
