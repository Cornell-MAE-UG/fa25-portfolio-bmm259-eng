---
layout: project
title: "Small-Scale Wind Turbine Blade Design"
description: "MAE 4272 Final Report"
technologies: []
image: /assets/images/4272-1.png
---

# Small-Scale Wind Turbine Blade Design

**Aarian Mepani, Aloyse Maille, Bridget McAvoy**  
**MAE 4272**  
**12/7/2026**

---

## 1. Executive Summary

The objective of this project was to design, manufacture, and experimentally evaluate a small-scale wind turbine that maximizes mechanical power output at a wind speed of 5 m/s while maintaining at least 60% of this power output at neighboring wind speeds. The design was subject to geometric, material, structural, rotational speed, and braking power constraints. To achieve these objectives, a three-bladed rotor was developed using a NACA 4412 airfoil, a tapered chord distribution, and varying pitch angles along the blade span. These design characteristics were selected to promote lift generation, maintain favorable angles of attack, and improve aerodynamic performance.

The manufactured blades were experimentally evaluated at wind speeds of 2.64, 3.52, 4.50, and 5.16 m/s by varying the applied braking torque and measuring the corresponding rotational speed and mechanical power output. The highest measured mechanical power was 1.178 W at a wind speed of 5.16 m/s and a rotational speed of approximately 902 RPM, corresponding to a power coefficient of 14.92%. At 4.50 m/s, the turbine produced a maximum measured power of 0.654 W, retaining 55.52% of the reference power and falling slightly short of the 60% power retention objective. The maximum recorded rotational speed of 1,763 RPM and mechanical power output remained below their respective operating limits.

Overall, the design demonstrated competitive performance relative to previously tested laboratory blades, but the measured power retention fell below the target and the full operating range was not assessed. Future design iterations should focus on optimizing blade chord and twist distributions across a broader range of operating conditions rather than primarily targeting a single wind speed.

---

## 2. Context, Objectives, and Design Constraints

### 2.1 Context

Wind turbines convert the kinetic energy of moving air into mechanical energy through aerodynamic forces acting on rotating blades. The performance of a wind turbine is influenced by its blade geometry, airfoil selection, chord distribution, pitch distribution, and operating conditions. These parameters must be carefully selected to maximize energy extraction while satisfying structural, geometric, and operational constraints.

The purpose of this project was to design, manufacture, and experimentally evaluate a small-scale wind turbine rotor using the equipment available in the MAE 4272 laboratory. The project provided an opportunity to apply aerodynamic principles to a physical engineering design problem and evaluate the effectiveness of the resulting design through controlled wind tunnel testing.

### 2.2 Design Objectives

The primary objective was to maximize the mechanical power output of the wind turbine at a nominal wind speed of 5 m/s. The secondary objective was to maintain at least 60% of this power output at neighboring wind speeds. This secondary objective was intended to promote a design capable of operating effectively under varying wind conditions rather than being optimized exclusively for a single operating point.

The available power in the wind is expressed as

$$
P_{wind} = \frac{1}{2} \rho A U^3
$$

where $$\rho$$ is the air density, $$A$$ is the rotor swept area, and $$U$$ is the freestream wind velocity. The mechanical power extracted by the turbine is expressed as

$$
P_{mech} = C_P \frac{1}{2} \rho A U^3
$$

where $$C_P$$ is the power coefficient of the turbine.

These relationships demonstrate the importance of maximizing the rotor swept area and improving aerodynamic energy conversion. However, the cubic dependence of available wind power on wind velocity also presents a significant challenge in maintaining consistent mechanical power output across different wind speeds.

### 2.3 Design Constraints

The turbine design was subject to several geometric, structural, material, and operational constraints imposed by the manufacturing process and experimental equipment. These constraints are summarized in the table below.

| Parameter/Feature | Constraint |
|---|---|
| Blade length | ≤ 6 in |
| Axial extent | ≤ 2 in |
| Rotational speed | ≤ 2,000 RPM |
| Hub radius | 1 in |
| Manufacturing material | Accura 25 resin |
| Manufacturing method | 3D printing |
| B5Z brake operating power | ≤ 2 W |
| Bending stress | Below allowable material bending stress |

The geometric constraints limited maximum rotor swept area and allowable blade geometry. The prescribed hub geometry required the blade attachment to be compatible with the existing experimental assembly. Additionally, the material constraint required the blades to possess sufficient structural integrity to withstand aerodynamic and rotational loading during operation. The rotational speed and braking power limits ensured compatibility with the experimental equipment. Consequently, the design process required balancing aerodynamic performance, structural integrity, manufacturability, and safe operation.

