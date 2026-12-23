---
sidebar_position: 10
sidebar_label: 'Flight Information Service'
slug: /fis
---
# Flight Information Service

## Sectorization

![FIS Sectors](/assets/FIS_sectors.jpg)

| Position    | Callsign             | Frequency [MHz] |
| ----------- | -------------------- | --------------- |
| EPWW_I_CTR  | Warszawa Information | 128.325         |
| EPWW_IE_CTR | Warszawa Information | 127.660         |
| EPWA_I_APP  | Warszawa Information | 123.975         |
| EPSY_I_APP  | Warszawa Information | 118.775         |
| EPWA_IW_APP | Warszawa Information | 128.575         |
| EPWA_IE_APP | Warszawa Information | 119.450         |
| EPKK_I_APP  | Kraków Information   | 119.275         |
| EPKK_IE_APP | Kraków Information   | 119.950         |
| EPGD_I_APP  | Gdańsk Information   | 125.275         |
| EPGD_IE_APP | Gdańsk Information   | 127.150         |
| EPPO_I_APP  | Poznań Information   | 126.300         |
| EPPO_IS_APP | Poznań Information   | 127.250         |

**EPWA_I_APP** covers southern part of Warszawa Information sectors (EPWA_I_APP, EPWA_IE_APP, EPWA_IW_APP).
**EPWW_IE_CTR** covers all Warszawa Information sectors (EPSY_I_APP, EPWA_I_APP, EPWA_IE_APP, EPWA_IW_APP).

## Provided services

**Flight Information Service**

The Flight Information Service provides the following information:
- meteorological information, SIGMET, and AIRMET,
- information on known air traffic – within the scope of duties related to providing information in Class G airspace,
- coordinated information regarding access and permissions for entry into
controlled airspace, in consultation with the relevant ATC controllers,
- information on pre-eruption volcanic activity, volcanic eruptions, and volcanic ash clouds,
- information on changes affecting the availability of radio navigation services,
- ground conditions when covered with snow, ice, or a significant layer of water, and other information that may affect safety.

**Alerting service**

When a pilot submits a flight plan to ATS services, the FIS officer is obligated to provide an alerting service for both VFR and IFR flights throughout the entire flight.

The alerting service consists of three phases:
- uncertainty phase (INCERFA),
- alert phase (ALERFA),
- distress phase (DETRESFA).

Due to the specific nature of VATSIM (logouts, simulator crashes, errors, etc.), the simulation of the alerting service is not practical and is therefore not simulated on the VATSIM network.

**Radar service**

The Flight Information Service (FIS) officer provides Radar Information Service (RIS) for aircraft that have been properly identified using the methods described in ICAO Doc 4444: PANS-ATM, Chapter 8, Sections 8.6.2 and 8.6.3.

In uncontrolled airspace, the FIS officer cannot provide air traffic control and does not ensure separation between aircraft.

The FIS officer, within their capabilities and based on available traffic information, provides traffic information. Upon request from the aircraft crew, the FIS officer may also offer advisory information to help avoid collisions.

Radar service provided by the FIS officer is terminated when:
- the aircraft leaves the FIS sector, and there is no further logged ATS unit available to continue the service,
- the aircraft leaves the FIR Warszawa into uncontrolled airspace,
- radar contact with the aircraft is lost.

## Uncontrolled airspace structure

**Radio Communication Mandatory Zone (RMZ)**

In the vFIR Warszawa 12 Radio Communication Mandatory Zones (RMZ) have been
established:
- RMZ Bydgoszcz (EPBY),
- RMZ Gdańsk (EPGD),
- RMZ Kraków (EPKK) / Katowice (EPKT),
- RMZ Lublin (EPLB),
- RMZ Łódź (EPLL),
- RMZ Poznań (EPPO),
- RMZ Rzeszów (EPRZ),
- RMZ Szczecin (EPSC),
- RMZ Olsztyn-Mazury (EPSY),
- RMZ Warszawa (EPWA/EPMO),
- RMZ Wrocław (EPWR),
- RMZ Zielona Góra (EPZG),
- RMZ DORSZ*.

