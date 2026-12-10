---
layout: project
title: Torque Wrench Design
description: Torque wrench design and analysis
technologies: [CAD, Materials Selection, Finite Element Analysis]
image: /assets/images/torque-wrench-design-cover.png
---

## 5.1 The Baseline Design

### 5.1.1 Results

#### Hand calculation: maximum normal stress and load-point deflection

Inputs: T = M = 600 in-lbf, L = 26 in, h = 0.40 in, b = 0.75 in, E = 31.3 Mpsi

Model: a cantilever clamped at the drive end with a lateral end load P at x = L, bending across the width h.

1. Load

P = T / L = 600 / 26 = 23.08 lbf

2. Section properties

I = b h³ / 12 = (0.75)(0.40)³ / 12 = 0.00400 in⁴

c = h / 2 = 0.20 in

3. Maximum normal stress

The bending moment is largest at the drive end, M_max = P·L = 600 in-lbf. The stress is highest on the outer faces there.

σ_max = M c / I = (600)(0.20) / 0.00400 = 30,000 psi = 30.0 ksi

Check with the closed form: 6M / (b h²) = 3600 / (0.75 × 0.16) = 30,000 psi ✓

4. Load point deflection

δ = P L³ / (3 E I) = (23.08)(26)³ / [3 (31.3×10⁶)(0.00400)]

= (23.08)(17,576) / 375,600 = 405,600 / 375,600 = 1.08 in

Check with the closed form: M L² / (3 E I) = (600)(676) / 375,600 = 1.08 in ✓

#### FEM results

Max stress: 30213 psi (excluding stress concentrations)

Deflection: 1.1164 in

### 5.1.2 Questions

1. How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?

The hand-calculated maximum normal stress was 30.0 ksi, found from σ = Mc/I = 6M/(bh²) at the outer fibers of the handle at the drive end, where the bending moment is largest. The FEM gave 30.2 ksi, a difference of less than 1%, so the two agree very well. This is expected because the handle is a long, slender beam (L/h ≈ 65), where Euler-Bernoulli beam theory is very accurate. The small remaining difference likely comes from effects the hand model ignores: discretization error in the mesh, a slight local stress concentration where the handle meets the drive, and the constraint the clamped boundary places on cross-section warping. Because the discrepancy is so small, the hand calculation is a reliable basis for sizing the design.

3. How do the FEM and hand-calculated displacements compare? If they differ, why?

   The hand-calculated load point deflection was 1.08 in, from δ = PL³/(3EI), while the FEM gave about 1.11 in. This is about 3% higher, so the FEM model is slightly more compliant than the idealized cantilever. The hand model assumes a perfectly rigid clamp at the root, but in the FEM the handle is held through the 3/8 in drive post, which is narrower than the handle and clamped only over its upper 0.4 in. This allows a small amount of rotation at the root, which the long 26 in lever arm magnifies at the tip. Deflection also scales with L³, so a small difference in effective length between the hand model and the CAD geometry could account for part of the gap. Shear deformation, which beam theory neglects, contributes only about 0.0002 in and is negligible. Both methods show that the design exceeds the 1 in deflection requirement.

I wrote the root flexibility and effective length explanations as the likely causes, but I haven't confirmed them. If you want to state them as fact, check the deformed shape near the drive in ANSYS. If you'd rather not claim a specific cause, change "likely" to "may" in the stress paragraph and "allows" to "may allow" in the displacement paragraph.

## 5.2 Your Design

### 5.2.1 Results

#### 1. CAD images with key dimensions
![CAD]({{ "assets/images/cad.png" | relative_url }}){: style="width: 600px; height: auto;" }
![DIMs]({{ "assets/images/dims.png" | relative_url }}){: style="width: 600px; height: auto;" }


#### 2. Material used and relevant properties

### Material: AISI 4140 steel (oil quenched, tempered at 315 °C)

AISI 4140 is a low-alloy chromium-molybdenum steel. Property ranges are from the Granta database for the oil-quenched, 315 °C temper condition (not quenched and annealed). Where Granta gives a range, I used the conservative end for the design checks.