---

## 3. Design Process and Choices

### 3.1 Design Approach

The design approach focused on developing a three-bladed wind turbine rotor capable of efficiently extracting mechanical power at relatively low wind speeds. Airfoil selection, blade length, chord distribution, and spanwise pitch were guided by aerodynamic performance, structural integrity, manufacturability and experimental constraints.

### 3.2 Airfoil Selection

The NACA 4412 airfoil was selected for its cambered geometry and favorable lift-generating characteristics. The airfoil has a maximum camber of 4% of the chord length, located at 40% of the chord, and a maximum thickness of 12% of the chord length.

The cambered profile allows the blade to generate positive lift at relatively small angles of attack. This characteristic is desirable for a wind turbine operating at low wind speeds, where generating sufficient aerodynamic torque is an important consideration.

The aerodynamic lift and drag forces acting on a blade section can be expressed as

$$
L = \frac{1}{2} \rho V_{rel}^2 S C_L
$$

$$
D = \frac{1}{2} \rho V_{rel}^2 S C_D
$$

where $$V_{rel}$$ is the relative airflow velocity, $$S$$ is the reference area, $$C_L$$ is the lift coefficient, and $$C_D$$ is the drag coefficient.

The tangential components of these aerodynamic forces contribute to the torque generated by the rotor. Therefore, an airfoil capable of producing favorable lift relative to drag is desirable for maximizing mechanical power output. The NACA 4412 was selected with the expectation that its cambered geometry would provide suitable aerodynamic performance under the intended operating conditions.

### 3.3 Blade Length

A blade length of 5.802 in was selected to maximize the rotor swept area while maintaining a margin relative to the maximum allowable blade length of 6 in. The rotor swept area is defined as:

$$
A = \pi R^2
$$

where $$R$$ is the distance from the rotor axis to the blade tip.

Because available wind power is proportional to swept area, longer blades capture more wind energy and provide a larger moment arm for aerodynamic forces, but increase structural loading. The selected length is 96.7% of the allowable 6 in, leaving a margin of 0.198 in. At the predicted operating point, the estimated bending stress was 0.0655 MPa, well below the 55 MPa allowable stress (Section 4.1). These estimates support the structural feasibility of the selected length while retaining a large rotor swept area within the geometric limit.

### 3.4 Chord Distribution

A tapered chord distribution was incorporated into the blade geometry. Based on approximate CAD measurements, the chord increases from 63.30 mm at a radial position of 25.4 mm to 91.93 mm at 57.4 mm, before decreasing to 35.80 mm at 169.4 mm. The local tangential velocity increases with radial position:

$$
V_{tan} = \omega r
$$

where $$\omega$$ is the angular velocity and $$r$$ is the radial distance from the axis of rotation. Neglecting aerodynamic induction, the magnitude of the relative airflow velocity can be approximated as

$$
V_{rel} = \left(U^2 + (\omega r)^2\right)^{1/2}
$$

Consequently, blade sections farther from the rotor axis generally experience higher relative airflow velocities. A tapered chord distribution accounts for this variation by providing greater aerodynamic surface area near the root and reducing the chord toward the tip.

The taper was intended to improve the spanwise distribution of aerodynamic loading, reduce unnecessary drag near the blade tip, and limit structural loading. Additionally, the larger root chord provides space for a more substantial blade cross-section near the attachment region, where bending moments are generally greatest.

### 3.5 Blade Twist and Pitch Distribution

A variable pitch distribution was incorporated along the blade span, with the pitch angle decreasing from root to tip to account for the variation in relative airflow direction along the rotating blade. Using a simplified velocity model, the local inflow angle can be expressed as

$$
\phi(r) = \tan^{-1}\left(\frac{U}{\omega r}\right)
$$

and the local angle of attack as

$$
\alpha(r) = \phi(r) - \beta(r)
$$

where $$\phi$$ and $$\beta$$ are the local inflow and blade pitch angles, respectively, with $$\beta$$ measured relative to the rotor plane.

Approximate CAD measurements indicate that the blade pitch decreases from 51.87° at a radial position of 25.4 mm to 5.94° at 169.4 mm. This spanwise twist of 45.93° compensates for the decreasing inflow angle toward the blade tip, helping maintain favorable local angles of attack. The twist and pitch distributions were expected to improve lift generation, reduce the likelihood of local aerodynamic stall, and increase the overall torque and mechanical power generated by the turbine.

