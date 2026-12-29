# Layout constraints

| Item | Constraint |
|---|---|
| Stackup | JLCPCB JLC04161H-7628: RF and signals / unbroken ground / power / signals |
| RF traces | 50 Ω, about 0.35 mm on layer 1 (confirm with JLCPCB's impedance calculator) |
| FL801 low-pass (LFCN-1000+) | Rated 10 W at 25 °C, 3.5 W at 100 °C. Place away from Q801 and its heatsink copper |
| Q801 (PD55015-E) | Center pad is the source and sheds about 11 W: via array to ground and a heatsink path |
| Q801 matching | Keep R809, C814, C815 at the gate and L811, C825, C826 at the drain, as short as possible |
| Tuning parts | Leave probe and soldering access around R803–R808, C812–C835 and RV801 |
