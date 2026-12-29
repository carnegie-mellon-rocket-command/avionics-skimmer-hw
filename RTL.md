# RTL constraints

| Item | Constraint |
|---|---|
| TX power | Nothing in hardware limits drive. Full radio output can push the final amplifier past FL801's 10 W rating |
| AD9363 TX attenuation | Start at maximum (89.75 dB). Clamp writes to the value measured for 5 W on a power meter |
| PA_EN | Drive low at reset. Raise only when transmitting: it enables the driver and the 12 V rail |
