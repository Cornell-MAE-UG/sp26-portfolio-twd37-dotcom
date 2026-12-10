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

<iframe src="../../assets/socket_wrench_beam_design.txt" title="MATLAB torque wrench calculation source" width="100%" height="720" style="border: 1px solid #d1d5db; border-radius: 6px;" loading="lazy"></iframe>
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
