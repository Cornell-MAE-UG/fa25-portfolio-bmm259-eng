---
layout: project
title: "Torque Wrench Design"
description: "Materials Portfolio Project"
technologies: []
image: /assets/images/3270-2.png
---

# Torque Wrench Design

**Bridget McAvoy, Deepti Kousik, Isaac Kahn**  

---

## 5.1 The Baseline Design

### 5.1.1 Results

**1. Results from hand calculation of base design showing maximum normal stress (anywhere) and deflection of the load point.**

<img src="{{ "/assets/images/3270-1.png" | relative_url }}" width="60%" alt="Hand Calculations of Base Design" class="center-image">

**2. Results from FEM calculation of base design. From the FEM find the maximum normal stress (anywhere) and deflection of the load point.**

<img src="{{ "/assets/images/3270-2.png" | relative_url }}" width="48%" alt="Base Design FEM Total Deformation">
<img src="{{ "/assets/images/3270-3.png" | relative_url }}" width="48%" alt="Base Design FEM Normal Stress">

### 5.1.2 Questions

**1. How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?**

The hand calculated and FEM max normal stresses differ by a factor of 3.7, since the hand calculations do not account for the stress concentrations around the wrench head. These concentrations create localized extreme stresses which cannot be predicted by beam bending theory. If you place a line along the center of the wrench (down the z-axis), the stress along that line will reflect the beam bending hand calculations.

**2. How do the FEM and hand calculated displacements compare? If they differ, why?**

The FEM displacements are 11% higher than the hand calculated displacements, which is close agreement. Unlike maximum stress, displacement can be approximated by beam theory, since the geometry of the head has little effect on displacement along the beam.

---

## 5.2 Your Design

### 5.2.1 Results

**1. Image(s) of CAD model. Must show all key dimensions.**

<img src="{{ "/assets/images/3270-4.png" | relative_url }}" width="80%" alt="CAD Model with Key Dimensions" class="center-image">

**2. Describe material used and its relevant mechanical properties.**

We used Aluminum 7075-T6, a high-strength, heat-treated aluminum alloy with Zinc as the main strengthening agent. The modulus of elasticity (Young’s Modulus) is $$10.5 \cdot 10^6$$ psi. The yield stress is 71.8 ksi. The fracture toughness ($$K_{IC}$$) is 24.3 $$ksi\sqrt{in}$$. The fatigue strength at $$10^5$$ cycles is 33.3 ksi. The density is 0.101 $$lb/in^3$$, and the cost per pound is $2.72/lb.

**3. Diagram communicating how loads and boundary conditions were applied to your FEM model.**

The boundary conditions applied included a displacement located on the outward faces of the driver. The only load applied to the torque wrench was a 30 lb force applied perpendicular on the face at the tip of the torque wrench. Both of these are depicted below:

<img src="{{ "/assets/images/3270-5.png" | relative_url }}" width="48%" alt="FEM Displacement Boundary Condition">
<img src="{{ "/assets/images/3270-6.png" | relative_url }}" width="48%" alt="FEM Applied Force">

**4. Contour plot of maximum normal stress from FEM**

<img src="{{ "/assets/images/3270-7.png" | relative_url }}" width="70%" alt="FEM Normal Stress Contour Plot" class="center-image">

**5. Summarize results from FEM calculation showing maximum normal stress (anywhere) and load point deflection**

The maximum normal stress experienced was on the fillet located at the edge of the driver. The maximum normal stress was around 38406 psi, and it was extremely close to a minimum stress (acting in compression) of magnitude -38455 psi. This is significantly less than the original design. The load point deflection was 1.13” at the end of the torque wrench where the load was applied, which is within the requirement.

<img src="{{ "/assets/images/3270-8.png" | relative_url }}" width="48%" alt="FEM Normal Stress at Driver Fillet">
<img src="{{ "/assets/images/3270-9.png" | relative_url }}" width="48%" alt="FEM Total Deformation">

**6. Give weight in lb, cost in USD and summarize recyclability, machinability and corrosion resistance of your design.**

The final design weighs 0.5999 lbs and costs $1.63. It is recyclable: it can be melted and reused. It has good machinability with an ideal machining speed of 250 sfm (well above typical steels). It has excellent corrosion resistance in fresh water, acids, solvents, and UV. Its main weakness is that it is susceptible to corrosion cracking in chloride, halide, or wet environments. This risk is mitigated by the fact that a torque wrench is never under sustained stress, especially in those environments.

---

## 5.2.2 Reflection

This design would clearly be just a first step. A lot of other factors would come into the process and a lot to know. Address the questions below with a few lines for each question.

**1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?**

When creating parts to sell for profit, I’d consider the affordability of the stock required to make the part, ease of access to the material, and ability to scale up for mass production. I would want the torque wrench to be made of a material that is relatively cheap at a large scale and easy to manufacture/machine so that most of the parts pass through quality checks on the first try and to consumers without defects or recalls. Additionally, I would want to choose a material that is easily recyclable or repurposable in the future to ensure that something can still be made in the future after the original design is changed or stops being used. Finally, I would want the torque wrench to have consumer appeal through an aesthetically pleasing appearance - this could be done by polishing the metal parts, adding gripping that increases the ergonomics of the torque wrench, or using different colors to market towards different audiences.

**2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?**

I would need to understand who the primary consumer market is to understand how I should shape the aesthetics of the product - for example, what should the packaging look like?. Additionally, I would need to know the most common uses of the torque wrench to adjust its design for the comfort of the user and to potentially add new features for usability. What features make the torque wrench multipurpose for users? What lengths allow them to apply reasonable force, and what lengths could cause discomfort or pain? I would also need to understand the cost of the stock, the limitations of machining/manufacturing the torque wrench, comparison of costs of different materials, and comparison of different manufacturing processes with their pros and cons.

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?**

I would go to local hardware and general tooling stores to see what kinds of features current torque wrenches being sold have. I’d try to ask questions to the people around me to see if they use torque wrenches, and if so, in which applications they find it useful. This would give me a good background on what kind of torque wrenches commonly exist, how they’re marketed, and their general uses. I would then research different types of materials: I could use some of the resources we’ve explored in class for this, such as materials textbooks and Granta. I would use these to create a trade table of different types of materials, their density (to ensure the torque wrench stays lightweight), and their yield strength. I’d likely add additional material properties, but would try to stay within reason to not overcomplicate the trade study. I could also set up some sort of testing rig to use different types of torque wrenches on a joint, and document how easy or difficult they are to torque a joint. I could test their fatigue life through this and determine which lengths are feasible or unreasonable. Finally, I could talk to manufacturing engineers or other engineering students to see what kind of manufacturing processes may work for this product.

**4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?**

Lifelong learning is essential for engineers as each new perspective aids in the design and creative thinking behind products. We live in a constantly changing world, and if I, as an engineer, cannot grow and adapt with our surroundings, then I cannot be a contributor to that growth. New technologies are being developed and integrated every day, and it is the responsibility of a good engineer to learn about them and understand their impact. I envision myself approaching continuous learning through hard work and an open mind. I think it is really important to continue to seek out new learning opportunities beyond a structured classroom setting. It is also essential to not form preconceptions about new ideas and technologies simply because they are new. By keeping an open mind, I will be able to learn a lot more and grow my perspective throughout my life.