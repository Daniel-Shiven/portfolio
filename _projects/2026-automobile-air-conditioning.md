---
layout: project
title: Automobile Air-Conditioning System Redesign
description: Thermodynamic analysis of a vapor-compression refrigeration cycle and conversion from R-134a to R-1234yf.
technologies:
  - Excel
featured: false   # change to true to always show this project on your home page
image: /assets/images/function-graph.png
imagealt: Default Placeholder
---


## Project Overview

As part of MAE 2210 (Thermodynamics) at Cornell University, I investigated the thermodynamic implications of converting an automobile air-conditioning system from R-134a to R-1234yf.

The objective of this project is to evaluate how changing the refrigerant affects system operating pressures, compressor power, refrigerant mass flow rate, coefficient of performance (COP), and component sizing. The main constraint is maintaining the same cooling capacity.

## Part A: Determine the R-1234yf Operating Pressures

__Q1: From the R-1234yf saturated-temperature table, determine the evaporator pressure at 5°C.__

The refrigerant exits the evaporator as a saturated vapor at 5°C. Since pressure losses across the evaporator are negligible:

$$
P_1 = P_4 = P_{\mathrm{sat}}(5^\circ\mathrm{C})
$$

From the R-1234yf saturation temperature table (row 13):

$$
\boxed{P_1 = P_4 = 3.73075 \text{ bar (absolute)}}
$$

__Q2: Determine the condenser pressure at 50°C.__

The refrigerant exits the condenser as a saturated liquid at 50°C. Since pressure losses across the condenser are negligible:

$$
P_2 = P_3 = P_{\mathrm{sat}}(50^\circ\mathrm{C})
$$

From the R-1234yf saturation temperature table:

$$
\boxed{P_2 = P_3 = 13.023 \text{ bar (absolute)}}
$$

__Q3: Calculate the compressor pressure ratio. Compare it with the R-134a pressure ratio.__

The compressor pressure ratio:

$$
r_p = \frac{P_2}{P_1}
$$

For the R-1234yf system:

$$
r_{p,\mathrm{1234yf}} = \frac{13.023}{3.73075}
$$

$$
\boxed{r_{p,\mathrm{1234yf}} = 3.491}
$$

For the baseline R-134a system:

$$
r_{p,\mathrm{134a}} = \frac{13.189}{3.626}
\approx 3.64
$$

The percentage change in compressor pressure ratio is:

$$
\%\Delta r_p =
\frac{3.491-3.64}{3.64}\times100
$$

$$
\boxed{\%\Delta r_p = -4.09\%}
$$

The R-1234yf system operates at a compressor pressure ratio approximately 4.09% lower than that of the baseline R-134a system, despite maintaining the same evaporator and condenser saturation temperatures.

## Part B: Determine the Four Thermodynamic States

__Q1: State 1: Determine $h_1$, $s_1$, and $v_1$ for saturated R-1234yf vapor at 5°C.__

The refrigerant enters the compressor as a saturated vapor with zero superheat. Therefore, the vapor quality at state 1 is:

$$x_1 = 1$$

Using the R-1234yf saturated-temperature table at 5°C:

$$
\boxed{h_1 = h_g = 366.52 \text{ kJ/kg}}
$$

$$
\boxed{s_1 = s_g = 1.5987 \text{ kJ/(kg}\cdot\text{K)}}
$$

$$
\boxed{v_1 = v_g = 0.048235 \text{ m}^3/\text{kg}}
$$

__Q2: State 3: Determine $h_3$ for saturated R-1234yf liquid at 50°C.__

The refrigerant exits the condenser as a saturated liquid with zero subcooling. Therefore:

$$
x_3 = 0
$$

Using the R-1234yf saturated-temperature table at 50°C:

$$
\boxed{h_3 = h_f = 269.85 \text{ kJ/kg}}
$$

__Q3: State 4: Apply the isenthalpic expansion-valve relation, $h_4 = h_3$. Determine the quality $x_4$ at the evaporator pressure.__

Applying the steady-flow energy balance across the expansion valve, assuming negligible heat transfer, work transfer, and changes in kinetic and potential energy:

$$
h_4 = h_3
$$

Therefore:

$$
h_4 = 269.85 \text{ kJ/kg}
$$

At the evaporator saturation temperature of 5°C, the following properties can be obtained from the saturated temperature table:

$$
h_f = 206.51 \text{ kJ/kg}
$$

$$
h_g = 366.52 \text{ kJ/kg}
$$

Since $h_f < h_4 < h_g$, the refrigerant at state 4 is a saturated liquid-vapor mixture Using the relationship between specific enthalpy and vapor quality I can determine the following:

$$
h_4 = h_f + x_4(h_g-h_f)
$$

Solving for vapor quality:

$$
x_4 = \frac{h_4-h_f}{h_g-h_f}
$$

$$
x_4 = \frac{269.85-206.51}{366.52-206.51}
$$

$$
\boxed{x_4 = 0.39585}
$$

Approximately 39.59% of the refrigerant mass is vapor upon exiting the expansion valve, while the remaining 60.41% is liquid.

__Q4: State 2s: At the condenser pressure, use $s_{2s}=s_1$ to determine the isentropic compressor discharge enthalpy $h_{2s}$. You may need to interpolate in the R-1234yf superheated-vapor table. Check whether this state is in the superheated region or inside the saturation dome.__

For an isentropic compression process:

$$
s_{2s}=s_1=1.5987 \text{ kJ/(kg}\cdot\text{K)}
$$

The compressor discharge pressure is:

$$
P_{2s}=P_2=13.023 \text{ bar}
$$

From the saturated-temperature table at 50°C, which corresponds to a saturation pressure of 13.023 bar:

$$
s_f=1.2312 \text{ kJ/(kg}\cdot\text{K)}
$$

