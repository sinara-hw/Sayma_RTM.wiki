Phase stability and reproducibility over time and between power cycles is a key part of the design specification for Sayma. Our target is phase stability is <1°, with 0.1° being our "stretch" target. For RF at 400MHz (roughly the max frequency for Sayma in baseband mode) these correspond to timing stability at the level of 7ps/0.7ps respectively.

## Si5324 Time Distribution

In the current ARTIQ implementation (as of [2538840](https://github.com/m-labs/artiq/commit/2538840756ee76ee49a72dc714361f25be2170ff)) we clock the DACs from the DRTIO clock recovered by the SI5324. This introduces both variation between power cycles (due to the digital phase shifters used in the DRTIO "Si-Phaser") and longer-term instability (e.g. due to ambient temperature variations). This is expected to limit the overall system performance although, better results will likely be achieved in future versions of ARTIQ that make use of the WR-PLL (the hardware is already present on this version of Sayma).

## Kasli -> Sayma RF Stability Measurement

- Using the Si5324 recovered clock as the HMC830 reference clock
- Kasli as ARTIQ core device, Sayma as a DRTIO Satellite
- Phase detector: MCL mixer (?) and high-resolution DMM (Keysight 34470A)
- Kasli MMCX clock output (125MHz, ?dBm) used to drive mixer LO
- Sayma + BaseMod output RF (125MHz, ?dBm) used to drive mixer RF port
- Mixer IF connected to DMM

### Results

### Future Work

Repeat with WR PLL.
