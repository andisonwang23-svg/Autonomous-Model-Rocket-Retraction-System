# Phoenix Lander

## Autonomous Guided Upright Recovery System for Model Rockets

Phoenix Lander is a one-month hackathon project that explores autonomous, guided, upright recovery for a complete model rocket.

The rocket launches normally with a commercially manufactured model-rocket motor. After apogee, it deploys a steerable parafoil or controllable parachute. An onboard flight computer uses GPS, IMU, altitude, and heading data to guide the rocket toward a predefined safe landing zone. During final descent, the system stabilizes the rocket vertically, deploys landing legs or an impact-absorbing base, and determines whether touchdown was upright.

> [!IMPORTANT]
> Phoenix Lander is **not** a propulsion-powered vertical-landing system. It does not modify or actively control the rocket motor. The project uses an established, non-powered recovery approach and commercially manufactured motors operated according to applicable safety procedures.

## Why this project?

Most model rockets recover beneath round parachutes and have almost no control over where they land. Wind can carry them into trees, roads, roofs, water, or inaccessible terrain. Horizontal touchdowns can also damage fins, cameras, sensors, airframes, and other valuable electronics.

Phoenix Lander turns recovery into an autonomous navigation problem. Its goal is to demonstrate that a complete model rocket can:

1. Deploy a steerable recovery system.
2. Navigate autonomously toward a selected landing zone.
3. Remain vertically suspended during descent.
4. Touch down on landing legs and remain upright.

## System overview

The proposed vehicle contains:

- GPS module
- IMU
- Barometric altimeter
- Flight controller
- Two steering servos
- Steerable parafoil
- Balanced suspension harness
- Deployable landing legs or crushable landing base
- Optional telemetry radio
- Upright-landing and touchdown detection

The flight controller continuously estimates position, altitude, descent rate, orientation, direction of travel, wind drift, target distance, predicted landing point, and the steering correction required. It pulls the parafoil's left or right control line with servo motors to turn the descending vehicle.

The safest hackathon design combines **active parafoil guidance** with **passive mechanical stability**. Software guides the rocket toward the target, while the harness, low center of gravity, landing footprint, and shock absorption help it remain upright.

## Recovery sequence

### 1. Launch

The rocket launches using a commercially manufactured model-rocket motor. The controller records acceleration, altitude, orientation, flight time, and launch position. Steering remains locked during powered ascent.

### 2. Apogee detection

The flight computer identifies apogee using barometric altitude, vertical velocity, and a safe timing window. Indicators include altitude no longer increasing, vertical speed approaching zero, and descent beginning.

### 3. Recovery deployment

At apogee, the complete rocket deploys and remains connected to its recovery system. A small stabilizing parachute may deploy before the main parafoil.

### 4. Autonomous navigation

After the canopy stabilizes, the controller calculates target bearing, heading error, glide range, and predicted landing location, then commands the steering servos.

### 5. Final approach

Below a configured altitude, the controller reduces aggressive turns, aligns with the wind, minimizes oscillation, centers the rocket beneath the canopy, and prepares the landing legs. At this point, vertical stability takes priority over perfect target accuracy.

### 6. Upright touchdown

The landing legs deploy or unlock, and the impact-absorbing base handles touchdown. The system records final target error, tilt angle, impact acceleration, deployment status, and whether the rocket remained upright. A candidate definition of success is a stable final tilt of less than 15 degrees from vertical.

## Flight-state machine

1. Pre-launch
2. Launch detected
3. Powered ascent
4. Coasting
5. Apogee detected
6. Recovery deployed
7. Parafoil stabilization
8. Guided descent
9. Final approach
10. Landing
11. Post-landing beacon

## Control strategy

### Guided descent

- Calculate bearing from the current GPS position to the landing target.
- Compare the bearing with the current direction of travel.
- Pull the left line to turn left or the right line to turn right.
- Release both lines to fly forward.
- Avoid rapid repeated corrections.
- Continuously update the predicted landing point and target reachability.

### Final approach

- Reduce large steering inputs.
- Align the parafoil with the wind.
- Keep the rocket centered beneath the canopy.
- Avoid sharp turns and reduce oscillation.
- Deploy the landing legs.
- Prioritize upright recovery over exact landing accuracy.

## Core engineering challenges

### Landing-zone guidance

The controller must compensate for wind, GPS noise, changing descent rate, limited glide range, limited turn radius, servo delay, and oscillation beneath the canopy.

### Upright landing

Candidate mechanical techniques include:

- Balanced suspension harness
- Low center of gravity
- Three- or four-leg landing system
- Wide landing footprint
- Shock-absorbing joints or flexible feet
- Crushable foam base
- Spring-loaded feet
- Centering tether
- Passive aerodynamic stabilizers
- Self-righting lower-body geometry

## Hackathon scope

### Level 1 — Required

Complete this level even if a powered launch is not possible:

- Parafoil flight simulator
- GPS target selection
- Predicted landing-point calculation
- State-based steering algorithm
- Servo steering rig
- Upright suspension prototype
- Deployable landing-leg prototype
- Landing-orientation detector
- Telemetry/dashboard visualization
- Controlled-versus-uncontrolled landing comparison

The simulator should show rocket and target positions, wind, predicted landing point, steering commands, descent rate, tilt, final landing error, and upright-landing result.

### Level 2 — Recommended

Perform controlled, low-altitude drop tests with a non-powered, rocket-shaped vehicle. Depending on permission and local rules, testing could use an approved elevated structure, indoor high-ceiling area, hilltop release, tethered rig, controlled test rig, or an experienced and authorized drone operator.

