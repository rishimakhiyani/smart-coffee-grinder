
# Smart Coffee Grinder

Engineering Design Project | Simon Fraser University

**Team Size:** 8 members  
**Duration:** 12 weeks

## Overview

Designed and built an automated coffee grinder that allows users to specify their desired weight of ground coffee. The objective was to develop a cost-effective alternative using affordable components within a $260 budget.

The project involved mechanical design, motor control, weight measurement and the integration of these subsystems into a working prototype.

## System Design

The grinding mechanism uses a 24V brushless DC motor, while a stepper motor controls the auger. A load cell measures the weight of the coffee. The motors were programmed to operate together using the HX711 and SabertoothSimplified libraries.

### Hardware Components

| Component | Purpose |
| --- | --- |
| 24V Brushless DC Motor | Grinding mechanism |
| SSP Grinding Burrs | Grinding coffee beans |
| NEMA 17 Stepper Motor | Auger control |
| Load Cell | Weight measurement |
| HX711 | Load cell signal processing |
| Capacitor and Diodes | Electrical protection |

### Design Specifications

- Target weight tolerance: ±0.1 g
- Grinding burr clearance: 0.1–0.3 mm
- Project budget: $260
- Adjustable target coffee weight

Additional design considerations included motor speed, load cell resolution, casing dimensions and component availability.

## My Contributions

- Researched and procured components based on technical requirements, cost and availability.
- Worked on prototype construction, assembly and system integration.
- Assisted with software development and troubleshooting.
- Supported project scheduling and coordination.
- Worked across different subsystems wherever additional support was needed.


## Prototype & Demonstration

The final prototype was assembled in week 12 and demonstrated the operation of the integrated grinding system.

[Watch the prototype demonstration](./prototype-demo.mp4?raw=true)

### Project Poster

![Smart Coffee Grinder Project Poster](./project-poster.png)

## Future Improvements

- Improve weight measurement accuracy.
- Reduce overall component costs.
- Improve mechanical tolerances.
