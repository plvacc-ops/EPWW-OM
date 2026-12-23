---
sidebar_position: 11.5
sidebar_label: 'Voice Coordination'
slug: /voice_coordination
---

# Voice Coordination

This chapter describes the procedures and standard phraseology for verbal coordination between ATS units within vFIR Warszawa and with adjacent units. Its purpose is to keep coordination calls short, unambiguous and predictable, so that each controller knows exactly what was agreed.

Voice coordination complements silent coordination – it does not replace it. If traffic is handled in accordance with standard operating procedures and Letters of Agreement, no voice coordination is needed (see [Approach Control Service - Silent coordination](./approach#silent-coordination)). All non-standard matters shall be coordinated by voice.

## General principles

### Means of coordination

Voice coordination between Polish VACC units is conducted via VACS, in accordance with [Appendix 2 - Mandatory Voice Communication Software](./controller_pack#mandatory-voice-communication-software). Coordination with adjacent vACCs is conducted by the means agreed in the relevant Letter of Agreement.

Text (private chat) coordination may be used for simple, non-urgent matters (e.g. a direct routing well ahead of the AoR boundary), when VACS is unavailable or when the other controller cannot be reached by voice. Anything time-critical or safety-related shall be coordinated by voice.

### Language

Coordination is conducted in English. Polish may be used between Polish-speaking controllers of Polish VACC, provided that the structure of the call described in this chapter is retained.

### Before the call

Before initiating a call, the controller shall:

- know exactly what they want to coordinate and have a fallback (counter-proposal) in mind,
- check that the request is not already covered by an LoA or silent coordination,
- be ready to issue the coordinated instruction immediately after the call.

Coordination calls shall be made in good time – as a rule well before the aircraft reaches the AoR boundary – and shall not be initiated while the called controller is clearly busy on frequency, unless the matter is urgent.

### Structure of a coordination call

Every coordination call consists of the following parts:

1. **Identification** – the calling controller identifies the called unit and themselves (*called unit, calling unit*). The called controller answers with their unit identification only.
2. **Message** – the aircraft callsign (and, if needed, its position or SSR code) followed by the request or information.
3. **Answer** – the called controller replies using one of the standard answers (see [Standard words](#standard-words-and-answers)).
4. **Readback** – the calling controller reads back the essential elements of the agreement (callsign, level, heading, point, restriction).
5. **Termination** – the call is ended by either controller with "**Thank you**" / "**Bye**". No further acknowledgement is required.

The aircraft callsign is always given **as written in the flight plan / label** (e.g. "LOT3901", "Ryanair 1AB" or "R-Y-R-1-A-B" are both acceptable, but a callsign shall never be shortened as is done on frequency). Where confusion is possible, state additionally the position of the aircraft ("5 miles west of SORIX") or its SSR code.

### Unit identification

The unit identification is composed of the station name and the type of unit or sector. Examples:

| Position              | Identification                 |
| --------------------- | ------------------------------ |
| EPWA_TWR              | "Okęcie Tower" / "Tower"       |
| EPKK_TWR              | "Kraków Tower"                 |
| EPWA_APP              | "Warszawa Approach"            |
| EPKK_APP              | "Kraków Approach"              |
| EPWW_D_CTR            | "Warszawa Radar, sector D"     |
| EPWW_DTC_CTR          | "Warszawa Radar, sector DTC"   |
| EPWW_I_CTR            | "Warszawa Information"         |
| EDWW_xxx_CTR          | "Bremen Radar"                 |

Within the same unit or operations room the short form (e.g. "Tower", "Approach", "Sector T") may be used.

### Standard words and answers

| Word / phrase              | Meaning                                                                                                     |
| -------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **REQUEST**                | Used to ask for an approval, a release or a clearance limit.                                                |
| **APPROVED**               | The request is accepted as stated. Binding for both controllers.                                            |
| **UNABLE**                 | The request cannot be accepted. Should be followed by a reason or a counter-proposal, if available.         |
| **PROPOSE / I CAN OFFER**  | Counter-proposal after UNABLE, or an initial proposal by the transferring controller.                      |
| **STAND BY**               | Wait – the called controller will call back. The calling controller shall not act until an answer is given. |
| **RELEASED**               | The aircraft may be instructed by the receiving controller within the scope of the release.                 |
| **NOT RELEASED**           | The aircraft may not be instructed (or may not depart) until further coordination.                          |
| **CORRECT**                | The readback is correct.                                                                                    |
| **NEGATIVE**               | The readback is incorrect – followed by the correct version.                                                |
| **TRAFFIC INFORMATION**    | Information on conflicting traffic, no action requested.                                                    |
| **CANCEL**                 | Annuls a previously agreed coordination.                                                                    |
| **REVISION**               | Change to a previously coordinated estimate, level or route.                                                |

:::note
A coordination is binding only after it has been **approved** and **read back**. "Stand by" is not an approval – until an answer is given, the aircraft shall be handled according to the standard procedures.
:::

### Example of a complete call

> **Sector D:** "Warszawa Approach, sector D."<br/>
> **APP:** "Approach."<br/>
> **Sector D:** "Request direct SORIX for LOT3901."<br/>
> **APP:** "LOT3901 direct SORIX, approved."<br/>
> **Sector D:** "Direct SORIX, LOT3901. Thank you."<br/>
> **APP:** "Bye."

## Coordination phrases

In the examples below the calling controller is shown first. The phrases apply to any pair of units (TWR – APP, APP – ACC, ACC – ACC, ACC – adjacent FIR), unless stated otherwise.

### Direct routing

Used when an aircraft is to be cleared on a route deviating from the flight-planned route into or within the AoR of the next unit.

> **Transferring:** "Request direct LOGDA for LOT3901."<br/>
> **Receiving:** "LOT3901 direct LOGDA, approved."<br/>
> **Transferring:** "Direct LOGDA, LOT3901."

The receiving unit may also initiate the direct routing:

> **Receiving:** "Request direct SOXER for WZZ1234, if able."<br/>
> **Transferring:** "WZZ1234 direct SOXER."<br/>
> **Receiving:** "Direct SOXER, WZZ1234, thank you."

If the direct routing cannot be accepted:

> **Receiving:** "Unable due to traffic, I can offer direct NEPOX."

:::tip
A direct routing to a point on a STAR shall be followed by a STAR clearance – see [Area Control Service - Arrival information](./acc#coordination-with-app).
:::

### Level coordination (approval request)

Used when an aircraft is to enter the AoR of the next unit at a level other than the one specified in the LoA, or when the transferring unit wants to climb/descend an aircraft into the airspace of another unit.

> **Transferring:** "Request FL160 for LOT3901 via LOGDA."<br/>
> **Receiving:** "LOT3901 FL160, approved."<br/>
> **Transferring:** "FL160, LOT3901."

With a counter-proposal:

> **Receiving:** "Unable FL160, I can offer FL180."<br/>
> **Transferring:** "FL180, LOT3901."

With a condition:

> **Receiving:** "LOT3901 FL160 approved, level by LOGDA."<br/>
> **Transferring:** "FL160 level by LOGDA, LOT3901."

**Exit level (XFL) proposal between LOW / MIDDLE / HIGH sectors**

> **Transferring (LOW sector):** "Warszawa Radar upper sector, lower sector. LOT21P, request climb FL360."<br/>
> **Receiving (HIGH sector):** "LOT21P FL360, approved."<br/>
> **Transferring:** "FL360, LOT21P."

The XFL may also be coordinated with the corresponding EuroScope/TopSky tools; if the tool proposal is not answered in good time, it shall be coordinated by voice.

### Release

A release allows the receiving controller to instruct the aircraft before it enters their AoR (see [Traffic release in vFIR Warszawa](./approach#traffic-release-in-vfir-warszawa)).

> **Receiving:** "Request release for descent for LOT3901."<br/>
> **Transferring:** "LOT3901 released for descent."<br/>
> **Receiving:** "Released for descent, LOT3901."

Possible scopes: "released for climb", "released for descent", "released for turns", "released for speed", "released" (full release – climb, descent, turns and speed).

With a restriction:

> **Transferring:** "LOT3901 released for descent, not below FL120 until 10 miles west of SORIX due to traffic."

Refusal:

> **Transferring:** "Negative, not released, traffic SAS456 FL150 below. I will call you back."

### Departure release (TWR – APP)

Used at aerodromes where a departure release is required, when silent coordination does not apply or is suspended (see [Aerodrome Control Service - Silent coordination with APP](./aerodrome#silent-coordination-with-app)), after a missed approach, or for non-standard departures.

> **TWR:** "Approach, Tower. Request release LOT3901, runway 28."<br/>
> **APP:** "LOT3901 released."<br/>
> **TWR:** "Released, LOT3901."

With conditions:

> **APP:** "LOT3901 released, climb 4000 feet only, runway heading."<br/>
> **TWR:** "Released, 4000 feet, runway heading, LOT3901."

> **APP:** "LOT3901 released at time 25, plus minus 1 minute."<br/>
> **APP:** "LOT3901 released after the departure of WZZ1234."

> **APP:** "LOT3901 not released, expect release in 3 minutes. I will call you."

A release is valid only for the immediate departure. If the aircraft cannot depart within approximately 3 minutes of the release (or of the release time), the TWR shall inform APP and obtain a new release.

### Non-standard transfer – heading, speed, level

Used when an aircraft is transferred on a heading, with an assigned speed or not established on the standard route (see also [LoA - Transfer on heading](./loa#tma-warszawa-fl225fl245)).

> **Transferring:** "Request LOT3901 on heading 310, speed 250 knots, descending FL150."<br/>
> **Receiving:** "LOT3901 heading 310, speed 250 knots, FL150, approved."<br/>
> **Transferring:** "Heading 310, speed 250 knots, FL150, LOT3901."

Information about an already issued instruction (the receiving controller only acknowledges it):

> **Transferring:** "For information, RYR4AB on heading 090 avoiding weather, will be back on own navigation in about 20 miles."<br/>
> **Receiving:** "RYR4AB heading 090, thank you."

### Missed approach (TWR – APP)

Unless otherwise coordinated, the aircraft follows the published missed approach procedure. The TWR informs APP immediately, either with the *Missed Approach* function of GRPlugin or by voice.

If the TWR activates the *Missed Approach* function (`MissedApp` in the [Callsign menu](./controller_pack#p21-twr-tag-grp)) and the aircraft follows the published missed approach procedure after an unsuccessful approach, there is no need to call APP to report the go-around. In all other cases (e.g. non-standard instructions or an approach without a published missed approach procedure), the go-around shall be coordinated by voice.

Voice report:

> **TWR:** "Approach, Tower. LOT3901 going around, runway 33, standard missed approach."<br/>
> **APP:** "LOT3901, thank you."

If APP issues non-standard instructions:

> **APP:** "LOT3901, after the go-around climb 4000 feet, turn left heading 240, transfer to me as soon as possible."<br/>
> **TWR:** "4000 feet, heading 240, LOT3901."

After the missed approach, the TWR shall obtain a release for the next departure, regardless of how the go-around was reported.

### Point-out and traffic information

Used when an aircraft will pass close to the AoR boundary of another unit without entering it, or when traffic in one AoR may affect traffic in another.

> **Calling:** "Point-out, SP-ABC, 5 miles north of Grójec, VFR southbound, 2500 feet, will remain clear of your airspace."<br/>
> **Called:** "SP-ABC, identified, thank you."

> **Calling:** "Traffic information, LOT3901 climbing FL240 via SOXER, traffic for your WZZ1234 at FL250."<br/>
> **Called:** "Traffic in sight, thank you."

### Request to keep or to transfer earlier

> **Receiving:** "Request LOT3901 on my frequency now."<br/>
> **Transferring:** "LOT3901 is coming to you now."

> **Receiving:** "Request to keep LOT3901 on your frequency until further notice, I am busy. I will call you."<br/>
> **Transferring:** "Keep LOT3901, wilco."

> **Receiving:** "Request LOT3901 stop descent FL170, unable to accept at FL150."<br/>
> **Transferring:** "LOT3901 stop descent FL170."

### Holding and flow restrictions

Used by the receiving unit to restrict the inflow of traffic (see also [Airspace - Traffic priority](./airspace#traffic-priority)).

> **APP:** "Warszawa Radar, Warszawa Approach. Holding at LOGDA, expect about 10 minutes delay. Please send traffic via LOGDA at FL150 and above, minimum 10 miles in trail."<br/>
> **ACC:** "Holding LOGDA, 10 minutes, 10 miles in trail, FL150 and above."

> **APP:** "Hold LOT3901 at LOGDA FL160, expect approach clearance at time 45."<br/>
> **ACC:** "Hold LOT3901 at LOGDA FL160, time 45."

Lifting the restriction:

> **APP:** "Holding at LOGDA terminated, normal operations."

### Estimate and revision (procedural control, FIS, adjacent units without silent coordination)

Used for traffic that cannot be coordinated silently, e.g. towards units providing procedural control or adjacent units outside the network coverage of EuroScope tools.

> **Transferring:** "Estimate LOT3901, squawk 4521, B738, from EPWA to EPLL, ABAKU at time 32, FL100."<br/>
> **Receiving:** "LOT3901, ABAKU time 32, FL100."

Revision (when the estimate changes by 3 minutes or more, or the level/route changes):

> **Transferring:** "Revision LOT3901, ABAKU now at time 36."<br/>
> **Receiving:** "Revision LOT3901, time 36."

### VFR coordination (FIS – TWR / APP)

> **FIS:** "Kraków Tower, Kraków Information. SP-ABC, Cessna 172, 10 miles south of the CTR, VFR, 2500 feet, request to enter the CTR via SIERRA, landing EPKK."<br/>
> **TWR:** "SP-ABC, approved via SIERRA, 2000 feet or below, contact me on 123.255."<br/>
> **FIS:** "Via SIERRA, 2000 feet or below, SP-ABC."

> **TWR:** "Unable at the moment, request SP-ABC to hold outside the CTR, expect entry in 5 minutes."

### Airspace delegation and takeover

Notifications concerning delegated airspace (e.g. CTA01, CTA02, CTA05, CTA08) shall be made at least 5 minutes in advance (see [Area Control Service - Airspace delegation](./acc#airspace-delegation)).

> **ACC:** "Warszawa Approach, sector D. I will take over CTA01 and CTA02 at time 40."<br/>
> **APP:** "CTA01 and CTA02 to you at time 40, correct. Currently no traffic in the CTAs."<br/>
> **ACC:** "Time 40, thank you."

### Opening, closing and changes in sectorisation

Controllers shall notify all adjacent units, by voice or text, when they open or close a position, merge/split sectors, or change runway in use.

> **APP:** "Warszawa Radar, Warszawa Approach. Information: runway change at EPWA from 29 to 11 at time 15. Last arrival for runway 29 is LOT3901."<br/>
> **ACC:** "Runway 11 at time 15, last for 29 is LOT3901, thank you."

> **ACC:** "Warszawa Approach, sector DTC. For information, sector T is opening at time 20, frequency 130.625. Traffic via LOGDA will be with T from then on."<br/>
> **APP:** "Sector T at time 20, thank you."

### Cancelling a coordination

> **Calling:** "Cancel the direct routing for LOT3901, aircraft continues on the flight-planned route."<br/>
> **Called:** "Cancelled, LOT3901."

### Emergencies and unusual situations

The unit controlling an aircraft in an emergency shall inform the next unit and the aerodrome of destination as soon as possible. The coordination shall contain: callsign, nature of the emergency, intentions of the crew and any assistance requested.

> **Calling:** "Okęcie Tower, Warszawa Approach. Emergency LOT3901, engine failure, B738, 20 miles east, request priority landing runway 33, 4 hours of fuel, 145 persons on board. Request emergency services on standby."<br/>
> **Called:** "LOT3901 emergency, runway 33, emergency services informed."

Radio failure:

> **Calling:** "LOT3901, squawking 7600, no radio contact since time 12, last cleared FL150 via LOGDA, expected to continue on the STAR."<br/>
> **Called:** "LOT3901, radio failure, FL150 via LOGDA, thank you."

## Quick reference

| Situation                             | Calling controller                                    | Called controller (positive answer) |
| ------------------------------------- | ----------------------------------------------------- | ----------------------------------- |
| Direct routing                        | "Request direct (point) for (callsign)."              | "(callsign) direct (point), approved." |
| Level                                 | "Request (level) for (callsign)."                     | "(callsign) (level), approved."     |
| Release                               | "Request release for (scope) for (callsign)."         | "(callsign) released for (scope)."  |
| Departure release                     | "Request release (callsign), runway (rwy), (SID)."    | "(callsign) released."              |
| Non-standard transfer                 | "Request (callsign) on heading/speed/level (...)."    | "(callsign) heading/speed/level (...), approved." |
| Missed approach                       | "(callsign) going around, runway (rwy), (instructions)." | "(callsign), thank you." Call not required if the GRPlugin *Missed Approach* function is used and the published procedure is followed. |
| Point-out                             | "Point-out (callsign), (position), (level), (intentions)." | "(callsign) identified."       |
| Estimate                              | "Estimate (callsign), squawk, type, route, (point) at time (time), (level)." | Readback of point, time and level. |
| Revision                              | "Revision (callsign), (new data)."                    | Readback of new data.               |
| Cancel                                | "Cancel (coordination) for (callsign)."               | "Cancelled, (callsign)."            |
| Negative answer                       | –                                                     | "Unable (reason), I can offer (...)." |
