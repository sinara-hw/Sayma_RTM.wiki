Serial Numbers and PCB modifications post manufacture are [here](https://github.com/sinara-hw/Sayma_RTM/wiki/PCB-Modifications-and-Serial-Numbers). 

# Sayma Smart Arbitrary Waveform Generator 

Sayma is a smart arbitrary waveform generator, providing 8 channels of 1.2 GSPS 16-bit DACs (2.4 GHz DAC clock) and 125 MSPS 16-bit ADCs. It consists of an AMC, providing the high-speed digital logic, and a RTM, holding the data converters and analog components.


# Features

* May be used in a uTCA rack or stand-alone operation with fibre-based DRTIO link
* Analog input and output front-ends provided by plug-in [analog front-end modules](SaymaAFE) (eg BaseMod) for maximum flexibility.
* Extremely flexible [clocking options](SinaraClocking)
* Flexible feedback to SAWG parameters planned. Specification [here](Servo).

## Key RTM Components
* **DAC**: AD9154 4-channel high-speed data converter 
    * data rate is 1.2 GS/s at 16-bit
    * clock is up to 2.4 GHz (1x, 2x, 4x and 8x interpolating modes)
    * supports mix-mode to emphasize power in 3rd Nyquist Zone
    * interface is 8-lane JESD204B (subclass 1)
    * power consumption is 2.11 W
    * each Sayma has 2 AD9154 

* **clock generation**: (summarized [here](SinaraClocking))
    * Sayma has several distinct clock domains
        * DAC, JESB204B output clock
        * LO for analog mezzanines
    * These clocks may be generated using a low phase noise [Clock Mezzanine](ClockMezzanines) PCB. 
* **clock distribution** 
    * HMC830 SPI fractional-N PLL

v1.0 of the Sayma RTM board
![v1.0](https://raw.githubusercontent.com/wiki/sinara-hw/meta/images/Sayma%20rtm%20top%20with%20moodules.PNG)
