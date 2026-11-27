# PROJECT 2 — EV High-Voltage Battery & Vehicle Electrical System Design

**Subtitle:** Conceptual Electric Vehicle High-Voltage Battery, BMS & Electrical Distribution System Design

## Project purpose
This portfolio demonstrates a structured, conceptual systems-engineering workflow for an electric-vehicle high-voltage battery and vehicle electrical architecture. It includes requirements, illustrative battery calculations, functional interfaces, architecture, switching/pre-charge concepts, HVJB concept, drawings, engineering registers, a bill of materials, and an engineering report.

## Repository contents
| Folder | Contents |
|---|---|
| `01_System_Requirements` | System requirements register |
| `02_Battery_Calculations` | Illustrative battery configuration and calculations |
| `03_BMS_Interfaces` | BMS functional interface register |
| `04_HV_Architecture` | System blocks, conceptual interfaces and power-flow summary |
| `05_Contactors_Precharge` | Switching/pre-charge functional concept and open items |
| `06_HVJB_Design` | HV junction box conceptual design workbook |
| `07_AutoCAD_Drawings` | EVD-101 to EVD-108 conceptual drawings |
| `08_Bill_of_Materials` | Conceptual BOM with unselected/TBD component details |
| `09_Engineering_Registers` | Cable schedule, interface matrix, requirements traceability, verification plan and open items |
| `10_Engineering_Report` | Conceptual engineering report |
| `11_Interview_Preparation` | Interview preparation notes |

## Architecture summary
The conceptual energy path is:

`HV Battery → Upstream HV Switching & Protection Boundary → HVJB → Inverter / OBC / DC-DC`

The inverter interfaces with the traction motor. The OBC interfaces with the AC charging inlet and a battery-side charging path whose detailed topology remains TBD. The DC/DC converter interfaces the HV domain to the LV system. BMS and VCU functions are represented as monitoring, control and coordination interfaces.

## Illustrative battery basis
The calculation workbook uses an illustrative 96S2P arrangement, 3.65 V nominal cell voltage and 85 Ah per cell. The resulting nominal values are calculations from those assumptions, not validated component or vehicle specifications. Refer to the workbook for formulas and units.

## Drawing register
- EVD-101 — Overall EV HV System Architecture (Rev C)
- EVD-102 — Battery & BMS Interface (Preview A3)
- EVD-103 — Contactor & Pre-charge Concept
- EVD-104 — HVJB Layout Concept
- EVD-105 — Inverter & Motor Interface
- EVD-106 — OBC & Charging Interface
- EVD-107 — DC-DC Converter & LV Interface
- EVD-108 — Inverter & Electric Motor Interface

**Drawing register review note:** EVD-105 and EVD-108 both describe inverter/motor interfaces. Their intended distinction and drawing numbering should be confirmed before presenting the drawing set as a fully controlled issue. EVD-102 filename identifies it as a preview. These have not been silently renumbered or represented as final CAD source files.

## Engineering status and limitations
- This is a conceptual learning and portfolio project only.
- It is not a construction-ready, manufacturing, purchasing, service, energisation or vehicle-ready design.
- Component selections, voltage/current ratings, fault-current capability, protection coordination, cable sizing, thermal design, insulation coordination, detailed charging topology, communication protocols and safety analysis remain open engineering work unless explicitly supported in the individual files.
- Requirements are draft portfolio requirements. Traceability mappings have been reconciled to SYS-001 through SYS-010, but supporting evidence references remain provisional where source artifacts do not fully define them.
- Verification activities are proposed only. **No physical verification, safety validation, standards compliance or PASS result is claimed.**
- All assumptions and TBD items must be resolved by qualified engineering work before any real-world application.

## Suggested portfolio presentation
Explain the problem, system boundary, requirements, assumptions, architecture choices, calculations, interface decisions, open items and proposed verification approach. Be transparent that this is a conceptual portfolio exercise rather than a validated vehicle design.
