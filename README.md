# Smart Trolley Telemetry Simulator

## Project Overview

This project simulates a fleet of smart shopping trolleys moving around a store.

Each trolley produces telemetry data showing its position, speed, direction, battery level and basket weight. The simulator can also steer a trolley towards a target position, detect low battery levels, store telemetry records and plot the routes followed by the trolley fleet.

This telemetry simulator forms part of the wider Smart Shopping Assistant project. The shopping website represents the customer-facing part of the system, while this simulator represents the physical smart trolleys operating inside the store.

## Features

The simulator includes:

- A fleet of three smart trolleys
- Random speed simulation
- Changing basket weight
- Battery level monitoring
- Low-battery alerts below 20%
- JSON telemetry output
- Navigation towards the target `(6, 8)`
- Telemetry storage in a JSONL file

## Technologies Used

The project uses:

- Python
- JSON
- Object-oriented programming
- Mathematics
- Matplotlib

The following Python modules are imported:

```python
import random
import json
import math
import matplotlib.pyplot as plt
```

## Project Structure

```text
Smart-Shopping-Assistant/
│
├── telemetry_simulator.py
└── README.md
```

## How to Run the Project

Open the Smart Shopping Assistant project folder in Visual Studio Code.

Open the terminal and run:

```bash
python3 telemetry_simulator.py
```

On Windows, use:

```bash
python telemetry_simulator.py
```

The program will:

1. Create a trolley at the origin.
2. Navigate the trolley towards `(6, 8)`.
3. Print the position after each movement.
4. Stop when the trolley reaches the target.
5. Create a fleet of three trolleys.
6. Generate JSON telemetry for each trolley.
7. Store the telemetry in `telemetry_data.jsonl`.
8. Print a warning when a battery is below 20%.
9. Plot each trolley's route.


## Connection to the Smart Shopping Assistant

This simulator is connected to the wider Smart Shopping Assistant project.

The Smart Shopping Assistant website allows customers to:

- Search for products
- Filter products
- Receive product suggestions
- Add products to a basket
- View the basket total

The telemetry simulator represents the physical smart trolley being used by the customer inside the store.

The complete system could work like this:

```text
Smart trolley
      ↓
Telemetry data
      ↓
Flask API
      ↓
Render cloud service
      ↓
Smart Shopping Assistant dashboard
```

The telemetry could allow store staff to monitor:

- Trolley locations
- Trolley speeds
- Battery levels
- Basket weights
- Low-battery warnings
- Routes followed around the store

## Deployment

The wider Smart Shopping Assistant project (Smart Shopping Assistant Repository) uses a Flask API deployed through Render.

The Render start command is:

```text
gunicorn app:app --bind 0.0.0.0:$PORT
```

The Flask app reads the port provided by Render:

```python
import os

if __name__ == "__main__":
    port = int(os.environ.get("PORT", 5000))
    app.run(host="0.0.0.0", port=port)
```

The telemetry simulator currently runs as a local Python simulation. Its data could later be sent to the existing Flask API and displayed on the deployed Smart Shopping Assistant website.

## Responsible Use

The simulator currently collects trolley information only. It does not collect customer names or other personal information.

If the telemetry is exposed through a public API, authentication and access controls should be added. A public unauthenticated endpoint could allow people outside the store to view trolley information.

Only data needed for operating and monitoring the trolley system should be collected.

## Possible Improvements

Possible future improvements include:

- Sending live telemetry to the Flask API
- Displaying trolley data on the shopping website
- Storing telemetry in a cloud database
- Adding timestamps to every reading
- Adding charging stations
- Making low-battery trolleys navigate to a charging station
- Adding collision avoidance
- Preventing trolleys from leaving the store map
- Connecting basket weight to products in the customer's basket
- Adding error handling for invalid target coordinates
- Showing live trolley locations on a dashboard
- Adding authentication to the telemetry API

## Conclusion

This project demonstrates how Python can be used to simulate telemetry from smart shopping trolleys.

It combines object-oriented programming, random data generation, JSON output, navigation mathematics, file storage, battery monitoring and data visualisation.

The completed simulator can:

- Simulate several smart trolleys
- Generate speed and basket-weight readings
- Update trolley positions
- Steer a trolley towards `(6, 8)`
- Stop the trolley when it arrives
- Store telemetry records
- Detect low battery levels
- Plot the routes followed by the trolley fleet

The simulator extends the Smart Shopping Assistant from a shopping website into a wider smart-store system.
