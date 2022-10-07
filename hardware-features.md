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

_Schematic of the analog current control (simulation available here_ _https://tinyurl.com/mtt5xsmv\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_)\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_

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

_Twist board in buck mode_

The source in the example above is a 40V PV panel which is connected to the high-side. Both legs are driven together, to maximize power transfer and minimize the current ripple. The load in the example is a 12V battery connected to the low-side.

Notice that to operate in DC mode, the converter has a special Neutral to Ground swich (TN_GND) **which must be ON** to allow the power to flow.

### Boost mode

When connected in boost mode, the converter drives power from a low-voltage (up to 80V) source to a high-voltage sink (up to 100V). The image below gives the example of a PV battery charger in boost mode.

![twist_board_boost_mode](uploads/f4a9450237a87b51771e5e28b5157012/twist_board_boost_mode.png "Twist board in boost mode")

_Twist board in boost mode_

The source in the example above is a 40V PV panel which is connected to the low-side. Both legs are driven together, to maximize power transfer and minimize the current ripple. The load in the example is a 72V battery connected to the high-side.

Notice that to operate in DC mode, the converter has a special Neutral to Ground swich (TN_GND) **which must be ON** to allow the power to flow.

### Independent buck-boost mode

Imagine you wish to connect two batteries in parallel. When connected in independent buck-boost mode, the converter drives power from a low-voltage (up to 80V) source to another low-voltage sink (up to 80V). The image below gives the example of a battery to battery connection.

![twist_board_independent_mode](uploads/ef0ba65614b180001c166bf0a8b13465/twist_board_independent_mode.png "Twist board in independent buck-boost mode")

_Twist board in independent buck-boost mode_

The battery connected to leg 1 in the example above is 24V and the battery connected to leg 2 is a 12V. Both legs are driven independently, to allow bi-directional power transfer.

Notice that to operate in DC mode, the converter has a special Neutral to Ground swich (TN_GND) **which must be ON** to allow the power to flow.

### AC mode

Imagine you wish to drive a single phase AC motor. When connected in AC mode, the converter drives power from a high-voltage (up to 100V) source to both low-voltage legs (up to 80V<sub>pk</sub> or 56V<sub>RMS</sub>). The image below gives the example of a battery to battery connection.

![twist_board_AC_mode](uploads/572db628a6749a0b837bc67412046958/twist_board_AC_mode.png)

_Twist board in AC mode_

The battery connected to leg 1 in the example above is 24V and the battery connected to leg 2 is a 12V. Both legs are driven independently, to allow bi-directional power transfer.

Notice that to operate in AC mode, the special Neutral to Ground swich (TN_GND) **must be OFF** to allow the neutral to float.

## The Measurement Block

Power control requires accurate measurements. The TWIST board has 6 different measurements which allow full visibility of its power flow:
| Measurement | Sensor Technology | Sensibility | Signal Bandwidth | Component reference |
|-------------|-------------------|-------------|------------------|---------------------|
| Leg 1 Low-side Voltage | Voltage divider and isolation amplifier | +/- 80V | <span dir="">\~</span>kHz | R + AMC1100 + OPA316 |
| Leg 1 Low-side Current | 1MHz +/- 20A Isolated Hall effect sensor | +/- 10A | 200kHz | ACS730 + OPA316 |
| Leg 2 Low-side Voltage | Voltage divider and isolation amplifier | +/- 80V | <span dir="">\~</span>kHz | R + AMC1100 + OPA316 |
| Leg 2 Low-side Current | 1MHz +/- 20A Isolated Hall effect sensor | +/- 10A | 200kHz | ACS730 + OPA316 |
| High-side Voltage | Voltage divider and isolation amplifier | +120V | <span dir="">\~</span>kHz | R + AMC1311+ OPA316 |
| High-side Current | 120kHz +/- 20A Isolated Hall effect sensor | +/- 20A | <span dir="">\~</span>kHz | ACS712 + OPA316 |
| Leg 1 Temperature | Thermistor-based temperature sensor | <span dir="">-40 to 110°C</span> | Hz |  |
| Leg 2 Temperature | <span dir="">Thermistor-based temperature sensor</span> | -40 to 110°C | Hz |  |

All measurements are conditioned and boosted by an operational amplifier that sends the raw signal from the sensor to the Spin board.  

## The Connectors

## The Feeder Block

### 