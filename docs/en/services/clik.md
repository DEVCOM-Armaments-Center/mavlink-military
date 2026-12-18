# Common Lethality Integration Kit Protocol

## Introduction

The Picatinny Common Lethality Integration Kit (CLIK) Design Standard defines common mechanical, electrical, safety, and data interfaces between platforms and replaceable payloads. MAVLink 2 with the MAVLink-M dialect is the CLIK data protocol.

This service uses the first of the CLIK integration patterns considered by the working group:

- the Platform Interface Module (PIM) implements the MAVLink-M Generic Payload Manager presented to controllers;
- each attached payload implements a small, private CLIK device interface over its physical payload channel; and
- the PIM translates between that device interface and the Generic Payload service.

A controller therefore discovers and operates payload functions through the PIM's Generic Payload Manager. It does not need payload-specific catalogue logic. Standard MAVLink services implemented by a payload module, such as the Camera or Gimbal protocols, can still be referenced by service bindings in the PIM's payload catalogue.

> [!NOTE]
> This document is used with the [Picatinny CLIK Design Standard](https://ac.devcom.army.mil/picatinny-clik/). The Design Standard defines physical interfaces, device parameters, timing, electrical limits, and safety requirements that are outside this service.

The private CLIK definitions are in [`clik.xml`](https://github.com/DEVCOM-Armaments-Center/mavlink-military/blob/payloadmgr-on-platform/clik.xml).

## Architecture

### Platform and Payload Manager

A CLIK platform has one or more independently controlled physical payload channels. The PIM:

- detects attachment through the physical CLIK interface;
- controls channel power;
- terminates the private CLIK payload service on each channel;
- associates received payload data with the physical ingress channel;
- validates and stores complete payload catalogue snapshots;
- allocates manager-local Generic Payload identifiers and epochs;
- publishes Generic Payload reports and Component Metadata to controllers; and
- translates authorized Generic Payload operations to the owning payload module.

The PIM's MAVLink system/component pair identifies the Generic Payload Manager. The `payload_id` and `function_id` values it allocates are logical identifiers, not MAVLink routing addresses.

### Payload, modules, and functions

One physical CLIK channel contains one physical payload. A payload has:

- one base module that implements the private CLIK catalogue service;
- zero or more additional modules; and
- one or more functions owned by those modules.

A module is a MAVLink component and therefore every module that sends MAVLink has a source system ID and component ID in the MAVLink header. The base module advertises `MAV_PROTOCOL_CAPABILITY_CLIK_PAYLOAD` in `COMPONENT_INFORMATION_BASIC`. Other modules advertise the standard services they implement.

The payload is not a Generic Payload Manager. Its module component IDs identify MAVLink endpoints for discovery, routing, and optional bound services. The PIM remains the owner of the Generic Payload IDs and operation exchange presented to controllers.

Module addresses used in service bindings must be unique in the MAVLink routing domain in which those services are exposed. The PIM assigns them from a platform-managed component-ID pool during link-local commissioning. The assignment lasts only for the powered attachment lifetime and is recreated after every payload power cycle.

### Component discovery

CLIK roles are capabilities rather than `MAV_TYPE` values. A newly discovered non-autopilot component is queried for `COMPONENT_INFORMATION_BASIC`:

- `MAV_PROTOCOL_CAPABILITY_CLIK_PLATFORM` identifies a CLIK platform component; and
- `MAV_PROTOCOL_CAPABILITY_CLIK_PAYLOAD` identifies the base module that serves a payload catalogue.

`COMPONENT_INFORMATION_BASIC` also supplies vendor, product, serial-number, and version information, so the CLIK service does not duplicate those fields in a custom identification message.

Before commissioning, the base module uses the fixed link-local bootstrap identity system 1/component 99. Bootstrap traffic is consumed on the physical payload connector and is never learned by the platform router or forwarded to another payload channel or the controller network. Component 99 is therefore excluded from the platform's assignable pool.

## Channel power and discovery lifecycle

Payload power is off when the PIM starts. Detecting the physical CLIK loopback reports that a payload is attached but does not power it automatically. A controller or platform policy explicitly commands channel power with `MAV_CMD_DO_CLIK_PWR_SET`.

After power is enabled, the PIM waits for the electrical and UART settling interval, opens the MAVLink link, discovers the base module, and requests a catalogue. Power-off or physical detach immediately invalidates the channel's catalogue, routes, pending transfers, and operations.

```mermaid
stateDiagram-v2
    [*] --> NotDetected
    NotDetected --> DetectedOff: CLIK loopback detected
    DetectedOff --> Discovering: channel power commanded on
    Discovering --> Commissioning: CLIK base module discovered
    Commissioning --> Cataloguing: component assignments committed
    Cataloguing --> Active: complete catalogue committed
    Discovering --> Unresponsive: discovery timeout
    Commissioning --> Unresponsive: assignment retries exhausted
    Cataloguing --> Unresponsive: transfer retries exhausted
    Active --> Commissioning: payload restart/bootstrap observed
    Active --> Cataloguing: catalogue revision changed
    Unresponsive --> Discovering: retry
    Discovering --> DetectedOff: power off
    Commissioning --> DetectedOff: power off
    Cataloguing --> DetectedOff: power off
    Active --> DetectedOff: power off
    Unresponsive --> DetectedOff: power off
    DetectedOff --> NotDetected: payload detached
```


## MAVLink component commissioning

MAVLink requires every source component ID to be unique within its system, but it does not define a dynamic allocator. CLIK therefore assigns payload module identities over MAVLink before enabling normal routing.

The platform owns a configured pool of component IDs within the privately managed MAVLink range. The initial PIM profile uses components 69 through 98; component 99 is the bootstrap identity. A product may select a different pool when its complete static component inventory reserves that pool exclusively for the PIM allocator. Runtime heartbeat discovery is an additional conflict check and is not a substitute for that reservation, because another component may be silent or may start later.

Commissioning proceeds as follows:

1. The powered payload base module sends `HEARTBEAT` from bootstrap system 1/component 99.
2. The PIM requests `COMPONENT_INFORMATION_BASIC` and verifies `MAV_PROTOCOL_CAPABILITY_CLIK_PAYLOAD`.
3. The PIM sends `CLIK_PAYLOAD_COMMISSIONING_REQUEST` with a new nonzero transaction ID.
4. The base module responds with `CLIK_PAYLOAD_COMMISSIONING_INFO`, including a boot identifier and the number of independently addressable MAVLink modules. Module 1 is always the base module.
5. The PIM leases one unused component ID per module and sends a `CLIK_PAYLOAD_COMPONENT_ASSIGNMENT` for each module. Every module receives the PIM's MAVLink system ID.
6. The PIM sends `CLIK_PAYLOAD_COMMISSIONING_COMMIT` after staging the complete mapping.
7. The payload validates the complete mapping and atomically activates every module identity.
8. Module 1 sends `CLIK_PAYLOAD_COMMISSIONING_STATUS` with result `COMPLETE` from its newly assigned source identity.

Assignments can be duplicated or received out of order. A commit is accepted only when module IDs 1 through `module_count` are each present exactly once, every assigned ID is nonzero and unique, the assignment count matches, and the transaction and payload boot identifiers match. Invalid or incomplete transactions leave the payload at its bootstrap identity.

Repeating a request, assignment, or commit for the same transaction is idempotent. If the completion status is lost, a repeated request for the completed transaction causes the active base module to resend it. A new transaction is not accepted after successful activation; reassignment requires a payload power cycle.

The PIM allocates from the lowest available pool entry unless product policy specifies another order. An ID is unavailable when it is statically reserved, observed in the PIM's MAVLink system, actively leased, or awaiting route expiration after release. If the pool cannot satisfy the entire payload, the PIM does not partially commission it and reports the channel as unresponsive or resource-limited.

The commissioning service assigns MAVLink identities only. Signing keys, network addresses, and other security-sensitive configuration have separate provisioning lifecycles and are not carried by these messages.

## Link-local catalogue protocol

### Physical association

The receiving PIM derives the platform channel from the physical MAVLink link. Payload-originated catalogue and status messages do not contain a `channel_id`. This avoids stale or spoofed platform-local configuration when a payload is moved between connectors.

The platform does not need to assign its channel number to the payload for catalogue operation. An implementation may expose the connector number to a payload for diagnostics through a future optional service, but the value must not override the PIM's ingress association.

Catalogue responses are addressed to the requesting PIM component with the normal MAVLink `target_system` and `target_component` fields. The PIM consumes them on the payload link and does not forward them to the controller network.

### Snapshot transfer

The platform requests a catalogue only after discovering the payload base module. One transfer describes an immutable snapshot:

1. The PIM sends `CLIK_PAYLOAD_CATALOGUE_REQUEST` with a nonzero opaque `request_id`.
2. The base module sends exactly one `CLIK_PAYLOAD_INFO` for that request.
3. It sends the declared `CLIK_PAYLOAD_MODULE_INFO` records.
4. It sends the declared `CLIK_PAYLOAD_FUNCTION_INFO` records.
5. It sends `CLIK_PAYLOAD_CATALOGUE_STATUS` with result `COMPLETE` only after every record has been sent.

```mermaid
sequenceDiagram
    participant PIM as PIM Payload Manager
    participant Base as Payload base module
    PIM->>Base: CLIK_PAYLOAD_CATALOGUE_REQUEST(request_id)
    Base-->>PIM: CLIK_PAYLOAD_INFO(instance, revision, counts)
    loop Every module
        Base-->>PIM: CLIK_PAYLOAD_MODULE_INFO(module_id)
    end
    loop Every function
        Base-->>PIM: CLIK_PAYLOAD_FUNCTION_INFO(module_id, function_id)
    end
    Base-->>PIM: CLIK_PAYLOAD_CATALOGUE_STATUS(COMPLETE, counts)
```

Records can be duplicated or arrive out of order. The PIM keys them by physical channel, request, payload instance, catalogue revision, and record identifier. It commits the new catalogue atomically only when:

- all records have the expected target, request, instance, and revision;
- module and function identifiers are nonzero and unique in their documented scopes;
- every function references a present module;
- per-module and total record counts match; and
- the final status is `COMPLETE` with the same counts.

An incomplete or invalid transfer never modifies the active catalogue. The PIM retries an unanswered request using the same `request_id`. A fresh acquisition uses a new value. If the payload changes its catalogue during a transfer, it ends that transfer with `SUPERSEDED`; the PIM then starts a new acquisition.

After activation, module 1 sends targeted `CLIK_PAYLOAD_CATALOGUE_CHANGED` whenever a descriptor changes. It repeats the announcement until the PIM sends a new `CLIK_PAYLOAD_CATALOGUE_REQUEST`; receipt of that request acknowledges the announcement. A duplicate or stale revision is harmless. A newer revision causes the PIM to remove that payload temporarily from its Generic inventory, quarantine normal connector routing, acquire the announced immutable snapshot, and publish it only after atomic validation and commit.

The independently addressable module topology is fixed for one commissioned powered lifetime. Function descriptions and the number of functions may change through a catalogue revision, but a different `module_count` requires payload restart and component recommissioning. The PIM rejects and quarantines an announcement that violates this rule until it observes the base module at the bootstrap identity.

`payload_instance_id` equals the `payload_boot_id` reported during commissioning and therefore changes whenever the base module restarts. This binds the snapshot to the commissioned powered lifetime and lets the PIM detect a payload-side restart without treating the payload's value as a Generic Payload epoch. `catalogue_revision` starts at 1 within that instance, increases strictly whenever any descriptor in the snapshot changes, and does not wrap during that powered lifetime.

## Generic Payload mapping

### Logical identifiers

The initial platform mapping is:

| CLIK concept | Generic Payload representation |
| --- | --- |
| Physical channel | One logical `payload_id` equal to the nonzero channel ID; channel 0 remains reserved for platform-wide power control |
| `(module_id, function_id)` | One PIM-allocated `function_id` within that payload |
| Module system/component ID | Target for a standard bound MAVLink service, when the address is unambiguous |
| Payload or function descriptor change | Incremented Generic `descriptor_revision` and platform catalogue revision |
| Detach, replacement, payload restart, or PIM restart | A new Generic `instance_epoch` |

Function IDs remain stable for an attached payload instance. A removed ID is not reused in that instance. A new function receives a previously unused ID.

### Function state translation

A CLIK activate or deactivate command selects whether the function may operate. It does not directly command the physical `ARMING`, `ARMED`, `FIRING`, or `FIRED` states. Those states normally result from Safety Enable, Safety Execute, payload interlocks, and the function's own mechanisms.

Generic `PAYLOAD_STATE` reports availability, health, and activation independently. The PIM translates a CLIK observation conservatively:

| CLIK function state | Generic availability | Generic health | Generic activation state |
| --- | --- | --- | --- |
| `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` |
| `UNAVAILABLE` | `UNAVAILABLE` | `UNKNOWN` | Last independently observed physical state, otherwise `UNKNOWN` |
| `FAULTED` | `UNAVAILABLE` | `FAULT` | Last independently observed physical state, otherwise `UNKNOWN` |
| `NOT_ACTIVATED` | `AVAILABLE` | `NOMINAL` | `DISARMED` when the function uses safety-based arming; otherwise `INACTIVE` |
| `ACTIVATED` | `AVAILABLE` | `NOMINAL` | `DISARMED` when it is selected but not physically arming; otherwise `INACTIVE` |
| `ARMING` | `AVAILABLE` | `NOMINAL` | `ARMING` |
| `ARMED` | `AVAILABLE` | `NOMINAL` | `ARMED` |
| `FIRING` | `AVAILABLE` | `NOMINAL` | `ACTIVATING` |
| `FIRED` | Derived from remaining resource/readiness | `NOMINAL` | `COMPLETED` only when no further action remains; otherwise the next observed reusable state |
| `COMPLETED` | Derived from remaining resource/readiness | `NOMINAL` | `COMPLETED` for an exhausted `SINGLE` or `MULTIPLE` function; otherwise `DISARMED` or `INACTIVE` when it becomes reusable |
| `FAILED` | `UNKNOWN` unless separately reported | `UNKNOWN` unless a persistent degradation or fault is reported | Last independently observed physical state, otherwise `UNKNOWN` |
| Payload-specific value | As defined by recognized private metadata, otherwise `UNKNOWN` | As defined by recognized private metadata, otherwise `UNKNOWN` | As defined by recognized private metadata, otherwise `UNKNOWN` |

Availability never overrides a known physical state. An unavailable or faulted function may still be armed or active, so the PIM must report that state when it can still observe it. Conversely, `AVAILABLE` means only that the function is present and usable; it does not grant permission to operate it.

`CLIK_FUNCTION_FLAGS_SAFETY_ENABLE` and `CLIK_FUNCTION_FLAGS_SAFETY_EXECUTE` describe physical prerequisites. They do not advertise Generic ARM or ACTIVATE operations. The PIM does not advertise Generic ARM merely because a function can report `ARMED`. It advertises Generic DISARM only when a defined CLIK deactivation path is guaranteed to return that function to its safe state. This limitation should also be raised with the MAVLink-M working group because the current Generic Payload rules require a function that reports `ARMED` to advertise DISARM.

This translation does not replace a domain-specific safe-and-arm service. For example, an electronic safe-and-arm device continues to use the MAVLink-M ESAD service for detailed semantics and authorization.

### Epochs and stale-operation protection

`manager_epoch` identifies one running instance of the PIM Payload Manager. `instance_epoch` identifies the equipment lifetime currently occupying a logical `payload_id`. These values prevent cached reports and delayed operation requests for a removed payload from being applied to its replacement.

An actionable function needs a nonzero `instance_epoch` that increases across PIM restarts. The PIM therefore allocates both manager and instance epochs from one journalled monotonic counter in nonvolatile memory. It may reserve a range durably at startup and consume that range from RAM; unused values are skipped after restart and never reused. F-RAM avoids erase and wear-management requirements; a flash implementation needs a power-fail-safe, wear-levelled journal. If the journal cannot guarantee continuity after nonzero epochs may have been published, the PIM fails catalogue publication closed rather than reverting an instance to epoch 0.

### Runtime information and downloadable metadata

Runtime `PAYLOAD_INFO` is the mandatory fallback description used even when no metadata file can be downloaded. Component Metadata adds richer product data, service bindings, inhibition and measurement descriptions, and capability profiles.

Implementation can therefore be phased without changing the startup order:

1. publish runtime `PAYLOAD_INFO` and report `PAYLOAD_CATALOGUE_STATE_UNAVAILABLE`;
2. add a deterministic payload-catalogue JSON builder;
3. publish the completed file atomically through Component Metadata and MAVLink FTP; and
4. report `AVAILABLE` only after the advertised URI, counts, revision, and CRC all describe that exact file.

`GENERATING` is used only while replacing an already supported downloadable catalogue. It is not a substitute for a partially received payload-side snapshot.

## Operations and authorization

The PIM terminates the controller-facing `PAYLOAD_OPERATION_REQUEST`, `PAYLOAD_OPERATION_STATUS`, and `PAYLOAD_OPERATION_CANCEL` exchange. It checks the target, current instance epoch, declared capability, function state, request lifetime, duplicate key, and authorization before commanding the payload. A GCS request is never forwarded unchanged because its logical identifiers, epoch, requester key, and authorization belong to the PIM Payload Manager.

The PIM creates a separate link-local transaction using the simplified CLIK operation request, status, and cancel messages. That transaction is bound to the commissioned `payload_instance_id`, a PIM-assigned nonzero transaction identifier, and the payload-native `(module_id, function_id)`. Repeating an identical transaction is idempotent, and the payload retains its terminal result for the documented retry window so that a lost status cannot cause a one-shot operation to execute twice.

The downstream command set contains only behavior the payload can actually command, initially CLIK activation/deactivation and any explicitly supported reset or self-test behavior. It contains no command that directly enters `ARMING`, `ARMED`, `FIRING`, or `FIRED`; those remain observations driven by the safety inputs and payload mechanisms. Cancellation is optional per operation and returns unsupported when the catalogue does not declare the operation cancellable.

Generic ACTIVATE is exposed only when the corresponding CLIK action actually performs or starts the advertised function. When CLIK activation merely selects a safety-gated function for later physical execution, the PIM exposes selection as a declared capability-profile action rather than misrepresenting it as Generic ACTIVATE.

The exact link-local message fields remain to be added to `clik.xml`. Operation forwarding must stay disabled until those definitions and their duplicate, timeout, terminal-result, and cancellation rules are implemented.

Authorization answers a separate question from capability: a function may be able to perform an operation without a particular requester being permitted to request it. During bench development, policy can allow one configured GCS system/component pair received from the configured network peer. Production deployments should authenticate control traffic with MAVLink 2 signing and an explicit key-provisioning and rotation policy. Signing authenticates the sender and provides replay protection; it does not encrypt MAVLink traffic.

Discovery and status reporting can remain available when no requester is authorized. Mutating operations default to denied unless policy explicitly allows them.

## Platform reports and power control

The platform reports static limits with `CLIK_PLATFORM_INFO` and `CLIK_PLATFORM_CHAN_INFO`, and current state with `CLIK_PLATFORM_STATUS` and `CLIK_PLATFORM_CHAN_STATUS`. `MAV_CMD_DO_CLIK_PWR_SET` controls master or per-channel payload power. A platform accepts a power request only from an authorized requester and reports the observed result through the Command Protocol.

`MAV_CMD_DO_CLIK_PWR_SET_CURRENT_LIMIT` is meaningful only when the hardware implements a configurable current-limit actuator. A platform without one rejects the command as unsupported.

## CLIK safety

CLIK Safety Provider and Safety Consumer components recreate safety inputs across the platform boundary using the applicable safety architecture defined by the CLIK Design Standard. MAVLink is used for discovery, configuration, monitoring, and black-channel transport.

Safety-service command policy, timing, fault handling, and the final mapping of the safety SPDU messages require a separate safety-owned review. Generic Payload state or an accepted payload operation never overrides a physical or protocol safety interlock.
