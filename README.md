# WatDet

**An IoT concept for water-quality monitoring, alerts, and treatment support**

WatDet explores how connected sensors and a simple digital service could help communities observe selected water-quality indicators, review changes over time, and flag readings that need follow-up. The proposed system combines a sensor unit built around an ESP32 with a backend, a dashboard, and future mobile and community-reporting workflows.

> **Project status:** This is a prototype/design-stage project. Project materials describe backend/API and alert-logic checks with simulated data. They do not establish that the complete sensor hardware, firmware, mobile app, or treatment system has been implemented or field-validated.

## Contents

- [Project goals](#the-problem-and-project-goals)
- [Project visuals](#project-visuals)
- [Implementation status](#implementation-status)
- [System and user workflows](#proposed-system)
- [Sensors and hardware](#proposed-sensing-inputs)
- [Software and data handling](#software-architecture-proposed)
- [Setup, validation, and safety](#getting-started)
- [Roadmap and project files](#roadmap)

## At a glance

| Area | Current project direction |
| --- | --- |
| Device | ESP32-based sensor unit (proposed) |
| Measurements | Water-quality and supporting sensor readings |
| Data path | Device → backend API → SQL storage → dashboard and alerts |
| Proposed software | Embedded C/C++, Python/Flask, SQL, JavaScript, and Dart/Flutter |
| Current evidence | Design documents and visuals; backend/API and alert logic checked with simulated data |
| Intended users | Communities, operators, and teams responsible for investigating reported water concerns |

## The problem and project goals

Water conditions can vary between sources and over time. In many settings, people may not have an easy way to view recent measurements or share a concern with the team responsible for follow-up. WatDet is intended to explore a low-cost, connected monitoring workflow.

The project aims to:

- collect selected readings at the water source;
- make readings and their history easier to review;
- identify unusual or missing measurements for investigation;
- provide a path for users to report water-related concerns; and
- explore how monitoring might connect to a treatment concept.

These are project goals, not claims of measured impact or deployed service.

## Project visuals

The images below are concept and design references supplied with the project. They illustrate the intended direction; they are not proof of a validated installation or production-ready construction plans.

### Prototype concept

![WatDet prototype concept showing sensors, a display, and a filtration train](assets/watdet-prototype-concept.jpeg)

*Illustrative prototype view. The displayed readings and “SAFE” label are visual examples only and are not validated test results or a drinking-water assessment.*

### Mechanical / CAD concept

![CAD-style concept view of the proposed WatDet filtration assembly](assets/watdet-cad-concept.jpeg)

*Conceptual mechanical view. Confirm dimensions, materials, seals, flow paths, and fabrication details against the engineering drawings before building.*

### Circuit concept

![WatDet circuit concept showing an ESP32, sensors, display, and supporting modules](assets/watdet-circuit-diagram.jpeg)

*Circuit illustration for discussion only—not a wiring guide. Check each component datasheet, interface, power requirement, grounding, and ESP32 input-voltage limit before connecting hardware.*

### End-to-end workflow concept

![Concept flowchart from a citizen water report through sensor readings, review, alerts, and proposed follow-up](assets/watdet-workflow-concept.jpeg)

*This flowchart is a high-level proposal, not a description of implemented behavior. Its “safe” and “contaminated” branches, AI analysis, authority calls, and automatic filtration are unvalidated concepts; they must not be used to make public-health decisions or operate treatment equipment. The graphic's generic Arduino/IoT label does not change the proposed ESP32 direction.*

## Implementation status

The status below reflects the project material supplied for this README, not a guarantee about work performed outside this folder.

| Area | Status in supplied materials | What is needed next |
| --- | --- | --- |
| System architecture and sensor concepts | Documented as a design | Confirm requirements, sensor models, and interfaces |
| Backend/API and alert logic | Described as checked with simulated data | Publish reproducible tests and connect validated device data |
| Firmware, wiring, and hardware integration | Not established as complete | Implement, inspect against datasheets, and test safely |
| Dashboard and mobile workflows | Proposed | Implement and validate with intended users |
| AI risk prediction, authority calling, and automatic treatment | Conceptual only | Do not operationalize without independent validation, approvals, and human oversight |

## Proposed system

```text
Water source
    |
    v
Selected sensors --> ESP32 sensing unit
                           |
                           v
                     Backend API
                      /        \
                     v          v
                SQL storage   Threshold checks
                     |          |
                     +----+-----+
                          v
                Dashboard / notifications
                          |
              Community reports and follow-up
```

The intended data flow is:

1. Sensors produce measurements at the source.
2. Device firmware reads the sensors and associates readings with a time and device.
3. The device sends data to a backend API.
4. The backend stores readings and applies configured data-quality and alert rules.
5. A dashboard or mobile workflow presents readings and notifications for human review.
6. Users or operators can record a concern and its follow-up.

The exact device protocol, API contract, database schema, alert thresholds, and user workflow still need to be finalized in the implementation.

### Proposed user journeys

- **Community member:** review available information about a source and submit a concern with enough context for follow-up.
- **Operator or field team:** review a flagged or reported issue, check measurement time and quality, and record an investigation outcome.
- **System maintainer:** register a device, monitor connectivity and sensor health, and keep calibration and maintenance records.

These are design scenarios. Authentication, complaint handling, notifications, and operator tools are not delivered by the files in this folder.

### Design principles

- **Show evidence, not certainty:** display the measurement, unit, time, source, and relevant quality/calibration status.
- **Separate data states:** distinguish a valid reading from a missing, stale, out-of-range, or faulty sensor result.
- **Keep decisions reviewable:** explain why a threshold rule raised an alert and retain the information needed to investigate it.
- **Keep people accountable:** treat alerts as prompts for a qualified person to review, not as automatic diagnoses or treatment instructions.
- **Protect users and devices:** collect only necessary personal information, restrict access, and protect device credentials and transmitted data.

## Proposed sensing inputs

The project materials describe the following measurements:

| Measurement | What it can indicate | Notes |
| --- | --- | --- |
| pH | Acidity or alkalinity | Requires calibration and temperature-aware interpretation where applicable |
| TDS / electrical conductivity | Approximate dissolved ionic content | Does not identify individual contaminants |
| Turbidity | Cloudiness from suspended particles | Not a direct measure of pathogen presence |
| Temperature | Temperature conditions at the measurement point | Useful context for interpreting other readings |
| Water level | Level in a tank or source | Sensor type and mounting depend on the installation |
| Flow | Water movement or usage | Requires suitable placement and calibration |

The supplied circuit illustration also labels dissolved-oxygen (DO) and oxidation-reduction-potential (ORP) sensors. The final sensor package is not yet confirmed; resolve this difference between the design references before preparing a bill of materials or firmware pin map.

Sensor outputs must be calibrated and checked against suitable reference methods. A reading can be affected by sensor quality, installation, temperature, contamination, drift, and maintenance.

## Hardware and treatment concept

The proposed monitoring unit centers on an ESP32 and water sensors. The circuit concept depicts signal-conditioning modules, a display, a relay board, and optional communications/alert hardware. These elements remain design references until the exact components, interfaces, and safe wiring are verified.

The prototype visual depicts filtration stages labeled activated carbon, sand, activated alumina, and UV/chlorine disinfection. Treat these as a treatment concept only. The actual treatment process, media, flow rate, contact time, maintenance schedule, chemical handling, and effectiveness require qualified engineering and appropriate testing. Do not infer that treated water is safe from this illustration or from sensor readings.

## Software architecture (proposed)

| Component | Proposed role | Suggested technology in project materials |
| --- | --- | --- |
| Device firmware | Read sensors, apply basic checks, transmit measurements | Embedded C/C++ on ESP32 |
| Backend API | Receive data, enforce validation, provide application endpoints | Python / Flask |
| Data store | Keep time-stamped readings and related records | SQL database |
| Web dashboard | Present latest values, history, and alerts | JavaScript |
| Mobile workflow | Provide a mobile interface and community reporting | Dart / Flutter |

The listed technologies describe the proposed stack, not a claim that source code for these components is present in this folder.

### Measurement and alert handling

A robust implementation should retain the timestamp, device/source identifier, value, unit, and relevant calibration or quality status for each reading. Alert rules should be configurable, documented, and based on appropriate standards and expert review—not invented solely for a demo.

An alert should explain which measurement triggered it and when it was observed. Missing, stale, out-of-range, or sensor-fault data should be distinguished from a valid measurement. Notifications should prompt investigation rather than make an unsupported safety determination.

No production API contract or threshold values are provided here. Define and test those interfaces before connecting a device or presenting alerts as operational.

## Getting started

This folder contains the README, its PDF version, and the supplied project visuals. It does not currently contain firmware, backend, dashboard, mobile-app source code, a database setup, or a runnable simulation; therefore, there are no build or launch commands yet.

When implementation code is added, extend this section with:

1. required hardware and supported sensor models;
2. software prerequisites and component-specific setup commands;
3. configuration and environment-variable names (never publish secret values);
4. database initialization and API startup instructions;
5. test commands and expected results; and
6. device flashing, calibration, and safe wiring procedures.

## Validation plan

Before relying on measurements or alerts:

- verify sensor models, signal ranges, interface requirements, and power supplies against manufacturer documentation;
- confirm that every signal connected to an ESP32 stays within the board's permitted input voltage;
- calibrate sensors and compare measurements with suitable reference instruments or laboratory methods;
- test API validation, storage, threshold handling, and notification behavior with reproducible data;
- test disconnects, stale readings, sensor faults, and invalid payloads;
- validate the assembled device under controlled conditions before any field trial; and
- document test conditions, results, limitations, and maintenance needs.

### Suggested acceptance gates

| Gate | Evidence to require before proceeding |
| --- | --- |
| Sensor bench test | Calibration records and comparison with suitable reference measurements |
| Device-to-service test | Traceable readings arrive with correct units, timestamps, and device identity |
| Alert test | Repeatable tests cover normal, threshold, stale, missing, and sensor-fault cases |
| User workflow test | Users can distinguish a measurement, an alert, and an unresolved report |
| Treatment evaluation | Qualified review and independent efficacy testing under defined operating conditions |

## Safety and limitations

- WatDet readings are indicative measurements, not a laboratory analysis.
- The prototype does **not** certify water as potable and must not replace accredited laboratory testing or public-health guidance.
- A dashboard status or threshold alert is not proof that water is safe or unsafe.
- Circuit images are conceptual; incorrect wiring, unsuitable power, or unsafe voltage levels can damage equipment or create hazards.
- Treatment claims require validation of the complete process under defined conditions by qualified personnel.
- Field deployment requires suitable electrical protection, enclosures, water-contact materials, maintenance, and operating procedures.
- Protect device credentials and user-report data when implementing the backend and mobile workflows.

## Roadmap

1. **Resolve the design:** confirm sensor selection, treatment scope, interfaces, and measurable requirements.
2. **Build the device:** produce a verified wiring plan, implement firmware, and calibrate each sensor.
3. **Complete the data path:** implement the API and database, then document setup and security requirements.
4. **Validate alerts:** test normal, threshold, stale, missing, and faulty readings with traceable test data.
5. **Create user interfaces:** implement dashboard history, alert explanation, and community-reporting workflows.
6. **Evaluate the prototype:** run controlled tests, document results and limitations, and only then plan a supervised field trial.

## Project materials

### Included in this folder

- `README.md` — project overview and implementation notes.
- `README.pdf` — printable version of this document.
- `assets/watdet-prototype-concept.jpeg` — prototype concept visual.
- `assets/watdet-cad-concept.jpeg` — CAD-style mechanical concept visual.
- `assets/watdet-circuit-diagram.jpeg` — circuit concept visual.
- `assets/watdet-workflow-concept.jpeg` — high-level user and system workflow concept.

### Supplied separately

- `WatDet_Combined_Project_Document.pdf` — system concept, architecture, component design, API/data concepts, and validation notes.
- `WatDet_CAD_Drawing_Set.pdf` — proposed mechanical drawings and component references.
- `SYNAPSE PPT (1).pdf` — project presentation and proposed impact.

The source PDFs were supplied separately and are not included in this folder.
