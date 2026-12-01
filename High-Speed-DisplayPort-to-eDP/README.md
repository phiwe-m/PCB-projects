# High-Speed PCB Design — DisplayPort-to-eDP Adapter

## Project Overview

This project involved completing a partially modified DisplayPort-to-embedded-DisplayPort (DP-to-eDP) adapter using Altium Designer as part of my high-speed PCB design coursework at the University of Oklahoma.

The objective was to translate electrical and electromagnetic requirements into a physical PCB layout, implement appropriate design constraints, and verify compliance through engineering analysis and design-rule checks.

The original circuit architecture, component placement, footprints, and PCB stackup were preserved.

## Technical Specifications

| Parameter | Specification |
|---|---|
| Design software | Altium Designer |
| Copper layers | 4 |
| Differential impedance | 100 Ω |
| Main Link differential pairs | 4 |
| AUX differential pairs | 1 |
| Intra-pair matching tolerance | 20 ps |
| Inter-pair matching tolerance | 20 ps |
| Prepreg thickness | 4.2 mil |
| Core thickness | 48 mil |
| Inner-layer copper weight | 1 oz |
| Surface finish | ENIG |

## My Contributions

### 1. Schematic Restoration

- Restored missing differential-signal connections and net labels.
- Configured differential-pair directives.
- Verified schematic connectivity and synchronized the schematic with the PCB.

### 2. Controlled-Impedance Routing

- Configured a 100 Ω differential impedance profile using Altium's Layer Stack Manager.
- Determined appropriate trace widths and differential spacing based on the supplied PCB stackup.
- Configured routing constraints and routed the four Main Link lanes and AUX channel.

### 3. xSignals and Length Matching

The signal paths contained 0 Ω series resistors, resulting in multiple individually named nets along each complete signal path.

I used Altium's xSignals feature to define end-to-end signal paths across these components and evaluate propagation delays.

- Achieved intra-pair matching within 20 ps.
- Achieved inter-pair matching within 20 ps across the four Main Link lanes.
- Maintained AUX as a separate signaling channel.
- Configured design-rule scopes and priorities to enforce both matching requirements.

### 4. Grounding and Return-Current Management

- Restored ground polygons across all four copper layers.
- Configured differential-pair polygon-clearance rules.
- Implemented ground return-path vias adjacent to signal-layer transitions.
- Added ground stitching vias to improve ground continuity.
- Preserved reference-plane continuity beneath high-speed traces.

### 5. Design Verification

- Verified differential-pair connectivity.
- Reviewed impedance profiles and routing constraints.
- Evaluated end-to-end propagation-delay matching.
- Performed Altium design-rule checks.
- Documented routing results and engineering verification.

## Engineering Concepts Applied

- Transmission-line behavior
- Differential signaling
- Controlled impedance
- Propagation delay and signal skew
- Return-current paths
- Impedance discontinuities
- Multilayer PCB stackup
- Ground-reference continuity
- Signal integrity

## Lessons Learned

This project strengthened my understanding of how PCB geometry, dielectric properties, reference planes, and routing constraints influence high-speed signal behavior.

It also demonstrated the importance of defining measurable electrical requirements before routing and using design-rule verification to evaluate the completed implementation.

## Project Scope

This was a controlled schematic restoration and PCB routing assignment, not a complete circuit redesign. The original adapter architecture and supplied manufacturing parameters were retained.

Impedance and propagation-delay compliance were evaluated using Altium's design tools rather than physical measurements on a manufactured PCB.
