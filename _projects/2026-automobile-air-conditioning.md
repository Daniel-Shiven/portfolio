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

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

## Project Overview

As part of MAE 2210 (Thermodynamics) at Cornell University, I investigated the thermodynamic implications of converting an automobile air-conditioning system from R-134a to R-1234yf.

The objective of this project is to evaluate how changing the refrigerant affects system operating pressures, compressor power, refrigerant mass flow rate, coefficient of performance (COP), and component sizing. The main constraint is maintaining the same cooling capacity.

## Part A — Operating Pressure Analysis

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
