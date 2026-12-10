---
layout: project
title: Torque Wrench Design
description: Torque wrench design and analysis
technologies: [CAD, Materials Selection, Finite Element Analysis]
image: /assets/images/torque-wrench-design-cover.png
---

## 5.1 The Baseline Design

### 5.1.1 Results

#### Hand-calculation results

The detailed LaTeX calculations for both the assignment baseline and the selected design are available below. The baseline hand calculation gives a maximum nominal stress of 35.56 ksi and load-point deflection of 0.421 in, reproducing the assignment sample.

[Open or download the complete hand calculations (PDF)](../../assets/torque-wrench-hand-calculations.pdf) · [LaTeX source](../../assets/torque-wrench-hand-calculations.tex)

<iframe src="../../assets/torque-wrench-hand-calculations.pdf#view=FitH" title="Torque wrench hand calculations" width="100%" height="850" style="border: 1px solid #d1d5db; border-radius: 6px;" loading="lazy"></iframe>

#### FEM results

### 5.1.2 Questions

1. How do the FEM and hand-calculated maximum normal stresses compare? If they differ significantly, why?
2. How do the FEM and hand-calculated displacements compare? If they differ, why?

## 5.2 Your Design

### 5.2.1 Results

#### Hand-calculation summary at the rated torque of 600 in-lbf

| Criterion | Required | Hand result | Check |
|---|---:|---:|---|
| Load-point deflection | ≥ 1.00 in | 1.551 in | Pass |
| Yield factor of safety | ≥ 2.00 | 5.67 | Pass |
| Fracture factor of safety | ≥ 2.00 | 2.03 | Pass, close |
| Fully reversed fatigue factor of safety | ≥ 1.50 | 2.75 | Pass |

The first-cut allowable torque is 608.4 in-lbf, governed by fracture. The estimated end force at 600 in-lbf is 23.25 lbf. The idealized beam plus square extrusion has an estimated mass of 2.73 lb and material cost of $2.03; the estimate excludes blends and other CAD details. See the LaTeX calculations above for substitutions and assumptions.

#### MATLAB calculation code

This MATLAB script uses the selected dimensions and 4140 material inputs to calculate beam stress and deflection, yield/fracture/fatigue safety factors, allowable torque limits, the governing torque, and an estimated mass and material cost.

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
