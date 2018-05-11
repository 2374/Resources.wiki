## Introduction

This page was originally created in the off-season in our 2017 to 2018 season by your local software savior, Nicolas Espinoza. Ironically enough, I will probably be the only one actually reading this article in the future. While some parts of these page may seem very obvious or simple, this page is created to be easy to understand and simple. This page would also be extremely useful in the case of my absence.

These tutorials are written from my memory and therefore not 100% reliable. Please refer to the sources at the bottom of this page for the original unedited steps if necessary. If there is an issue that you encounter that I do not address, please edit this page to help future users with your solution.

The following tutorials are written in order.

## 1. Flashing the Radio

**Materials**
- Radio to flash
- Power cable for radio
- Ethernet cable
- Ethernet to USB adapter

**Procedure**
- Download latest version of _FRC Radio Configuration_ from the Links section this page
- Open the downloaded Wizard, and click through all steps, no configuration is needed 
- After Wizard is finished, turn off WiFi from the settings or hotbar
- Connect Ethernet with adapter into USB on the computer, and also plug in the radio power cable
- Open the _FRC Radio Configuration Utility_ application created by Wizard on the desktop
- Select a Network Interface, which should be named something similar to _Local Area Connection_
- If multiple options appear for first step, consider viewing the Troubleshooting section on this page
- Enter 2374 in the team number field, and no additional configuration should be necessary
- Unplug the power cable to the radio
- Press the “Load Firmware” button, then when prompted, plug in the power cable back into the radio
- Wait until the small window prompts saying that it has successfully finished the flash
- Press the "Configure" button, then wait until prompted that it has successfully finished
- Unplug the power cable to the radio then disconnect the ethernet cable
- Repeat for multiple radios

## Links

#1 FRC Radio Configuration: https://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/144986-programming-your-radio#download_the_software

## Troubleshooting

#1 Multiple Network Interfaces: https://wpilib.screenstepslive.com/s/4485/m/getting_started/l/144986-programming-your-radio#Troubleshooting-Disabling-Network-Adapters

## Sources

#1 Flashing the Radio: https://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/144986-programming-your-radio