Except for RMZ Warszawa and RMZ DORSZ, all other RMZs coincide with controlled airspace boundaries and therefore do not apply in vFIR Warszawa, as top-down air traffic control service is provided.

:::note

On VATSIM, under the “top-down” service model, if the FIS officer is offline, responsibility for RMZ Warszawa communication falls to Warszawa Approach or Warszawa Radar.

:::

RMZ Warszawa:

![RMZ Warszawa](/assets/FIS_RMZ_Warszawa.jpg)

RMZ DORSZ:

![RMZ DORSZ](/assets/FIS_RMZ_DORSZ.jpg)
  
\* DORSZ - Dowództwo Operacyjne Rodzajów Sił Zbrojnych

All RMZ:

![RMZ](/assets/FIS_RMZ_all.jpg)

**Transponder Mandatory Zone [TMZ]**

In vFIR Warszawa 4 Transponder Mandatory Zones have been established:
- TMZ Gdańsk (EPGD),
- TMZ Poznań North (EPPO),
- TMZ Poznań South (EPWR),
- TMZ Warszawa,
- TMZ DORSZ*.

TMZs coincide with controlled airspace boundaries and therefore do not apply in vFIR Warszawa, as top-down air traffic control service is provided.

\* DORSZ - Dowództwo Operacyjne Rodzajów Sił Zbrojnych

![TMZ](/assets/FIS_TMZ_all.jpg)

**Flight Plan Mandatory Areas (FPL)**

In vFIR Warszawa 5 Flight Plan Mandatory Zones have been established:
- FPL Gdańsk (CTR/TMA Gdańsk),
- FPL Kraków (CTR/TMA Kraków and CTR Katowice),
- FPL Poznań (CTR Poznań and TMA Poznań North),
- FPL Wrocław (CTR Wrocław and TMA Poznań North),
- FPL Warszawa (CTR Okęcie, CTR Modlin and TMA Warszawa),
- FPL DORSZ*.

\* DORSZ - Dowództwo Operacyjne Rodzajów Sił Zbrojnych

![FPL](/assets/FIS_FPL_all.jpg)

## Aerodrome Flight Information Service (AFIS)

In vFIR Warszawa, the Aerodrome Flight Information Service (AFIS) is provided at Warszawa-Babice (EPBC) and Mielec (EPML) within the boundaries of their Aerodrome Traffic Zones (ATZ).

Within AFIS, both the Flight Information Service and the Alerting Service are provided. As a result, the AFIS officer (AFISO) cannot issue clearances or instructions. The primary tool of an AFISO is traffic information.

### EPBC - Warszawa - Babice

| Position   | Frequency [MHz] | Callsign           |
| ---------- | --------------- | ------------------ |
| EPBC_I_TWR | 119.980         | Babice Information |

Air traffic in the ATZ Babice operates using an aerodrome traffic pattern, with the northern circuit being the standard pattern.

At Warszawa-Babice (EPBC), non-standard traffic patterns are in effect:
- northern circuit at 1,800 ft AMSL,
- southern circuit at 1,200 ft AMSL.

When runway 15 at EPWA is in use for arrivals:
- the southern circuit is unavailable,
- the northern circuit altitude is limited to 1,500 ft AMSL,
- the maximum flight altitude in ATZ Babice A is restricted to 1,300 ft AMSL.

During glider operations, the grass runway is unavailable for aircraft other than those participating in glider flights.

### EPML - Mielec

| Position   | Frequency [MHz] | Callsign           |
| ---------- | --------------- | ------------------ |
| EPML_I_TWR | 119.105         | Mielec Information |

## Air traffic management in ATZ

On the VATSIM network, the following positions have been designated for managing flights at uncontrolled aerodromes and their ATZs:

