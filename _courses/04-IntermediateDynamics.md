---
layout: project
title: "MAE 4730: Intermediate Dynamics"
description: Deriving the equations of motion of rigid-body systems and simulating their trajectories in MATLAB
banner: /assets/images/banners/IntermediateDynamics_banner.png
banner-alt: simulated trajectories of a periodic solution to the three-body problem
banner-offset: 0px
date-text: "Fall 2024 | Semester 5"
---

Dynamics is the framework in which physicists model real systems as mathematical equations, but unfortunately, only very rarely does this process result in equations which are analytically solvable. I would learn in my [folllowing semester]({{ '/courses/03-AdvancedDynamics/' | relative_url }}) some of the techniques used to analyze these nonlinear systems, but the focus of this class was derivation and simulation. For the former, we would learn the vector calculus behind basis changes and the resulting ficticious forces, as well as the calculus of variations required to understand the Euler-Lagrange Equation. For simulation, we would make heavy use of MATLAB's Symbolic Math Toolbox, using it to arrange equations of motion into DAE matrix form.

For my final project I decided to model a system of absurd and pointless complexity: a ball rolling inside of a shell that itself can roll. 3D rolling is already frustratingly complicated, and here I was compounding it. Over 80 lines of densely mathematical code would be required just to calculate the equations of motion governing the 18 independent variables of this system. And that was just the beginning: I remember spending hours trying to find the source of an error that was causing the shell to rotate impossibly, only to discover that it was due not to a problem with the math but rather a tiny typo in rendering the animation.

The result, however, was worth it:

<div style="display: flex; justify-content: center; gap: 20px;">
    <img src="{{'/assets/images/ballAnimation1.gif' | relative_url}}" alt="animation of simulation of 3D rolling squared" width="270" height="275">
    <img src="{{'/assets/images/ballAnimation2.gif' | relative_url}}" alt="animation of simulation of 3D rolling squared" width="270" height="275">
</div>