# Thermomechanical FEA of an Aero-Engine HPT Disc

Finite element analysis of the high-pressure turbine (HPT) disc of the NASA/Pratt & Whitney Energy Efficient Engine (E3), under rotation and a steady bore-to-rim temperature difference. Independent student project, December 2026.

**Main result:** a temperature difference of 400 K from bore to rim raises the peak hoop stress at the bore by 48 %, from 1,132 MPa to 1,671 MPa.

![Hoop stress under rotation and temperature](images/hoop_stress_rotational_thermal.png)

## Model
- Disc: HPT disc of the Pratt & Whitney E3 design, main dimensions from NASA CR-165608. Rim width, fillet radii and the symmetric section are assumptions; blade slots, drum arms and sideplates are not modelled.
- Analysis type: 2D axisymmetric, linear elastic, steady state
- Material: Inconel 718, age-hardened, temperature-dependent properties from the Special Metals datasheet (values and sources in the report)
- Mesh: quadratic elements, 2 mm overall, 0.25 mm at the web-to-rim fillets, 26,691 nodes
- Software: ANSYS Mechanical 2026 R1 (Student), Siemens NX (CAD), Python (cross-section geometry)

## Loads and boundary conditions
1. Rotational speed: 13,921 rpm
2. Rim pressure: 183.3 MPa outward, from the total blade pull of 8.594 MN plus an estimated 8.25 MN from the lugs and blade roots
3. Temperature: 250 °C at the bore, 650 °C at the rim, side faces adiabatic. Steady-state thermal analysis on the same mesh, temperature field passed to the structural analysis (stress-free reference temperature 21.1 °C)
4. Support: one point fixed axially, to remove the only rigid-body motion

![Temperature field](images/temperature.png)

## Verification
1. Equilibrium check: the average hoop stress calculated by hand from the cross-section and loads is 758 MPa; the E3 design report gives 759–796 MPa for this disc
2. Mesh convergence: the last refinement changed the fillet von Mises stress by 0.3–0.5 %. Richardson extrapolation gives a mesh-independent value of 1,469 MPa (rotation only), with a grid convergence index of 0.15 %
3. Further checks: radial stress at the free bore surface is zero, and the radial growth of the rim matches the ring relation plus free thermal expansion within 1 %

![Mesh convergence](images/mesh_convergence.png)

## Results
| Result | Rotation only | Rotation + temperature | Change |
|---|---|---|---|
| Bore hoop stress, maximum | 1,132 MPa | 1,671 MPa | +48 % |
| Web-to-rim fillet, von Mises, maximum | 1,467 MPa | 1,824 MPa | +24 % |
| Rim hoop stress, minimum | 505 MPa | 59 MPa | −88 % |
| Radial growth at the rim | 0.74 mm | 3.12 mm | ×4.2 |

The hot rim expands more than the cooler bore, so the inner disc holds the rim back. As a result, hoop stress moves from the rim to the bore. In this linear-elastic analysis, both critical locations (bore and fillet) exceed the yield strength of Inconel 718: 896 MPa at 649 °C and about 990 MPa at 250 °C. This fits with the original disc having been designed for the stronger powder-metallurgy alloy MERL 80.

## Limitations
- 2D and linear elastic. Where yield is exceeded, an elastic-plastic analysis or a Neuber correction would give the real local stress
- Blade loads applied as a uniform rim pressure, so slot-bottom stresses are not captured
- Bore and rim temperatures are typical values for HPT discs, not E3 data. Transient start-up and shut-down gradients are not covered
- The stresses are an input to lifing, not a life prediction. A low-cycle fatigue assessment at the bore would follow
- Inconel 718 is used instead of the original MERL 80, for which no open data exist

## Report
Full report with method, sources and all figures: [HPT_disc_report.pdf](HPT_disc_report.pdf)

## Author
Richard Kaup-Lapõnin, B.Sc. Mechanical Engineering student, Karlsruhe Institute of Technology (KIT)