| Aerodrome                   | Position   | Callsign           | Frequency [MHz] |
| --------------------------- | ---------- | ------------------ | --------------- |
| EPAR - Arłamów              | EPAR_R_TWR | Arlamow Radio      | 119.030         |
| EPBA - Bielsko-Biała        | EPBA_R_TWR | Bielsko Radio      | 118.330         |
| EPBK - Białystok            | EPBK_R_TWR | Bialystok Radio    | 123.205         |
| EPBO - Borsk                | EPBO_R_TWR | Borsk Radio        | 121.990         |
| EPCD - Depułtycze           | EPCD_R_TWR | Depultycze Radio   | 119.580         |
| EPEL - Elbląg               | EPEL_R_TWR | Elblag Radio       | 122.305         |
| EPGE - Giże                 | EPGE_R_TWR | Gize Radio         | 118.055         |
| EPGI - Lisie Kąty           | EPGI_R_TWR | Lisie Katy Radio   | 119.885         |
| EPGL - Gliwice              | EPGL_R_TWR | Gliwice Radio      | 118.260         |
| EPGY - Grądy                | EPGY_R_TWR | Grady Radio        | 126.855         |
| EPIN - Inowrocław           | EPIN_R_TWR | Inowroclaw Radio   | 120.810         |
| EPJA - Jastarnia            | EPJA_R_TWR | Jastarnia Radio    | 122.830         |
| EPJG - Jelenia Góra         | EPJG_R_TWR | Jelenia Gora Radio | 122.905         |
| EPJS - Jeżów Sudecki        | EPJS_R_TWR | Jezow Radio        | 121.405         |
| EPKA - Kielce-Masłów        | EPKA_R_TWR | Maslow Radio       | 118.080         |
| EPKC - Kraków-Czyżyny       | EPKC_R_TWR | Czyzyny Radio      | 135.180         |
| EPKE - Kętrzyn              | EPKE_R_TWR | Ketrzyn Radio      | 119.580         |
| EPKG - Bagicz               | EPKG_R_TWR | Bagicz Radio       | 118.830         |
| EPKI - Kikity               | EPKI_R_TWR | Kikity Radio       | 119.405         |
| EPKM - Katowice-Muchowiec   | EPKM_R_TWR | Katowice Radio     | 120.080         |
| EPKN - Kamień Śląski        | EPKN_R_TWR | Kamien Radio       | 120.305         |
| EPKO - Korne                | EPKO_R_TWR | Korne Radio        | 121.180         |
| EPKP - Pobiednik            | EPKP_R_TWR | Pobiednik Radio    | 118.605         |
| EPKR - Krosno               | EPKR_R_TWR | Krosno Radio       | 119.555         |
| EPKW - Kaniów               | EPKW_R_TWR | Kaniow Radio       | 127.730         |
| EPLI - Linowiec             | EPLI_R_TWR | Linowiec Radio     | 118.055         |
| EPLR - Lublin-Radawiec      | EPLR_R_TWR | Radawiec Radio     | 121.390         |
| EPLS - Leszno               | EPLS_R_TWR | Leszno Radio       | 120.085         |
| EPLU - Lubin                | EPLU_R_TWR | Lubin Radio        | 119.535         |
| EPMR - Mirosławice          | EPMR_R_TWR | Miroslawice Radio  | 122.605         |
| EPMX - Milewo               | EPMX_R_TWR | Milewo Radio       | 124.415         |
| EPMY - Giżyn                | EPMY_R_TWR | Gizyn Radio        | 118.285         |
| EPNC - Chrcynno             | EPNC_R_TWR | Chrcynno Radio     | 125.940         |
| EPNL - Łososina             | EPNL_R_TWR | Lososina Radio     | 127.940         |
| EPNT - Nowy Targ            | EPNT_R_TWR | Nowy Targ Radio    | 122.305         |
| EPOD - Olsztyn-Dajtki       | EPOD_R_TWR | Dajtki Radio       | 124.480         |
| EPOM - Michałków            | EPOM_R_TWR | Michalkow Radio    | 127.960         |
| EPOP - Opole                | EPOP_R_TWR | Opole Radio        | 122.360         |
| EPPB - Bednary              | EPPB_R_TWR | Bednary Radio      | 120.415         |
| EPPG - Kąkolewo             | EPPG_R_TWR | Kakolewo Radio     | 119.935         |
| EPPI - Piła                 | EPPI_R_TWR | Pila Radio         | 122.405         |
| EPPK - Kobylnica            | EPPK_R_TWR | Kobylnica Radio    | 122.905         |
| EPPL - Płock                | EPPL_R_TWR | Plock Radio        | 122.805         |
| EPPT - Piotrków Trybunalski | EPPT_R_TWR | Piotrkow Radio     | 119.305         |
| EPPZ - Przasnysz            | EPPZ_R_TWR | Przasnysz Radio    | 122.600         |
| EPRD - Radzieje             | EPRD_R_TWR | Radzieje Radio     | 118.090         |
| EPRG - Rybnik               | EPRG_R_TWR | Rybnik Radio       | 122.405         |
| EPRJ - Rzeszów-Jasionka     | EPRJ_R_TWR | Jasionka Radio     | 122.455         |
| EPRP - Radom-Piastów        | EPRP_R_TWR | Piastow Radio      | 122.905         |
| EPRU - Częstochowa-Rudniki  | EPRU_R_TWR | Rudniki Radio      | 121.315         |
| EPSD - Szczecin-Dąbie       | EPSD_R_TWR | Szczecin Radio     | 125.335         |
| EPSK - Krępa                | EPSK_R_TWR | Krepa Radio        | 118.255         |
| EPSL - Świdnik              | EPSL_R_TWR | Swidnik Radio      | 122.600         |
| EPSS - Świdnica             | EPSS_R_TWR | Swidnica Radio     | 120.140         |
| EPST - Stalowa Wola-Turbia  | EPST_R_TWR | Turbia Radio       | 118.480         |
| EPSU - Suwałki              | EPSU_R_TWR | Suwalki Radio      | 122.805         |
| EPTO - Toruń                | EPTO_R_TWR | Torun Radio        | 120.660         |
| EPWK - Kruszyn              | EPWK_R_TWR | Kruszyn Radio      | 122.405         |
| EPWS - Szymanów             | EPWS_R_TWR | Szymanow Radio     | 124.115         |
| EPWT - Watorowo             | EPWT_R_TWR | Watorowo Radio     | 118.730         |
| EPZA - Zamość               | EPZA_R_TWR | Zamosc Radio       | 122.540         |
| EPZE - Żerniki              | EPZE_R_TWR | Zerniki Radio      | 122.205         |
| EPZP - Zielona Góra-Przylep | EPZP_R_TWR | Przylep Radio      | 130.780         |
| EPZR - Żar                  | EPZR_R_TWR | Zar Radio          | 122.805         |
| EPZW - Zawiszyn             | EPZW_R_TWR | Zawiszyn Radio     | 120.060         |

The director of flights does not provide any air traffic services (ATS). However, the purpose of the director of flights is to ensure the safe flow of air traffic within the aerodrome's ATZ.

### ATZ activation

ATZs of the above aerodromes are activated through the vLARA system ([https://lara.lusep.fi/](https://lara.lusep.fi/)). An ATZ is considered active only when a valid airspace reservation exists for it in vLARA.

To activate an ATZ, create an airspace reservation for it in vLARA and fill in the **Activity** section as follows:

| Field              | Value                                   |
| ------------------ | --------------------------------------- |
| Booking Type       | Other                                   |
| Responsible Agency | CIVIL                                   |
| Permeability       | Permeable                               |
| Activity Type      | Glider Flying and Recreational Activity |
| Priority           | 99                                      |
