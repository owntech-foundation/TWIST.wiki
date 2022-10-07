# Twist features

The TWIST board provides a fully integrated fast prototyping platform for anyone wishing to start learning and/or developing in power electronics. Its multiple features are explained in this page.

## Board sub-systems Overview

There are 4 main sub systems inside the SPIN board.

- The Spin which you can know more about in its repository
- The Communication Block
- The Power Block
- The Measurement Blocks (High and Low Side)
- The Connectors (High and Low Side)
- The Feeder Block

The image below illustrates their interconnection.

```mermaid
flowchart TB
    subgraph TWIST
      direction TB
      B <--> |Data| A[Communication Block]    
      B[Spin] --> |PWM| C1[Power Block]
      D --> |Signals| B
      E --> |Signals| B
      C1 <-.-> |Power| D[High-Side Meas. Block]
      C1 <-.-> |Power| E[Low-Side Meas. Block]
      J[Feeder] 
      D <-.-> |Power| F[High-Side Connector]    
      E <-.-> |Power| G[Low-Side Connector]
end
```

These blocks can be seen on the photo of the TWIST below.

![twist_board_and_sub_blocks](uploads/63842691b82ad53ae3d45e5ff1d1a36b/twist_board_and_sub_blocks.png "View of the twist board and its sub-blocks")

_View of the twist board and its sub-blocks_

### The Communication Block

The communication block deploys an unique communication architecture currently under development at LAAS-CNRS. Combining multiple solutions for exchanging information between two power conveters, this block allows the user to deploy a daisy chain and coordinate multiple power converters.

![twist_communication_daisy_chain](uploads/7f206f78e20d80f6264f87614579f909/twist_communication_daisy_chain.png "Three TWIST boards connected in a Communication and Power Daisy Chain")

_Three TWIST boards connected in a Communication and Power Daisy Chain_

The RJ45 connector deploys 4 different types of communication methods:

* A slow communication via CAN Bus
* A fast communication via RS485 and ModBus
* An ultra-fast analog communication
* A sync signal

Its schematic is shown in the image below.

![RJ45_cable_connection_twist](uploads/bcb8171e6f9e3e279bad4d466a827f05/RJ45_cable_connection_twist.png "Schematic of the RJ45 connector used in the communication block")

_Schematic of the RJ45 connector used in the communication block_

The CAN bus implementation is based on a similar implementation done by LibreSolar in their power converters (a big thanks to Marin Jager).

![libre_solar_can_bus_implementation](uploads/7032473dd3c19ed4d328dffbaab5b485/libre_solar_can_bus_implementation.png "The schematics of the CAN bus implementation done by LibreSolar")

_The schematics of the CAN bus implementation done by LibreSolar_

The RS485 communication allows the power converters to exchange data on a much faster pace, typically using it in their inner control loops.

![RS485_implementation_twist](uploads/49412e0fe401fbd609a0f03524486b58/RS485_implementation_twist.png "The schematics of the RS485 implementation")

_The schematics of the RS485 implementation_

For a much faster current sharing capabilities, an analog bus sharing bus is also available.

![analog_current_sharing_implementation_twist](uploads/ee601bc7f7a4948d86caca927b754bb5/analog_current_sharing_implementation_twist.png "Schematic of the analog current control")

