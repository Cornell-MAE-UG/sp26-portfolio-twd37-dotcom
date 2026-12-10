---
layout: project
title: Torque Wrench Design
description: Torque wrench design and analysis
technologies: [CAD, Materials Selection, Finite Element Analysis]
image: /assets/images/torque-wrench-design-cover.png
---

<script>
window.MathJax = {
  tex: { inlineMath: [['\&#92;(', '\&#92;)']], displayMath: [['\&#92;[', '\&#92;]']] },
  options: { skipHtmlTags: ['script', 'noscript', 'style', 'textarea', 'pre', 'code'] }
};
</script>
<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>

## 5.1 The Baseline Design

### 5.1.1 Results

#### Hand calculation

The assignment's sample baseline uses a rectangular cantilever, a 600 in-lbf end torque, and a perpendicular force applied 16 in from the drive. The beam model treats the drive as fixed and ignores local drive compliance and stress concentrations.

**Inputs:** &#92;(T=600&#92;,\mathrm{in&#92;!\cdot&#92;!lbf}&#92;), &#92;(L=16&#92;,\mathrm{in}&#92;), &#92;(h=0.45&#92;,\mathrm{in}&#92;) (bending depth), &#92;(b=0.50&#92;,\mathrm{in}&#92;), &#92;(E=32.0\times10^6&#92;,\mathrm{psi}&#92;), &#92;(\sigma_u=370&#92;,\mathrm{ksi}&#92;), &#92;(K_{IC}=15&#92;,\mathrm{ksi}\sqrt{\mathrm{in}}&#92;), &#92;(S_f=150&#92;,\mathrm{ksi}&#92;) at &#92;(10^5&#92;) cycles and &#92;(R=-1&#92;). The assumed crack depth is &#92;(a=0.04&#92;,\mathrm{in}&#92;).

The end load and rectangular-section properties are

&#92;[
P=\frac{T}{L}=\frac{600}{16}=37.50&#92;,\mathrm{lbf},\qquad
I=\frac{bh^3}{12}=\frac{(0.50)(0.45)^3}{12}=3.7969\times10^{-3}&#92;,\mathrm{in}^4,
&#92;]
&#92;[
S=\frac{I}{h/2}=\frac{bh^2}{6}=0.016875&#92;,\mathrm{in}^3.
&#92;]

At the fixed end, &#92;(M=PL=T&#92;), so the maximum nominal bending stress is

&#92;[
\sigma_{\max}=\frac{M}{S}=\frac{600}{0.016875}=35.56&#92;,\mathrm{ksi}.
&#92;]

The load-point deflection from Euler–Bernoulli cantilever theory is

&#92;[
\delta_L=\frac{PL^3}{3EI}
=\frac{(37.50)(16)^3}{3(32.0\times10^6)(3.7969\times10^{-3})}
=0.4214&#92;,\mathrm{in}.
&#92;]

Using the sample's ultimate-strength basis, the strength factor of safety is

&#92;[
X_o=\frac{\sigma_u}{\sigma_{\max}}=\frac{370}{35.56}=10.41.
&#92;]

For an edge crack in bending, use &#92;(K_I=Q\sigma_{\max}\sqrt{\pi a}&#92;), with &#92;(Q=1.12&#92;) for &#92;(a/h<0.3&#92;). Here &#92;(a/h=0.04/0.45=0.089&#92;).

&#92;[
K_I=(1.12)(35.56)\sqrt{\pi(0.04)}=14.12&#92;,\mathrm{ksi}\sqrt{\mathrm{in}},\qquad
X_K=\frac{K_{IC}}{K_I}=\frac{15}{14.12}=1.06.
&#92;]

The fully reversed fatigue factor of safety at &#92;(10^5&#92;) cycles is

&#92;[
X_S=\frac{S_f}{\sigma_a}=\frac{150}{35.56}=4.22,
&#92;]

where the stress amplitude &#92;(\sigma_a&#92;) equals the nominal stress magnitude at a torque amplitude of 600 in-lbf. These results reproduce the assignment's sample baseline outputs (rounding differences only).

#### Finite-element results

### 5.1.2 Questions

1. How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?
2. How do the FEM and hand-calculated displacements compare? If they differ, why?

## 5.2 Your Design

### 5.2.1 Results

#### Hand calculations for the selected design

**Geometry from the latest model:** a &#92;(26\times0.30\times1.22&#92;,\mathrm{in}&#92;) rectangular handle. A &#92;(0.375\times0.375&#92;,\mathrm{in}&#92;) square drive is extruded &#92;(0.40&#92;,\mathrm{in}&#92;) upward from the broad face at the root; its footprint begins at the root, so its axis is &#92;(0.1875&#92;,\mathrm{in}&#92;) from that end. The load is applied at the opposite end of the 26 in handle. Thus the drive-axis-to-load span is &#92;(L=26-0.1875=25.8125&#92;,\mathrm{in}&#92;). The hand model uses &#92;(h=0.30&#92;,\mathrm{in}&#92;) as the bending depth and &#92;(b=1.22&#92;,\mathrm{in}&#92;) as the other section dimension.

