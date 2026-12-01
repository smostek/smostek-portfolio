---
layout: project
title: "MATH 4900: Supervised Research"
description:  Investigation into the structure of the equilibirum distributions of n electrons confined to a sphere
banner: /assets/images/banners/NPoints_banner.png
banner-alt: stereographic projection of a polyhedron with I_h symmetry
banner-offset: -100px
date-text: "Fall 2022 - Spring 2025"
---
<script type="text/javascript" async
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js">
</script>

I've always enjoyed a good math puzzle, and it's pretty frequent that I will randomly stumble into one. When I came up with a strange electrostatic equilibrium problem in my first semester, I expected it to simply provide a few hours' distraction and consume some pages in the back of my notebook. I certainly would not have guessed that asking my professor for input would turn into two years and seven credits of research that would lead me to such disparate fields as Group Theory, Graph Theory, and Numerical Optimization.

A full explanation of the problem along with all relevant code can be found on my [GitHub page](https://github.com/smostek/n-points-on-a-sphere).


#### Problem Statement
Imagine \\(n\\) electrons confined to a sphere: they each push away from each other such that the net force on point \\(i\\) is

$$\mathbf{F}_i=\sum_{\substack{k=1 \\ k\neq i}}^n \frac{\mathbf{r}_i-\mathbf{r}_k}{|\mathbf{r}_i-\mathbf{r}_k|^3}$$

If you were to arrange the electrons perfectly, you could make it so that each of these force vectors point directly out, perpendicular to the sphere, thus preventing the electrons from moving. It turns out that for \\(n>3\\) there are actually multiple such equilibrium distributions, and it was my goal to find all of them.

#### Nonlinearity
I, of course, was not the first person to think of a problem like this. Interest in this system goes back at least to J. J. Thomson and his 1904 "Plum Pudding" model of the atom. Reasearch into the "Thomson Problem" would falter once better atomic models were developed, but would soon resurge as computers unlocked new numerical approaches to problem solving. Indeed, much of the current literature around the Thomson Problem uses it's distinct nonlinearity as a convenient test case for advanced optimization algorithms. Specifically, as I quickly learned, standard gradient-descent style algorithms, which require the system to be locally approximated as linear, do not work here: because moving one point changes the forces experienced by both itself and all the others, the effect of a combination of steps is completely unrelated to the combined effects of the steps taken separately, regardless of step size.

<img src="{{ '/assets/images/contourAnimation.gif' | relative_url}}" alt="animation of the potential energy well of a point moving as the point does" style="float: left; max-width: 300px; object-fit: contain; margin-right: 5px;">

One of the many tools I made to help understand this problem was an applet in which the user could click and drag points around on a shape and see the resulting changes in the forces. In the animation to the left, the black lines indicate the contour lines of the potential energy distribution of the blue point. The red, blue, and yellow lines indicate mirror planes (more specifically, the boundaries of this distribution's fundamental domain), meaning that as the blue point moves, all the other points also move. As you can see, there is little relationship between the movement of the blue point and the movement of its energy well, which is what makes this such a challenging problem.

#### Symmetry
The Thomson Problem only concerns itself with the single distribution with the lowest total energy, and the aforementioned papers sought to identify this global minimum from a randomized starting point. Because of the inherent stability of such a distribution, this actually isn't that difficult: as long as the minimization method doesn't get disoriented by the nonlinearity, consistent progress in decreasing the objective will lead to a stable solution. My goal, finding *all* equilibria, is challenging for the same reason the Thomson Problem isn't: the vast majority of equilibria are unstable.

<img src="{{ '/assets/images/NPoints_solutions12.png' | relative_url }}" alt="the 20 equilibrium distributions of 12 electrons I was able to find." style="width: 100%;">
<p style="text-align: center; font-size: 0.9rem;">The 20 equilibrium distributions of 12 points</p>

What this means practically is that a randomized search is impractical as the vast majority of starting positions naturally lead to the Thomson solution. Instead, I need generate a set of starting positions that leads to all of the solutions, which is a bit like needing to know what the answer is before trying to solve for it. The trick I used to get around this was to leverage symmetry.

Unfortunately, that is roughly where the story ends. Learning about symmetry groups and writing programs to identify, compare, and visualize them took months, so by the time I began to tackle the the difficult problem of generating initial positions with a specific symmetry, I was already preparing for my semester abroad. After that I would spend my time with a proper [research group]({{ '/jobs/02-LPBF' | relative_url }}), and that would take me to graduation. One day I hope to return to the problem, but then again "engineering" and "free-time" don't often mix.