| Property | Granta range | Value used | Basis |
|---|---|---|---|
| Young's modulus, E | 30.2–31.3 Mpsi | 31.3 Mpsi | Conservative for the minimum deflection requirement (a higher E gives less deflection) |
| Poisson's ratio, ν | 0.285–0.295 | 0.29 | Midpoint (not used in the beam hand calculations; used in FEM) |
| Yield strength | 186–229 ksi | 186 ksi | Low end; yield is used because the material is ductile |
| Tensile strength | 202–247 ksi | not used | Ductile material, so the yield criterion applies |
| Fracture toughness, K_Ic | 26.4–49.1 ksi√in | 26.4 ksi√in | Low end, conservative for crack growth |
| Fatigue strength (10^5 cycles, R = -1) | about 88–132 ksi (read from the Granta graph) | 90 ksi | Conservative end of the band; estimated from the plot, not a tabulated value |
| Density, ρ | 0.282–0.285 lb/in³ | 0.285 lb/in³ | Upper end, conservative for weight |
| Cost | $0.494–$0.744 per lb | $0.744 per lb | Upper end, conservative for cost |

**Environmental and manufacturing factors**

- **Recyclable:** yes (check mark in Granta)
- **Fresh water corrosion resistance:** acceptable
- **Machinability:** Granta reports a machining speed of 34 sfm; no categorical machinability rating is given

**Notes**

- The Granta table lists fatigue data at 10^7 cycles, but the design requirement is 10^5 cycles, so the 90 ksi fatigue value is read from the fatigue-strength graph at 10^5 cycles. It should be updated if an exact range is obtained from Granta.
- Because the requirements are checked against the low end of each range, the design margins reported are conservative.

#### 3. FEM load and boundary-condition diagram

![Loads and BCs in ANSYS]({{ "/assets/images/BCs.png" | relative_url }}){: style="width: 600px; height: auto;" }

#### 4. FEM maximum-normal-stress contour plot

![Normal stress Contours]({{ "/assets/images/cont1.png" | relative_url }}){: style="width: 600px; height: auto;" }
({{ "/assets/images/cont2.png" | relative_url }}){: style="width: 600px; height: auto;" }
({{ "/assets/images/cont3.png" | relative_url }}){: style="width: 600px; height: auto;" }

#### 5. FEM maximum stress and load-point deflection results

![Stress]({{ "/assets/images/stress.jpg" | relative_url }}){: style="width: 600px; height: auto;" }

![Deflection]({{ "/assets/images/deflection.jpg" | relative_url }}){: style="width: 600px; height: auto;" }

#### 6. Weight, cost, recyclability, machinability, and corrosion-resistance summary

