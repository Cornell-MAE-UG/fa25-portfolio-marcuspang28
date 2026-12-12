# Designing and Testing a Small Wind Turbine Blade

*MAE 4272 Fluids & Heat Transfer Laboratory · Fall 2026 · Team of four*

**Key results**

- **0.84 W**: estimated Weibull-average power (range 0.68–1.06 W)
- **0.96 W**: measured at 5 m/s wind, Cp = 0.17
- **13%**: peak brake torque vs. the 0.035 N·m limit
- **≈ 15×**: structural safety factor (3.5 MPa vs. 55 MPa)

## Project overview

Our team was asked to design a three-blade rotor with a 6-inch radius for a small wind turbine, 3D-print it in resin, and measure how well it performs in a wind tunnel. The rotor drives a magnetic-particle brake at a constant speed, so the goal was to maximize *average* power over a realistic spread of wind speeds (a Weibull distribution with a 5 m/s scale), not peak power at one speed. The design had to respect hard limits on blade size, rotation speed (2,000 rpm), brake torque (0.035 N·m), and the smallest feature the printer can reproduce (0.025 in).

## Design process

We chose the SD7037, a cambered airfoil built for the low Reynolds numbers a blade this small experiences, and shaped the chord and twist with the Schmitz optimum-rotor equations. We then used a blade element momentum (BEM) model in Python to predict power, torque and loads. Our first design targeted 10 m/s wind; checking the wind statistics showed winds that strong almost never occur, so we redesigned for 5 m/s at 1,800 rpm (tip-speed ratio 5.75) and swept lift coefficient and angle of attack in BEM, which raised predicted average power from 0.63 W to 0.84 W. The final geometry was lofted from 11 airfoil sections in Fusion 360 and checked against every constraint: 6.00 in tip radius, 0.98 in axial depth, 0.039 in smallest feature, 73% of the brake torque limit in the worst case, and a 3.5 MPa root stress against a 55 MPa material strength.

<img src="images/blade-cad.png" alt="Fusion 360 model of the blade with its 4.80 inch span dimensioned, attached to the hub piece" height="380"> <img src="images/blade-tip-view.png" alt="View from the blade tip toward the root showing the twist from root to tip" width="330">

**Figure 1.** Final blade in Fusion 360. Left: 4.80 in blade span on the hub attachment piece. Right: view from the tip showing the twist, from 22° at the root to under 2° at the tip.

## Testing summary

We tested the printed blades in the Big Blue wind tunnel with the rotor loading a magnetic-particle brake. LabVIEW logged wind speed (pitot tube), rotor speed, brake current and torque. We computed shaft power as torque × angular speed and the power coefficient Cp as power divided by the power available in the wind, and removed 12 of 79 readings where the rpm sensor glitched or the rotor was unsteady. Measured power rose from 0.26 W at 3 m/s to 0.96 W at 5 m/s (Cp 0.16–0.22), and the blade kept producing power at low wind speeds where our model predicted it would lose power. Weighting the power curve by the wind distribution gives an estimated average of about 0.84 W, in line with our design estimate; because we could not test above 5 m/s, that figure rests on an extrapolation. The main surprise was stability: with a constant-torque brake, the rotor is only stable when its own torque falls as it speeds up, and our design speed turned out to sit on the unstable side, so we ran at about 2,000 rpm instead of 1,800. For a second iteration we would calibrate the airfoil model with low-Reynolds-number data and re-twist the blade so the design speed sits in the stable region.

![Plot of measured power versus wind speed at about 2000 rpm compared with BEM predictions at 1800 and 2000 rpm](images/power-curve.png)

**Figure 2.** Measured power curve (about 2,000 rpm) versus BEM predictions. The model predicted negative power below about 4 m/s; the real blade still produced 0.26–0.53 W there.

![Hand-drawn schematic of rotor torque versus rotor speed with a horizontal brake torque line, showing an unstable region at low rpm and a stable region at high rpm](images/stability-sketch.jpg)

**Figure 3.** Why the rotor stalled (schematic). The brake applies a nearly constant torque (orange). Where the rotor's torque curve (green) rises with speed, any disturbance grows (red, unstable); where it falls with speed, disturbances correct (stable).

## My contribution

I was one of two optimization experts on the team. My role was to decide the design parameters (design wind speed, rotor speed, lift coefficient and angle of attack), to explain the reasoning behind each choice, and to optimize them with the BEM model when a choice needed refining, so that predicted average power was as high as possible within the torque, speed and structural limits.

**Skills:** Design optimization · Blade element momentum modeling · Engineering trade-off analysis · Python

---

Marcus Pang · MAE 4272 Blade Design Project, Fall 2026
