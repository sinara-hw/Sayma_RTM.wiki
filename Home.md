Sayma is a high-performance Smart Arbitrary Waveform Generator providing 8 channels of [AD9154](https://www.analog.com/en/products/ad9154.html) 16-bit DACs running at up to 1.2GSPS (2.4GHz max DAC clock with 2x interpolation). It is part of the [Sinara](https://github.com/sinara-hw) family of [ARTIQ](https://github.com/m-labs/artiq) hardware originally designed for use in AMO/quantum physics.

Sayma consists of a MicroTCA (uTCA) [AMC](https://github.com/sinara-hw/sayma_amc) providing the high-speed digital logic and a [RTM](https://github.com/sinara-hw/sayma_rtm) holding the data converters and analog front ends. For maximum flexibility, the analog front ends (including optional ADCs) are provided by a pair of plug-in mezzanines (FMC form factor), such as [BaseMod](https://github.com/sinara-hw/BaseMod), each providing 4 DAC channels.

When used with [BaseMod](https://github.com/sinara-hw/BaseMod), Sayma provides 8 channels of phase-coherent RF between 10MHz-400MHz, as well as 8 analog inputs ([LTC2324-16](https://www.analog.com/en/products/ltc2324-16.html) 16-bit, 5MSPS) used, for example, for intensity of phase stabilization. The [MixMod](https://github.com/sinara-hw/MixMod) upconverting mezzanine is also in development for microwave applications.

Syama is currently in v2.0 prototyping. It can be ordered from [Creotech](mailto:sales@creotech.pl). The schematics are [here](https://github.com/sinara-hw/sayma_amc/releases) for the AMC and [here](https://github.com/sinara-hw/sayma_rtm/releases) for the RTM.

## Using Sayma With ARTIQ

While Sayma can can operate as the [ARTIQ](https://github.com/m-labs/artiq) core device, it is typically used as a DRTIO satellite with either [Kasli](https://github.com/sinara-hw/kasli) (via optical fibre) or [Metlino](https://github.com/sinara-hw/Metlino) (via a uTCA rack backplane or optical fibre) acting as the core device. Mounting options include uTCA racks, such as the [NAT Native R9](https://www.nateurope.com/products/NATIVE-R9.html), or low-cost [single-unit enclosures](https://github.com/elhep/MicroTCA-chassis/).

Sayma is flashed as usual using `artiq_flash`. Only the AMC FPGA needs to be flashed as the AMC programs the RTM FPGA at each boot.

### Basic connections

To use Sayma in an R9 chassis ... TO DO

For debugging, it's often useful to operate Sayma on a bench. In this case:
- Provide 12V (5A) to 4-pin AXI (Mini-Fit Jr.) connector J9 on Sayma AMC
- Connect the USB on Sayma AMC to the PC for flashing/UART diagnostics
- Connect a Sayma AMC to the core device via SFP on the AMC front panel

## V2.0 Production

Serial Numbers and PCB modifications post manufacture are [here](PCB-Modifications-and-Serial-Numbers.md).
