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

## Project Report

[📄 View Full Thermodynamics Project Report]({{ '/assets/images/thermo-portfolio-project.pdf' | relative_url }})

<iframe
  src="{{ '/assets/images/thermo-portfolio-project.pdf' | relative_url }}"
  width="100%"
  height="700px">
</iframe>