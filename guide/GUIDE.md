# GroundControl user guide

GroundControl puts you in the ground and tower positions of Roma Fiumicino (LIRF) and Milano Malpensa (LIMC). You talk to the pilots with your voice, in English, and they answer. The screens and lists work like EuroScope's.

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

The menu is on the left. Beside it, Malpensa and Fiumicino at sunset follow one another, starting with the airport you used last. With **Performance mode** on, the aircraft stand still.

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
- Pilots also check the QNH you give against the real one.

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

SID, transition, level and squawk of each flight are in the Startup List.

**Ramp / Operations**

| When | Say |
|---|---|
| It is too early | *"expect start up at 1435"* or *"TSAT 1435"* |
| It is time (within 5 minutes of the TSAT) | *"start up approved"* |
| After start-up | *"contact ground 122.125"* |

At Malpensa, Operations gives the start-up only to the stands without pushback. The others go to Ground for push and start: *"contact ground 121.9"*. With Operations online, Ground gets no start-up calls.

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
| Stop, then go on | *"hold position"*, then *"continue taxi"* |
| To the other Ground | *"contact ground 122.125"* |
| To the Tower | *"contact tower 118.7"*, or *"monitor tower 118.7"* if the pilot should listen without calling |

With both Fiumicino Grounds online, the computer hands traffic over at the border in both directions. A departure from the West for runway 25 taxies on B, holds short of N, and calls East from BE onwards. An arrival calls the other Ground shortly before the border.

If you name the holding point (*"runway 25, bravo alpha"*, *"via delta, bravo bravo"*, *"hold short bravo bravo"*), the aircraft goes there and queues if it is taken. If you give only the runway, the pilot chooses: at Fiumicino, BA or BB for runway 25, the free one.

At Malpensa all the stands from 701 to 730 are parked nose west and need a pushback, facing north or south, with or without a release point (Q18 to Q22). If a direction is said but not understood, the pilot asks you to say it again. When you give no direction, the nose is the one of the SOP for that stand (stands 505 to 508: north on Q7 and Q8). On the west apron Q5 is on S past Q6 and Q9 is on R past Q10: facing east (the default) or west.

Release points are the numbered cyan dots on the map. If you do not give a route, the pilot takes the shortest one.

**Tower**

| When | Say |
|---|---|
| Line up | *"runway 25, line up and wait"* |
| Take-off | *"runway 25, cleared for take-off"* |
| Airborne | Fiumicino *"contact Roma radar 130.9"*, Malpensa *"contact Milano radar 134.175"* |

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

![Ground map](img/ground.jpg)

Drag to move the map and use the wheel to zoom. Departures are blue, arrivals are green.

**What a label shows**

| Line | Departure | Arrival |
|---|---|---|
| 1 | Callsign, wake category unless medium, runway | Callsign, stand |
| 2 | Type, ground speed | Type, ground speed (runway too when known) |
| 3 | Status, your notes | Status, your notes |

A red runway means the flight leaves from a different runway than the main one, as heavy aircraft at Fiumicino do with 16R.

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

As Tower you also get the air radar on the left, with the arrivals on final and the departures after take-off. Drag to move it and use the wheel to zoom. Labels can be dragged too.

**Label colours**

| Colour | Meaning |
|---|---|
| Dark green | Not assumed |
| Bright green | Assumed by you |
| Grey | Being transferred to or from you |

The label shows the callsign, the level in hundreds of feet with an arrow for climb or descent, the speed and the wake category. Put the mouse over it to see heading, vertical speed and next sector.

**What to click**

- **Callsign:** opens a menu with **ASSUME**, or **FREE** if the flight is already yours, and **MISAP**, for an arrival on final or going around: it writes MISAP in red over the label, another click removes it. It is grey for the other flights.
- **Level of an arrival:** sets the **CTL** flag, your reminder that it is cleared to land. CTL is green when set. If it is not set it turns orange within 10 NM and red within 2 NM.
- **Sector, bottom right with the mouse over the label:** if nobody has assumed the flight, a click assumes it. If it is yours, a click starts the transfer to the sector shown, and another click cancels it. A flight on final shows the approach sector (AEM at Fiumicino, MAR at Malpensa) until it is assumed, then the Ground. During the transfer the label is grey and shows the Ground frequency: you can still work the flight, and Ground takes it when you send the pilot there by voice.

You must still give the landing clearance by voice: the CTL flag is only a reminder.

**MISAP** in red is your own mark for a missed approach: it never appears by itself, and it does not make the aircraft go around. For that say *"go around"*. An aircraft without a landing clearance at the threshold goes around by itself.

**Outbound windows** (only when you play as Tower): when a departure passes 40 kt on the runway, a window for that runway shows callsign, type, wake category, SID and the time since it left (DT). Use it to separate departures. Each line stays for 4 minutes.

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
| Menu | Back to the menu. The shift can be resumed |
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
| Runway incursion | −50 |

## 10. Keys and mouse

| Key | What it does |
|---|---|
| Left Ctrl (hold) | Push-to-talk, can be changed |
| Alt+1 | Aircraft shown as planes or dots |
| Alt+2 | Hides the labels of departures without a status |
| Alt+3 | Stand numbers |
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

### Once only

**Host**

1. Install Tailscale and sign in.
2. Let your friends in, from the Tailscale website:
   - **Machines**, the `…` menu next to your PC, **Share**, then send the link. Your friend sees only that PC.
   - Or **Users**, **Invite users**. Your friend joins your whole network.

**Guests**

1. Install Tailscale, sign in with your own account and open the link you received.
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
| The pilots do not answer | Hold the key until you finish speaking. Check the microphone in Settings and in Windows |
| The aircraft is not recognised | Say the full callsign, at the start of the call |
| The wrong thing is understood | Speak at a steady pace, close to the microphone, and try a larger speech model |
| Answers are slow | Choose a smaller speech model in Settings |
| "Not on your frequency" | Another position has that aircraft. Wait for the handoff |
| An aircraft has stopped | It is waiting for a crossing, is at its clearance limit or has another aircraft in front. Give it the crossing or a new route |
| I hear nothing | Check **Vol**, the speakers and **Pilot voices** in Settings |
| Multiplayer: the connection fails | Is Tailscale running on both PCs? Does the IP start with 100? Is the session open? |
| Multiplayer: it still fails | On the host's PC: Windows Security, Firewall, Allow an app, tick GroundControl for private and public networks |
| Multiplayer: different versions | Close and reopen the game on both PCs so that it updates |
