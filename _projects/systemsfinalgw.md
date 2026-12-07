---
layout: project
title: "Brake for Impact! Modeling Rocket Apogee Control"
description: "MAE 3260 Final Group Work: Exploring a System of Interest"
technologies: []
image: /assets/images/spaceship-design.png
---

# Brake for Impact! Modeling Rocket Apogee Control

**Deepti Kousik, Bridget McAvoy**  
**MAE 3260**

---

## Topic of Interest
**Airbrakes for Rocket Drag & Apogee Control**

---

## Abstract

This project focuses on the controller for an airbrakes system that deploys flaps outside of a rocket with a goal of hitting a specific target apogee. We decided on this project because our project team (Cornell Rocketry) has been developing an airbrakes system over the past couple of years. Bridget worked on the mechanical aspect, but neither of us has specifically thought about the controls. We plan to develop a model of the system and design a controller. While this controller is being worked on by the team, it is a useful exercise to imagine designing it from scratch. We will create a matlab model to derive requirements for the system. There are a couple different options for controller architecture that we will trade against each other. We will look at all the different sensor inputs available and decide which to use. We will develop a method of going from those inputs to an airbrake extension. If there is time, we will simulate a launch, feed our controller fake inputs, and examine the result. The mechanism uses a Maxon motor and a rack and pinion to deploy four ‘leaves’ perpendicular to air velocity. The motor receives a position command from the rocket’s central flight computer (CFC) located in the rocket’s avionics (AV) bay.

---

## Students/Roles

| Student | Task/Role | Portfolio |
|---|---|---|
| Deepti Kousik | Model (pages 2-3) | |
| Bridget McAvoy | Controller (pages 4-6): I performed a comprehensive trade study of the different options for airbrakes control schemes. | [Bridget's Portfolio](https://cornell-mae-ug.github.io/fa25-portfolio-bmm259-eng/) |

**List of MAE 3260 concepts or skills used in this group work:**
- Block Diagrams
- Closed-Loop Feedback Control
- PID Control
- Sensors & Actuators

---

## Physics-Based Model and Derivation of System Requirements

(placeholder)

---

## Controller Design and System Architecture

### Overview

In this section, I will design a controller for the airbrakes system I developed last year as a part of Cornell Rocketry. The goal of this system is to use deployable control surfaces to vary drag force on our rocket during the coast phase to hit a target apogee. Values will come from this year’s competition rocket and iteration of airbrakes. The target apogee is set by our competition and is 10000 feet as measured by an onboard COTS (commercial off the shelf) altimeter. The output of this controller will be a number (u) between 0 and 1 at any given point during the coast phase that corresponds to a fraction of airbrake extension.

This controller is run on the central flight computer (CFC), a dual core Raspberry Pi 2350, located in the rocket’s avionics (AV) bay. The CFC uses UART to send the controller output to a Moteus motor controller. The Moteus runs its own position control algorithm on the Maxon motor (cascaded loop). The sensors available (located on the AV Bay’s sense board and continuously transmitting data to the CFC) are a barometer (altitude), accelerometer (acceleration), gyro (angle - calibrated on pad), and GPS (position). In this section, I will look into several options for controller architecture and down-select one to develop further.

### System Architecture selection

**Simple PID Controller:** Every cycle, the controller uses the current state to predict an apogee. It uses the difference between the predicted apogee and the target apogee as an error input to a PID controller:

$$
e = apogee_{predicted} - apogee_{target}
$$

$$
u = K_P e + K_i \int e \cdot dt + K_D \frac{de}{dt}
$$

This is a standard, well characterized controller design. However, because drag scales with $v^2$, airbrakes have significantly higher control authority early in the coast phase. Therefore ideal gains (values for $K_P$, $K_i$, and $K_D$) are not constant. Saturation at u=1 is likely, so integrator buildup leading to overshoot and oscillation is possible. This can be fixed by not accumulating error when u=1 (like we did in Lab 3). PID controllers also require significant tuning, which requires (or at least wants) real flight data. Real flight data require successful launches with airbrakes working and is not guaranteed.

**Pure Look Up Table:** u is precomputed in simulation based on all possible combinations of inputs. Inputs to the table are generally current height and vertical velocity. Each cycle, the controller just plugs in the current values for the inputs and gets u from the table. The main advantage of this method is that it is very fast during flight. The main issues with this solution are that it takes up a lot of storage and it cannot correct for deviation from the model during flight.

**Guess and Check:** The controller guesses an extension u and predicts apogee using the current state variables assuming a fixed extension. It adjusts u and predicts apogee again and again until it is equal to the target apogee. It repeats this process every cycle. The advantages of this approach are that there is no error build up: the algorithm starts over each cycle and has no memory of previous calculations. It corrects for what is actually happening in flight: if the rocket does not slow down enough, the next cycle will call for a greater u. It does not require a lot of memory or simulation on the ground, but it does use a lot of computing power during flight. It assumes a constant extension always, which is somewhat limiting. There is also some risk that the solver won’t converge.

**∆ Altitude Look Up Table:** This is the option Cornell Rocketry is currently developing. It is an alternate look up table that gives how much altitude the rocket will gain from where it is now for current height and velocity and some number of potential extensions. It compares that to the difference between the target apogee and current height and picks the corresponding extension u or interpolates between two values of u. It takes less storage than a standard lookup table because current altitude is not a dimension. It also requires less computing power than a guess and check solution. Using a drag scale factor s, we account for differences between the model and what actually happens in flight.

**Other (too complicated-not investigated):** Model Predictive Control (MPC) & Linear Quadratic Regular (LQR) [1]

### Controller Development

I am going to select the guess and check controller architecture. Its main disadvantage is that it takes significant computing power during flight. It takes very little storage, does not require a lot of simulation/stored values, and accounts for what happens during flight. It is easy to modify based on changes to the rocket or airbrakes, and inputs like angle do not significantly increase CFC requirements. I think this is the best choice because there is so much that is hard to characterize about a system like this. We do not have flight data, and CFD is time consuming and hard to generate and verify. Therefore, a controller that relies only on data from the current flight is ideal for a first try. A PID controller also has these advantages but has the saturation and tuning problems.

### Block Diagrams (sort of)

System:

```
Target Apogee -> Controller -> Actuator -> Rocket ------|
                     ^------------------------ Sensors <----|
```

Controller:

```
State (h,v) -> Guess u & Predict Apogee <-> Compare to Target Apogee -> u
                                     Target Apogee ------^
```

---

## Summary/Reflection

I selected a guess and check algorithm for controlling this airbrakes system. For every cycle of the CFC, the controller will guess an extension, predict apogee, and adjust the guess until predicted matches target or until u is 0 or 1. The controller will predict apogee using the physics model from the first section of this report (to be completed by my partner). This is a simple but effective control scheme. It requires very little upfront simulation work and does not require a lot of flight data. It is easy to test: you just feed it fake values for height and velocity and check the output. It does not take a lot of storage.

---

## References

[1] S. Jack, "The evaluation of various controller architectures for an air brake on a high-powered model rocket," B.S. honors thesis, Dept. Aerosp. Eng., Univ. of Maryland, College Park, MD, USA, 2026, doi: 10.13016/bepq-so9q.