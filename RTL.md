# RTL constraints

| Item | Constraint |
|---|---|
| Transmit power | Hardware doesn't limit it. Full radio output can push the final amplifier past the 10 W rating of `FL801`. |
| AD9363 transmit attenuation | Start at the maximum, 89.75 dB. Never set it below the value that gave 5 W on a power meter. |
| `PA_EN` | Hold it low at reset. Raise it only while transmitting. It turns on both the driver and the 12 V rail. |