### 3.6 Hub Integration and Manufacturability

The blade root was designed to be compatible with the existing experimental turbine hub, which had a prescribed radius of 1 in. The attachment geometry was incorporated directly into the CAD model to facilitate assembly and secure the blades during operation.

The blades were designed for manufacture using Accura 25 resin through 3D printing. This manufacturing method allowed the complex airfoil geometry, tapered chord distribution, and spanwise twist to be incorporated into a continuous blade geometry without requiring separate manufacturing or assembly operations for individual blade sections.

The manufacturing and structural requirements also influenced the blade geometry, particularly near the root, where aerodynamic loading must be transferred into the hub.

### 3.7 Operating Assumptions

Several simplifying assumptions were adopted throughout the design process:

- Freestream airflow is steady and uniform across the rotor swept area.
- The three blades have identical geometry and aerodynamic characteristics.
- The blades behave as rigid bodies, with negligible deformation during normal operation.
- The relative airflow velocity and direction were evaluated using a simplified aerodynamic model that neglected aerodynamic induction and other complex three-dimensional flow effects.

These assumptions allowed the fundamental aerodynamic relationships to guide the design process while reducing the complexity of the analysis. However, deviations from these could contribute to differences between anticipated and experimentally measured performance.

### 3.8 Design Hypotheses

The first hypothesis was that decreasing the blade pitch angle from root to tip would maintain favorable angles of attack along the blade span, resulting in improved aerodynamic torque generation and mechanical power extraction.

The second hypothesis was that the turbine would demonstrate its strongest performance near the nominal design wind speed of 5 m/s. Additionally, the selected blade geometry was expected to provide sufficient aerodynamic performance at neighboring wind speeds to maintain at least 60% of the reference mechanical power output. These hypotheses guided the selection of the final blade geometry and provided a basis for evaluating the experimental results.

### 3.9 Final Design

The final design incorporates a NACA 4412 airfoil, a blade length of 5.802 in, tapered chord, and spanwise twist to balance aerodynamic performance and design constraints. Fig.1 shows the manufactured blade mounted in the wind tunnel for experimental evaluation.

<p align="center">
  <img src="{{ "/assets/images/4272-1.png" | relative_url }}" width="50%" alt="Final wind turbine blade design mounted in the wind tunnel">
  <br>
  <em>Fig.1: Final wind turbine blade design mounted in the wind tunnel</em>
</p>

---

## 4. Performance Assessment Approach

### 4.1 Performance Metrics & Data Processing Plan

We judged the performance of our design based on the objectives and constraints described in sections 2.2 and 2.3. We sought to answer the following questions:

- Does our design conform to geometric, rotational speed, brake power, and bending stress constraints prescribed in section 2.3?
- Does our design maximize power at a wind speed of 5 m/s?
- At neighboring wind speeds, does our design maintain 60% of its power?

Blade dimensions and maximum bending stress values were determined in the initial design process and were discussed in the Blade CAD Design and Experimental Protocol submitted earlier. All geometric constraints were met. At 5 m/s, we estimated an angular velocity of ~800 rpm. From these values and the geometry of the rotor, we used a model developed in lab 5 to calculate an expected bending stress of 0.0655 MPa, well below the material’s maximum allowable bending stress of 55 MPa. At that operating condition, we did estimate a torque and power above the brake limit (0.0385 N·m vs 0.0353 N·m and 3.22 W vs 2 W). These calculations were approximate and conservative. We closely monitored brake power and rotational speed during our time in the lab to ensure they did not exceed the limits.

The second two questions are design metrics (as opposed to constraints). We defined success for maximum power at design speed as whether or not the max power we record overall at any rotational speed is at a wind velocity of 5 m/s. Power is recorded directly by the VI or can be calculated using the equation

$$
P = \tau \omega
$$

where $$\tau$$ is brake torque and $$\omega$$ is angular velocity. We defined a neighboring wind speed as approximately +/- 0.5 m/s from our design speed of 5 m/s. If max power recorded at any angular velocity at a neighboring wind speed is greater than or equal to 60 percent of the max power recorded at ~ 5 m/s, the design succeeds at this metric.

