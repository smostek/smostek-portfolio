---
layout: project
title: "41522: Advanced Dynamics and Vibrations"
description: Analyzing the response of nonlinear systems subject to vibrational loads
banner: /assets/images/banners/AdvancedDynamics_banner.png
banner-alt: integral-heavy step in simplifying the equations of motion of a vibrating beam system
banner-offset: -40px
date-text: "Spring 2025 | Semester 6"
---
<script type="text/javascript" async
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js">
</script>

Much of applied mathematics operates on an assumption of linearity: physical systems are modeled as linear differential equations which in turn are converted into eigenvalue problems that are solved using the tools of linear algebra. Nature, however, rarely works in straight lines. All familiar linear behavior breaks down once certain constraints are exceeded: given enough energy, elastic deformation becomes plastic, solid melts, liquid boils, gasses ionize. At a certain point relativity starts becoming relevant. But the most common way for systems to start behaving unexpectedly is through vibration. As a simple example, consider the pendulum.

Though typically modelled as a simple harmonic oscillator \\((\,\ddot\theta+k\theta=0\,)\\) the stiffness is actually nonlinear \\((\,\ddot\theta+k\sin\theta=0\,)\\) an equation of motion that is only just barely solvable in closed form. But things get even more complicated once vibrational loading is added. Move the pivot point up and down fast enough and all intuition becomes useless: the stability of its two equilibria invert and the pendulum will start to swing upside-down.

This class, taken abroad at Denmark Technical University, examined that kind of unexpected behavior, teaching the math required to analyze and make predictions about the behavior of nonlinear systems. The final project involved the analysis of a system far more complex than the pendulum: a clamped, tensioned beam with a point mass.

<div style="display: block; height: 800px; margin-bottom: 20px;">
  <object data="{{ '/assets/41522_FinalReport.pdf' | relative_url }}" type="application/pdf" width="100%" height="100%">
    <p>If the embedded pdf doesn't work, click <a href="{{ '/assets/41522_FinalReport.pdf' | relative_url }}">here</a> to open it.</p>
  </object>
</div>