$$
s_g=1.6092 \text{ kJ/(kg}\cdot\text{K)}
$$

Comparing the isentropic discharge entropy with the saturated liquid and vapor entropies:

$$
s_f < s_{2s} < s_g
$$

$$
1.2312 < 1.5987 < 1.6092
$$

__Therefore, state 2s lies inside the saturation dome. The vapor quality at state 2s can be determined using:__

$$
s_{2s}=s_f+x_{2s}(s_g-s_f)
$$

Solving for vapor quality:

$$
x_{2s}=\frac{s_{2s}-s_f}{s_g-s_f}
$$

$$
x_{2s}=\frac{1.5987-1.2312}{1.6092-1.2312}
$$

$$
x_{2s}=0.97222
$$

Using the saturated enthalpy values at 50°C:

$$
h_f=269.85 \text{ kJ/kg}
$$

$$
h_g=391.98 \text{ kJ/kg}
$$

The isentropic compressor discharge enthalpy is:

$$
h_{2s}=h_f+x_{2s}(h_g-h_f)
$$

$$
h_{2s}=269.85+0.97222(391.98-269.85)
$$

$$
\boxed{h_{2s}=388.5875 \text{ kJ/kg}}
$$

__Q5: State 2: Use the specified compressor isentropic efficiency of 0.75 to determine the actual discharge enthalpy $h_2$.__

The compressor isentropic efficiency is defined as the ratio of the ideal isentropic work input to the actual work input:

$$
\eta_c=\frac{h_{2s}-h_1}{h_2-h_1}
$$

Rearranging to solve for the actual compressor discharge enthalpy:

$$
h_2=h_1+\frac{h_{2s}-h_1}{\eta_c}
$$

Substituting the known values:

$$
h_2=366.52+\frac{388.5875-366.52}{0.75}
$$

$$
\boxed{h_2=395.9433 \text{ kJ/kg}}
$$

## Part C: Calculate R-1234yf System Performance

Using the thermodynamic properties determined in Part B, the performance of the R-1234yf refrigeration cycle can be evaluated.

__Q1: Calculate the refrigeration effect, $q_e=h_1-h_4$.__

The refrigeration effect represents the thermal energy absorbed by the refrigerant per unit mass as it passes through the evaporator.

Applying the steady-flow energy balance across the evaporator:

$$
q_e=h_1-h_4
$$

Substituting the enthalpies determined in Part B:

$$
q_e=366.52-269.85
$$

$$
\boxed{q_e=96.67\text{ kJ/kg}}
$$

__Q2: Calculate the required refrigerant mass flow rate, using $\dot{Q}_e=6.50$ kW.__

The evaporator cooling capacity is related to the refrigerant mass flow rate and refrigeration effect by:

$$
\dot{Q}_e=\dot{m}q_e
$$

Rearranging for mass flow rate:

$$
\dot{m}=\frac{\dot{Q}_e}{q_e}
$$

$$
\dot{m}=\frac{6.50}{96.67}
$$

$$
\boxed{\dot{m}=0.067239\text{ kg/s}}
$$

__Q3: Calculate the compressor power, $\dot{W}_c=\dot{m}(h_2-h_1)$.__

Assuming adiabatic compression and negligible changes in kinetic and potential energy, the steady-flow energy balance across the compressor gives:

$$
\dot{W}_c=\dot{m}(h_2-h_1)
$$

Substituting the mass flow rate and the actual compressor discharge enthalpy determined in Part B:

$$
\dot{W}_c=0.067239(395.9433-366.52)
$$

$$
\boxed{\dot{W}_c=1.9784\text{ kW}}
$$

__Q4: Calculate the cooling coefficient of performance, $COP_R=\dot{Q}_e/\dot{W}_c$.__

The cooling coefficient of performance is defined as the ratio of the desired cooling capacity to the mechanical power supplied to the compressor.

$$
COP_R=\frac{\dot{Q}_e}{\dot{W}_c}
$$

$$
COP_R=\frac{6.50}{1.9784}
$$

$$
\boxed{COP_R=3.2855}
$$

For every unit of mechanical energy supplied to the compressor, approximately 3.29 units of thermal energy are removed from the vehicle interior.

__Q5: Calculate the condenser heat-rejection rate, $\dot{Q}_c=\dot{Q}_e+\dot{W}_c$.__

Applying the first law of thermodynamics to the entire refrigeration cycle, the energy rejected through the condenser must equal the sum of the energy absorbed through the evaporator and the work supplied to the compressor.

$$
\dot{Q}_c=\dot{Q}_e+\dot{W}_c
$$

$$
\dot{Q}_c=6.50+1.9784
$$

$$
\boxed{\dot{Q}_c=8.4784\text{ kW}}
$$

This result can also be verified by applying the steady-flow energy balance directly across the condenser:

$$
\dot{Q}_c=\dot{m}(h_2-h_3)
$$

$$
\dot{Q}_c=0.067239(395.9433-269.85)
$$

$$
\dot{Q}_c=8.4784\text{ kW}
$$

__Q6: Calculate the compressor inlet volumetric flow rate, 
$\dot{V}_1=\dot{m}v_1$.__

The compressor inlet volumetric flow rate is determined 
using the refrigerant mass flow rate and the specific 
volume at state 1.

$$
\dot{V}_1=\dot{m}v_1
$$

$$
\dot{V}_1=0.067239(0.048235)
$$

$$
\boxed{\dot{V}_1=0.0032433\text{ m}^3/\text{s}}
$$

Converting to cubic meters per hour for comparison 
with the R-134a baseline:

$$
\dot{V}_1=0.0032433(3600)
$$

$$
\boxed{\dot{V}_1=11.676\text{ m}^3/\text{h}}
$$