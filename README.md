# Smart Trolley Telemetry Simulator

## Overview

This project simulates a fleet of smart shopping trolleys moving around a store. Each trolley generates telemetry data showing its position, speed, direction, battery level and basket weight.

The simulator is part of the wider Smart Shopping Assistant project. It represents the physical trolley system that could later connect to the existing Flask API and shopping website.

## Features

- Simulates three smart trolleys
- Generates random trolley speeds
- Updates each trolley's position
- Simulates products being added to and removed from the basket
- Tracks battery level
- Produces low-battery warnings below 20%
- Outputs telemetry as JSON
- Stores telemetry in a JSONL file
- Steers a trolley towards the target `(6, 8)`
- Plots trolley paths on a 2D graph

## Technologies Used

- Python
- JSON
- Matplotlib
- Object-oriented programming
- Navigation mathematics

## Project Files

```text
Trolley-Telemetry/
├── telemetry_simulator.py
├── telemetry_data.jsonl
├── fleet_paths.png
└── README.md
```

- `telemetry_simulator.py` contains the trolley simulation and navigation code.
- `telemetry_data.jsonl` stores the generated telemetry records.
- `fleet_paths.png` displays the routes followed by the trolleys.
- `README.md` explains the project and how to run it.

## Telemetry Output

Each trolley produces data containing:

- Trolley ID
- X-position
- Y-position
- Speed
- Heading
- Battery level
- Basket weight
- Low-battery status

Example:

```json
{
  "id": 1,
  "x": 2.4,
  "y": 3.2,
  "speed": 1.0,
  "heading": 0.93,
  "battery": 99.8,
  "basket_kg": 1.45,
  "low_battery": false
}
```

## Navigation

The trolley can navigate from the origin `(0, 0)` to the target `(6, 8)`.

The distance to the target is calculated using `math.hypot()` and is equal to `10` units.

The heading is calculated using `math.atan2()` and is approximately `53.1` degrees.

The trolley updates its position after each movement and stops when it reaches the target.

Expected final output:

```json
{
  "id": 1,
  "x": 6,
  "y": 8,
  "distance_remaining": 0,
  "status": "arrived"
}
```

## Telemetry Storage

The generated telemetry is stored in:

```text
telemetry_data.jsonl
```

Each line contains one separate JSON telemetry record. This format is suitable for storing a continuous stream of trolley data.

## Low-Battery Alert

The simulator checks whether a trolley's battery is below 20%.

When the battery is low, it displays a warning such as:

```text
WARNING: Trolley 0 has low battery: 19.4%
```

## Path Visualisation

Matplotlib is used to plot the route followed by each trolley.

The graph is saved as:

```text
fleet_paths.png
```

Each trolley has its own path on the graph.

## Installation

Python 3 is required.

Install Matplotlib using:

```bash
python3 -m pip install matplotlib
```

## Running the Project

Run the simulator from the VS Code terminal:

```bash
python3 telemetry_simulator.py
```

On Windows, use:

```bash
python telemetry_simulator.py
```

The program will generate the telemetry, save it to a file, display low-battery alerts and create the trolley path graph.

## Testing

Check that:

- The telemetry contains position, speed, battery and basket weight.
- The trolley reaches `(6, 8)` and changes its status to `arrived`.
- The navigation stops after arrival.
- A warning appears when battery is below 20%.
- `telemetry_data.jsonl` is created.
- `fleet_paths.png` is created.

## Connection to the Smart Shopping Assistant

The simulator could connect to the existing Smart Shopping Assistant system like this:

```text
Smart trolley
      ↓
Telemetry data
      ↓
Flask API
      ↓
Render
      ↓
Smart Shopping Assistant
```

This would allow trolley locations, battery levels, basket weights and warnings to be monitored through a web application.

## Possible Improvements

Future improvements could include:

- Sending live telemetry to the Flask API
- Displaying trolley positions on the shopping website
- Storing telemetry in a cloud database
- Adding timestamps
- Adding collision avoidance
- Automatically sending low-battery trolleys to a charging station
- Adding authentication to protect the telemetry API

## Responsible Use

The simulator only generates trolley data and does not collect personal customer information.

If the telemetry is exposed through a public API, authentication should be added to prevent unauthorised access.

## Conclusion

This project demonstrates how Python can simulate smart trolley telemetry, navigation, battery monitoring, data storage and path visualisation. It extends the Smart Shopping Assistant into a wider smart-store system.