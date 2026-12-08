---
layout: project
title: Automobile Air-Condition System
description: Class project converting from R-134a to R-1234yf
technologies:
  - Thermodynamics
  - Refrigeration Cycles
  - Property Table Analysis
featured: false   # change to true to always show this project on your home page

---

## Project Overview

As part of a class project, I redesigned an automobile air-conditioning system to use R-1234yf refrigerant instead of R-134a while maintaining the same cooling capacity and operating temperatures. I used refrigerant property tables and thermodynamic cycle analysis to calculate system performance, compare compressor requirements, and assess the effects of refrigerant substitution on overall efficiency.

## Project Objectives

- Analyze the baseline R-134a refrigeration cycle.
- Determine the operating conditions of the R-1234yf replacement.
- Compare compressor power, mass flow rate, and cooling efficiency.

### R-1234yf State Table

| State | Pressure (bar) | Temperature (°C) | Enthalpy (kJ/kg) | Entropy (kJ/kg·K) | Specific Volume (m³/kg) |
|:---:|---:|---:|---:|---:|---:|
| 1 | 3.73 | 5 | 366.52 | 1.5987 | 0.0482 |
| 2s | 13.02 | — | 388.5875 | 1.5987 | — |
| 2 | 13.02 | — | 395.943 | — | — |
| 3 | 13.02 | 50 | 269.85 | — | — |
| 4 | 3.73 | — | 269.85 | — | — |

| State | Description |
|:---:|:---|
| 1 | Saturated vapor, compressor inlet |
| 2s | Isentropic compressor outlet |
| 2 | Actual compressor outlet |
| 3 | Saturated liquid, condenser outlet |
| 4 | Two-phase mixture, expansion valve outlet |

## R-1234yf System Performance Calculations

Using the calculated thermodynamic state properties, the following performance parameters were determined for the R-1234yf refrigeration cycle.

| Parameter | Result |
|:---|---:|
| Refrigeration effect (kJ/kg) | 96.67 |
| Mass flow rate (kg/s) | 0.06724 |
| Compressor power (kW) | 1.9784 |
| Cooling COP | 3.286 |
| Condenser heat rejection (kW) | 8.4784 |
| Compressor inlet volume flow (m³/s) | 0.00324 |

## Comparing Both Refrigerants 

| Performance Parameter | R-134a | R-1234yf | Change |
|:---|---:|---:|---:|
| Evaporator pressure (bar) | 3.626 | 3.73 | +0.104 |
| Evaporator temperature (°C) | 5 | 5 | 0 |
| Condenser pressure (bar) | 13.189 | 13.02 | -0.169 |
| Condenser temperature (°C) | 50 | 50 | 0 |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | -32.53 |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +0.01693 |
| Compressor power (kW) | 1.79 | 1.9784 | +0.1884 |
| Cooling COP | 3.63 | 3.286 | -0.344 |
| Condenser heat rejection (kW) | 8.29 | 8.4784 | +0.1884 |
| Compressor inlet volumetric flow (m³/s) | 0.00283 | 0.00324 | +0.00041 |

## Project Report

[📄 View Full Thermodynamics Project Report]({{ '/assets/images/thermo-portfolio-project.pdf' | relative_url }})

<iframe
  src="{{ '/assets/images/thermo-portfolio-project.pdf' | relative_url }}"
  width="100%"
  height="700px">
</iframe>