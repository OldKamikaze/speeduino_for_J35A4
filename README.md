## IMPORTANT: At this moment I have NOT started a car on this version of firmware 

Speeduino forum topic: https://speeduino.com/forum/viewtopic.php?t=6027&start=10

Changes Fot SparkEFI ECU and J35A4 specific: 
1. Fully Sequantial Spark and Injection. [globals.h  IGN/INJ_CHANNELS = 6]
2. Decoder For J35A4. Primary - 12 tooth with 0 skips. Secondary - 4/2. [init.cpp - only J35A4 trigger setup, decoder.cpp - only J35A4 trigger was left]
3. Specific Spark EFI Pinout. [init.cpp file. case 31]
4. ISR(TIMER1_COMPX_vect) was appropriated for 6+6 config from aux, board_avr2560.cpp and .h - remaped

<br>

Not working or tested:
1. VVT
2. Idle Control 

Tested:
1. Dedcoder synced 
2. 6+6 Sequantial firing

<br>

Cylinders Wiring (H - Honda, S - Speeduino)

| Left | Right | 
| --- | --- |
| H1-S1 | H4-S2 |
| H2-S3 | H5-S4 |
| H3-S5 | H6-S6 |

<br><br>


<img src="https://github.com/speeduino/wiki.js/raw/master/img/Speeduino%20logo_med.png" alt="Speeduino" width="600" />

[![Release](https://img.shields.io/github/release/noisymime/speeduino.svg)](https://github.com/noisymime/speeduino/releases/latest)
[![License](https://img.shields.io/badge/license-GPLv3-blue.svg)](https://github.com/noisymime/speeduino/blob/master/LICENSE)
[![Build Status](https://img.shields.io/github/actions/workflow/status/noisymime/speeduino/build-firmware.yml?label=Build%20Status&branch=master)](https://github.com/noisymime/speeduino/actions/workflows/build-firmware.yml)
[![Unit Tests](https://img.shields.io/github/actions/workflow/status/noisymime/speeduino/unit-tests.yml?label=Unit%20Tests&branch=master)](https://github.com/noisymime/speeduino/actions/workflows/unit-tests.yml)
![badge](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/noisymime/d8a449a3f6d3307dab457431512502f9/raw/misra_results.json)
[![Sponsors](https://img.shields.io/github/sponsors/noisymime)](https://github.com/sponsors/noisymime)
[![GitHub commits](https://img.shields.io/github/commits-since/noisymime/speeduino/202310.svg)](https://github.com/noisymime/speeduino/compare/202310...master)
[![https://img.shields.io/discord/879495735912071269 ](https://img.shields.io/discord/879495735912071269?label=Discord&logo=Discord)](https://discord.gg/YWCEexaNDe)

##### A low cost, DIY friendly Engine Management System (ECU) based on the Arduino framework
</div>


## Speeduino
The Speeduino project is a flexible, fully featured Engine Management Systems (EMS aka ECU) based on the low cost and open source Arduino platform. It provides the hardware, firmware and software components that make up an engine management system, all provided under open licenses. With over 1000 installations, Speeduino has matured into a product that meets the needs of the hobbyist and enthusiast community without driving prices to the levels of traditional aftermarket ECUs.

## Documentation
The Speeduino online manual can be found at: https://wiki.speeduino.com

## Where to Buy
[Pre-made Speeduino units/boards are available from a number of official resellers](https://speeduino.com/home/where-to-buy)

These resellers all contribute a portion of sales back to the project to allow for continued development to take place and we encourage sales through them whenever possible. 
 
Of course, being open source, you are free to use the design files provided here to create your own hardware! 

## Support
In addition the manual referenced above, Speeduino has a large and very vibrant community of people to help out with your setup or any questions you might add. 

* [Discord](https://discord.gg/YWCEexaNDe)
* [Speeduino Forum](https://speeduino.com/forum) 
* [Facebook](https://www.facebook.com/groups/191918764521976/)

## Contributors

This project exists thanks to all the people who contribute, both in terms of code and testing provided. If you'd like to get involved, please have a read through [Contributing](contributing.md) and then jump on Discord to discuss things further