A secondary goal of ours was to evaluate our blade in comparison to those from lab 4. We overlaid the power curve for our blade at 8 Hz with the lab 4 blades’ power curves at the same frequency. This is necessarily a qualitative comparison as we do not know what the design criteria of the lab 4 blades were, and we have very specific design goals apart from this comparison. Our blade is also not optimized for an 8 Hz fan frequency and its corresponding wind speed. The objective of this comparison is to look at a range of different rotors and see how ours measures up: what is similar and different, better and worse.

We also graphed power coefficient ($$C_P$$) vs tip-speed ratio ($$\lambda$$) to compare blade efficiency across different wind speeds and potentially different rotors (from Lab 4). Tip-speed ratio is calculated with the equation

$$
\lambda = \frac{2\pi \cdot RPM \cdot R}{60 \cdot U}
$$

and power coefficient is

$$
C_P = \frac{P}{0.5 \rho A U^3}
$$

### 4.2 Experimental Protocol Overview

Our rotor was mounted on a horizontal shaft in the test section of the wind tunnel. The shaft was connected to an angular velocity sensor and a B5Z magnetic particle brake. We controlled the air velocity by changing fan frequency on the wind tunnel’s control interface and measured it with a pitot tube setup. We varied the brake voltage and recorded data using a LabView VI on the laboratory computer. A data point consists of air speed (m/s), rotation rate (rpm), brake torque (oz*in), and power (W).

We performed four brake torque “sweeps” at different fan frequencies (5 Hz: 2.64 m/s, 6.5 Hz: 3.52 m/s, 8 Hz: 4.50 m/s, and 9 Hz: 5.16 m/s). Each sweep started with the wind tunnel fan set to 0 Hz and the brake voltage set to 0 V. We slowly increased the fan frequency and watched the rotational speed to ensure it didn’t surpass the 2000 rpm limit. We started with a frequency that resulted in a rotation rate of ~800 rpm (5 Hz: 2.64 m/s). We then slowly increased the brake voltage (in intervals of 0.5-1 V) and took data points after each increment until the rotor stopped spinning. We watched the brake power output on the VI carefully to ensure it did not exceed its limit of 2 Watts.

We based our choices of frequency on TA guidance during the lab but made sure to do one sweep at approximately the design condition of 5 m/s air speed. We defined a “neighboring” wind speed based on the closest one we tested (8 Hz: 4.50 m/s). We were unable to run a sweep at a wind speed of 0.5 m/s above the design speed due to the angular velocity limit. 9 Hz: 5.16 m/s led to a free rotational speed of ~1800 rpm, so any higher would have been too close to 2000 rpm.

---

## 5. Results and Discussion

### 5.1 Results

Figures 2–6 show the power curves at different wind speeds.

<p align="center">
  <img src="{{ "/assets/images/4272-2.png" | relative_url }}" width="70%" alt="Mechanical Power vs Rotational Speed at 5 Hz">
  <br>
  <em>Fig.2: Mechanical Power vs Rotational Speed at 5 Hz (2.64 m/s). 9 data points. No-load speed of 786 rpm and max power of 0.072 W at 502 rpm.</em>
</p>

<p align="center">
  <img src="{{ "/assets/images/4272-3.png" | relative_url }}" width="70%" alt="Mechanical Power vs Rotational Speed at 6.5 Hz">
  <br>
  <em>Fig.3: Mechanical Power vs Rotational Speed at 6.5 Hz (3.52 m/s). 15 data points. No-load speed of 1139 rpm and max power of 0.222 W at 647 rpm.</em>
</p>

<p align="center">
  <img src="{{ "/assets/images/4272-4.png" | relative_url }}" width="70%" alt="Mechanical Power vs Rotational Speed at 8 Hz">
  <br>
  <em>Fig.4: Mechanical Power vs Rotational Speed at 8 Hz (4.5 m/s). 18 data points. No-load speed of 1511 rpm and max power of 0.654 W at 817 rpm.</em>
</p>

<p align="center">
  <img src="{{ "/assets/images/4272-5.png" | relative_url }}" width="70%" alt="Mechanical Power vs Rotational Speed at 9 Hz">
  <br>
  <em>Fig.5: Mechanical Power vs Rotational Speed at 9 Hz (5.16 m/s). 22 data points. No-load speed of 1763 rpm and max power of 1.178 W at 902 rpm. At this frequency, the rotor hit its maximum angular velocity and mechanical power: both were well below the limits.</em>
</p>

