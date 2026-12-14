---
layout: project
title: MAE 4272 Fluids and Heat Transfer Lab
description: Brief summary of the process of designing our small-scale wind turbine blade
image: /assets/images/power_vs_rotor_speed.png
---

# Small-Scale Wind Turbine Blade Design

As part of MAE 4272: Fluids and Heat Transfer Lab, we were tasked with designing a small-scale wind turbine blade to maximize mechanical power generation under a given set of dimensional, structural, and operational constraints. The turbine was designed to operate at a fixed rotational speed below 2,000 RPM in an environment with by a Weibull wind speed distribution. Based on the distribution, we selected a design wind speed of 4.5 m/s and a tip-speed ratio of 6, corresponding to a rotational speed of approximately 1,450 RPM.

Previous experience with the NACA 4412 airfoil in class led us to select it for our blade design. Using aerodynamic coefficient data, we determined an optimal angle of attack of 10° and implemented a twist distribution along the blade to maintain this angle under our selected operating conditions. We also incorporated a tapered chord distribution to balance aerodynamic performance and structural loading. My contributions to the project primarily involved developing a MATLAB model to evaluate the aerodynamic forces along the blade span, calculating the resulting torque and bending stresses, and using these calculations to inform our blade geometry. I also assisted with the CAD and the calculations for operating RPM based on the probability distribution. 

![cp vs tip to speed ratio](/fa25-portfolio-apurvahan/assets/images/cp_vs_TS_ratio.png)

To evaluate our design, we tested the blades in a three-blade configuration in the wind tunnel at three different wind speeds. By varying the load on the rotor, we were able to calculate shaft power, power coefficient, and stalling behavior across a range of rotational speeds. At our design wind speed, the turbine produced a peak power of 0.333 W at 1,545 RPM, with the power at our predicted rotational speed falling within 1% of this value. The maximum power measured across all testing conditions was 0.494 W, and the blades experienced no structural failure.

![Expected power vs operating speed](/fa25-portfolio-apurvahan/assets/images/expected_power_vs_op_speed.png)

While our blade performed well near its intended design point, further analysis of the results revealed limitations in our approach to selecting an operating speed. We found that increasing the fixed rotational speed to just below 2,000 RPM could substantially increase the expected power generation across the given wind distribution. One of the main takeaways from this project was the importance of optimizing a turbine for a range of operating conditions rather than a single design point, as well as accounting for more complex aerodynamic effects when predicting blade performance.