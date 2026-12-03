# Common Lethality Integration Kit Protocol

## Introduction

The Picatinny CLIK Design Standard is being developed by Combat Capabilities Development Command (DEVCOM) Armaments Center (AC) as a standardized means of pairing lethal payloads to platforms. The purpose of this standard is to minimize the proliferation of physical, electronic, and data interface standards between unmanned platforms and payloads. 

The CLIK ecosystem consists of three primary component types: Platforms, Payloads, and Controllers. One or more Payloads physically attach themselves to a Platform. For the most basic of CLIK systems, that is where the integration effort ends. A fully integrated CLIK system incorporates full sharing of power, safety, and data communication between the Platform, its Payloads, and one or more Controllers. 

CLIK does not limit itself to a single physical interface. Interface attributes like physical mounting, electrical connections, electrical signals, power bus voltage, and data busses are defined by a specific CLIK Payload Interface Type. Core attributes like safety and data communication messaging are kept common to maximize interoperability. The MAVLink Military protocol has been selected as the data communication protocol for CLIK. Its wide adoption, data bus agnostic protocol, and broad availability of services and definitions make it well suited for the goals of CLIK. It is responsible for facilitating command and state data transfer between CLIK devices. This includes configuration of safety devices and black channel transport of the safety state data.

> [!NOTE]
> The information contained in this repository is intended to be used in conjunction with the [Picatinny CLIK Design Standard](https://ac.devcom.army.mil/picatinny-clik/). Additional information including required MAVLink services, device parameters, and timing requirements are documented in Part 2 of the Design Standard.


## Concepts

There a four types of CLIK devices recognized as disctinct MAVLink component types.
* **CLIK_TYPE_PAYLOAD:** a device which attaches to a platform and adds some new functionality to the platform.
* **CLIK_TYPE_PLATFORM:** detects the presence of attached payloads, monitors and controls payload power, assigns one or more system unique component identifiers when a payload powers on, routes MAVLink messages to/from payloads.
* **CLIK_TYPE_SAFETY_CONSUMER:** entity that implements the data sink of a unidirectional safety communication link as defined in IEC 62541-15.
* **CLIK_TYPE_SAFETY_PROVIDER:** entity that implements the data source of a unidirectional safety communication link as defined in IEC 62541-15.

Each CLIK component is identified by its unique combination of System Identifier and Component Identifier. A MAVLink component is identified as being a CLIK device by its [`HEARTBEAT`](https://mavlink.io/en/messages/common.html#HEARTBEAT) [`MAV_TYPE`](https://mavlink.io/en/messages/common.html#MAV_TYPE) field being set to [`MAV_TYPE_CLIK`](../messages/clik.md#MAV_TYPE_CLIK). The custom_mode field is set to the appropriate [`CLIK_TYPE`](../messages/clik.md#CLIK_TYPE).

The CLIK MAVLink definitions are currently implemented as a private extension to the MAVLink Military dialect and are defined in the [clik.xml](../messages/clik.xml) file.

### CLIK Platform

A CLIK Platform implements one or more payload channels corresponding with the number of interfaces it implements per the requirements of a specified CLIK Payload Interface Type. The Platform MAVLink interface provides important information to a controller via the [Parameter Protocol](https://mavlink.io/en/services/parameter.html). This includes: number of payload channels, electrical current limits, and weight capacities. 

The MAVLink messages for the platform primarily provide state data as it relates to the CLIK functionality via the [`CLIK_IDENT`](../messages/clik.md#CLIK_IDENT), [`CLIK_PLATFORM_STATUS`](../messages/clik.md#CLIK_PLATFORM_STATUS), and [`CLIK_PLATFORM_CHAN_STATUS`](../messages/clik.md#CLIK_PLATFORM_CHAN_STATUS) messages. This includes: identification information, state of safety signals, power measurements, and payload communication states for the platform as a whole and for each channel instance. CLIK platforms include the ability to control power output to attached payload(s). Control of power is implemented via the [`MAV_CMD_CLIK_PWR_SET`](../messages/clik.md#MAV_CMD_CLIK_PWR_SET) command.

The CLIK Platform is responsible for assigning unique identifiers when a payload is first powered on as defined in [Payload Initialization](#payload-initialization). Once a payload is configured it is enabled and at that time behaves as a MAVLink component. The CLIK Platform then detects the heartbeats containing the assigned identifiers and routes them in accordance with MAVLink [routing](https://mavlink.io/en/guide/routing.html) guidelines.

### CLIK Payload

A CLIK Payload directly implements the MAVLink Military Generic Payload Protocol. Every CLIK Payload implements exactly one Payload Manager instance which provides access to the Payload's functions and other services. In most cases the Payload is presented with a single payload_id though a Payload developer could choose to represent itself using multiple IDs. One possible use case would be a payload which itself implements additional sub-payloads.

### CLIK Safety

A CLIK Safety Producer and Safety Consumer pair are responsible for recreating inputs captured at the controller on the platform for distribution to attached payloads. The safety data itself is communicated in accordance with IEC 62541-15 (OPC Unified Architecture - Part 15: Safety). Communications are initiated by the Safety Consumer which resides on the platform. A Safety Consumer is configured to request data from a single Safety Provider. It periodically sends requests to the Safety Provider for the current safety data. There are several features incorporated into the IEC standard to ensure detection of faulty data. This includes sequence numbers, a watchdog timer, identifiers, and CRC checks. If the message received in response to a request fails any of these mechanisms the outputs are forced to their fail-safe states.

This functionality is broken out to support the ability to meet the stricter requirements often imposed on safety critical systems. For example, a dedicated hardware component can be developed to collect and transmit the user inputs at the controller. A similar component would receive that data and generate the resultant signals which in turn are provided globally to attached payloads. These components could be developed to meet whatever safety requirements the application requires without imposing those requirements on the system as a whole. The typical use case would be for a payload to use these signals in conjunction with software commands and any payload specific safety interlocks. Additional information on CLIK safety architecture can be found in Part 3 of the Design Standard.

A CLIK Safety entity uses MAVLink communications for two purposes. The first is for configuration and monitoring. The Safety Consumer needs to be configured for the intended Safety Provider.  

TODO
* Identify support messages and commands

### Configuration Examples

The following diagrams show some architectural examples of the MAVLink components making up a CLIK system.

```mermaid
---
title: Platform with single Payload as one Mavlink Component
---
flowchart LR
  subgraph Controller
    USR["Client SW<br/>255/25"]
    SP["Safety Provider<br/>255/60"]
  end
  subgraph Platform
    direction LR
    PI["CLIK Payload<br/>Channel Controller<br/>1/30"]
    SI["Safety Consumer<br/>1/60"]
  end
  subgraph PL1["Payload 1"]
    C1["Payload<br/>Manager<br/>1/40"]
  end
  USR --- PI
  SP --- SI
  PI --- C1
```

```mermaid
---
title: Platform with multiple Payloads as multiple Mavlink Components
---
flowchart LR
  subgraph Controller
    USR["Client SW<br/>255/25"]
    SP["Safety Provider<br/>255/60"]
  end
  subgraph Platform
    direction LR
    PI["CLIK Payload<br/>Channel Controller<br/>1/30"]
    SI["Safety Consumer<br/>1/60"]
  end
  subgraph PL3["Payload 3"]
    C3["Payload<br/>Manager<br/>1/42"]
    C4["Executing<br/>Component<br/>1/43"]
  end
  subgraph PL2["Payload 2"]
    C2["Payload<br/>Manager<br/>1/41"]
  end
  subgraph PL1["Payload 1"]
    C1["Payload<br/>Manager<br/>1/40"]
  end

  USR --- PI
  SP --- SI
  PI --- C1
  PI --- C2
  PI --- C3
  C3 --- C4
```
## Payload Initialization

A Payload can be dynamically added and removed from a platform. This poses a problem for MAVLink as all components on a MAVLink data bus are required to have a unique combination of System and Component identifiers. CLIK addresses this issue by assigning identifiers at payload power on. 

The state diagram below shows the behavior of a CLIK payload data interface on power up. When initially powered on it enters an INIT state where it identifies itself using the Heartbeat Protocol as described above but with a fixed System Identifier set to 1 and Component Identifier set to MAV_COMP_ID_USER1 (25). While in the INIT state the payload only implements the heartbeat and command protocol. The  [`MAV_CMD_CLIK_INIT_SET_IDS`](../messages/clik.md#MAV_CMD_CLIK_INIT_SET_IDS) command is used by the platform to set the payload's system and component identifiers. The first value set is always used as the identifiers for the Payload Manager. The platform continues to send additional unique identifier values. The payload indicates successful assignment by returning MAV_RESULT_ACCEPTED as the MAV_RESULT. Once all required identifiers have been assigned the payload indicates this by returning MAV_RESULT_TEMPORARILY_REJECTED. Invalid identifier values result in a MAV_RESULT_DENIED response. The payload also accepts the SETUP_SIGNING cmd to configure it message signing key. Once configuration of the payload is completed the [`MAV_CMD_CLIK_INIT_START`](../messages/clik.md#MAV_CMD_CLIK_INIT_START) command is issued by the platform to beging normal payload operations. The Payload returns MAV_RESULT_ACCEPTED or MAV_RESULT_TEMPORARILY_REJECTED if the payload has not yet been fully configured. Once the Start command is accepted the payload transitions to its ACTIVE state.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> INIT: Power On
    INIT --> [*]: Power Off
    INIT --> ACTIVE: Start Cmd Accepted
    ACTIVE --> [*]: Power Off
```

The state diagram below shows the behavior of a platform payload channel's data interface. A platform implements one or more channels to communicate with paired payloads and each channel implements its own independant instance of this state machine. Once a channel has detected the presence of a mated payload and supplied it with power it enters its PAYLOAD_INIT state. In this state it listens for the payloads INIT state heartbeat. The channel can then configure and startthe payload. Once the command to start has been sent and confirmed the platform implements the typical MAVLink data bus functions and sets its state to PAYLOAD_ACTIVE. A platform may decide to transition to a PAYLOAD_UNRESPONSIVE state if no heartbeat is received after a period of time. If it becomes necessary to assign new identifiers the platform channel must cycle power to the payload to reset it back to its INIT state.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Channel[1..n]: Power On
    state Channel[1..n] {
        
        PAYLOAD_NOT_DETECTED --> PAYLOAD_DETECTED: Payload Sensed
        PAYLOAD_DETECTED --> PAYLOAD_NOT_DETECTED: Payload Not Sensed
        PAYLOAD_DETECTED --> _ : Payload Powered On
        _ --> PAYLOAD_DETECTED : Payload Powered Off
        _ --> PAYLOAD_NOT_DETECTED : Payload Not Sensed / PowerOff()
        state _ {
            direction LR
            [*] --> PAYLOAD_INIT
            PAYLOAD_INIT --> PAYLOAD_ACTIVE: Start Cmd
            PAYLOAD_INIT --> PAYLOAD_UNRESPONSIVE: No heartbeat detected
        }
    }
    Channel[1..n] --> [*]: Power Off
```
## Payload Initialization

A Payload can be dynamically added and removed from a platform. This poses a problem for payloads which require additional configuration prior to becoming active or for payloads which support . The Payload Initialization Protocol addresses this issue by acting as a lightweight bootstrapping interface for identifying protocol support and performing any configuration steps necessary to bring a given protocol online.

A Payload may be designed to support multiple protocols. It may also support instances of protocols on different interfaces. Which protocols are supported and where they are made available is dependent on the application and the selected Payload Interface Type.

The state diagram below shows the behavior of a CLIK payload data interface on power up. When initially powered on it enters an INIT state where it implements the initialization protocol defined in this section. Once the data interface has been configured and a valid Protocol Enable Cmd has been received the data interface transitions to its ACTIVE state where it implements the selected protocol. Note that while a data interface may support multiple instances of a protocol it only implements one instance of the initialization protocol. For example, a serial port data interface may be the endpoint for multiple MAVLink components, but while in the INIT state it uses a single initialization instance for configuration. Specific data interfaces and details for connecting to the Payload Initialization Protocol are defined in their respective CLIK Payload Interface Type documents of the CLIK Design Standard.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> INIT: Power On
    INIT --> [*]: Power Off
    INIT --> ACTIVE: Protocol Enable Cmd Accepted
    ACTIVE --> [*]: Power Off
```

The state diagram below shows the behavior of a platform channel's payload data interface. A platform implements one or more channels to communicate with paired payloads. Each channel implements its own independant instance of this state machine. Once a platform channel has detected the presence of a mated payload and supplied it with power it enters its PAYLOAD_INIT state. In this state it periodically queries the payload to determine what protocol(s) it implements. The platform can then configure and enable, if applicable, the target protocol. Once the command to enable the protocol has been sent and confirmed the platform implements the selected protocol to sets its state to PAYLOAD_ACTIVE. If a payload is unresponsive it enters the PAYLOAD_UNRESPONSIVE state. It is at the developers discretion if/how additional attempts are made. If it is necessary to change to a different protocol the platform channel must cycle power to the payload to reset it back to its INIT state.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Channel[1..n]: Power On
    state Channel[1..n] {
        
        PAYLOAD_NOT_DETECTED --> PAYLOAD_DETECTED: Payload Sensed
        PAYLOAD_DETECTED --> PAYLOAD_NOT_DETECTED: Payload Not Sensed
        PAYLOAD_DETECTED --> _ : Payload Powered On
        _ --> PAYLOAD_DETECTED : Payload Powered Off
        _ --> PAYLOAD_NOT_DETECTED : Payload Not Sensed / PowerOff()
        state _ {
            direction LR
            [*] --> PAYLOAD_INIT
            PAYLOAD_INIT --> PAYLOAD_ACTIVE: Protocol Enable Cmd
            PAYLOAD_INIT --> PAYLOAD_UNRESPONSIVE: No responses received
        }
    }
    Channel[1..n] --> [*]: Power Off
```


### Initialization Protocol

A simple protocol is implemented to perform initialization. A single start of frame byte is used to indicate the start of the message and a CRC is appended to the end using the MAVLink 16bit algorithm. A single shared message is utilized for both the platform command to a payload and its response. 

| Byte |    Data Type    |     Description                         |
| ---- | --------------- | --------------------------------------- |
| 1    | Start of Frame  | Fixed value of 0xAA hexadecimal.        |
| 2    | Protocol        | Protocol type <br> 0x00 - Core (common to all) <br> 0x01 - MAVLink 2  |
| 3    | REQ/RES         | Platform Request. Payload Response.     |
| 4    | Parameter 1     | Command/Result specific parameter 1     |
| 5    | Parameter 2     | Command/Result specific parameter 2     |
| 6    | Parameter 3     | Command/Result specific parameter 3     |
| 7    | Parameter 4     | Command/Result specific parameter 4     |
| 8    | CRC LSB         | LSB of CRC for bytes 1 through 7.       |
| 9    | CRC MSB         | MSB of CRC for bytes 1 through 7.       |


All Payload Initialization Message transactions are executed as a request/response pattern with the platform sending a request to the payload and the payload returning a response. Messages with an invalid CRC are silently discarded. Accepted messages received by a payload are responded to with matching Protocol and REQ/RES fields and Parameter fields set as indicated by the message. A rejected message is indicated by setting the Protocol field to 0x00 and the REQ/RES field to the appropriate error code from the table below.

|         Error        | REQ/RES Value |
| -------------------- | ------------- |
| Unsupported Protocol |  0xC0         |
| Unsupported Command  |  0xC1         |
| Invalid Parameter    |  0xC2         |
| Not fully configured |  0xC3         |
| Interface Unavailable|  0xC4         |
| Instance not used    |  0xC5         |

### Core Commands

The core message set implements the basic functions that all CLIK payloads must support while in the initialization state. These messages determine what protcols are available and enable activation of the desired protocol.

|    Command Name      | REQ/RES Value |
| -------------------- | ------------- |
| Protocol Type Count  |  0x00         |
| Protocol Definition  |  0x01         |
| Set Platform Channel |  0x02         |
| Protocol Enable      |  0x03         |

The **Protocol Type Count** message retrieves the number of protocol types supported by the payload on the current interface. The request message contains no parameters. The response message populates Parameter 1 with the number of types supported by the payload on the current interface.

The **Protocol Definition** message retrieves the definition for a selected ayload supported protocol type. The request message populates Parameter 1 with an identifier. A payload assigns each supported protocol type a unique identifier starting at 1 and incrementing sequentially. The response message populates Parameter 1 with the requested instance identifier. Param 2 is set with the protocol code as defined by the Protocol field of the Payload Initialization message. Parameters 3 and 4 are reserved for use by the indicated protocol type.

The **Set Platform Channel** message tells the payload what platform channel it is assigned to. The request message populates Parameter 1 with the platform channel and the response returns no parameters. This data is provided to the payload so it is available for future reporting, if needed, by its other supported protocols.

The **Protocol Enable** message enables the protocol indicated by the identifier set in Param 1. Once the protocol is activated the Initialization Protocol is no longer supported and control is transfered to the indicated protocol.

### MAVLink Initialization Commands

MAVLink requires that every device on a MAVLink bus be assigned a unique combination of System ID and Component ID. The expectation is that all devices on a Platform share a common System ID. While MAVLink provides guidance on how components can determine the System ID it does not define any mechanisms to dynamically assign Component IDs. The MAVLink Initialization messages described here provide the means to set those IDs prior to enabling communication.

A CLIK platform stores a reserved pool of Component IDs to assign to mounted Payloads. MAVLink supports payloads implementing multiple MAVLink interfaces so a platform must reserve more identifiers than just its channel count to support this. The platform incrementally assigns identifiers until the payload indicates that all instances are assigned. At this point the payload data interface, and all its MAVLink components, can be enabled via the Payload Enable request.


|    Command Name         | REQ/RES Value |
| ----------------------- | ------------- |
| MAVLink Component Count |  0x00         |
| MAVLink Get Identifiers |  0x01         |
| MAVLink Set Identifiers |  0x02         |

The **MAVLink Component Count** message retrieves the number of MAVLink component instances supported by the payload. The request message contains no parameters. The response message populates Parameter 1 with the number of MAVLink components the payload implements.

The **MAVLink Get Identifiers** message retrieves the system and component identifiers for a selected payload MAVLink component. The request message populates Parameter 1 with an instance value. A payload assigns each MAVLink component with an instance value starting at 1 and incrementing sequentially. The response message populates Parameter 1 with the requested instance identifier. Param 2 is set with the current system identifier and Param 3 is set with the current component identifier.

The **MAVLink Set Identifiers** message sets the system and component identifiers for a selected Payload MAVLink component. The request message populates Parameter 1 with an instance value, Parameter 2 with the desired system identifier, and Parameter 3 with the desired component identifier. The response message populates Parameter 1 with the requested instance identifier, Parameter 2 with the current system identifier, and Parameter 3 with the current component identifier.