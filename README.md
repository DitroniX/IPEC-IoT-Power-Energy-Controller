# IPEC ESP32 ATM90E32 IoT Power Energy Controller and Monitor SDK

<!-- ditronix-project-overview -->
IPEC is the original power-energy monitoring and controller project, combining multi-phase measurement with control and expansion outputs.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/ipec/) · [Code docs](https://docs.ditronix.net/code/IPEC-IoT-Power-Energy-Controller/) · [GitHub Wiki](https://github.com/DitroniX/IPEC-IoT-Power-Energy-Controller/wiki) · [Board updates (GitHub Wiki)](https://github.com/DitroniX/IPEC-IoT-Power-Energy-Controller/wiki/Updates) · [Discussions](https://github.com/DitroniX/IPEC-IoT-Power-Energy-Controller/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Generation | Superseded project; newer energy monitors are linked below. |
| Monitoring | Three-phase or multiple single-phase measurement arrangements. |
| Control | DAC, PWM, MPPT-related and I²C expansion options. |
| Controller | ESP32-based board configurations. |
| Resources | Original firmware, setup guidance and hardware references. |
<!-- /ditronix-project-at-a-glance -->

### NOTE: This version has now been superseded by:

- [IPEM S3-AI](https://github.com/DitroniX/IPEM-S3-AI-ESP32-S3-IoT-Ethernet-Mains-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/ipem-s3-ai/)
- [IPEM SIX](https://github.com/DitroniX/IPEM-SIX-ESP32C5-ATM90E32-IoT-Mains-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/ipem-six/)
- [IPEM Plus](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/ipem-plus/)
- [IPEM NB-IoT](https://github.com/DitroniX/IPEM-NBIoT-ESP32C5-ATM90E36-SIM7070G-GPRS-IoT-Mains-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/ipem-nb-iot/)
- [EPEM E32](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/epem/)
- [EPEM E36](https://github.com/DitroniX/EPEM-Ethernet-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/epem/)
- [IPEM PiHat](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/ipem-pihat/)
- [IPEM PiHat Lite](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor) — [Documentation](https://docs.ditronix.net/projects/ipem-pihat/)

**[Compare DitroniX mains power and energy monitors](https://ditronix.net/pages/compare-mains-power-energy-monitors)** to choose a model for your sensing, connectivity and control requirements. Features and outputs differ between models.

The S3-AI, SIX, Plus, NB-IoT and EPEM models include embedded MCUs. PiHat and PiHat Lite use a Raspberry Pi or another external controller.

This repository retains documentation and firmware for the original IPEC board.

-----------



**IPEC** is an **IoT Power Energy Monitor and Controller.** 3 Phase, or 3 x Single Phase with DAC/PWM/MPPT/I2C Expansion Port Outputs

**250112 UPDATED FIRMWARE**: [**FliX**](https://github.com/DitroniX/FLIX-DitroniX-Power-Energy-Monitors-Firmware) is an Integrated Firmware for DitroniX Power Energy Monitor SDK Boards

**IPEC Overview**
![IPEC](https://github.com/DitroniX/IPEC-IoT-Power-Energy-Controller/blob/main/Datasheets%20and%20Information/IPEC%20Power%20Energy%20Monitor%20Board%20Overview.jpg)

**DitroniX.net Power Energy Monitor Boards SDK Overview**
![Display-Type-B](https://ditronix.net/wp-content/uploads/2023/08/DitroniX.net-Power-Energy-Monitor-Boards-SDK-Overview-scaled.jpg?raw=true)

 The **IPEC IoT Power Energy Controller** board main features:
 - **Compact** and **Flexible Design** SDK Board
	 - All connections are **low voltage**, for **safe operation**
	 - **Easy to interface**
 - *Optional* **Espressif** **ESP32** **WROOM**
	 - **ESP32-WROOM-32E-N4** 
		 - Integral Antenna Wireless and Bluetooth  
	 - **ESP32-WROOM-32UE-N4** 
		 - Ext Antenna - U.FL Socket 
		 - Wireless and Bluetooth
 - **ATM90E32** Energy Monitor 
	 - 3 x Phases Line CT Clamp Input  
		 -  Example YHDC SCT013000
	 - 3 x Voltage Sensing Inputs (AC RMS)
		 - Can be used with Single Phase, or Multi AC Inputs (For Split or 3Phase)
		 - Normally Taken from AC Power Input (by Default)
	 - Power Modes Settings
 - **MCP4728** DAC
	 - 12bit I2C DAC
	 - Four Independent Buffered Output Channels
	 - Configured for Default DAC Out, or Modulated (Example MPPT)
		 - Configurable Solder Pads
	 - On-Board DAC EEPROM (For DAC Codes and Addressing)
	 - Can be configured to drive DAC based on CT Clamp Current / Power
 - **24C64** EEPROM I2C
	 - Parameter Settings
	 - Logging
 - **OLED I2C**
	 - I2C Interface
	 - OLED I2C Connector
		 - Configurable Power Pins
 - **AC Low Voltage** Input (for Safety)
	 - Standard 2.1mm Jack Socket
	 - Power safely derived from a SELV / Wall AC/AC Power Supply 
		 - 8 to 12V AC RMS (Nominal 12V)
		 - Examples GreenBrook DAT01A or TLC TC TR7
 - Onboard **3V3 DC SMPS** Power Supply
	 - Power taken from AC Input, or USB 5V
 - Arduino **Wemos D1 Compatible** USB Interface
	 - On-board Micro USB Socket
	 - Flashing and Programming
	 - Example wemos_d1_mini32
	 - Can also used to power the board
	 - Debugging
 - **Expansion Port**
	 - Configurable and Flexible Port
	 - DAC Outputs
	 - I2C Interface
	 - 3v3 Power
	 - Standard JST SH 6 Way Header
 - **USER GPIO/UART**
	 - 2 GPIO for User (GP16 and GP17)
	 - UART Interfacing (UART 2)
 - **Reset Button** 
 - User **Programmable Button** 
 - **RGB Status LED**
	 - User Configurable
 - **Power LED**
	 - On 3V3 
 - **ATM CT LEDs**
	 - CF1 - Active 
	 - CF2 - ReActive
	 - CF3 - Fundamental
	 - CF4 - Harmonic
 - **Configuration**
	 - Solder Pads on Rear of PCB.
 - PCB designed to fit neatly into an BMC enclosure 
	 - Also allows for the display to be included, or not. 
 - **Firmware - Code**
	 - Full Example Code in GitHub
	 - Source Code Based on IPEM
	 - Publish to MQTT
	 - Publish to Domoticz
	 - Publish to ThingSpeak
	 - Drive DAC for PWM / Voltage or MPPT Based on CT Readings
 - **Size** 70 mm x 53 mm
## **Purchase**

Check the DitroniX website for IPEC boards, kit options and compatible accessories. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/IPEC-IoT-Power-Energy-Controller/discussions) for questions and feedback |
| [Datasheets and information](Datasheets%20and%20Information/) for hardware documentation | [Issues](https://github.com/DitroniX/IPEC-IoT-Power-Energy-Controller/issues) for bug reports and fixes |
| [Certification](Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://github.com/DitroniX/IPEC-IoT-Power-Energy-Controller/wiki) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>
