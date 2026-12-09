---
layout: project
title: Pedestrian Truss Bridge Design
description: Design and optimization of a lightweight 12-meter pedestrian truss bridge.
technologies:
  - Statics
  - Mechanics of Materials
  - Structural Analysis
featured: false
image: /assets/images/finaltruss4.png
---

## Project Summary

The objective of this project is to design a lightweight pedestrian truss bridge spanning a 12-meter gorge in Ithaca, NY. The bridge must safely support a maximum vertical pedestrian load of 30 kN while minimizing the amount of material required for construction.

The design process involves evaluating different truss configurations, analyzing internal member forces, and selecting appropriate materials and cross-sectional dimensions. The final design will be evaluated based on its structural strength, stability, vertical deflection, and total weight.

## Design Requirements

The proposed bridge must satisfy the following specifications:

| Parameter | Requirement |
|:---|---:|
| Bridge span | 12 m |
| Bridge width | 2 m |
| Truss height | 2–3 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |

The 30 kN pedestrian load is distributed equally between the two longitudinal trusses, resulting in a 15 kN vertical load carried by each truss. The self-weight of the structural members must also be included in the final design verification.

Additional requirements include maintaining a rigid and symmetrical structure composed of straight members connected through idealized pin joints.

## Initial Design and Truss Geometry

Several truss configurations were considered as potential solutions for the bridge. Different arrangements of diagonal and vertical members influence how forces are distributed throughout the structure and affect the overall efficiency of the design.

The initial configurations were evaluated based on structural efficiency, member-force distribution, and design simplicity.

### Pratt Truss

![Pratt Truss](/portfolio/assets/images/truss1.png)
*Figure 1. Pratt truss configuration.*

### Smaller Pratt Truss

![Smaller Pratt Truss](/portfolio/assets/images/truss2.png)
*Figure 2. Drawn smaller truss configuration.*

I ultimately selected having a smaller pratt truss design. There are 13 members per truss and 8 pins. I decided to have my truss be 2.5 meters tall and have each member on the bottom be 3 meters long. The diagonal members are all 3.905 meters long. 

### Decided Design

![Decided Truss](/portfolio/assets/images/finaltruss1.png)
*Figure 3. Decided truss configuration.*

The arrangement of diagonal members distributes tension and compression, and is a relatively simple truss.

## Structural Analysis

It is important to ensure that the truss can support the required loading.

### Loading and Support Reactions

The truss has a total 15 kN load applied to it, and two support reactions. 

![Support Reactions](/portfolio/assets/images/supportreactionstruss.png)
*Figure 4. Support reactions drawing.*

Each reaction at the supports is 7.5 kN.

### Member Force Analysis

To analyze the forces for each member, I used the method of joints an double checked my work with the method of sections.

![Method of Joints](/portfolio/assets/images/methodofjoints.png)
*Figure 5. Exploded view of members and joints.*

![Joints formulas](/portfolio/assets/images/jointsformulas.png)
*Figure 6. Calculated forces.*

![Method of Sections](/portfolio/assets/images/methodofsections.png)
*Figure 7. rough sketch of method of sections.*

| Member | Axial Force (kN) | Type |
|:---|---:|---:|
| AC = CF = GF = GB | 11.715 | C |
| AD = DF = HB = FH| 9 | T |
| CD = GH | 0 | - |
| CE = EG | 18 | C |
| EF | 15 | C |

### Self Weight Considerations

The weight of the members themselves were also considered into the loading analysis. 
\[
W_{\text{total}}=\sum_i \rho A_i L_i g
\]

## Material and Member Verification 

I decided to use structural steel with a max yield stress of 250 MPa, modulus of elasticity of 200 GPa and density of 7,860 kg/m^3.
I decided to have cross sections on all the bars be solid square bars

### Member Stress and Factor of Safety

For tension members, 
$\sigma$. = F/A

For compression members, both material strength and buckling must be checked.
Pcr = (pi^2 * E * I)/(Le)^2

The factor of safety for buckling is Pcr/Papplied and for yielding is sigma(y)/sigma(applied)

| Member | Cross Section (bxh) | Length |
|:---|---:|---:|
| AC = CF = GF = GB | 4 mm x 85 mm | 3.905 m |
| AD = DF = HB = FH| 7.2 mm x 10 mm | 3 m |
| CD = GH | 3 mm x 40 mm | 2.5 |
| CE = EG | 4 mm x 75 mm | 3 m |
| EF | 3 mm x 40 mm | 2.5 m |

For members in compression, I decided on the cross section by making sure the moment of inertia was large enough for the factor of safety of 2.

## Vertical Deflection Analysis

The unit-load method was used to make sure the truss deflection was less than 25 mm. 

![Unit Load Formula](/portfolio/assets/images/unitloadmethod.png)
*Figure 8. Unit Load Formula.* 

![Vertical Load Deflection](/portfolio/assets/images/vertdeflection.png)
*Figure 9. Members and vertical load deflection.* 

![Vertical Load Calculation](/portfolio/assets/images/vertcalc.png)
*Figure 10. Vertical load deflection calculation.* 

## Structural Weight
Each member was chosen with a cross sectional area to be strong enough to hold up against applied forces, with the intention to minimize the weight.

The total structural mass is calculation by multiplying density, cross sectional area, and length.

| Member | Length | Cross-Section | Weight |
|:---|---:|---:|
| AC = CF = GF = GB | 3.905 m | 4 mm x 85 mm | 10.436 N |
| AD = DF = HB = FH| 3 m | 7.2 mm x 10 mm | 1.698 N |
| CD = GH | 2.5 m | 7.2 mm x 10 mm | 1.4148 N |
| CE = EG | 3 m | 4 mm x 75 mm | 7.074 N |
| EF | 2.5 m | 3 mm x 40 mm | 3.358 N |

Additional 68.872 N, which is still under maximum load with factor of safety

## Final Design

![final 2](/portfolio/assets/images/finaltruss2.png)
*Figure 11. Final Design.* 

![Final 3](/portfolio/assets/images/finaltruss3.png)
*Figure 12. Final Design.* 

## Full Calculations

[📄 View Full Statics Report]({{ '/assets/images/statics-portfolio-fin.pdf' | relative_url }})

<iframe
  src="{{ '/assets/images/statics-portfolio-fin.pdf' | relative_url }}"
  width="100%"
  height="700px"
  style="border: 1px solid #ddd; border-radius: 8px;">
</iframe>