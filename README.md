# Biped Motion: Energy vs Time

This is an independent project my teacher suggested I try over my fall 2025 school break. Question: How does the energy in bipedal motion (using heartbeats as a stand-in for oxygen consumption) compare to the mechanical work predicted by physics?

## Contributions and AI use

I recorded the walking data in experiment.db and wrote the SQL query (o2vwork.sql) myself, without AI assistance. This README was drafted with help from Claude Opus (Anthropic) and edited by me.

## Experiment

Recorded two walking trials (about 320 m each) with GPS watch and heart rate monitor sampling at 1 Hz. Raw data in `experiment.db` as tables `test1` and `test2`: timestamps, coordinates, altitude, heart rate, and distance per sample columns.

## Physics Equations

Walking is modeled as an inverted pendulum: Pivot leg during step is a rod where torque is applied over the foot with the body's mass swinging over it. My measurements: 
- Leg length: 0.94 m
- Step angle: 55 deg (11π/36)
- Mass: 162.2 lb (conversion to kg /2.2)

Other calculations:
- sin(theta) from 3-term Taylor series, written out by hand in SQL (accurate to about 0.0001)
- Moment of inertia of leg-body system
- Angular acceleration from total distance and time
- Mechanical Work = distance x (rotational force + gravity force)
- Mechanical work converted to kJ by /1000 for ease

## Terminal Usage

```bash
sqlite3 experiment.db < o2vwork.sql          # whole walk
```

Results for `test1`: About 605 heartbeats and 204 kJ over 283 seconds. Trial 2: Similar work (about 201 kJ) with fewer heartbeats.

## Known limitations (found by auditing my own work)

I am aware of these and may not fix them all, since the idea was to utilize physics and the SQL practice, not perfect software:

- GPS data is unclean: the first sample of trial 1 jumps 66 m in one second while the watch got a fix, the cumulative distance column is not strictly increasing, and some cells contain " - "
- Heart rate only appears in about half the rows since the sensor reports every couple seconds
- Mass, leg length, and step angle are hardcoded into the SQL. These measurements were taken before the test, without drinking water, eating food, wearing newer clothes, or pocketing items after.
- The pendulum model is a rough approximation.

## Post-facto review (December 2026)

I added this section after a review of this repo in December 2026. The data and the SQL query above are unchanged.

**How the distances were computed.** I computed both distance columns from the GPS coordinates with the haversine formula in an excel  spreadsheet before loading them into experiment.db. Despite its name, the "Cumulative distance from previous sample" column holds the straight-line distance from each walk's first GPS point, not a running total. The query uses its largest value as the walk's distance.

**The issue.** The first GPS sample of trial 1 is the bad fix listed under Known limitations, about 66 m behind where I actually started. Because every distance in trial 1 is measured from that point, the query counts trial 1 as 324 m, but its farthest point was about 269 m from where I started, so "about 320 m each" above does not hold for trial 1. Deleting the bad row alone barely changes the result, because the remaining distances are still measured from it; they also have to be re-measured from the first good point.

**Where the model stands after the correction.** Ran my query again, changing only the table name, on a corrected copy of trial 1: bad row removed and distances re-measured from the first good point. That copy is not part of this repo.

| | Trial 1 as recorded | Trial 1 corrected | Trial 2 |
|---|---|---|---|
| Time | 283 s | 282 s | 305 s |
| Distance used | 324 m | 269 m | 321 m |
| Heartbeats | 604.6 | 602.5 | 476.1 |
| Modeled work | 204.4 kJ | 166.5 kJ | 200.6 kJ |

As recorded, trial 1 shows 1.9% more modeled work than trial 2 and 27.0% more heartbeats. Corrected, it shows 17.0% less modeled work and 26.5% more heartbeats. Either way, the model does not explain why trial 1 took more heartbeats, and after the correction it points the opposite way. A fair test of the model needs longer walks, more data and better sensors.

To run trial 2, change `test1` to `test2` in the query's four `FROM` lines. I also removed an unfinished second query (o2vworkinterval.sql), started later, because it did not run.

## License

GPL-3.0
