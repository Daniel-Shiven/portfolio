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

## Part A: Determine the R-1234yf Operating Pressures

### Evaporator and Condenser Pressures

The refrigerant exits the evaporator as a saturated vapor at 5°C and the condenser as a saturated liquid at 50°C. Assuming negligible pressure losses, the operating pressures are obtained from the R-1234yf saturated-temperature table (rows 13 and 22).

$$
P_1=P_4=P_{\mathrm{sat}}(5^\circ\mathrm{C})=\boxed{3.73075\text{ bar}}
$$

$$
P_2=P_3=P_{\mathrm{sat}}(50^\circ\mathrm{C})=\boxed{13.023\text{ bar}}
$$

Both temperatures are explicitly listed in the property table, so interpolation is not required. All pressures are absolute.

### Compressor Pressure Ratio

For the R-1234yf system:

$$
r_{p,\mathrm{1234yf}}=\frac{P_2}{P_1}=\frac{13.023}{3.73075}=\boxed{3.491}
$$

For the baseline R-134a system:

$$
r_{p,\mathrm{134a}}=\frac{13.189}{3.626}\approx 3.64
$$

The R-1234yf system operates at a slightly lower compressor pressure ratio despite maintaining the same evaporator and condenser saturation temperatures.

## Part B: Determine the Four Thermodynamic States

### State 1 - Compressor Inlet

The refrigerant enters the compressor as a saturated vapor at 5°C ($x_1=1$). From the saturated-temperature table:

$$
h_1=h_g=\boxed{366.52\text{ kJ/kg}}
$$

$$
s_1=s_g=\boxed{1.5987\text{ kJ/(kg}\cdot\text{K)}}
$$

$$
v_1=v_g=\boxed{0.048235\text{ m}^3/\text{kg}}
$$

### State 3 - Condenser Outlet

The refrigerant exits the condenser as a saturated liquid at 50°C ($x_3=0$). From the saturated-temperature table:

$$
h_3=h_f=\boxed{269.85\text{ kJ/kg}}
$$

### State 4 - Expansion Valve Outlet

The refrigerant undergoes isenthalpic expansion:

$$
h_4=h_3=\boxed{269.85\text{ kJ/kg}}
$$

At 5°C, the saturated liquid and vapor enthalpies are 206.51 kJ/kg and 366.52 kJ/kg, respectively. Since $h_f<h_4<h_g$, state 4 is a saturated liquid-vapor mixture.

$$
x_4=\frac{h_4-h_f}{h_g-h_f}=\frac{269.85-206.51}{366.52-206.51}=\boxed{0.39585}
$$

Approximately 39.59% of the refrigerant mass is vapor upon entering the evaporator.

### State 2s - Isentropic Compressor Outlet

The theoretical isentropic compressor outlet has the following properties:

$$
s_{2s}=s_1=1.5987\text{ kJ/(kg}\cdot\text{K)}
$$

$$
P_{2s}=P_2=13.023\text{ bar}
$$

From the saturated-temperature table at 50°C:

$$
s_f=1.2312,\quad s_g=1.6092\text{ kJ/(kg}\cdot\text{K)}
$$

$$
s_f<s_{2s}<s_g
\quad\Rightarrow\quad
1.2312<1.5987<1.6092
$$

State 2s lies inside the saturation dome. Therefore, its vapor quality and enthalpy are determined using saturated properties rather than the superheated-vapor table.

$$
x_{2s}=\frac{s_{2s}-s_f}{s_g-s_f}=\frac{1.5987-1.2312}{1.6092-1.2312}=0.97222
$$

$$
h_{2s}=h_f+x_{2s}(h_g-h_f)
$$

$$
h_{2s}=269.85+0.97222(391.98-269.85)=\boxed{388.5875\text{ kJ/kg}}
$$

### State 2 - Actual Compressor Outlet

Accounting for the compressor isentropic efficiency of 75%:

$$
\eta_c=\frac{h_{2s}-h_1}{h_2-h_1}
$$

$$
h_2=h_1+\frac{h_{2s}-h_1}{\eta_c} =366.52+\frac{388.5875-366.52}{0.75}
$$

$$
\boxed{h_2=395.9433\text{ kJ/kg}}
$$

Since $h_2>h_g$ at the condenser pressure (395.9433 > 391.98 kJ/kg), the refrigerant exits the actual compressor as a superheated vapor.

### R-1234yf Thermodynamic State Table

| State | Pressure (bar abs.) | Temperature | Phase | Enthalpy (kJ/kg) | Quality |
|---|---:|---:|---|---:|---:|
| 1 | 3.73075 | 5°C | Saturated vapor | 366.52 | 1 |
| 2s | 13.023 | 50°C | Liquid-vapor mixture | 388.5875 | 0.97222 |
| 2 | 13.023 | >50°C | Superheated vapor | 395.9433 | N/A |
| 3 | 13.023 | 50°C | Saturated liquid | 269.85 | 0 |
| 4 | 3.73075 | 5°C | Liquid-vapor mixture | 269.85 | 0.39585 |

Additional compressor inlet properties:

$$
s_1=1.5987\text{ kJ/(kg}\cdot\text{K)},\quad v_1=0.048235\text{ m}^3/\text{kg}
$$

## Part C: Calculate R-1234yf System Performance

### Refrigeration Effect

$$
q_e=h_1-h_4=366.52-269.85=\boxed{96.67\text{ kJ/kg}}
$$

### Required Refrigerant Mass Flow Rate

To maintain the required cooling capacity of 6.50 kW:

$$
\dot{m}=\frac{\dot{Q}_e}{q_e}=\frac{6.50}{96.67}=\boxed{0.067239\text{ kg/s}}
$$

### Compressor Power

$$
\dot{W}_c=\dot{m}(h_2-h_1)=0.067239(395.9433-366.52)=\boxed{1.9784\text{ kW}}
$$

