# Design Review 12/28/2026

This review covers the merged schematic. No board has been laid out or built yet.

## Wiring and power

| Problem | Fix |
|---|---|
| The 3.3 V and 1.8 V regulators took their input from a power good signal. Neither would have turned on. | Their inputs now come from 5 V. |
| The 12 V rail was set to 2.0 V. | A 9.09 kΩ resistor sets it to 12 V. |
| The 12 V rail could never turn on. | The FPGA now enables it with `PA_EN`. |
| The 5 V and 12 V rails were missing output capacitors. | Both rails now have them. |
| The old driver amplifier had no ground connection. | A new driver replaces it. |
| The bandpass filter symbol had no pin numbers. | A new filter replaces it. |
| Several signals stopped at their sheet edge. This covered Ethernet, the radio, the flash and power good. | All of them are connected. |

## Battery and charging

| Problem | Fix |
|---|---|
| The board had no battery protection or balancing. | A BQ7791501 protects and balances the four cells. |
| The battery protector could not block charging correctly. | A diode in the charge gate path fixes this. |
| The board could not see the battery temperature. | The battery now uses an MR30 connector with a thermistor lead. The board won't run a pack without a 10 kΩ thermistor. |

## Architecture

| Problem | Change |
|---|---|
| The spec sent samples to a separate DAC over Ethernet, while the schematic also had a radio on board. | The AD9363 on board is the only radio. The DAC port is gone. |
| The Ethernet inputs were gigabit. Pelican only has 10/100. | Two LAN8720A 10/100 inputs. |
| The board had USB hosts that nothing used. | The hosts are gone. USB-C charging stays. |
| The 70 W transistor needed 32 V and a large heatsink for far more power than the link needs. | A PD55015 on 12 V gives up to 5 W. A 0 Ω link bypasses it for a 1 W build. |
| The bandpass filter wasn't available at JLCPCB. | An LFCN-1000+ low pass and a discrete high pass replace it. |
| Several parts weren't available at JLCPCB. | Every fitted part now has a JLCPCB part number. |
| The spec's data rate was higher than the radio link can carry. | Each Pelican now sends 4 Mbps. |
