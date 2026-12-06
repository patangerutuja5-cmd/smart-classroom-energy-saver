# Smart Classroom Energy Saver

An interactive simulation of an automated classroom lighting and fan-control system, created as a group academic project for **Digital Electronics and Logic Design**.

## About the Team

We are a team of four first-year B.Tech students pursuing Computer Science Engineering (Software Engineering). For our Digital Electronics and Logic Design subject, we were assigned to develop a working 3D model of a real-world application using logic gates. This simulation represents the working and logic of our Smart Classroom Energy Saver project.

## Project Overview

The Smart Classroom Energy Saver is designed to help reduce unnecessary electricity consumption in classrooms. It uses doorway light beams to provide an occupancy signal, an LDR (Light Dependent Resistor) with a comparator to determine whether the room is dark, and a manual override for the lights.

The system uses these three digital inputs:

- **P – Occupancy:** `1` when the detection logic identifies classroom presence; otherwise `0`.
- **D – Darkness:** `1` when the room is dark and `0` when it is bright.
- **M – Manual override:** When set to `1`, the lights are switched on regardless of occupancy or ambient brightness.

## Logic Gates and Boolean Expressions

The design uses the following logic-gate ICs:

- **NOT – 7404:** Inverts a digital signal. It can be used to obtain the active-high darkness signal from an active-low sensor/comparator output.
- **AND – 7408:** Produces `1` only when both inputs are `1`. It evaluates occupancy and darkness (`P · D`).
- **OR – 7432:** Produces `1` when at least one input is `1`. It combines the automatic lighting condition with the manual override.

The output equations are:

```text
LIGHT = (P · D) + M
FAN   = P
```

Therefore, the lights turn on automatically when the classroom is occupied and dark, or whenever the manual override is enabled. The fan is controlled by the occupancy signal.

## Truth Table

| P | D | M | P · D | Light | Fan |
|---|---|---|-------|-------|-----|
| 0 | 0 | 0 |   0   | OFF   | OFF |
| 0 | 1 | 0 |   0   | OFF   | OFF |
| 1 | 0 | 0 |   0   | OFF   | ON  |
| 1 | 1 | 0 |   1   | ON    | ON  |
| 0 | 0 | 1 |   0   | ON    | OFF |
| 0 | 1 | 1 |   0   | ON    | OFF |
| 1 | 0 | 1 |   0   | ON    | ON  |
| 1 | 1 | 1 |   1   | ON    | ON  |

## Live Simulation

**[Open the Smart Classroom Energy Saver simulation](https://gentle-nougat-969dad.netlify.app/)**

The live simulation is provided as a visual demonstration of the project. The original presentation PDF is included in this repository for reference.

## Project Presentation

[View the updated project presentation (PDF)](docs/Smart_Classroom_Energy_Saver_Updated_Simulation.pdf)

## Project Details

- **Project:** Smart Classroom Energy Saver
- **Course:** First-year B.Tech – Computer Science Engineering (Software Engineering)
- **Subject:** Digital Electronics and Logic Design
- **Team size:** 4 members
- **Application:** Automated classroom lighting and fan control

## Future Scope

Possible extensions mentioned in our project presentation include temperature sensing for smarter fan control or speed regulation, and IoT monitoring to track energy use and system status.