**Material inputs used in this calculation:** AISI 4140 oil quenched and tempered at 315 °C (Granta record supplied). The model uses &#92;(E=31.3&#92;,\mathrm{Msi}&#92;), lower-bound yield strength &#92;(\sigma_y=186&#92;,\mathrm{ksi}&#92;), lower-bound fracture toughness &#92;(K_{IC}=26.4&#92;,\mathrm{ksi}\sqrt{\mathrm{in}}&#92;), density &#92;(\rho=0.285&#92;,\mathrm{lb/in^3}&#92;), and the conservative user-selected fatigue strength &#92;(S_f=90&#92;,\mathrm{ksi}&#92;) at &#92;(10^5&#92;) cycles, &#92;(R=-1&#92;). The Granta ranges shown were &#92;(E=30.2\text{–}31.3&#92;,\mathrm{Msi}&#92;), yield strength &#92;(186\text{–}229&#92;,\mathrm{ksi}&#92;), and &#92;(K_{IC}=26.4\text{–}49.1&#92;,\mathrm{ksi}\sqrt{\mathrm{in}}&#92;). Fracture uses the assignment crack depth &#92;(a=0.04&#92;,\mathrm{in}&#92;) and &#92;(Q=1.12&#92;); &#92;(a/h=0.133<0.3&#92;).

The applied force, section properties, and nominal stress at rated torque are

&#92;[
P=\frac{T}{L}=\frac{600}{25.8125}=23.245&#92;,\mathrm{lbf},\qquad
I=\frac{bh^3}{12}=\frac{(1.22)(0.30)^3}{12}=2.7450\times10^{-3}&#92;,\mathrm{in}^4,
&#92;]
&#92;[
S=\frac{I}{h/2}=\frac{bh^2}{6}=0.018300&#92;,\mathrm{in}^3,
\qquad
\sigma_{\max}=\frac{T}{S}=\frac{600}{0.018300}=32.79&#92;,\mathrm{ksi}.
&#92;]

The rated-torque load-point deflection is

&#92;[
\delta_L=\frac{PL^3}{3EI}
=\frac{(23.245)(25.8125)^3}{3(31.3\times10^6)(2.7450\times10^{-3})}
=1.551&#92;,\mathrm{in}.
&#92;]

For this ductile 4140 condition, the hand calculation checks yield with &#92;(X_o=2&#92;):

&#92;[
X_{o,\mathrm{actual}}=\frac{\sigma_y}{\sigma_{\max}}=\frac{186}{32.79}=5.67\quad(\text{required }\ge2).
&#92;]

The stress-intensity factor and crack-growth factor of safety are

&#92;[
K_I=Q\sigma_{\max}\sqrt{\pi a}
=(1.12)(32.79)\sqrt{\pi(0.04)}=13.02&#92;,\mathrm{ksi}\sqrt{\mathrm{in}},
&#92;]
&#92;[
X_{K,\mathrm{actual}}=\frac{K_{IC}}{K_I}=\frac{26.4}{13.02}=2.03\quad(\text{required }\ge2).
&#92;]

For fully reversed torque at &#92;(10^5&#92;) cycles, the fatigue factor of safety is

&#92;[
X_{S,\mathrm{actual}}=\frac{S_f}{\sigma_a}=\frac{90}{32.79}=2.75\quad(\text{required }\ge1.5).
&#92;]

The corresponding torque capacities from each criterion are

&#92;[
T_{y,\mathrm{allow}}=\left(\frac{186}{2}\right)(0.018300)(1000)=1701.9&#92;,\mathrm{in&#92;!\cdot&#92;!lbf},
&#92;]
&#92;[
T_{K,\mathrm{allow}}=\frac{K_{IC}}{X_K Q\sqrt{\pi a}}S
=608.4&#92;,\mathrm{in&#92;!\cdot&#92;!lbf},\qquad
T_{S,\mathrm{allow}}=\left(\frac{90}{1.5}\right)(0.018300)(1000)=1098.0&#92;,\mathrm{in&#92;!\cdot&#92;!lbf}.
&#92;]

The hand-calculation governing limit is therefore &#92;(T_{\mathrm{allow}}=608.4&#92;,\mathrm{in&#92;!\cdot&#92;!lbf}&#92;), set by fracture. At the required 600 in-lbf, the design passes all four hand-calculation criteria, with fracture the closest: the estimated torque margin is only 8.4 in-lbf (1.4%). The rated load is &#92;(23.25&#92;,\mathrm{lbf}&#92;). These are first-cut beam results; the square-drive junction, its stress concentration, and the actual clamp/contact details are not represented and need review in FEM.

A rough material-only mass and cost estimate for the idealized handle plus square extrusion (no blend or other CAD features) is

&#92;[
V=(26)(0.30)(1.22)+(0.375)(0.375)(0.40)=9.5723&#92;,\mathrm{in}^3,
&#92;]
&#92;[
W=\rho V=(0.285)(9.5723)=2.73&#92;,\mathrm{lb},\qquad
C=(2.73)(0.744)=2.03\mathrm{USD}.
&#92;]

#### 1. CAD images with key dimensions

#### 2. Material used and relevant properties

#### 3. FEM load and boundary-condition diagram

#### 4. FEM maximum-normal-stress contour plot

#### 5. FEM maximum stress and load-point deflection results

#### 6. Weight, cost, recyclability, machinability, and corrosion-resistance summary

### 5.2.2 Reflection

1. What other environmental, economic, safety, or aesthetic factors would you consider in a design that you were going to manufacture and sell?
2. What additional information, knowledge, and skills would you need to acquire to fully design, cost, and manufacture such a torque wrench?
3. Beyond Google searching and AI queries, and if your job depended on it, how would you acquire the requisite knowledge and skills, and where might you find needed information?
4. As you consider these questions, why do you think lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?
