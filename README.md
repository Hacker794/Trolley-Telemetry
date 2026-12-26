# Smart trolley telemetry simulator

The [simulator](telemetry_simulator.py) first steers a trolley to a target, then tracks three trolleys moving at random. It records one JSON object per trolley per step and plots the fleet’s paths.

![Simulated paths of three trolleys](fleet_paths.png)

## Run the simulation

From the root directory:

```bash
python3 -m pip install matplotlib
python3 telemetry_simulator.py
```

Each run replaces the [telemetry log](telemetry_data.jsonl) and [route plot](fleet_paths.png). Save a copy beforehand if you want to compare runs.

## What to check

**Navigation.** A trolley starts at the origin and travels towards (6, 8). The initial distance is 10 units and the bearing is about 53.1° from the positive x-axis. The final step is capped at the remaining distance so the trolley stops at the target.

**Fleet simulation.** Three trolleys each take 20 steps, producing 60 records. Each record includes position, heading, speed, battery level and basket weight. The plotted routes change each time because the simulator draws random speeds and changes of direction.

**Battery warning.** Trolley 0 starts at 19.5% charge to exercise the alert for batteries below 20%. Its warnings are deliberate.

The simulation uses synthetic data. It does not account for shop walls, collisions or real sensor noise. The [shopping assistant](https://github.com/Hacker794/Smart-Shopping-Assistant) is a related project, not a live connection.
