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
![Normal stress Contours]({{ "/assets/images/cont2.png" | relative_url }}){: style="width: 600px; height: auto;" }
![Normal stress Contours]({{ "/assets/images/cont3.png" | relative_url }}){: style="width: 600px; height: auto;" }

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

<details>
<summary>View MATLAB source</summary>
<pre><code class="language-matlab">
%% MAE 3270 Last HW - Torque wrench hand calculations
% Cantilever handle (b thick x h wide, length L), load P = M/L at the free end,
% bending in the direction of the width h.  Units: inches, pounds, psi.
clear; clc;

%% ---------------- Inputs (final design: AISI 4140) ----------------
name   = 'AISI 4140 (oil quenched, 315 C temper)';
M      = 600;       % rated torque (in-lbf)
L      = 26;        % drive to load point (in)
h      = 0.40;      % width, the bending depth (in)
b      = 0.75;      % thickness (in)
E      = 31.3E6;    % Young's modulus (psi), conservative end of 30.2-31.3 Mpsi
nu     = 0.29;      % Poisson's ratio (not used in the hand calcs)
su     = 186.E3;    % yield strength (psi), low end of 186-229 ksi (ductile steel)
KIC    = 26.4E3;    % fracture toughness (psi*sqrt(in)), low end of 26.4-49.1 ksi*sqrt(in)
sfat   = 90.E3;     % fatigue strength, 1e5 cycles, R = -1 (psi), read from Granta graph
rho    = 0.285;     % density (lb/in^3), upper end of 0.282-0.285
cost   = 0.744;     % $/lb, upper end of $0.494-$0.744
recyclable = 'yes';
fresh_water_resistance = 'acceptable';
machinability = '34 sfm (Granta machining speed)';

% Requirements
defl_req = 1.0;     % minimum load point deflection (in)
Xo_req   = 2.0;     % strength safety factor
XK_req   = 2.0;     % crack growth safety factor
XS_req   = 1.5;     % fatigue safety factor
a        = 0.04;    % assumed crack depth (in)
Y        = 1.12;    % edge-crack geometry factor (single edge crack, a << h)

%% ---------------- Stress and deflection ----------------
P      = M/L;                     % end load (lbf)
I      = b*h^3/12;                % second moment of area (in^4)
c      = h/2;                     % distance to extreme fiber (in)
sigma  = M*c/I;                   % max normal stress = 6M/(b h^2) (psi)
delta  = P*L^3/(3*E*I);           % tip deflection = M L^2/(3 E I) (in)

%% ---------------- Safety factors ----------------
Xo = su/sigma;                            % strength
K  = Y*sigma*sqrt(pi*a);                  % stress intensity factor (psi*sqrt(in))
XK = KIC/K;                               % crack growth
XS = sfat/sigma;                          % fatigue (fully reversed, so amplitude = sigma)

%% ---------------- Weight and cost ----------------
weight = rho*b*h*L;                       % lb
matcost = weight*cost;                    % USD

%% ---------------- Report ----------------
chk = @(ok) char(ifelse(ok, 'PASS', 'FAIL'));
fprintf('Material: %s\n\n', name);
fprintf('Stress and deflection analysis\n');
fprintf('  load point deflection = %.3f in   [%s, need >= %.2f]\n', delta, chk(delta>=defl_req), defl_req);
fprintf('  max normal stress     = %.2f ksi\n\n', sigma/1e3);
fprintf('Safety factor results\n');
fprintf('  strength     = %.2f   [%s, need >= %.1f]\n', Xo, chk(Xo>=Xo_req), Xo_req);
fprintf('  crack growth = %.2f   [%s, need >= %.1f]\n', XK, chk(XK>=XK_req), XK_req);
fprintf('  fatigue      = %.2f   [%s, need >= %.1f]\n\n', XS, chk(XS>=XS_req), XS_req);
fprintf('Environmental and economic factors\n');
fprintf('  weight = %.2f lb\n  material cost = $%.2f\n', weight, matcost);
fprintf('  recyclable: %s\n  fresh water resistance: %s\n  machinability: %s\n', ...
        recyclable, fresh_water_resistance, machinability);

%% ---------------- Optional: sweep h and b to find designs that pass ----------------
% Set do_sweep = true to list passing (b,h) pairs for the material above (at the L above).
do_sweep = false;
if do_sweep
    hs = 0.375:0.005:1.0;  bs = 0.20:0.05:2.0;   % h kept >= 3/8 in to hold the drive
    best = [];
    for hh = hs
        for bb = bs
            Ii = bb*hh^3/12;  s = M*(hh/2)/Ii;  d = M*L^2/(3*E*Ii);
            ok = d>=defl_req && su/s>=Xo_req && KIC/(Y*s*sqrt(pi*a))>=XK_req && sfat/s>=XS_req;
            if ok, best(end+1,:) = [bb hh d s rho*bb*hh*L]; end %#ok<SAGROW>
        end
    end
    if isempty(best), disp('No passing (b,h) found for this material.');
    else
        best = sortrows(best,5);  % lightest first
        disp('   b(in)   h(in)  defl(in)  stress(psi)  weight(lb)');
        disp(best(1:min(10,end),:));
    end
end

%% Local helper (script-file local function; needs R2016b+)
function out = ifelse(cond, a, b)
    if cond, out = a; else, out = b; end
end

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
   
