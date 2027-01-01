# GroundControl user guide

GroundControl puts you in the ground and tower positions of Roma Fiumicino (LIRF), Milano Malpensa (LIMC), Istanbul (LTFM), Antalya (LTAI), Munich (EDDM) and Frankfurt (EDDF). You talk to the pilots with your voice, in English, and they answer. The screens and lists work like EuroScope's.

**Contents**

1. [Install and update](#1-install-and-update)
2. [Your first shift](#2-your-first-shift)
3. [Positions and frequencies](#3-positions-and-frequencies)
4. [Talking to the pilots](#4-talking-to-the-pilots)
5. [Phrases, from stand to stand](#5-phrases-from-stand-to-stand)
6. [The ground map and labels](#6-the-ground-map-and-labels)
7. [Tower: the air radar](#7-tower-the-air-radar)
8. [The lists](#8-the-lists)
9. [The top bar](#9-the-top-bar)
10. [Keys and mouse](#10-keys-and-mouse)
11. [Settings](#11-settings)
12. [Replay](#12-replay)
13. [Playing together](#13-playing-together)
14. [If something does not work](#14-if-something-does-not-work)
15. [Problems and ideas](#15-problems-and-ideas)

---

## 1. Install and update

You need Windows 10 or 11, a microphone and headphones or speakers.

1. Download the installer from the [main page](../README.md) (about 830 MB, it includes the voices and the speech recognition).
2. Run it and open GroundControl.
3. The first time, the game shows the **code of your PC**. Send it to the person who gave you the game, paste the **key** you receive and press **Activate**.
4. If Windows asks for permission to use the microphone, allow it.

The key works only on that PC and is asked only once. You need a new one on another PC, or after reinstalling Windows or changing the motherboard or the disk. Some keys last a limited time: the menu shows until when.

**Mentor keys** last 3 months and host one pupil. The mentor gives the same key to the pupil, who pastes it on their own PC: there it only joins that mentor's game (and opens replays), and ends on the same day. The mentor can host as **Observer** and watch the pupil in any position ([section 13](#13-playing-together)). **3-hour pupil keys** are made for one PC and last 3 hours from when they are created. They only join another player's game, with the IP and code, and open replays. The menu shows the time they end, a warning comes 10 and 2 minutes before, then the game closes and asks for a new key.

**Change key** in the menu replaces the key, for example to join another mentor.

**Updates are automatic.** When you open the game it looks for a new version. If it finds one, it installs it and reopens. Updates are normally small.

Speech recognition and pilot voices run on your PC.

## 2. Your first shift

![Main menu](img/menu.jpg)

The menu is on the left. Beside it is your diary: the shifts you have played, the time on frequency, the movements of the last 10 shifts, your record at each airport and a tip that changes every day. A shift counts after one minute; the ones you only observe do not count. In someone else's session, only what happens after you join counts. The diary stays on your PC.

1. Choose the language at the bottom left, then **Singleplayer**.
2. Choose the airport, the runways in use and your position.
3. Choose which other ATC are online and press **Start**.
4. Hold the **push-to-talk key (Left Ctrl)**, speak, then release it.

![Choosing the ATC online](img/atc.jpg)

**Who does what**

- The positions you tick are handled by the computer. Yours is marked with a star.
- If a position is **not** ticked, its work goes to another position, as on VATSIM. For example, a Tower with nobody else online also gives clearances, start-up, pushback and taxi.
- Some positions open only if others are already online. Ramp needs Delivery, for example.

> **Tip for beginners:** start as Ground with Delivery and Tower online, and lower the traffic with **Rate** in the top bar.

**Runways in use**

| Fiumicino (LIRF) | Malpensa (LIMC) |
|---|---|
| Arrivals 16L 16R, departures 25 | Arrivals 35R, departures 35L |
| Arrivals 34R 34L, departures 25 | Arrivals 35L, departures 35R |
| Arrivals 16L, departures 16R | Arrivals 35L, departures 17R |
| Arrivals 34R, departures 34L | Arrivals 17L, departures 17R |
| | Arrivals 35L, departures 35L |

| Istanbul (LTFM), landing north | Istanbul (LTFM), landing south |
|---|---|
| Arrivals 34L 35R, departures 35L 36 | Arrivals 16R 17L, departures 17R 18 |
| Arrivals 34L 35R 36, departures 35L 36 | Arrivals 16R 17L 18, departures 17R 18 09 |
| Arrivals 34L 35R 36, departures 35L 36 09 | |
| Arrivals 34L 36, departures 35R 09 | |

| Antalya (LTAI), landing north | Antalya (LTAI), landing south |
|---|---|
| Arrivals 36C, departures 36R | Arrivals 18C, departures 18L |
| Arrivals 36R, departures 36C | Arrivals 18L, departures 18C |
| Arrivals 36C 36R, departures 36R | Arrivals and departures 18C 18L |

| Munich (EDDM) | Frankfurt (EDDF) |
|---|---|
| Arrivals and departures 26L 26R | Arrivals 25L 25R, departures 25C 18 |
| Arrivals and departures 08L 08R | Arrivals 07L 07R, departures 07C 18 |
| | Arrivals 25L 25R, departures 25C |
| | Arrivals 07L 07R, departures 07C |

## 3. Positions and frequencies

**Roma Fiumicino**

| Position | Frequency | What it does |
|---|---|---|
| Delivery (LIRF_DEL) | 121.800 | IFR clearance and readback |
| Ramp (LIRF_P_DEL) | 121.725 | Start-up and TSAT |
| Ground East (LIRF_E_GND) | 121.900 | Pushback and taxi, east side |
| Ground West (LIRF_W_GND) | 122.125 | Pushback and taxi for stands 501 and above, and arrivals on 16R/34L |
| Tower (LIRF_TWR) | 118.700 | Runways, landings, take-offs, crossings |
| Tower East (LIRF_E_TWR) | 127.625 | Computer only |

**Milano Malpensa**

| Position | Frequency | What it does |
|---|---|---|
| Planning (LIMC_DEL) | 120.900 | IFR clearance and readback |
| Operations (LIMC_O_DEL) | 131.880 | Start-up and TSAT |
| Ground West (LIMC_W_GND) | 121.900 | Pushback and taxi |
| Ground North (LIMC_N_GND) | 121.825 | Pushback and taxi for stands up to 225 |
| Tower (LIMC_TWR) | 128.350 | Runways, landings, take-offs, crossings |
| Tower East (LIMC_E_TWR) | 123.600 | Runway 35R/17L, and taxiways C and H from C5 to H5 |

**Istanbul**

| Position | Frequency | What it does |
|---|---|---|
| Delivery (LTFM_DEL) | 121.700 | IFR clearance and readback |
| Ground West (LTFM_W_GND) | 126.300 | Start-up, pushback and taxi west of the dashed line through the terminal, and arrivals on 34L/16R and 35R/17L |
| Ground East (LTFM_E_GND) | 124.425 | Start-up, pushback and taxi east of the line, and arrivals on 36/18 |
| Tower 1 (LTFM_1_TWR) | 131.100 | Runway 34L/16R |
| Tower 3 (LTFM_3_TWR) | 118.075 | Runways 35L/17R and 35R/17L |
| Tower 5 (LTFM_5_TWR) | 119.025 | Runway 36/18 |
| Tower 6 (LTFM_6_TWR) | 122.700 | Runway 09 |

If a tower is offline, another one takes its runway. When both Grounds are online, the computer hands traffic over at the line.

**Antalya**

| Position | Frequency | What it does |
|---|---|---|
| Delivery (LTAI_DEL) | 120.200 | IFR clearance and readback |
| Ground North (LTAI_N_GND) | 121.650 | Start-up, pushback and taxi on apron 1 (stands 106 to 147), taxiway G, and arrivals on 36C/18C |
| Ground South (LTAI_S_GND) | 121.700 | Start-up, pushback and taxi on taxiways E, J, K, L and M and on the other aprons, and arrivals on 36R/18L |
| Tower West (LTAI_W_TWR) | 126.100 | Runway 36C/18C |
| Tower East (LTAI_E_TWR) | 120.125 | Runway 36R/18L |

Runway 36L/18R is military and is not used.

**Departure runway at Antalya.** With both runways in use for departures (18C and 18L), the stands on the east side (206 to 230, 306 to 313, 409 to 434 and the 500s) use 18L, the others 18C.

**Holding points at Antalya.** Heavies use the full length: G10 for 36C, M8 for 36R, G1 for 18C, M1 for 18L. The others use the one before it: G9, M7, G2, M2. For 36C, flights from the 400s, 500s and 600s come to G10.

**Munich**

| Position | Frequency | What it does |
|---|---|---|
| Delivery (EDDM_DEL) | 121.730 | IFR clearance and readback |
| Ground North (EDDM_N_GND) | 121.980 | Start-up, pushback and taxi north of the dashed line, and arrivals on 26R/08L |
| Ground South (EDDM_S_GND) | 121.830 | Start-up, pushback and taxi south of the line, and arrivals on 26L/08R |
| Tower North (EDDM_N_TWR) | 118.705 | Runway 26R/08L |
| Tower South (EDDM_S_TWR) | 120.505 | Runway 26L/08R |

**Frankfurt**

| Position | Frequency | What it does |
|---|---|---|
| Delivery (EDDF_DEL) | 122.035 | IFR clearance and readback |
| Apron Center (EDDF_C_GND) | 121.855 | Start-up, pushback and taxi in the middle of the north side, round N5, N7 and N8. It also has West if West is offline |
| Apron East (EDDF_E_GND) | 121.955 | The same for the east end of the north side, round N1 and N3. It also has South if South is offline |
| Apron West (EDDF_W_GND) | 121.755 | The same for the west end, up to runway 18, and the arrivals on 25R |
| Apron South (EDDF_S_GND) | 121.655 or 121.915 | Start-up, pushback and taxi for stands G, H, J, K and V322 to V328 |
| Ground (EDDF_GND) | 121.805 | Taxiways R, S, T, U and Y, between Apron South and the runways |
| Tower North (EDDF_N_TWR) | 136.500 | Runway 25R/07L |
| Tower West (EDDF_W_TWR) | 124.855 | Runway 18 |
| Tower Center (EDDF_C_TWR) | 118.780 | Runway 25C/07C |
| Tower South (EDDF_S_TWR) | 119.905 | Runway 25L/07R |

At Munich the real ground service has more sectors: here they are joined into two. At Frankfurt the positions are the ones of VATSIM Germany. The dashed lines on the map are their borders, and they change with the runways in use (25 or 07). A single Apron online has all the aprons. If Ground is offline, its taxiways go to Tower South, or to Tower Center if Tower South is offline too, never to an Apron. An Apron has them only when no Tower is online. As Apron, send those departures with *"contact tower 119.905"* (or *"118.780"*). As that Tower, taxi them yourself, and send the arrivals to their Apron with *"contact apron 121.655"*. If a tower is offline, another one takes its runway.

**Departure runway by SID at Munich.** AKINI, ANKER, BIBAG, GIVMI and INPUD leave from the north runway (26R/08L), all the others from the south one (26L/08R), so the departures do not cross in the air.

**Departure runway by SID at Frankfurt.** MARUN, TOBAK and OBOKA leave from 25C or 07C, all the others from 18. With 07 in use SULUS and ERTES leave from 07C as well. In the setups without 18, everybody leaves from 25C or 07C.

**Holding points at Munich.** A13 to A15 for 26R, A1 to A3 for 08L, B13 to B15 for 26L, B1 to B3 for 08R.

**Holding points at Frankfurt.** 18: L or N. 25C: L1 or L3 from the north side, M6 from Apron South. 07C: L20 or L21 from the north side, M34 from Apron South.

**Departures from 35R and 09 at Istanbul.** Stands A, B, C, D up to D19 and the 200s use 35R, like everything west of D19. The stands east of D19 use 09, except heavy and super aircraft, which use 35R.

**Holding points for 35R at Istanbul.** C2A for supers and for heavies going far, C3A for the other heavies, C4A for the bigger mediums (A321, B737-900) and long flights, C5A for the rest. C1A is not used for departures.

**Arrivals on 34L at Istanbul.** They cross 34R, which is not in use, without stopping, and call before A. Then there are two ways to the terminal:

- round the south end: *"taxi to stand delta one zero via alpha, alpha three, echo one, echo"*;
- across 35L and 35R, behind the departures: *"taxi to stand delta one zero via alpha, alpha three, echo one, bravo one alpha, bravo one bravo, charlie one alpha, echo"*. The pilot stops before each runway and asks to cross.

The computer sends them across only with departures from 35R and 35L not in use, and round when two are already on their way to B1A.

**Holding points for 35L at Istanbul.** Heavies use B1A or B2, the others B4A.

**Departure runway by SID at Istanbul.** With two departure runways close to each other, the first point of the SID decides:

| Departure runways | First point of the SID |
|---|---|
| 36 and 09 | BARPE, IVGUS, VICEN and RATVU from 09, the others from 36 |
| 18 and 09 | BARPE, IVGUS, VICEN and RATVU from 18, the others from 09 |

The SIDs from 09 end in 1L when landing north and in 1M when landing south.

With 35R and 09, and between 35L and 36 or 17R and 18, the stand decides. The A380 never departs from 09.

**Pushback at Istanbul.** Say *"pushback approved"* and the tug follows the published pushback of that stand. Some stands end at a pushback position, PSN 1 to PSN 10: *"pushback approved, PSN five"*. You can still give a direction: *"pushback approved, facing south"*.

| Stands | Position |
|---|---|
| B4, B6, B8 | PSN 1 |
| D7, D9, D11 | PSN 2 |
| F4, F6, F8 | PSN 3 |
| D6, D8, D10 | PSN 4 |
| A10, A11 | PSN 5 |
| 218, 219 | PSN 7 |
| 316, 317 | PSN 8 |
| 318, 319 | PSN 9 |
| G9, G10, G11 | PSN 10 |

**Published taxi routes at Istanbul.** Instead of the list of taxiways you can give the name of the route. The pilot joins it where it is met, and you can add the first taxiways:

- departure: *"taxi via tango delta, tango seven, departure two alpha"*. The flight taxies to the holding point of the route;
- arrival: *"taxi via arrival one alpha"*. The flight stops at the end of the route, if its stand is further on: then say *"continue taxi"*. With *"taxi to stand delta one zero via arrival one alpha"* it goes all the way.

| Runway | Departure routes (holding point) | Arrival routes |
|---|---|---|
| 34L, 16R | | 1A |
| 35L | 2A (B4A) | |
| 35R | 2B (C5A), 2C (C1A), 2D (C4A) | 2A, 2B, 2C, 2D, 2E |
| 17R | 2F (B9A) | |
| 17L | 2G, 2H (C11) | 2A, 2B, 2C, 2D, 2E |
| 36 | 3A (G7A), 3B, 3C (G6A) | 3A, 3B, 3C, 3D, 3E |
| 18 | 3F, 3G (G17) | 3F, 3G, 3H |
| 09 | 4A | |

Give 2C only if you want C1A: the computer never uses it. A route of another runway gets *"unable"*.

**Taxi routes at Antalya.** The departures have published routes: the number is the runway (1 for 36C, 2 for 36R, 3 for 18C, 4 for 18L), the letter is the taxiway where the route starts. For example *"taxi route one golf via taxiway alpha"*, or *"taxi route two echo"*.

| | 36C | 36R | 18C | 18L |
|---|---|---|---|---|
| From G | 1G: G | 2G: G E7 L M | 3G: G | 4G: G E2 J M |
| From E | 1E: E E3 G | 2E: E J M | 3E: E E2 G | 4E: E J M |
| From K | 1K: K E E8 | 2K: K M | 3K: K E6 G | 4K: K M |
| From L | 1L: L E E8 | 2L: L M | 3L: L E7 G | 4L: L M |
| From M | | 2M: M | 3M: M J E2 G | 4M: M |

**Taxiing at Antalya.** G and E run side by side between apron 1 and J: the computer's Ground uses G for the departures and E for the arrivals. Between aprons 2 and 3, departures go by F and arrivals by H. There are no runway crossings.

**Orange and blue lanes at Antalya.** Beside J1, J3, A1, A2, C1, D, D1, E1 and E4 there are two more painted lines, one orange and one blue, so two aircraft can pass each other. Say the taxiway and the colour: *"taxi to holding point M7 runway 36R via juliett one orange, alpha two orange, mike"*. Without the colour the pilot follows the centre line. With the colour it stays on that line up to the next taxiway you gave: from A2 orange to A2 blue it goes straight on and takes the first link, it never cuts across the centre line. If another aircraft is holding on the line beside its way, the pilot goes round it on a coloured lane; behind one on its own line it waits its turn. The computer's Ground uses them too: its pushbacks end on the lane nearest to the stand, and its arrivals come in by the lane on the other side. Typed: `T M7 VIA J1 ORANGE A2 ORANGE M`. A pushback can end on them too: *"push and start approved onto juliett one orange, facing north"*.

**Runway exits at Antalya.** Arrivals stop on the exit well clear of G or M (about 50 m to the side, 65 m for heavies), so the traffic on that taxiway can go past in front of them. Where the exit divides, as on G5 and G6, they stop before the fork and then take the branch for the direction you give.

**From North Ground to South Ground at Antalya.** Arrivals that leave 36C/18C north of E2 for a stand of the South come by G, E2 and E and stop before J5. They call you on E, between E2 and J5. Arrivals on 18C for a stand of the South call you while they are still rolling off the runway, before E. For the stands of the east side (214 to 221) they go straight on along J instead, then J1. Traffic that crosses the border on J calls about 700 m before it.

**Taxiway J is one way when aircraft land on 36R or 18L.** The computer's Ground works like this, and you can do the same:

| Arrivals on | J is used | The others |
|---|---|---|
| 36R | Westbound only | Departures from apron 1 to 36R, and arrivals off 36C for stands 214 to 221: *"taxi via golf, alpha three, hold short echo"*. They call South Ground on G, between A2 and A3 |
| 18L | Eastbound only | Arrivals off 18L for apron 1: *"taxi via kilo, hold short echo"*. They call North Ground on K, between F and E |

**Taxiing at Munich.** There are no runway crossings: the terminals are between the two runways. The computer's Ground sends the departures by N and S and the arrivals by M and T, and you can do the same. Stands 103 to 108 are closed.

**Taxiing at Frankfurt.** On the north side L always goes towards the holding points of 25C/07C, and N the other way:

| In use | L | N |
|---|---|---|
| 25 | Eastbound | Westbound |
| 07 | Westbound | Eastbound (both ways west of N11) |

On the south side R is eastbound and S westbound. U is southbound and T northbound.

All the taxiways on the map are open, except W1 and W3, west of runway 18, which are for de-icing only. W is open too, but to reach it you have to cross runway 18, so the computer's Apron and Ground do not use it by themselves.

**Handoffs at Frankfurt.** Hand a flight off early, as soon as it is clear of your traffic. When the computer sends you one, it stops short of the next taxiway near the border and calls you: *"short of N5"*. These are the points:

| From | To | Where it stops |
|---|---|---|
| Apron | Apron | At the next taxiway near the border, for example on N short of N10 or on L short of N4 |
| Apron | Tower Center, for 25C | On L short of L3 coming from the west, short of L1 from the east, or on N1 short of L |
| Apron | Tower Center, for 07C | On L short of L20 coming from the east, short of L21 from the west, or on N15 or N16 short of L |
| Apron | Tower West, for 18 | It does not stop: change it to Tower from N11 on |
| Apron South | Ground | Short of S |
| Ground | Apron South | On R or S, short of the way in (S4 to S11) |
| Tower | Apron or Ground | See the arrivals below |

- As Apron or Ground, say *"contact apron 121.755"*, *"contact ground 121.805"* or *"contact tower 118.780"*. The next controller then gives the taxi.
- As Tower, take the departure on from there with *"continue taxi"*, a holding point (*"taxi to holding point L5"*), or directly line-up or take-off.

**Push areas at Frankfurt.** The green arrows on the taxiways are the numbered push areas. Say the number with the pushback: *"push back approved, area three, QNH niner niner seven"*. The aircraft stops on the arrow, with its nose at the bar. The numbers start again on each taxiway: the pilot takes the nearest one with that number. Where the arrow points both ways you can add the direction, or the pilot turns towards the runway. If the stand cannot use that area, the pilot says so. Without an area, the push goes the way you say and ends abeam the next stand.

**Pushback near N4 at Frankfurt.** From B23, B28, B42, B47 and B48, facing west ends on N east of N4 and facing east ends west of N4, so N4 stays free. From B27, facing west ends west of N4. B23 and B42 are in use too.

**Pushback from the V stands at Frankfurt.** When the push would end on a crossing (T, U, N1), the tug pulls the aircraft forward a little until the crossing is free.

**Arrivals on 25R or 07L at Frankfurt.** They stay with Tower along P or P1 and call you on the last stretch: on P after P4, or on P1 after it leaves P. They never pass its end on their own: they hold short of N11 on P, or of DP1 on P1.

**North or South after a taxiway at Frankfurt.** *"November south"* is the way from N to its holding point of runway 18: *"taxi to holding point runway 18 via N7, N, November south"*. *"November north"*, *"November east"* and *"Lima north"* are the parts of N and L with those names on the map.

**Arrivals on 25L or 07R at Frankfurt.** Flights for the south side leave the runway to the south, stop short of R and call Ground. Flights for the north side stay with Tower until they are past 25C/07C. Those that cross it stop at the holding point and ask: *"cross runway 25C"*. The way over depends on the stand:

| In use | Stands | Cross at | Then they stop |
|---|---|---|---|
| 25 | East | They do not cross: round the end of the runway, by T or U | Short of L |
| 25 | Center | M30 | On L short of N11: they call you anywhere between L17 and there |
| 25 | West (V164 to V178 and the F stands) | M30 | On L17 short of L: you choose left or right on L |
| 07 | All | They do not cross: round the end of the runway, by T or U | Short of L |

An arrival handed to you that cannot call at once, because the frequency is busy, stops short of the next taxiway and calls from there. It never goes on to its stand in silence.

While a flight stands on L17 short of L, the computer's Tower keeps the next ones on the other side of 25C. They cross when L17 is free.

**Flights left without an answer.** A flight that called for taxi and got no answer calls again after two and a half minutes, at every airport. At Munich and Frankfurt a flight told to hold and then forgotten calls after four minutes, and a pushback stopped by traffic behind says *"pushback stopped, traffic behind us"*.

**Departures from the south side at Frankfurt.** For 25C they cross 25L at R5, for 07C they cross 07R at R15. For 18 they go by Y, without crossing.

**The computer's Tower at Frankfurt.** It does not let a flight take off from 25C with an arrival on 25L within 4 NM. When a departure has waited 4 minutes, 3 NM are enough, and after 8 minutes 2.5 NM.

**Miles on final at Frankfurt.** On the ground map a dashed line shows the final of each arrival runway in use, with a mark every mile from the threshold, longer at 5 and 10.

**Stands without pushback at Frankfurt.** On stands A1, B10, C2 and the V stands from V134 to V178 (not V143 and V144) the aircraft comes in from N and leaves forward onto L: no tug, only the start-up and then the taxi. Example from V174 for runway 18: *"taxi to holding point runway one eight via L, N14, N"*. V143 and V144 are pushed back onto N7, for example to area 4.

**Arrivals over taxiways T and U at Frankfurt.** Flights from 25L or 07R that go round the end of 25C/07C stop short of L and call you: *"short of L"*. No arrival goes onto its stand before you have answered it: it waits on the taxiway.

**Orange and blue lines at Frankfurt.** N, N7 and N8 have an orange and a blue line beside the yellow one. Say the taxiway and the colour: *"taxi to stand A54A via P, L, November seven orange, November eight orange"*. Without the colour the pilot follows the yellow line. The pilot stays on a coloured line as far as it goes and takes the taxiways in the order you say them: *"via L, November seven orange, November seven, November eight orange, November seven"*. With *"hold short of N11"* it stops before the first curve into N11, so N11 stays free. You can also push onto them from the stands behind: *"pushback approved onto November eight orange"*. At Munich the lines are only drawn, pilots do not take them by voice yet.

**Hold short with a short taxiway in between (Munich and Frankfurt).** *"Taxi via P, hold short N"* works even if P reaches N by N11: the pilot goes on along N11 and stops before N. You can say *"November one one"* or *"November eleven"*. At Frankfurt L3, L5 and the others with that letter go to the runway: to an arrival already north of 25C, *"via P, L5"* is read back and taxied as *"P, L, N5"*.

Aircraft waiting in a queue stop about 60 metres apart, measured from centre to centre, and a little more behind or in front of a heavy.

As soon as an aircraft has been sent to your frequency it follows your orders, even if it has not found a gap to call yet.

An aircraft told to hold short of a taxiway stops before the line divides into the left and right curves, so you can then send it either way.

**Taxiing at Istanbul.** The computer's Ground uses one-way taxiways, and you can do the same: N1, N3 and N5 eastbound, N2 and N4 westbound, D southbound, E northbound. Between the piers, go in by T3 and T9 and out by T5 and T7. Departures for 35L and arrivals on 34L go round the south end of the runways: outbound on B, inbound on E1. Taxi speeds are the published ones: 10 knots beside the piers, 20 on F, N5 and part of G, 30 on the other main taxiways. Stands H20 to H25 and H30 to H46 have no pushback: the aircraft start up and taxi out by themselves, onto A3 or N4.

**Arrivals on 35R at Malpensa:** the flights for the west apron stay with the towers until they have crossed 35L. East Tower (or Tower, if East is offline) brings them to the holding point, Tower lets them cross, and then they go to Ground. As Tower, bring them to the crossing with *"taxi via charlie, delta mike, hold short runway three five left"* (you can say it while they are still leaving the runway), clear them to cross, then say *"contact ground 121.9"*: once across they stop before W and wait for it. At Malpensa the pilots never report the runway vacated, holding short of 35L or crossed: watch the map. On their first call to Ground they give only the callsign. The flights that do not cross 35L call Ground straight away.

**Playing as East Tower (LIMC_E_TWR):** you have 35R/17L; Tower has 35L/17R.

| Flight | What to say |
|---|---|
| Arrival for the north apron | *"contact ground 121.825"* once it is off the runway |
| Arrival for the west apron | *"taxi via charlie, delta echo, hold short runway three five left"*, then *"contact tower 128.35"*. It waits at the holding point, in silence, until you say it; Tower then lets it cross |
| Arrival for the cargo stands (851 to 863) | *"taxi via charlie, hotel, hold short hotel five"*, then *"contact ground 121.9"* |
| Departure from 35R | It stops at C5 (north apron) or H1 (west apron) and calls you there or on the way to it, from the north apron only once it is on C: give the taxi to the holding point, then line-up and take-off |

**Taxiway C at Malpensa:** from C5 to H5 it belongs to East Tower (Tower, if East is offline). As North Ground, tell the departures *"taxi via charlie, hold short charlie five"*: they wait there on your frequency until you say *"contact tower 123.6"*. Then that tower takes them to the holding point. You can say it before they reach C5. No departure of the north apron goes past C5 without that tower, whichever runway it goes to (35L too): if you play as that tower, they stop at C5 and call you there or on C just before it. Between C5 and C6, C is for the outbound flights only; the inbound ones reach the north apron by A or B. That is the way the pilots take when you do not give one, and the way used by the computer's Ground.

**Standard routes at Malpensa (west apron):**

| Runway | Route | Say |
|---|---|---|
| 35L | Standard 1: K, ZC, W to GW | *"taxi to holding point golf whiskey runway three five left via standard one"* |
| 35R | Standard 2: K, Z, Y, H to H1 | *"taxi to intermediate holding point hotel one via standard two"* |

You can add the first taxiways: *"via romeo and standard one"*. If you give only the runway, the pilot takes the standard route. The flights for 35R wait at H1 until you transfer them to East Tower, as they do at C5 from the north apron. To cross 35L instead, see below.

**Departures from 35L, west apron.** This is what the computer's Ground does; if you are Ground, you decide:

- The light aircraft and the smaller mediums (A319, A220, Embraer, ATR and similar) go to holding point WB. You see WB under INT in the lists.
- The others go to GW. When three or more are already on their way there, the next ones stop at the intermediate holding points W1, J1 or GY1, and the point is written in RMK, on the label and in the lists.
- From K2 on, the Ground sends them to a player's Tower. Some are told to contact it: they call you. The others are told to monitor it: they listen without calling, and you see MON in RMK (for example MON, or W1 MON) until you talk to them.
- At W1, J1 and GY1, as Tower, choose who goes next by TTOT, wake turbulence and SID: *"taxi to holding point golf whiskey"*. The remark goes away by itself. The computer's Tower does the same.

<a id="crossing-35l"></a>
**Crossing 35L to depart from 35R.** With arrivals on 35L and departures from 35R, open **Rate** and tick **35R departures: cross 35L at F and GW**. It is off at the start of every shift and you can change it at any time. When it is on, the computer's Ground sends the west apron's departures across 35L instead of round its end by H:

| Aircraft | Where it crosses |
|---|---|
| Light and medium | F or GW, whichever is quicker |
| Heavy and super | GW only: told to cross at F, the pilot answers "unable" |

- **Ground** taxis them to the crossing and passes them to Tower: *"taxi via kilo, uniform, foxtrot, hold short runway three five left"* or *"taxi to holding point golf whiskey via kilo"*, then *"contact tower 128.35"*. As Ground you can give these routes with the switch off too.
- **Tower** lets them cross, *"cross runway three five left"*, then passes them to East Tower: *"contact tower 123.6"*.
- **East Tower** is called just after the crossing, and gives the taxi to the holding point of 35R. Until then the aircraft stops at C2 (from F) or GE1 (from GW).

The computer's Tower never starts a crossing with an arrival within 3 NM of the threshold. As Tower, you decide. The north apron's departures do not cross.

The A380 and the B747-8 cannot use every taxiway: if you give one that is closed to them, the pilot says *"unable"*. The A380 cannot taxi on K, so it takes no standard route. Landing on 35R it always leaves by E and crosses 35L at EW; landing on 35L both leave by EW.

At Malpensa the aircraft stop with the nose at the bar of the holding point, and do not call when they get there: watch the map and send them to the tower. The same goes for the intermediate holding points (K7, M2, C5...): they wait in silence for your next instruction.

**After 35L, arrivals for the west apron.** If a pushback or another flight is in the way, the computer's Ground does not leave them on the exit: it sends them round another way (for example W, R, Y), or to wait on W at the nearest intermediate holding point (W9, W8, W7...). If the way stays closed, or their stand is taken, they get another stand nearby when there is one.

**Crossing 35L / 17R:** the traffic waits at the holding points (DE at the bar farther from the runway) while a take-off or a landing is in progress, and until a departure just off the ground has flown past the crossing. A departure may line up and wait meanwhile, and is cleared for take-off only when nobody is crossing. After crossing, the pilot calls Ground at any moment between the runway edge and the holding bar.

Arrivals on 35R for the cargo stands (851 to 863) go round by C and H. They call Ground anywhere between H2 and H5: *"on hotel, short of H5"*, or *"holding short H5"* if they are already there. Give the taxi route at once and they do not stop; without it they wait at H5.

Stands 201 to 224 are entered from A or B and parked facing C. Stands that share the same piece of apron (for example 706 and 707) are used one at a time.

**Off the runway** the aircraft do not stop at once: they slow down while they change frequency, and stop only if no taxi clearance comes before the next taxiway. At Malpensa, those leaving by EW go on along W to W9 by themselves and may call Ground at any moment on the way; those leaving by E or D for the north apron go on to A1 (stands 201 to 215) or B1 (stands 217 to 224); for the other stands it is A1, or B1 if A1 is taken. Off E they may call anywhere on E up to A1, or between C and B1; off D, at A1 or between C and B1.

**Turns:** aircraft slow down to 10 knots for a turn of about 90 degrees, on the taxiways, lining up and leaving the runway by a square exit.

## 4. Talking to the pilots

- **Hold the push-to-talk key while you speak** and release it when you finish. The default is Left Ctrl. You can speak slowly: the pauses inside a number or a name do not matter. The key is free again as soon as you release it, and the pilot normally answers within a second or two.
- **Say the callsign first**, then the instruction: *"Ryanair seven echo juliett, start up approved"*.
- You can shorten the callsign to its last characters if no other aircraft has the same ones.
- You can give several instructions in one call: *"push back approved, release point 54, facing east, QNH 1026"*.
- Use ***"break break"*** to speak to several aircraft in one transmission: *"…, hold position, break break, …, continue taxi"*.
- The pilot reads back what they understood. **Listen to the readback**: if it is wrong, say the instruction again.
- Do not talk over a pilot. Others wait for the frequency to be free before calling.
- Pilots also check the QNH you give against the one in the **Metars** list. If it is the same, nearly the same (up to 2 hPa away) or the game did not make it out, they read back the right one. If it is a different one they ask: *"confirm QNH 1013?"*. Say the right one again: *"QNH niner niner five"*. You can give it with the start-up too, also without the word QNH: *"start up approved, niner niner five"*. Then it is not asked for again with the pushback. Below 1000 the first zero is optional: for 0998 say *"QNH niner niner eight"* or *"QNH zero niner niner eight"*. *"Nine"* works like *"niner"*, and a nine heard once too often or too few is put right if the rest matches the real QNH.

The last calls appear briefly as text at the bottom left.

## 5. Phrases, from stand to stand

The examples leave out the callsign, which always comes first. Change the runways, taxiways and numbers to suit your case.

### Departures

**Delivery / Planning**

| When | Say |
|---|---|
| The pilot asks for the clearance | *"cleared to Madrid, SOSAK five alpha departure, ESINO eight hotel transition, climb 4000 feet, squawk 5123"* |
| The readback is right | *"readback correct, contact ramp 121.725"* (Malpensa: *"contact operations 131.880"*) |
| The readback is right and no Ramp is online | *"readback correct, contact ground 121.9"* |
| The squawk must change | *"squawk 5123"* |
| You need time | *"stand by"* |

SIDs and transitions named after a VOR are said with the name of the place, without the word "VOR", or letter by letter: TOP5U is *"Torino five uniform"* or *"tango oscar papa five uniform"*. The VORs are TOP Torino, SRN Saronno, MMP Malpensa and VOG Voghera at Malpensa, OST Ostia at Fiumicino. The pilot reads them back with the name.

SID, transition, level and squawk of each flight are in the Startup List.

**Ramp / Operations**

| When | Say |
|---|---|
| It is too early | *"expect start up at 1435"* or *"TSAT 1435"* |
| It is time (within 5 minutes of the TSAT) | *"start up approved"* |
| After start-up | *"contact ground 122.125"* |

At Malpensa, Operations gives the start-up only to the stands without pushback. The others go to Ground for push and start: *"contact ground 121.9"*. With Operations online, Ground gets no start-up calls.

**A-CDM at Istanbul.** There is no Ramp or Operations: Ground gives the start-up together with the pushback. The pilot calls within 5 minutes of the TSAT, *"request push and start"*: say *"push and start approved, facing south"*, or *"TSAT 1435"* if it is too early. If nobody approves it, the TSAT expires about 6 minutes after its time, and the pilot gives a new TOBT. As Delivery, close the clearance with *"readback correct, contact ground 126.3"* (124.425 for the stands of Ground East): the flight gets the status READY, and calls Ground 5 seconds later. When Delivery is the computer, it sends you each flight around its TSAT, in the same way.

**A-CDM at Munich and Frankfurt.** It works as at Istanbul: the clearance is from Delivery, start-up and pushback are together from Ground or Apron: *"push and start approved, facing west"*.

**Flights at Istanbul, Antalya, Munich and Frankfurt.** Callsigns and destinations come from real flights: Istanbul from a week of December 2026, Antalya from a week of August 2026, Munich and Frankfurt from five days of December 2026.

**A-CDM and pushback at Antalya.** It works as at Istanbul: the clearance is from Delivery, start-up and pushback are together from Ground. Give the direction: *"push and start approved, facing north"*. If you leave it out and more than one is possible, the pilot asks for it. Stands 401 to 434 and 234 to 236 face north. Stands 111 to 114 can also face south: from 113 and 114 the tug pushes back and then pulls forward. If the TSAT expires before the pushback, the status READY stays (at every airport). The tug always pushes straight back onto the taxiway behind the stand, never along the curves of the stand lines. Stands 122 and 223, at the closed end of their taxiways, have one way only: the tug pushes the aircraft towards the closed end and pulls it forward, nose to the way out (122 faces west, 223 south). If another aircraft taxies up behind a pushback the same way, the tug stops there and the pushback ends early. To push onto an orange or blue lane, say the taxiway and the colour with the direction: *"push and start approved onto juliett one orange, facing north"*, or just *"onto the blue line, facing south"* for the taxiway behind the stand. The aircraft then stands on that lane, and others can pass on the lane of the other colour. The tug keeps clear of the crossings (J, J2, H, M...): it pushes a little further, or pulls the aircraft forward, so that the others can go past. If the direction is not possible from the centre line but it is from a lane, the tug uses the nearest lane by itself. Stand 119B can be pushed facing north, south (centre line, orange or blue) or west; stand 106 facing north, south or east. If the stand cannot be pushed that way, the pilot says unable and names the directions that are possible. Typed: `PB J1 ORANGE FACE N`. The computer's Ground pushes onto the lane nearest to the stand, where there is one.

**Pushback at Istanbul.** If you say only *"push and start approved"*, the flight takes the published direction of its stand. F16, F17, B15 and B16 face west, but east when the runway is 36, 18 or 09.

**Border between the two Grounds at Istanbul.** The dashed line runs through the middle of pier D: stands D1 to D19 (odd numbers), A, B, C and the 200s are Ground West, D2 to D20 (even numbers), E, F, G and the 300s are Ground East.

**Ground**

| When | Say |
|---|---|
| Pushback | *"push back approved, release point 54, facing east, QNH 1026"* |
| Start-up and pushback together | *"push and start approved, facing north"* |
| The pilot asks for an intersection departure | *"intersection bravo charlie approved"* or *"negative intersection"* |
| Taxi to the runway | *"taxi to holding point runway 25 via november, delta"* |
| Taxi to a named holding point | *"taxi to holding point bravo charlie via november golf, november, bravo"* |
| Taxi with a limit | *"taxi november, delta, hold short of uniform"* |
| Stop at an intermediate holding point | *"taxi via mike, charlie, hold short charlie five"* |
| A limit while it is taxiing | *"hold short of delta"*, then *"continue taxi"*: it keeps the same route |
| Said by mistake | *"disregard"*: the pilot does not answer |
| Stop, then go on | *"hold position"*, then *"continue taxi"*. If it is already standing still, the pilot only answers *"roger"* |
| Let another aircraft go first | *"give way to the Turkish Airbus 321 neo"*, *"give way to the Boeing 737 from the left"* |
| To the other Ground | *"contact ground 122.125"* |
| To the Tower | *"contact tower 118.7"*, or *"monitor tower 118.7"* if the pilot should listen without calling |

**Give way.** Say the company and the type of the other aircraft, not its callsign: *"give way to the Turkish Airbus 321 neo"*, *"give way to the Sunexpress Boeing 737 Max 8"*. The type can be said in full or as its code (A21N, B38M, B738, B77W), and *"triple seven"* works too. You can add where it comes from: *"from the left"*, *"from the right"*, *"ahead"*. Company alone, type alone or *"the traffic from the left"* are also understood. If more than one aircraft fits, the pilot takes the nearest one that crosses its way. You can say it alone or with the taxi clearance: *"taxi via golf, hold short juliett, give way to the Turkish Airbus 321 neo"*. The aircraft stops before the point where the two would meet, lets the other one pass and goes on by itself. *"Continue taxi"* or a new taxi clearance cancels it, so say it again if you still need it. By keyboard: `GIVE WAY TO THY A21N`, with `LEFT`, `RIGHT` or `AHEAD` if you want.

With both Fiumicino Grounds online, the computer hands traffic over at the border in both directions. A departure from the West for runway 25 taxies on B, holds short of N, and calls East from BE onwards. An arrival calls the other Ground shortly before the border.

If you name the holding point (*"runway 25, bravo alpha"*, *"via delta, bravo bravo"*, *"hold short bravo bravo"*), the aircraft goes there and queues if it is taken. If you give only the runway, the pilot chooses: at Fiumicino, BA or BB for runway 25, the free one.

At Malpensa all the stands from 701 to 730 are parked nose west and need a pushback, facing north or south, with or without a release point (Q18 to Q22). If a direction is said but not understood, the pilot asks you to say it again. When you give no direction, the nose is the one of the SOP for that stand (stands 505 to 508: north on Q7 and Q8). On the west apron Q5 is on S past Q6 and Q9 is on R past Q10: facing east (the default) or west.

Release points are the numbered cyan dots on the map. If you do not give a route, the pilot takes the shortest one.

**Tower**

| When | Say |
|---|---|
| Line up | *"runway 25, line up and wait"* |
| Take-off | *"runway 25, cleared for take-off"* |
| Take-off with a lower first level | *"amended initial climb 3000 feet, runway 25, cleared for take-off"*, or *"stop climb 3000 feet, runway 25, cleared for take-off"* |
| Stop the climb of a departure already airborne | *"stop climb 3000 feet"*, *"maintain 3000 feet"*, *"do not climb above 3000 feet"* |
| Let it climb again | *"climb 4000 feet"*, *"continue climb 4000 feet"*, *"cancel stop climb, climb 4000 feet"* |
| Airborne | Fiumicino *"contact Roma radar 130.9"*, Malpensa *"contact Milano radar 134.175"*, Istanbul *"contact Yesilkoy approach 131.125"*, Antalya *"contact Antalya approach 119.65"*, Munich *"contact Munich radar 123.905"* from the north runway and *"127.955"* from the south one, Frankfurt *"contact Langen radar 120.155"* from 25C/07C and *"136.130"* from 18 |

**Departures from 25 and from 16R / 34L at Fiumicino.** With these pairs, wait until the first aircraft has passed 3000 ft, then clear the second one with its climb stopped at 3000 ft:

| First departure | SID of the first | Second departure |
|---|---|---|
| 25 | XIBRI, SOSAK | 16R |
| 25 | SOSIV, XENOL, NENIG, SOSAK | 34L |
| 16R | SOSIV, XENOL, NENIG, SOSAK | 25 |
| 34L | SOSAK, EKLOS, XENOL | 25 |

To give the second one its normal climb to 4000 ft, wait until the first has passed 4000 ft. A take-off clearance given too early costs 20 points. The computer's Tower follows the same rule.

A departure levels off at the level it has been given. Some time after you send it to Roma, the next sector lets it climb.

### Arrivals

**Tower**

| When | Say |
|---|---|
| The runway is not free yet | *"continue approach"* |
| The landing clearance will come late | *"expect late landing clearance"* or *"expect late clearance"*. The pilot answers with the callsign, *"wilco"*, or the callsign without the airline. You still have to clear it to land, or it goes around |
| Landing | *"runway 16 left, cleared to land"* |
| The landing cannot go ahead | *"go around"* |
| The pilot reports going around | *"roger, follow standard missed approach procedure"* |
| An aircraft is holding short of a runway | *"cross runway 25"* |
| Landed on 16L or 34R at Fiumicino | *"continue standard 1"* |
| Runway vacated | *"contact ground 121.9"* |

If an arrival gets no landing clearance, it goes around on its own.

**Missed approach at Malpensa.** The aircraft flies the published procedure by itself:

| Runway | Procedure |
|---|---|
| 35L | Runway track to 1450 ft and not before MC702, left direct to EGFOL, 4000 ft |
| 35R | Runway track to 1450 ft and not before MC801, right direct to MC804, then SRN, 4000 ft |
| 17L | Runway track to MC906, then INLER, 3000 ft |
| 17R | Runway track to MC907, then INLER, 3000 ft |

There it does not hold: Milano Radar brings it back to the final.

**Ground**

| When | Say |
|---|---|
| Taxi to the stand | *"taxi to stand 408 via delta, echo golf"* |
| Taxi with a limit | *"taxi to stand 408 via delta, hold short of golf"* |

## 6. The ground map and labels

Arrivals on final show their full ground label on the map (callsign, stand, type) before they land, at every airport.

![Ground map](img/ground.jpg)

Drag to move the map and use the wheel to zoom. Departures are blue, arrivals are green (yellow at Munich and Frankfurt).

**What a label shows**

| Line | Departure | Arrival |
|---|---|---|
| 1 | Callsign, wake category unless medium, runway | Callsign, stand |
| 2 | Type, ground speed | Type, ground speed (runway too when known) |
| 3 | Status, your notes | Status, your notes |

A red runway means the flight leaves from a different runway than the main one, as heavy aircraft at Fiumicino do with 16R.

**Munich and Frankfurt** have the labels of the German EuroScope packages:

| Line | Departure | Arrival |
|---|---|---|
| 1 | Callsign, runway | Callsign, stand |
| 2 | Type (wake category too with the mouse over the label) | The same |
| 3 | SID (at Frankfurt only with the mouse over the label), your notes | Your notes |

These labels do not show the status or the speed. **To set the status, click on the callsign**; you read it in the lists. MISAP is written MAPP.

**What you can do with a label**

| Action | Result |
|---|---|
| Left click | Selects the aircraft: its details appear in the top bar |
| Drag | Moves the label |
| Click on the third line, left part | Sets the status |
| Click on the third line, right part | Writes a short note (RMK, up to 6 characters) |
| Right click | Notes a request, with its place in the queue: C clearance, S start-up, P push, T taxi (C1, S1, P1, T1…) |
| Click on the callsign (Tower) | Opens a menu: **ASSUME** or **FREE** (releases the flight), and **MISAP** |
| Right click on the type of a departure (Tower) | Draws its SID on the air radar |
| X with the mouse over the label | Removes the aircraft |

**Status**

- Departures: STUP, PUSH, TAXI, DEICE, L/UP, T/O, READY.
- Arrivals: TAXI, ONB (on blocks).

The status is yours to keep: **it does not change by itself when you give an instruction**. The alerts below rely on it, so set it every time.

**Alerts over the label**

| Alert | Colour | Meaning |
|---|---|---|
| DUPE | Yellow | Two aircraft have the same squawk |
| NO PUSH CLR | Yellow | It is pushing back without the PUSH status |
| NO TAXI CLR | Yellow | It is taxiing without the TAXI status |
| RWY INCURSION | Red | It is on the runway without the L/UP or T/O status |
| NO TOF CLR | Red | It is on its take-off roll without the T/O status |

The yellow alerts are shown for departures only. Often these only mean that you forgot to set the status.

**Distance tool:** hold **F1** and press **D**, then click two aircraft. Click on the number to remove it, Esc to cancel. It also works on the air radar.

## 7. Tower: the air radar

![Tower position](img/tower.jpg)

As Tower you also get the air radar on the left, with the arrivals on final and the departures after take-off. Drag to move it and use the wheel to zoom. Labels can be dragged too. The radar turns every 5 seconds: aircraft in flight and their labels move only then, and the dots behind them are their positions on the last five turns. On the ground map the refresh is every second, with three dots, also for arrivals on short final.

**Label colours**

| Colour | Meaning |
|---|---|
| Dark green | Not assumed |
| Bright green | Assumed by you |
| Grey | Being transferred to or from you |

The label shows the callsign, the level in hundreds of feet with an arrow for climb or descent, the speed and the wake category. Put the mouse over it to see heading, vertical speed and next sector.

**Munich and Frankfurt:** arrivals have a yellow callsign, departures a light blue one, and the rest is white. The target is green when the flight is yours, white otherwise.

1. Callsign, wake category, type.
2. Level (A25 is 2,500 feet; at Munich A025), arrow, speed in tens of knots (14 is 140).
3. Indicated airspeed (I140), destination, CTL.
4. With the mouse over it: cleared level or stand, and the next sector.

**What to click**

- **Callsign:** opens a menu with **ASSUME**, or **FREE** if the flight is already yours, and **MISAP**, for an arrival on final or going around: it writes MISAP in red over the label, another click removes it. It is grey for the other flights.
- **Level of a departure**, or the cleared level (A40) on the last line with the mouse over the label: choose a new cleared level. It is only written on the label and lists, and stays red until you give the same level to the pilot by voice. A cleared level different from the normal one is always shown.
- **Level of an arrival:** sets the **CTL** flag, your reminder that it is cleared to land. CTL is green when set. If it is not set it turns orange within 10 NM and red within 2 NM.
- **Sector, bottom right with the mouse over the label:** if nobody has assumed the flight, a click assumes it. If it is yours, a click starts the transfer to the sector shown, and another click cancels it. A flight on final shows the approach sector (AEM at Fiumicino, MAR at Malpensa) until it is assumed, then the Ground. During the transfer the label is grey and shows the Ground frequency: you can still work the flight, and Ground takes it when you send the pilot there by voice.

You must still give the landing clearance by voice: the CTL flag is only a reminder.

**MISAP** in red is your own mark for a missed approach: it never appears by itself, and it does not make the aircraft go around. For that say *"go around"*. An aircraft without a landing clearance at the threshold goes around by itself.

**Outbound windows** (only when you play as Tower): when a departure passes 40 kt on the runway, a window for that runway shows callsign, type, wake category, SID, cleared level (ALV, click to change it) and the time since it left (DT). Use it to separate departures. Each line stays for 4 minutes.

## 8. The lists

![Startup List](img/startup-list.jpg)

Open and close them with **Lists** in the top bar or with the keys in [section 10](#10-keys-and-mouse). Drag them by the title.

### Startup List

All the departures, with their times.

| Column | Meaning |
|---|---|
| ARCID, FR, ATYP, PKB | Callsign, flight rules, type, stand |
| EOBT, TOBT | Filed off-block time, time the pilot will really be ready |
| TSAT, ASRT | Planned start-up time, time start-up was approved |
| CTOT, TTOT | Take-off slot if there is one, planned take-off time |
| ADEP, ADES | Departure and destination |
| ICP, TSE | SID and transition |
| DRW, ALV, ASSR, PLV | Runway, initial level, squawk, cruise level |
| REQ, C, INT, STS, RMK | Request, clearance given, intersection, status, notes |

**What to click**

| Click on | Result |
|---|---|
| C | Sets or clears the clearance flag |
| ASSR | Assigns a new squawk, red until the pilot reads it back |
| ALV | Changes the initial level. Red until it is the same as the one the pilot has: tell the pilot by voice |
| ICP or TSE | Confirms the flight plan |
| TOBT | Type a new time (HHMM) or NOW |
| TSAT | Plans the start-up for now |
| ASRT | Sets or clears the start-up approval time |
| REQ, INT, STS, RMK | Opens the menu or the note |
| The ARCID or TSAT heading | Sorts by callsign or by time |
| The number at the left of the title | How many flights to show (0 = all) |

**TSAT colours**

| Colour | Meaning |
|---|---|
| Light green | More than 5 minutes early |
| Dark green | Start-up can be approved (5 minutes before to 5 after) |
| Yellow, then red | Late |
| Grey | Already off blocks |

### The other lists

- **Combined Taxi Out List:** the departures that are taxiing.
- **Controller List:** who is online, with frequencies.
- **Metars:** the real METAR from VATSIM, checked every 10 minutes. Orange means it has changed, red that it is more than 70 minutes old. Click to read all of it. This is where you find the QNH.

## 9. The top bar

| Item | What it does |
|---|---|
| Departed, Landed, Alerts, Shift | Departures that have taken off and arrivals that have landed since the start of the shift, alerts, length of the shift |
| Centre | Details of the selected aircraft |
| Menu | Back to the menu. The shift can be resumed. **New shift** lets you choose airport, runways, position and ATC again; with **Close** you keep the shift you had |
| Pause | Stops and restarts the shift. The clock keeps following your PC, and the A-CDM times (EOBT, TOBT, TSAT, ASRT, CTOT, TTOT) move on with it, so no flight expires during a pause |
| 1× 2× 4× | Speed of the simulation |
| Rate | Traffic per hour: 0 to 150 departures, 0 to 150 arrivals. The number is how many aircraft move on the ground in an hour, as far as the runway allows: with 40 arrivals about 40 land at Fiumicino and on 35R at Malpensa, 30 to 35 on 35L or 17L, about 15 where the same runway, or one that crosses its traffic, is used for departures. With 70 departures about 70 leave their stands and take off at Fiumicino, 60 to 70 at Malpensa, where the arrivals on 35R also have to cross 35L; the TSATs follow the rate, and when the queue for the runway is full the computer's Ground keeps the next flights at their stands for a while. With more traffic the arrivals come closer to each other and some go around: lower the rate if there are too many. On 16L and 34R at Fiumicino reduced runway separation (RRSM) is used, with 2.5 NM on final: an arrival may land while the one ahead is still leaving the runway At Malpensa, with arrivals on 35L and departures from 35R, the same menu has the switch **35R departures: cross 35L at F and GW** (see [Malpensa](#crossing-35l)) |
| Vol | Volume of the voices, with the mouse wheel |
| ATC | Changes which positions are online during the shift |
| Lists | Opens and closes the lists |
| 👥 | Multiplayer session: IP, code and players |
| ● REC | Records a replay |
| Set PTT | Click, then press the key you want for push-to-talk. Esc keeps the old one |

**Score.** It is shown in the menu at the end of the shift.

| Event | Points |
|---|---|
| Take-off, or arrival at the stand | +10 each |
| A pilot waits more than 45 seconds for an answer | −1 every 10 seconds |
| Start-up more than 5 minutes away from the TSAT | −10 |
| Two aircraft nose to nose | −15 |
| Go-around because there was no landing clearance | −20 |
| Go-around because of traffic on the runway | −30 |
| Take-off with the runway not clear | −40 |
| Fiumicino: take-off without the separation between 25 and 16R / 34L | −20 |
| Runway incursion | −50 |

## 10. Keys and mouse

| Key | What it does |
|---|---|
| Left Ctrl (hold) | Push-to-talk, can be changed |
| Alt+1 | Aircraft shown as planes or dots |
| Alt+2 | Hides the labels of departures without a status |
| Alt+3 | Stand numbers (not at Istanbul, Antalya, Munich and Frankfurt, where the map has its own) |
| Alt+4 | Release points |
| Alt+5 | Startup List |
| Alt+6 | Controller List |
| Alt+7 | Metars |
| Alt+8 | Taxi Out List |
| F1 + D | Distance between two aircraft |
| X | Removes the aircraft whose label is under the mouse |
| Esc | Cancels, or returns to the menu |
| Wheel, drag | Zoom, move the map |

## 11. Settings

From the menu, at the bottom left.

- **Microphone** and **Speakers:** choose the devices.
- **Push to talk:** two keys of your choice.
- **Speech model:** larger models understand better but need a faster PC. **Test this PC** tells you whether the chosen one is fast enough. *Automatic* is fine for most people.
- **Pilot voices:** on or off.
- **Anti-aliasing** and **Performance mode:** if the game is slow, lower the first and turn on the second.
- **Starting speed:** the speed a new shift starts with.

## 12. Replay

1. During a shift press **● REC**. Press it again to stop.
2. The recording is saved in your Downloads folder, with a name that ends in `.gcreplay`.
3. To watch it, choose **Replay** in the menu and load the file. You can send it to other players.

## 13. Playing together

Up to 8 players can share a shift, each in a different position (with a mentor key: the mentor and one pupil). The game runs on the host's PC and the others connect through [Tailscale](https://tailscale.com), a free program that links your PCs as if they were at home together.

### Mentor and pupil: who uses which key

| Who | Key to use | Made for |
|---|---|---|
| **Mentor** | Their own **mentor key**. The menu must show **Host** | The mentor's PC |
| **Pupil**, option A | **The same key as the mentor**, copied exactly | No new key needed |
| **Pupil**, option B | A **3-hour pupil key** | The **pupil's** PC code |

The pupil needs only one of the two. A 3-hour key cannot host, so it is never for the mentor. The key opens the game, Tailscale connects the two PCs: both are needed.

### Once only

**Host**

1. Install Tailscale and sign in.
2. Let your friends in, from the Tailscale website:
   - **Machines**, the `…` menu next to your PC, **Share**, then send the link. Your friend sees only that PC.
   - Or **Users**, **Invite users**. Your friend joins your whole network.

Having Tailscale on both PCs is not enough: without the accepted link they do not see each other. Once for each friend.

**Guests**

1. Install Tailscale, sign in with your own account, open the link you received and accept.
2. Install GroundControl, **the same version as the host**, and activate it with your own key, or with your mentor's key if you are a pupil.

### Every time

**Host**

1. Check that Tailscale is running and open GroundControl.
2. Choose **Host**, write your name and press **Open the session**.
3. Press **Copy IP and code** and send them to your friends. The code changes every time.
4. Press **Choose airport and position** and start the shift.

If Windows asks whether to allow GroundControl on the network, choose **Allow**.

**Guests**

1. Choose **Join**, enter your name, the IP and the code, then press **Connect**.
2. Choose a free position. You can also join when the shift has already started.

### During the shift

- Everybody sees the same aircraft. You control only those on your frequency.
- If someone has assumed a flight, only they can change its data.
- The computer handles the free positions. If a player leaves, theirs goes back to the computer.
- The host decides pause, speed, traffic and ATC online.
- If the host closes the game, the session ends for everybody.

### Observer

The host can watch another player instead of controlling. In **Choose airport and position**, pick **Observer** as the position.

- You have no traffic. The computer runs every position that no player has, so the pupil can take any of them, Tower included.
- You see what the pupil sees, with the air radar when they are Tower. You read what they say, as the game understood it, and you read and hear the pilots' answers.
- You cannot give orders or change flight data. Pause, speed, traffic and ATC online stay yours.
- The pupil is told that you are observing.
- With more than one player connected, you follow the first one.
- The game does not carry your voice to each other: use Discord or similar to talk.

## 14. If something does not work

| Problem | What to do |
|---|---|
| The game asks for a key again | The screen says why: a new version of the keys, an expired or disabled key, or a change in the PC. Send the code it shows and ask for a new key |
| "This key is not valid for this PC" | Copy the whole key, from GC2 to the end. Check that it was made for the code shown on this PC |
| *"No voice from the microphone"* | The game got silence: it opens the microphone again by itself, so repeat the call. If it comes back, check the microphone in Windows and in Settings |
| The pilots do not answer | Hold the key until you finish speaking. Check the microphone in Settings and in Windows |
| The aircraft is not recognised | Say the full callsign, at the start of the call |
| The wrong thing is understood | Speak at a steady pace, close to the microphone, and try a larger speech model |
| Answers are slow | Choose a smaller speech model in Settings |
| "Not on your frequency" | Another position has that aircraft. Wait for the handoff |
| An aircraft has stopped | It is waiting for a crossing, is at its clearance limit or has another aircraft in front. Give it the crossing or a new route |
| I hear nothing | Check **Vol**, the speakers and **Pilot voices** in Settings |
| Multiplayer: the connection fails | The game says why: Tailscale off, the host's PC not shared with you (the link not sent or not accepted), the host's Tailscale off, or the session not open |
| Multiplayer: the mentor has no **Host** button | They are using a pupil key: **Change key** and put the mentor key back |
| Multiplayer: the host's game does not answer | On the host's PC: Windows Security, Firewall, Allow an app, tick GroundControl for private and public networks |
| Multiplayer: different versions | Close and reopen the game on both PCs so that it updates |

## 15. Problems and ideas

Click **Send feedback** in the menu: a small panel opens at the button. Choose the type (problem, idea or other) and the airport, write your message and press **Send**. No browser and no GitHub account are needed.

- Only the developer can read it. It carries what you write, the airport you chose and the version of the game, nothing else.
- Send one message for each problem, with position and callsign, what you said and what the pilot answered.
- If you want an answer, leave a name or a contact in the last box. It is optional.
- Never write your game key or your passwords.
- If it is not sent, for example without internet, your text stays there: try again later.