<p align="center">
  <img src="{{ "/assets/images/4272-6.png" | relative_url }}" width="70%" alt="Mechanical Power vs Rotational Speed for all wind speeds">
  <br>
  <em>Fig.6: Mechanical Power vs Rotational Speed for all wind speeds. Increasing wind speed shifts the power curves to the right (higher rpm) and up (higher power).</em>
</p>

<p align="center">
  <img src="{{ "/assets/images/4272-7.png" | relative_url }}" width="70%" alt="Maximum recorded mechanical power at each wind speed">
  <br>
  <em>Fig.7: Maximum recorded mechanical power at each wind speed. Max power at 4.50 m/s is ~56% of max power at 5.16 m/s.</em>
</p>

<p align="center">
  <img src="{{ "/assets/images/4272-8.png" | relative_url }}" width="70%" alt="Power Coefficient vs Tip-Speed Ratio at all wind speeds">
  <br>
  <em>Fig.8: Power Coefficient vs Tip-Speed Ratio at all wind speeds. C<sub>P</sub> increases as λ decreases. At a constant tip-speed ratio, power coefficient increases with wind speed.</em>
</p>

<p align="center">
  <img src="{{ "/assets/images/4272-9.png" | relative_url }}" width="70%" alt="Mechanical Power vs Rotational Speed at 8 Hz compared to Lab 4 rotors">
  <br>
  <em>Fig. 9: Mechanical Power vs Rotational Speed at 8 Hz (4.50 m/s) for our rotor and the 8 rotors analyzed in lab 4. Our design generates the same maximum power output (~0.65 W) as the highest performing lab 4 blade at a lower rotational speed (817 rpm vs ~950 rpm).</em>
</p>

### 5.2 Design Evaluation and Discussion

Our design met the brake power and rotational speed constraints discussed in Sections 2.3 and 4.1. As shown in Fig. 5, the maximum recorded power was 1.178 W, and the maximum rotational speed was 1763 rpm.

The highest recorded mechanical power occurred at approximately 5 m/s. Higher wind speeds were not tested because the no-load speed at 5.16 m/s was already close to the 2000 rpm limit. Additionally, Figures 2–5 show that the highest recorded power at each wind speed occurred at the lowest measured nonzero rotational speed. Consequently, neither the true maximum power at each wind speed nor the optimal operating wind speed could be conclusively established.

As shown in Fig. 7, the maximum recorded power at 4.50 m/s was 55.5% of that at 5.16 m/s, slightly below the 60% target. However, the tested wind speeds differed by 0.66 m/s rather than the intended 0.5 m/s. At a constant power coefficient, the cubic relationship between wind speed and power predicts a retention of 66.3%. The lower measured retention is consistent with the decrease in power coefficient observed in Fig. 8. Additional sweeps around 5 m/s would be necessary to fully assess this objective.

Our rotor also performed well compared to the designs tested in Lab 4. As illustrated in Fig. 9, at a wind tunnel fan frequency of 8 Hz, our design generated the same maximum recorded power as the highest-performing Lab 4 rotor, but at a lower rotational speed (817 rpm compared to approximately 950 rpm). Although we were unable to conclusively verify both design objectives, these results demonstrate promising performance near the intended operating conditions.

For a second iteration, we would use CFD to optimize chord length and blade twist along the span, which was not possible given our time constraints and limited CFD experience. We would also investigate alternative airfoil shapes, as our selection of the NACA 4412 was not based on a comprehensive trade study. Further research would focus on improving performance across a range of wind speeds rather than primarily targeting a single operating condition. Finally, we would concentrate data collection around the design wind speed to better characterize the rotor relative to our original objectives.

---

## 6. Conclusion

We successfully designed, integrated and tested our wind turbine blade. We conformed to all geometric and dynamic constraints given. Although the results demonstrate promising performance, we were unable to conclusively verify that both design objectives were met. We recorded our maximum power output at a little over 5 m/s, and generated a little less than 60 percent of that at exactly 4.5 m/s. Our turbine matched the highest-performing Lab 4 rotor's power output at a lower rpm. Further testing would be necessary to fully assess our design objectives before pursuing a redesign. A redesign would require further validation of our blade-element momentum models, a comprehensive airfoil trade study, and CFD optimization of chord length and blade twist. Throughout this project, we worked very well as a team. The main thing we struggled with was clearly defining our goals for testing before our timeslot which led to data that did not fully answer the questions we had about our design. We learned that reviewing the experimental protocol together before testing would have improved our preparation. We are, in general, very happy with our group dynamics, blade performance, and final submission.