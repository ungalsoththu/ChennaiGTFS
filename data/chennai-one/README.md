# Chennai One feeds

A second, independently collected set of GTFS feeds for the same city, covering
all three modes — MTC buses, CMRL Metro and, for the first time, **Southern
Railway's Chennai suburban network**.

These sit beside the feeds already in `data/`; nothing there is modified. See
[Why these are separate files](#why-these-are-separate-files) for why they are
not merged into them.

| Feed | Routes | Trips/day | Stops | Shape points | ZIP |
|------|-------:|----------:|------:|-------------:|-----|
| [`mtc/`](mtc) — MTC buses | 1,135 | 51,743 | 3,834 | 1,020,604 | [`chennai-one-mtc-gtfs.zip`](../chennai-one-mtc-gtfs.zip) |
| [`cmrl/`](cmrl) — CMRL Metro (Blue, Green, Yellow) | 4 | 749 + Yellow every 10–15 min | 51 | 5,047 | [`chennai-one-cmrl-gtfs.zip`](../chennai-one-cmrl-gtfs.zip) |
| [`suburban/`](suburban) — Southern Railway suburban + MRTS | 753 | 576 Mon–Sat · 591 Sun | 105 | 160,847 | [`chennai-one-suburban-gtfs.zip`](../chennai-one-suburban-gtfs.zip) |

Built from the Chennai One network snapshot published **17 October 2026** (app 3.6.0), with
MTC route variants Chennai One lacks added from MTC's own commuter site (trips of
30 November 2026, see [below](#mtc-variants-from-mtcs-commuter-site)), the 8 routes MTC launched on
1 December 2026 ([below](#mtc-routes-launched-1-december-2026)) and AC trips timed to
MTC's own A/C timetable (28 September 2026, see [below](#mtc-ac-trips-from-mtcs-ac-timetable)); the feeds are valid
to 31 December 2027 and will be refreshed when CUMTA publishes a new snapshot.

## What these add

Against the gaps the root README lists. The suburban feed here is a second, independent
collection beside `data/srr/`: Chennai One's current train times (CUMTA's are from 2025) with
a track-matched shape for each trip, which `data/srr/` does not have.

| Gap noted in the root README | In these feeds |
|---|---|
| "MTC shapes — still straight-line" | 1,007,889 points map-matched to the road network, on the bus's own road |
| "CMRL live schedule — source calendar expired 2021" | 749 trips with per-station times from the current (17 October 2026) Chennai One timetable |
| "MTC fare data — no fare_attributes for buses yet" | MTC's published stage fares in all 11 classes and per-stop fare stages for the 3,713 Chennai One workings ([Fares](#fares)) |

MTC trips also carry a `service_tier` column (ORDINARY, EXECUTIVE, EXPRESS, AC,
SPECIAL, NON_AC) — the board type the operator runs the trip under. It is an
extra column, ignored by any standard GTFS reader.

### MTC AC trips from MTC's A/C timetable

MTC publishes its A/C services schedule as a PDF
([acservice.pdf](https://mtcbus.tn.gov.in/uploads/pdfs/acservice.pdf), edition of 28 September 2026):
2,803 rows, which are 2,693 departures on 47 routes (every 29A and 40H departure is printed twice).
Each departure is matched to a trip with the same route and ends, nearest time first:

- 2,254 AC trips run at MTC's minute (28 of them were moved to it);
- 66 trips leaving at an AC departure's minute were relabelled `service_tier` AC;
- 43 departures with no trip were added as copies of the route's trip between the same ends
  (trip ids ending `-ACT<hhmm>`).

Every AC trip has `vehicle_fuel` electric, because MTC has no diesel AC bus.

Not every departure maps onto its own route:

- 288 departures already run in this feed under another route number (for example, MTC's 102X Island Ground
  departures are on 102). They are left there.
- 27 leave the same terminus at the same minute but end elsewhere.
- 15 have no trip in the feed at all: 570 Island Ground → Koyambedu (10), 500P Cement Road → Chengalpet
  (07:00, 07:25, 16:20, 16:45) and 104 Redhills → Island Ground (19:10).

MTC trips also carry three columns from the day's live roster (19 October 2026),
on the 31,322 trips whose first-stop time matched it exactly:

| column | meaning |
|---|---|
| `vehicle_number` | registration of the bus rostered to the trip that day (e.g. `K5177`) |
| `vehicle_fuel` | `electric` or `diesel` — Chennai One's `EV` flag |
| `wheelchair_accessible` | standard GTFS; `1` for low-floor buses, `0` = no information |

The roster is one day's, so the registration is not used as `block_id`: on the
published run times 9.6% of a bus's consecutive trips would overlap, which
`block_id` does not allow.

## Fares

**MTC's own fare table — [`fares/mtc_official_stage_fares.csv`](fares/mtc_official_stage_fares.csv)**
(and `.json`). MTC publishes stage-wise fares for one adult in every service class at
[mtcbus.tn.gov.in/Home/fares](https://mtcbus.tn.gov.in/Home/fares), in force since
29 January 2018 (G.O. (Ms.) No. 48, 28 January 2018); read 21 October 2026. A stage is
about 2 km, and a ₹1 cess is collected per passenger in every class.

| class | stage 1 → 30 |
|---|---|
| Ordinary, Pink | ₹5, rising ₹1 a stage to ₹15 at stage 11, then ₹1 every two stages to ₹24 |
| Express, Small | ₹7 → ₹35 (about 1.5 × Ordinary) |
| Deluxe, Night, E/V Deluxe, Chennai Ula Vintage | ₹11 → ₹49 (2 × Ordinary + 1) |
| E/V A/C, Chennai Ula A/C | ₹15, 15, 20, 20, 20, 30 … in steps of ₹10 to ₹80 |
| Premium | ₹50, 75, 100, 125, 150 for stages 1–5 |

Chennai Ula also sells a one-day hop-on pass, ₹50 (Vintage) and ₹100 (A/C).

**Fares per stop — [`fares/mtc_fare_stages.csv`](fares/mtc_fare_stages.csv).** For each
of the 3,713 workings, every stop's fare from the working's first stop in four classes
(`ORDINARY`, `EXPRESS`, `EXECUTIVE` = Deluxe, `AC`), as quoted by the Chennai One app's
fare search (harvested 19–20 October 2026; a search only quotes, nothing is booked), and
the stop's official fare stage from the first stop, `fare_stage_min`–`fare_stage_max`,
found by matching all four quoted fares against MTC's table. Above stage 11 an
Ordinary fare covers two stages, so a stop gets one exact stage where the classes tell
them apart (61,726 of 78,857 stops) and a two-stage range otherwise. The app's quotes
agree with MTC's table in every class at every stage, except at the top Ordinary fare
(₹24), where the app quotes Express ₹36 against the table's ₹35 (10 stops; their
stage is left blank). Stages are set per route by MTC and do not convert exactly to
kilometres.

**Mid-route quotes — [`fares/mtc_fare_pairs_midroute.csv`](fares/mtc_fare_pairs_midroute.csv).**
192 quotes for journeys that do not start at a working's first stop. Do not use them
as fares: of the 138 that can be checked, 130 equal the fare from the working's
*first* stop to the alighting stop, as if the rider had boarded at the start. The
fare for such a journey is MTC's table at the number of stages travelled.

**CMRL — [`fares/cmrl_fares.csv`](fares/cmrl_fares.csv).** Every station pair on the same
line, both directions (1,122, of which 110 on the Yellow Line). `ordinary_adult` is the ticket fare — ₹10/20/30/40/50 by
CMRL's distance slabs (0–2, 2–5, 5–12, 12–21, 21+ km); `ordinary_app_price` is what the
app charges, 20% less for a QR ticket. Journeys that change between the Blue and Green
lines are not priced by the app's search; their 600 pairs come from CUMTA's published
fare rules (`source` = `cumta`; the app price is the same 20% off). CUMTA's fares agree
with every pair the app priced. The CMRL feed also carries them as standard
`fare_attributes.txt` / `fare_rules.txt`, with each station's CMRL code as its `zone_id`.
Journeys between the Yellow Line and Blue/Green stations were not priced and have no rule.

**Suburban and MRTS — [`fares/suburban_fares.csv`](fares/suburban_fares.csv).** Every
station pair a route serves, both directions (3,906): Second and First Class, adult and
child. 854 pairs, mostly to and from Royapuram / Chennai Fort and on the Arakkonam and
Kanchipuram branches, return no fare in the app on any route that serves them and are
absent rather than guessed.

The suburban feed carries these adult fares as **GTFS-Fares v2**: one area per station
(`areas.txt`, `stop_areas.txt`, the station code as `area_id`), one product per class and
price (`fare_products.txt`: `SECOND_CLASS_5` … `FIRST_CLASS_90`) and, in `fare_leg_rules.txt`,
a Second Class rule for every priced pair plus a First Class rule where the pair has one
(6,771 rules). Both classes are offered for the same journey, which `fare_rules.txt`
cannot express. Child fares are in the CSV only.

## From CUMTA's published GTFS

CUMTA publishes static GTFS for all three modes at
[test.cumta.org/datasets](https://test.cumta.org/datasets) (Government Open Data
Licence – India; files dated 2 February 2026, timetables from October 2025). It comes
from the same backend as the Chennai One app, about a year older, so its timetables
are not used where ours exist. These are taken from it
(`enrich_from_cumta.py` in the build pipeline):

- **Station structure (CMRL and suburban).** Every stop keeps its `stop_id` and is
  still the boarding point `stop_times` use; it now has a parent station
  (`STN_<code>`, `location_type` 1) and its `stop_code` is the station code (`MSB`,
  `TBM`; CMRL's `SCC`, `SAL` …). 212 CMRL and 179 suburban entrances are added as
  `location_type` 2 (`ENT_…`), CMRL's with their own descriptions ("A2 entrance
  physically challenged ramp (near by lift)"), each joined to the platform by a
  walkway in `pathways.txt`. All 41 CMRL and 104 suburban stations matched by
  position and name.
- **CMRL fares** — as above.
- **Suburban service days.** Chennai One publishes one every-day calendar and no
  Sunday trains at all. CUMTA splits trains into daily, Monday–Saturday and
  Sunday-only. The 540 trains in both feeds (same trip id = same train service) take
  CUMTA's days: 375 `Daily`, 165 `MonSat`. The 36 trains CUMTA does not have stay on
  `Regular` (every day, days unconfirmed). CUMTA's 180 Sunday-only trains are added
  with its times, on service `Sunday`; 169 have a shape cut from a longer train's on
  the same track, 11 have none. Of the trains in both feeds, 143 have moved their
  departure since CUMTA's timetable, so Sunday times may be a little out of date.
- **Not used:** CUMTA's MTC bus feed (1,634 of its 7,128 stops sit on one placeholder
  coordinate, 12,800 trips repeat, it has no shapes), its per-train platform numbers
  (a year old), and its CMRL timetable (calendar ended 2021).

## Source and method

Collected from the **Chennai One** app, the CUMTA-backed multimodal app that
carries all three operators, so bus, metro and suburban schedules come from one
consistent source. Timetables are per stop, so each trip's times are the
operator's own, not interpolated.

- **Stops** are deduplicated. One physical stop appears in the source many times
  under near-identical names and slightly different coordinates — Kilambakkam
  terminus alone has 12 records spread over ~110 m. Records are clustered by
  normalised name within 200 m, then by shared distinctive token within 75 m,
  then unconditionally within 5 m. That takes 6,936 MTC records to 3,393 stops.
- **Bus shapes** are produced by routing each working's whole stop sequence in a
  single OSRM call against the OSM road network and keeping the returned
  polyline. Routing stop-pair by stop-pair and re-stitching is what produces the
  looping geometry seen in other Chennai feeds.
- **Bus shapes follow the bus's own road.** Routing stop to stop takes the shortest
  roads, and at junctions OSRM attached some stops to the side road beside the bus's
  road, dragging the line through interior streets (121A and 170CET at the Madhavaram
  Milk Colony gate, reported from the ground). Stops are therefore routed from their
  position on the operator's own path (the app's route `waypoints`), with that path's
  heading as an OSRM bearing, via points along it; legs that still loop (a stop on the
  far carriageway) are re-laid on the operator path. Median shape length against the
  operator path went from +18% to +3%; about 9,200 km of detours removed in all.
- **Rail shapes** are produced by Dijkstra routing over OSM rail geometry, with
  separate graphs per mode so Metro cannot leak onto suburban track.
- **Each rail trip's shape runs from its first stop to its last.** A route's track
  geometry runs end to end of its alignment, past a shorter trip's termini (Beach to
  Kanchipuram ran 12.5 km on toward Arakkonam), and one direction's line served
  both. Each trip's shape is cut by walking the track through its stops in calling
  order, reversed where the trip runs the other way: every shape now starts and ends
  within 150 m of its terminal stations, no stop is more than 140 m from its trip's
  track, and no shape is more than 1.31× the stop-to-stop distance (it was up to 16×).
- **Shape geometry is simplified** with Douglas-Peucker at 1 m, below the
  positional accuracy of the centrelines the routes were matched against. This
  drops 54% of bus vertices without moving a line off its road.
- **Bus stop times are derived from the first stop.** Every stop's time is the
  first-stop time plus the route's cumulative stop-to-stop run times, with a 15 s
  dwell — identical to the per-stop timetables on all 6,351 trip-stops sampled.
- **Times are unwrapped across midnight** — a trip leaving at 22:25 and arriving
  after midnight counts on past 24:00:00 rather than resetting to 00:xx.
- **Trips are attributed by trip id.** A trip appears in the timetable of every
  route whose stops it passes — one suburban train shows up under 558 route
  entries — and its id names the route that runs it. Keying on (route, trip id)
  instead multiplies 52,000 real trips into 973,000.
- Routes with nothing scheduled on them, trips with fewer than two stop times,
  and stops nothing calls at are dropped rather than published broken.
- **Placeholder stations were dropped.** Before the Yellow Line opened, CMRL filed its
  stations under names like `[TEST]-0417`, with a trial timetable; they were left out
  rather than published as a line in service. Since the 17 October 2026 snapshot they
  carry their real names, and the line is published (see [CMRL Yellow Line](#cmrl-yellow-line)).

## CMRL Yellow Line

Poonamallee Bypass – Vadapalani (Phase II Corridor 4) opened on 11 October 2026 with
**11 stations in service**: Poonamallee Bypass, Poonamallee Bus Stand, Poonamallee
Government Hospital, Karayanchavadi, Kumananchavadi, Kattupakkam, Iyappanthangal,
Thelliyaragaram, Porur Bypass, Porur Junction and Vadapalani. Trains run Porur Junction –
Vadapalani without stopping; the six stations between (Alapakkam to Saligramam) are not
open yet.

- **Stations, order and run times:** Chennai One (routes C4002 outbound, C4001 back).
  Its snapshot lists the line but has no timetable for it.
- **Service:** CMRL's notice *Phase 2 Corridor 4 Stage 1A & 1B revised service timings*,
  in force from 23 October 2026: 06:00–21:00 from both terminals; Monday–Saturday every
  10 min 08:00–11:00 and 17:00–20:00 and every 15 min otherwise; Sundays every 15 min all
  day. CMRL publishes headways, not departure times, so the line is in `frequencies.txt`
  (`exact_times` = 0), one trip pattern per direction for Monday–Saturday (`Yellow_MonSat`)
  and Sunday (`Yellow_Sun`). CMRL runs the Sunday service on holidays too; holidays are not
  listed.
- **Stop times:** each station's arrival is the previous one's plus Chennai One's run time,
  with a 20 s dwell: 39.5 min end to end, 20 of them Porur Junction – Vadapalani.
- **Shape:** OSM metro track, station to station.
- **Stations:** the ten new ones get a platform stop and a parent station (`STN_<code>`,
  the station code as `zone_id`). Chennai One gives the Yellow Line the same station code
  and position as the Green Line's Vadapalani (SVA), so Yellow trips call at that stop.
  No entrances yet: CUMTA's datasets predate the line.
- **Fares:** all 110 station pairs on the line, from Chennai One's fare search (₹10–40
  adult), in `fare_rules.txt` and `fares/cmrl_fares.csv`.

## MTC variants from MTC's commuter site

Chennai One does not carry every MTC working. MTC's own commuter site
(commuter.mtcbusits.in) lists each route direction's stops and the trips run on it.
With trips of 30 November 2026:

- **Directions Chennai One lacks are added** as new workings: 998 workings and 3,439
  trips, including route numbers Chennai One does not have at all. Their
  `shape_id`s start `shp_M`.
- **Workings MTC now runs with a different stop pattern take MTC's stops** (1,720
  workings); their trips and times are kept.
- **2,810 lines were redrawn onto MTC's own published road path**, cut at the first and
  last stop, where every stop lies on that path in running order. Workings whose stops
  do not fit MTC's path keep their routed line.

### MTC routes launched 1 December 2026

MTC launched 8 routes on 1 December 2026 (its posters, and the Transport Department's
press note). None is on MTC's commuter site yet, so they come from the posters: 21A and 21B
(deluxe electric), 5B, 21K, 49KX and 221K (AC electric), 78K and 47K (deluxe diesel); 16
workings, 131 trips, ids `M99xxxx`.

- **Stops** follow each poster's via list along stop-to-stop links that MTC's own running
  directions use, so they only use stops MTC buses already serve.
- **Run times** are MTC's scheduled times on those links.
- **Departures** are the poster's, one trip each.
- **Caveats:**
  - 21A, 49KX, 78K and 47K print the same times at both ends. The return times are kept as
    printed but are unverified.
  - 221K's return column also names Sholinganallur; all its returns are entered from
    Thiruporur.
  - The new AC 5B (by Greenways Road) is a separate working beside the existing ordinary 5B.
- **Replacement:** once MTC's commuter site lists a route, its own stop list and timetable
  replace the traced one.

## Why these are separate files

The two collections are not mergeable row for row:

|  | this repo's `data/mtc` | `chennai-one/mtc` |
|---|---|---|
| route rows | 4,611 | 1,120 services over 4,653 workings |
| distinct `route_short_name` | 2,305 (`101 CT1`, `101 CT11`, … counted separately) | 1,120 |
| stops | 5,580 | 3,831 deduplicated |
| stop names in common | 1,512 | 1,512 |

The route ids come from different collections, so there is no key to join on and
grafting these shapes onto the existing route ids would be guesswork. Publishing
them side by side lets both be used and compared. If you would rather these
replace or merge into the primary feeds, say so on the PR and we will do that
work.

## Licence

Published under ODbL, the same licence as the rest of this repo. Station codes, entrances,
CMRL fare rules, suburban service days and Sunday trains are from CUMTA's datasets,
used under the Government Open Data Licence – India: source CUMTA (Chennai Unified
Metropolitan Transport Authority).
