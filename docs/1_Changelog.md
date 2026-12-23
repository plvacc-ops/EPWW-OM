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
| 2613/1        | Procedures update: Airspace, ADC, APC, ACC, EPWA, EPMO, FIS, Voice Coordination, Controller Package Manual; aerodrome data corrections (see [2613/1](#26131)) | Dawid - ACCPL5                    | 24.12.2026 |

## 2609/1

- Current OM moved to Docusaurus
- All procedures applicable on VATSIM network are included in the document. There is no need to compare both OM and AIP data.

## 2613/1

- **Airspace** – Squawk code 0002 for flights in flexible airspace structures managed by the AMC (TRA, TSA; vLARA); Altimeter setting procedure (TA 6500 ft, transition level, QNH reference aerodromes per TMA); Traffic priority (priority order, arrivals vs departures, departure sequencing, simulated emergencies).
- **ADC** – Runway in use selection by DEL or GND in the absence of TWR (advisory runway in use, reclearance from the runway chosen by the crew, possible taxi delay by GND); VFR identification and acceptance of transfers on final by TWRs with surveillance; Ground state usage and SHOW status; XPGuard usage (mandatory for GND and TWR, optional for top-down coverage, stop bars switched on at least during LVP); Silent coordination with APP (2-minute departure interval, suspension conditions, TWR separation responsibility).
- **APC** – IFR training flights during top-down coverage of procedural control; Silent coordination initiation by the receiving unit, non-standard matters coordinated by voice; HAND OFF/ACCEPT procedure for transfers on final to TWR with surveillance. IFR training capacity set to 1 flight per each procedural TMA covered top-down; Limit between 1000 ft and 2000 ft vertical separation changed from FL280 to FL285.
- **ACC** – Coordination between ACC sectors: transfer of control, coordination initiation, transfer between LOW / MIDDLE / HIGH sectors (XFL), arrivals to FIR EPWW, shortcut coordination.
- **EPWA** – Removed information concerning only the pilot; Silent coordination with APP Warszawa (RNAV SID spacing 3 NM / 4 NM, no 2-minute departure interval, initial climb restriction for faster aircraft behind slower ones); LVO updated (line-up taxiways, taxiways unavailable for arrivals, landings on RWY 11 and 33 only).
- **EPMO** – Non-standard departures (runway heading, climb 4000 ft) after coordination with APP Warszawa.
- **FIS** – Air traffic management in ATZ: list of director of flights positions extended and presented as a table; ATZ activation through vLARA airspace reservations (replaces activation by logging in).
- **Voice Coordination** – New chapter: general principles of voice coordination (call structure, unit identification, standard words, readback) and standard coordination phraseology (direct routing, level, release, departure release, non-standard transfer, missed approach, point-out, holding, estimates, VFR, airspace delegation, emergencies). No call to APP required for a published missed approach reported with the GRPlugin *Missed Approach* function.
- **Controller Package Manual** – Mandatory voice communication software (AFV / TrackAudio, VACS connection requirements and contingency procedures).
- **Aerodromes** – Pilot-directed instructions reworded as controller actions and expectations: departure readiness and intersection take-offs (EPWA, EPMO, EPRZ, EPGD, EPPO), datalink clearance (EPWA, EPMO, EPKK, EPKT, EPRZ, EPGD, EPPO, EPWR), transponder operation (EPWA, EPGD), de-icing (EPWA, EPKK, EPRZ, EPPO), ice shedding (EPWA), runway vacated reports during LVP obtained by TWR (EPKK, EPSC, EPSY), transfer of departing aircraft to APP without a separate instruction (EPPO).
- **Military** – GAT/OAT entry and exit points and departures from Żerniki airstrip reworded for controllers.
- **Data corrections** – EPWA: true bearings of RWY 15 and RWY 29; EPLL and EPSY: ARP coordinates; EPPO: location relative to the city; EPWR: de-icing pads 3 and 5; EPLB: taxiway widths; TMA Kraków: LUMVE; TMA Szczecin: SCE; FIS: number of RMZ, TMZ and Flight Plan Mandatory Zones; LoA: parties and date of the Praha FIR agreement; ACC ownerships: EPWW_DBT_CTR and EPWW_E_CTR.
- Editorial: tables reformatted, heading levels corrected, proofreading of the whole manual.