_Schematic of the analog current control (simulation available here_ _https://tinyurl.com/mtt5xsmv_\_)\_

This implementation allows the highest current to yielding block to control the bus and provide its current value to the others. This value can then, in turn be used by other blocks to control their own current/voltage.

### The Power Block

Power conversion is the main feature of the twist board. To achieve a re-programmable and flexible power conversion, the twist board uses a special architecture called dual synchronous buck. The circuit below introduces its main components: 

![twist_power_block_circuit](uploads/ba8520392ccb23bae653d014290a6b55/twist_power_block_circuit.png "Circuit diagram of the power block")

_Circuit diagram of the power block_

This architecture has a high voltage and a low voltage side. On the low side, the converter features two channels, which are then connected in parallel on the high side. This high-side connection allows four main conversion functions :

* Buck mode : Power goes from the low to the high side
* Boost mode : Power goes from the high to the low side
* Independent buck-boost mode : Power can go from leg 1 to leg 2 and vice-versa
* AC mode : Both legs are used together to create a sine wave

### Buck mode

When connected in buck mode, the converter drives power from a high-voltage (up to 100V) source to a low-voltage sink. The image below gives the example of a PV battery charger in buck mode. 

![twist_board_buck_mode](uploads/a7a93897bffacd626fc16470c6a636c5/twist_board_buck_mode.png "Twist board in buck mode")

 

    

### The Measurement Block

### The Connectors

### The Feeder Block

### 

Using a classic USB-C connector, this part allows the user to connect to the computer to either send data and/or power the SPIN board.

![USB_connector_and_TVS_protection_schematic](uploads/dd825e9a58befe3fa5b80cd2afe6e613/USB_connector_and_TVS_protection_schematic.png "An extract of the SPIN schematic showing the USB connector and its associated TVS protection")

_The schematic of the USB connector and its TVS protection._

There are three protections in this board.

1. Electrostatic discharges and Overvoltages protection (TVS)
2. Computer reverse current/voltage protection (Diode)
3. Computer USB port short circuit (PTC fuse)

### The LDO

The USB provides the board with +5VDC power. However, the micro-controller requires +3.3V, which is provided via an onboard low dropout (LDO) component. Its schematics are given in the image below.

![ldo_circuit_schematics](uploads/f3b1cf46cc7e2367497d891e57943d68/ldo_circuit_schematics.png "Details of the schamatics associated with the Low-Dropout feeder embeeded onto the SPIN board")

_The schematics of the LDO implementation used in the SPIN board_

**Important note:** The stability of the LDO requires a dedicated resistor to raise the equivalent series resistance (ESR) of its output capacitor. This is done by resistor R1 in the schematic above.

For safety reasons, a PTC fuse is connected in the input of the LDO to protect the micro-controller from short-circuits.

### The JTAG

A JTAG allows programming the micro-controller when it does not have a bootloader or using advanced debugging features when necessary. Its schematic is shown in the image below.

![jtag_spin_schematics](uploads/b0cb23e23098e3fda6072b0f166455c4/jtag_spin_schematics.png "Details of the schematics associated with the JTAG of the SPIN board.")

_Schematics of the JTAG implementation in the SPIN board_

Notice the pull down resistor needed by the STLINKv3 to operate.

### The micro-controller block

The micro-controller is the brain of the power converter. To drive power electronics, power converters require:

* A high-resolution PWM peripheral to allow very precise control of the voltage, current or power in the input or output,
* A PWM peripheral that supports different types of modulation, mainly left-aligned and center aligned
* A very strict timing of the ADC trigger, which provides a very good control of the noise in the measurements used by the control
* A dedicated floating point unit peripheral for fast calculations needed by complex control loops
* Support for communication peripherals, which provides the power converter with the means of deploying high-level control algorithms

All of these features are present in the micro-controller used in the spin board, the **SMT32G474RE.** It was implemented onto the SPIN with a few support sub-systems, shown in the image below.

```mermaid
graph LR
    subgraph ide1 [STM32G474RE]
    B[HSE] --> G[IC]   
    C[Dec. Cap.] -->G   
    D[BOOT] -->G
    E[RST] --> G
    G --> F[LEDs]
    end
```

#### HSE Oscillator

The High-Speed External Oscillator (HSE) was chosen to match the design present in the nucleoG474RE board. Its schematic is shown below.

![HSE_schematic_spin](uploads/cc39df3b3b596022de67e2e4987412a9/HSE_schematic_spin.png)

_Schematic of the crystal ossilator implemented in the SPIN board_

The capacitors were chosen to match the 24MHz frequency and chosen according to the datasheet criteria explained in the image above.

#### Decoupling Capacitors

Powering the MCU requires not only a +3.3VDC supply from the LDO, but also a good noise rejection. This is achieved with the decoupling capacitors whose schematics is shows in the image below.

![decoupling_capacitors_mcu_spin](uploads/a962a3e36ed702de19d3c3ef29cf121b/decoupling_capacitors_mcu_spin.png "Details of the decoupling capacitors chosen to filter the input voltage of the spin board.")

_Details of the decoupling capacitors chosen to filter the input voltage of the spin board._

A ferrite bead is introduced to filter common mode noise, providing the analog pins with the +3.3VA, which is a stable DC potencial.

A voltage reference of 2048mV is also filtered, providing the board with a clear and stable voltage to be used with its ADC peripherals.

#### The RST and BOOT buttons

Two buttons were deployed in the SPIN board:

* The RESET (RST) used to reset the MCU
* The BOOT buttons used to trigger the bootloader into a mode that allows the user to upload the code

The bootloader function has been developed in a more advanced state, and now it is possible to flash the micro-controller via USB without pressing the button. Their schematic detail is shown in the image below.

![schematic_RST_BOOT_buttons_spin](uploads/c99b4daf92632386227a785a594948c5/schematic_RST_BOOT_buttons_spin.png "Detail of the schematic showing both buttons ")

_Detail of the schematic showing both buttons_

Notice that the gpio used by the bootloader is the PC14 as it provides no advanced feature to the board.

Finally, the MCU will be detailed below by exposing its pins and their functions.

## Pins and roles

The SPIN board gives access to all but one pin of the STM32G474RE. The pins, their names and functions are detailed in the image below.

![schematic_castellated_holes_spin_board](uploads/2b141bb75b5bdb171e031517f9246375/schematic_castellated_holes_spin_board.png "Detail of the pins available at the castellated hole edges of the SPIN board and its inner holes on the right ")

_Detail of the pins available at the castellated hole edges of the SPIN board and its inner holes on the right_

There are several groups of pins available at the edges of the board. Notice that ground pins are regularly connected. This guaranteed a good signal integrity on the board. Also notice that the SPIN board comes with inner holes which can be connected to unlock extra features.

The holes are mainly used for:

* HRTIM PWM pins: available at the `HRTIM_CHXX` pins
* Measurement pins: These pins are the input ports of the microcontroller ADCs. In the current implementation ADC1 and ADC2 are available. Other ADCs will be made available on the longer term, but their pins are already accessible.
* SPI pins: Used to communicated in SPI between micro-controllers
* USART pins: Used as serial communication pins by the micro-controller