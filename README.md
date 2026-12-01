# Gishushu Traffic Lights State Machine

A coursework model of a timed traffic signal at an intersection. It describes vehicle permissions, pedestrian signals, and the transition that follows each phase.

## Signal states

| State | Duration | Vehicle and pedestrian behavior | Next state |
| --- | --- | --- | --- |
| Green | 30–60 seconds | Vehicles may proceed. Pedestrians wait. | Yellow |
| Yellow | 3–5 seconds | Drivers prepare to stop. Vehicles too close to stop may continue. | Red |
| Red | 30–60 seconds | Vehicles stop. The pedestrian signal may allow crossing. | Green |

Each transition occurs when the current phase timer expires.

```mermaid
stateDiagram-v2
    Green --> Yellow: timer expires
    Yellow --> Red: timer expires
    Red --> Green: timer expires
```
