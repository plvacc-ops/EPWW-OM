---
sidebar_position: 2
sidebar_label: 'Changelog'
slug: /changelog
---

## Summary

| Change number | Change description                                                                                            | Changed by                        | Date       |
| ------------- | ------------------------------------------------------------------------------------------------------------- | --------------------------------- | ---------- |
| 2609/1        | Initial release on web                                                                                        | Karol - ACCPL1; Mateusz - ACCPL30 | 03.09.2026 |
| 2610/1        | Update in accordance with AIRAC 2610 changes                                                                  | Mateusz - ACCPL30                 | 01.10.2026 |
| 2612/1        | TWR EPKK - clarified engine run-up rules                                                                      | Dawid - ACCPL5                    | 26.11.2026 |
| 2613/1        | Procedures update: Airspace, ADC, APC, ACC, EPWA, EPMO, FIS, Voice Coordination, Controller Package Manual (see [2613/1](#26131)) | Dawid - ACCPL5                    | 24.12.2026 |

## 2609/1

- Current OM moved to Docusaurus
- All procedures applicable on VATSIM network are included in the document. There is no need to compare both OM and AIP data.

## 2613/1

- **Airspace** – Squawk code 0002 for flights in flexible airspace structures managed by the AMC (TRA, TSA; vLARA); Altimeter setting procedure (TA 6500 ft, transition level, QNH reference aerodromes per TMA); Traffic priority (priority order, arrivals vs departures, departure sequencing, simulated emergencies).
- **ADC** – Runway in use selection by DEL or GND in the absence of TWR (advisory runway in use, reclearance from the runway chosen by the crew, possible taxi delay by GND); VFR identification and acceptance of transfers on final by TWRs with surveillance; Ground state usage and SHOW status; XPGuard usage (mandatory for GND and TWR, optional for top-down coverage, stop bars switched on at least during LVP); Silent coordination with APP (2-minute departure interval, suspension conditions, TWR separation responsibility).
- **APC** – IFR training flights during top-down coverage of procedural control; Silent coordination initiation by the receiving unit, non-standard matters coordinated by voice; HAND OFF/ACCEPT procedure for transfers on final to TWR with surveillance.
- **ACC** – Coordination between ACC sectors: transfer of control, coordination initiation, transfer between LOW / MIDDLE / HIGH sectors (XFL), arrivals to FIR EPWW, shortcut coordination.
- **EPWA** – Removed information concerning only the pilot; Silent coordination with APP Warszawa (RNAV SID spacing 3 NM / 4 NM, no 2-minute departure interval, initial climb restriction for faster aircraft behind slower ones); LVO updated (line-up taxiways, taxiways unavailable for arrivals, landings on RWY 11 and 33 only).
- **EPMO** – Non-standard departures (runway heading, climb 4000 ft) after coordination with APP Warszawa.
- **FIS** – Air traffic management in ATZ: list of director of flights positions extended and presented as a table; ATZ activation through vLARA airspace reservations (replaces activation by logging in).
- **Voice Coordination** – New chapter: general principles of voice coordination (call structure, unit identification, standard words, readback) and standard coordination phraseology (direct routing, level, release, departure release, non-standard transfer, missed approach, point-out, holding, estimates, VFR, airspace delegation, emergencies).
- **Controller Package Manual** – Mandatory voice communication software (AFV / TrackAudio, VACS connection requirements and contingency procedures).
- Editorial: tables reformatted, heading levels corrected.