Measure target error, heading correction, servo response, parafoil turn rate, GPS accuracy, descent rate, final tilt, leg deployment, upright success rate, and wind effects.

### Level 3 — Stretch goal

Integrate the recovery system into a commercial model-rocket kit for a complete launch, apogee detection, deployment, guided descent, upright touchdown, and telemetry-recovery demonstration. Do not modify the propulsion system.

## Success metrics

### Navigation

- Final and average distance from target
- Maximum landing error
- Percentage of landings inside the target zone
- Controlled versus uncontrolled drift
- Heading-correction accuracy

### Upright recovery

- Final and maximum touchdown tilt
- Upright-landing success rate
- Landing-leg deployment reliability
- Impact acceleration
- Time to stable rest
- Post-landing structural damage

### System reliability

- GPS and sensor-data quality
- Servo response time
- Battery duration
- Telemetry range
- Apogee-detection reliability
- Recovery-deployment reliability

Development targets—not guarantees—are:

- Within 20–30 m of the target in outdoor tests
- Within 5–10 m in controlled low-altitude tests
- Stable within 15 degrees of vertical after touchdown
- At least 70% upright landings in controlled tests

## One-month plan

### Week 1 — Mechanical prototype

Build the rocket-shaped test vehicle, balanced harness, servo mechanism, landing legs, impact base, and orientation measurement. Prove that the vehicle hangs vertically, responds to control-line pulls, and remains upright after low-height drops.

### Week 2 — Navigation and simulation

Integrate GPS, IMU, and barometer data. Develop target-heading calculation, the state machine, parafoil simulation, landing-point prediction, dashboard, and upright detection. Demonstrate autonomous steering in simulation and on a ground rig.

### Week 3 — Controlled drop tests

Record trajectory, altitude, orientation, commands, landing prediction, actual landing point, wind, leg status, and final tilt. Tune harness points, center of gravity, steering limits and gains, leg width, and shock absorption.

### Week 4 — Integration and presentation

Integrate the airframe, flight computer, sensors, parafoil, servos, legs, telemetry, dashboard, and logging. Prepare test footage, simulation comparisons, landing-accuracy charts, upright-results data, architecture diagrams, and a future roadmap.

## Bill of materials

| Component | Suggested type | Quantity | Estimated cost |
| --- | --- | ---: | ---: |
| Flight controller | ESP32 development board | 1–2 | $10–30 |
| IMU | BNO055 or similar | 1 | $16–40 |
| GPS | Compact GPS module | 1 | $20–35 |
| Barometer | BMP388/BMP390 | 1 | ~$15 |
| Steering servos | Metal-gear micro servos | 2 | $20–40 |
| Landing-leg servo | Metal-gear servo | 1 | $10–25 |
| Telemetry | Optional LoRa modules | 2 | ~$30 |
| Battery | Appropriate protected LiPo | 1–2 | $20–40 |
| Charger | LiPo-compatible charger | 1 | $10–20 |
| Parafoil | RC parafoil or professionally made small canopy | 1–2 | $40–120 |
| Harness | Cord, swivels, connectors, and mounts | 1 set | $20–40 |
| Landing legs | Printed, carbon-fiber, or composite parts | 3–4 | $30–80 |
| Shock absorber | Foam, springs, crush structure, or flexible feet | 1 set | $20–50 |
| Rocket airframe | Commercial model-rocket kit | 1 | $40–100 |
| Commercial motors | Manufacturer-approved motors | Several | $20–50 |
| Payload enclosure | Printed or lightweight composite enclosure | 1 | $30–70 |
| Miscellaneous | Wiring, fasteners, connectors, heat shrink, spares | — | ~$50–100 |

### Budget ranges

- **Basic prototype:** $350–550
- **Recommended hackathon version:** $600–900
- **Competition demonstration version:** approximately $1,000–1,500

## Dashboard

The ground dashboard should display rocket and target locations, altitude, vertical speed, heading, tilt, GPS accuracy, predicted landing point, servo commands, flight state, landing-leg status, target distance, upright probability, and final result. It should support full post-flight replay and compare uncontrolled-parachute and guided-parafoil trajectories.

## Demonstration story

1. Show a normal parachute recovery drifting with the wind.
2. Explain the risk of inaccessible landings and damaged hardware.
3. Introduce Phoenix Lander as an autonomous recovery system.
4. Show the sensors, controller, parafoil, servos, legs, and dashboard.
5. Demonstrate target selection, steering, deployment, and touchdown.
6. Compare controlled and uncontrolled results using landing error, tilt, response time, and upright success rate.

## Future platform

Phoenix Lander could become the first version of an **OpenRocket Recovery Platform** supporting:

- Improved wind estimation
- Vision-based landing-zone detection
- Obstacle avoidance and automatic safe-zone selection
- Multi-rocket tracking
- High-altitude balloon and scientific-payload recovery
- Emergency UAV recovery
- Aerospace education kits
- Digital-twin and reinforcement-learning research

## Final recommendation

Phoenix Lander is a strong hackathon project because it combines aerospace engineering, embedded systems, navigation, sensor fusion, control software, mechanical design, telemetry, simulation, real-world testing, and data visualization.

The most achievable and visually compelling design is a complete model rocket suspended beneath a steerable parafoil, autonomously guided toward a selected landing zone, stabilized vertically, and recovered upright using deployable landing legs and an impact-absorbing base.

A reliable controlled drop test is more valuable than an unreliable powered-flight demonstration. Design the recovery system so it can be developed and validated independently from the rocket motor.
