---
layout: project
title: "MAE 3260: System Dynamics"
description: The basics of control theory and transfer functions; identifying resonance in linear systems
banner: /assets/images/banners/SystemDynamics_banner.png
banner-alt: Simulink plot of PI-control following a pulse train
banner-offset: 0px
date-text: "Fall 2024 | Semester 5"
---
For my final project in this class, I decided to incorporate some of the fun rigid-body dynamics I was studying in [Intermediate Dynamics]({{ '/courses/04-IntermediateDynamics' | relative_url }}) (taken concurrently) and design a control system for a reaction-wheel satellite attitude-control system. In other words, what torques need to be applied to a free-floating body to achieve a given orientation?

Amusingly, such a system is highly nonlinear and so cannot be represented by the linear transfer functions that were so central to the course content (what is the Laplace Transform of the sine of a function of time?). That limitation didn't fundamentaly affect the system -- I could still apply a PID control law for instance -- it just meant that everything had to be numerically integrated in the time domain.

Of course, real satellites don't tend to spin at speeds where things like the [intermediate axis theorem](https://en.wikipedia.org/wiki/Tennis_racket_theorem) are going to be a problem, and if you wanted you could ignore all the nonlinearities by just handling each axis separately, but where's the fun in that?

<div style="display: flex; justify-content: center;">
  <img src="{{'/assets/images/SatelliteAnimation.gif' | relative_url}}" alt="animation of simulation of reaction wheel satellite" width="222" height="275">
</div>