| Factor | Result |
|---|---|
| **Weight** | 2.22 lb (handle volume 26 in × 0.40 in × 0.75 in = 7.8 in³, at ρ = 0.285 lb/in³) |
| **Material cost** | $1.65 at the conservative upper price of $0.744/lb (range $1.10 to $1.65 across Granta's $0.494 to $0.744/lb) |
| **Recyclability** | Recyclable (check mark in Granta) |
| **Machinability** | Granta reports a machining speed of 34 sfm for this condition. This is a machining-speed figure rather than a categorical rating. |
| **Corrosion resistance** | Acceptable in fresh water (Granta rating). |

**Notes**

- Weight and cost are for the handle bar only. The drive post and indicator bar are not included, so the finished wrench would be somewhat heavier and more expensive.
- Material cost is raw stock only. It does not include heat treatment (oil quench and 315 °C temper), machining, or finishing.
- 4140 is a low-alloy steel with no inherent corrosion protection, so a coating or plating would likely be needed for long-term use despite the "acceptable" rating.
- The 34 sfm machining speed is for the quenched and tempered condition, which is hard and machines slowly. Machining before heat treatment would be easier.

#### MATLAB calculation code

This script calculates beam stress and deflection, yield, fracture and fatigue safety factors, allowable torque limits, the governing torque, and estimated mass and material cost for the selected design.

[Download MATLAB script (.m)](../../assets/socket_wrench_beam_design.m) · [View plain-text code](../../assets/socket_wrench_beam_design.txt)

<details>
<summary>View MATLAB source</summary>
<pre><code class="language-matlab">
%% Torque wrench beam design calculator
% Edit the USER INPUTS section, then run this script.
% It evaluates a simple rectangular cantilever under bending and reports:
%   - load-point deflection and maximum bending stress at the applied torque
%   - strength, fracture, and fully reversed fatigue safety factors
%   - allowable torque from each criterion and the governing combined limit
%   - weight, material cost, and material-selection notes
%
% Model assumptions: straight prismatic rectangular handle, end force
% perpendicular to the handle, fixed at the drive, small-deflection
% Euler-Bernoulli beam theory. h is the section depth in the bending direction;
% b is the other cross-section dimension. The drive stress concentration,
% shear, drive compliance, and detailed CAD/FEM effects are not included.

clear; clc;

%% USER INPUTS - direct-drive layout for existing 26 in Fusion handle
% Loads and dimensions
T_applied = 600;       % maximum torque / fully reversed torque amplitude [in-lbf]
L_total = 26;          % existing handle length; load is applied at far end [in]
drive_size = 3/8;      % square drive cross-section [in]
drive_projection = 0.40; % upward extrusion height from handle face [in]
drive_center_from_root = drive_size/2; % square footprint starts at handle root [in]
L = L_total - drive_center_from_root; % drive axis to end load point [in]
h = 0.30;              % handle width / bending depth [in]
b = 1.22;              % handle thickness / other section dimension [in]

% Material mechanical properties
E = 31.3e6;             % Young's modulus [psi], upper end of Granta range
nu = 0.29;              % Poisson's ratio [-] (recorded; not used in beam equations)
sigma_strength = 186e3; % conservative lower-bound yield strength [psi]
strength_basis = 'yield strength'; % 4140 is treated as ductile here
KIc = 26.4e3;           % conservative lower end of Granta range [psi*sqrt(in)]

% Failure criteria and safety factors
X_strength = 2.0;       % required strength safety factor [-]
a_crack = 0.04;         % assumed edge crack depth at max tensile stress [in]
XK = 2.0;               % required fracture safety factor [-]
Q_edge_bending = 1.12;  % edge-crack bending geometry factor for a/h &lt;= 0.3 [-]
Sf_fully_reversed = 90e3; % conservative graph estimate at 10^5 cycles, R = -1 [psi]
N_fatigue = 1e5;        % service life associated with fatigue strength [cycles]
XS = 1.5;               % required fatigue stress safety factor [-]

% Material selection data (informational fields from Granta)
rho = 0.285;            % upper end of Granta density range [lb/in^3]
cost_per_lb = 0.744;    % upper end of Granta price range [USD/lb]
recyclable = 'yes';
fresh_water_resistance = 'acceptable';
machinability = '34 sfm (Granta machining speed)';

% Optional ergonomic force target, retained from the earlier HW 11 problem
P_human_max = 50;       % selected maximum user force [lbf]

%% Input validation
if any([L, L_total, drive_size, drive_projection, h, b, E, sigma_strength, KIc, a_crack, X_strength, XK, XS] &lt;= 0)
    error('Lengths, properties, crack depth, and safety factors must be positive.');
end
if L_total &lt; L
    error('Total handle length L_total must reach beyond the load point L.');
end
if drive_size &gt; L_total || drive_size &gt; b
    error('The square drive footprint must fit on the broad face at the handle end.');
end
if a_crack &gt;= h
    error('Crack depth must be smaller than the section depth h.');
end
if a_crack/h &gt; 0.3
    error('Q_edge_bending = 1.12 is used here only for a_crack/h &lt;= 0.3.');
end
if T_applied &lt; 0 || Sf_fully_reversed &lt;= 0 || rho &lt;= 0 || cost_per_lb &lt; 0
    error('Torque must be nonnegative; fatigue strength and density positive; cost nonnegative.');
end

%% Section properties
I = b*h^3/12;           % second moment of area [in^4]
c = h/2;                % outer-fiber distance from neutral axis [in]
S = I/c;                % section modulus [in^3]

%% Applied-load response
% For a perpendicular end force, T = P*L and root bending moment equals T.
P_applied = T_applied/L;                  % force amplitude [lbf]
sigma_applied = T_applied/S;              % maximum normal stress amplitude [psi]
delta_applied = P_applied*L^3/(3*E*I);    % load-point deflection amplitude [in]

% Safety factors at the applied torque amplitude
FoS_strength_applied = sigma_strength/abs(sigma_applied);
KI_applied = Q_edge_bending*abs(sigma_applied)*sqrt(pi*a_crack);
FoS_fracture_applied = KIc/KI_applied;
FoS_fatigue_applied = Sf_fully_reversed/abs(sigma_applied);

%% Allowable torque from each criterion
% Linear-elastic bending makes stress proportional to torque.
sigma_allow_strength = sigma_strength/X_strength;
T_allow_strength = sigma_allow_strength*S; % [in-lbf]

KI_allow = KIc/XK;
sigma_allow_fracture = KI_allow/(Q_edge_bending*sqrt(pi*a_crack));
T_allow_fracture = sigma_allow_fracture*S; % [in-lbf]

sigma_allow_fatigue = Sf_fully_reversed/XS;
T_allow_fatigue = sigma_allow_fatigue*S; % fully reversed amplitude [in-lbf]

T_allow_combined = min([T_allow_strength, T_allow_fracture, T_allow_fatigue]);
P_allow_combined = T_allow_combined/L;
delta_allow_combined = P_allow_combined*L^3/(3*E*I);

%% Weight and material cost
volume = L_total*b*h + drive_size^2*drive_projection; % handle plus square extrusion [in^3]
weight = rho*volume;               % [lb]
material_cost = weight*cost_per_lb; % [USD]

%% Optional ergonomic handle length for selected force target
if P_human_max &gt; 0
    L_for_human_force = T_applied/P_human_max; % [in] at the currently entered torque
else
    L_for_human_force = NaN;
end

%% Results
fprintf('TORQUE WRENCH BEAM DESIGN RESULTS\n');
fprintf('Material strength basis: %s\n', strength_basis);
fprintf('Applied torque amplitude: %.2f in-lbf (%.2f ft-lbf)\n', ...
    T_applied, T_applied/12);
fprintf('Geometry: load span L = %.3f in, total length = %.3f in, h = %.3f in, b = %.3f in\n', ...
    L, L_total, h, b);
fprintf('Drive: %.3f in square, %.3f in upward extrusion; load is at handle end\n', ...
    drive_size, drive_projection);
fprintf('Section properties: I = %.7g in^4, S = %.7g in^3\n', I, S);
fprintf('Applied force amplitude: %.3f lbf\n', P_applied);
fprintf('Load-point deflection amplitude: %.4f in\n', delta_applied);
fprintf('Maximum normal stress amplitude: %.3f ksi\n', sigma_applied/1000);

fprintf('\nSAFETY FACTORS AT APPLIED TORQUE\n');
fprintf('Strength (%s): %.3f (required %.2f)\n', ...
    strength_basis, FoS_strength_applied, X_strength);
fprintf('Fracture: %.3f (required %.2f), a = %.4f in, KI = %.3f ksi*sqrt(in)\n', ...
    FoS_fracture_applied, XK, a_crack, KI_applied/1000);
fprintf('Fully reversed fatigue: %.3f (required %.2f) at %.3g cycles, R = -1\n', ...
    FoS_fatigue_applied, XS, N_fatigue);

fprintf('\nALLOWABLE TORQUE AMPLITUDES\n');
fprintf('Strength limit: %.2f in-lbf\n', T_allow_strength);
fprintf('Fracture limit: %.2f in-lbf\n', T_allow_fracture);
fprintf('Fatigue limit: %.2f in-lbf\n', T_allow_fatigue);
fprintf('Combined governing limit: %.2f in-lbf (%.2f ft-lbf)\n', ...
    T_allow_combined, T_allow_combined/12);
fprintf('At combined limit: force amplitude = %.3f lbf; deflection amplitude = %.4f in\n', ...
    P_allow_combined, delta_allow_combined);

fprintf('\nMATERIAL SELECTION DATA\n');
fprintf('Weight (handle plus square drive, excluding blends): %.3f lb\n', weight);
fprintf('Material cost estimate: $%.2f\n', material_cost);
fprintf('Recyclable: %s; fresh-water resistance: %s; machinability: %s\n', ...
    recyclable, fresh_water_resistance, machinability);

if P_human_max &gt; 0
    fprintf('\nAt a selected force limit of %.2f lbf, handle length for %.2f in-lbf is %.2f in\n', ...
        P_human_max, T_applied, L_for_human_force);
end

%% Optional sensitivity to assumed crack depth
% Uncomment to print fracture-limited torque for several crack depths.
% a_sweep = [0.005 0.01 0.02 0.04 0.08]; % [in]
% T_fracture_sweep = (KIc./(XK*Q_edge_bending.*sqrt(pi*a_sweep)))*S;
% fprintf('\nCrack depth [in]     Fracture-limited torque [in-lbf]\n');
% for k = 1:numel(a_sweep)
%     fprintf('   %8.4f                    %9.2f\n', a_sweep(k), T_fracture_sweep(k));
% end


</code></pre>
</details>

### 5.2.2 Reflection

1. What other environmental, economic, safety, or aesthetic factors would you consider in a design that you were going to manufacture and sell?

For a wrench I planned to sell, I would look at the full life cycle, not just raw material cost. That means the energy and emissions from making and heat treating the steel, the plating or coating needed for corrosion protection (including its environmental impact), and how the wrench is recycled at end of life. Economically, I would consider manufacturing process and volume (machining versus forging), scrap rate, heat treatment cost, tooling, calibration labor, packaging, warranty returns, and how the price compares with competing wrenches. For safety, the biggest issues are calibration accuracy and overload protection, since an inaccurate wrench can cause a fastener to fail on whatever it is tightening. Liability and conformance to standards such as ISO 6789 also matter. Aesthetically and ergonomically, the grip comfort, readability of the scale, weight, balance, and overall feel strongly affect whether people trust and enjoy using the tool. My 26 in handle is also longer than a typical wrench of this rating, so usability and storage would need to be considered.

   
2. What additional information, knowledge, and skills would you need to acquire to fully design, cost, and manufacture such a torque wrench?

I would need much more detailed knowledge of the loading than my first-cut model uses: real user loading, overload and drop events, and the dynamic and off-axis loads that occur in use. I would also need to design the parts I left out, including the indicator bar, the scale, and the drive-to-handle connection, where stress concentrations are most important. On the materials side, I would need to learn about heat treatment control, fatigue testing and scatter in fatigue data, and corrosion protection. For manufacturing and cost, I would need to learn the relevant processes (forging, machining, heat treating, finishing), tolerancing and GD&T, assembly and calibration methods, and how to build a bill of materials and cost model. I would also need to know the applicable standards, testing requirements, and basic business skills such as supplier selection and quality control.

   
3. Beyond Google searching and AI queries, and if your job depended on it, how would you acquire the requisite knowledge and skills, and where might you find needed information?

   If my job depended on it, I would start by talking to people who already know the field: experienced engineers and machinists at my company, manufacturers' process engineers, and suppliers, who are often willing to share practical knowledge. I would study the primary sources, including the ISO 6789 standard for torque tools, ASM Handbooks and Dowling-type textbooks for fatigue and fracture, and journal papers and patents on torque wrench designs. I would take apart commercial wrenches to see how they are built, and I would build and test prototypes, including fatigue and calibration testing, to check my analysis. Beyond that, I would take targeted short courses or professional training (for example on GD&T, heat treatment, or design for manufacturing), visit a factory, and ask for design reviews from more senior engineers before committing to a design.

   
4. As you consider these questions, why do you think lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?

Engineering knowledge keeps changing as new materials, manufacturing methods, software tools, and standards appear, and a degree only covers the starting point. Each new project also tends to require knowledge that I did not learn in class, as this design project showed when it combined materials selection, fracture, fatigue, CAD, and FEM in one problem. Engineers are also responsible for safety, so out-of-date or incomplete knowledge can cause real harm. I plan to keep learning by seeking out projects that stretch me, finding mentors, reading standards and technical literature in my field, and taking courses or certifications when I hit a gap. I also want to build a habit of documenting what I learn on each project, such as in a portfolio like this one, and to check my own work against testing and other engineers' reviews instead of relying on calculations alone.
   
