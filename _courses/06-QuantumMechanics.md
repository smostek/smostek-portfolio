---
layout: project
title: "AEP 3610: Intro Quantum Mechanics"
description: Solving the Schrödinger Equation in a variety of energy potentials, up to and including the Hydrogen atom.
banner: /assets/images/banners/QuantumMechanics_banner.png
banner-alt: "Spherical harmonic l=5, m=3"
banner-offset: -100px
date-text: "Fall 2023 | Semester 3"
---

<script type="text/javascript" async
  src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js">
</script>

It might seem strange that I, a Mechanical Engineer, took a Quantum Mechanics class in my third semester, that is to say concurrently with Thermodynamics and Statics. That's because it is strange. I don't even know how I was allowed to enroll: I completely ignored the pre-requisites. In fairness, I was still undecided and considering majoring in Applied Engineering & Physics. But to be honest I'm pretty sure I enrolled just because I thought it would be cool.

Unlike the other courses I've chosen to highlight on this website, I don't have a dramatic final project to show off. So, to show what I know, please enjoy the following (very brief) derivation and analysis of the wave equation of the Hydrogen atom.

#### The Hydrogen Atom
We start with the Schrödinger Equation:

$$ \hat{H}\left|\Psi(\mathbf{r},t)\right\rangle=\left(\frac{-\hbar}{2m}\nabla^2+V\right)\left|\Psi\right\rangle=i\hbar\frac{\partial}{\partial t}\left|\Psi\right\rangle $$

Since we'll be looking at a static potential, we can split off the time-dependent portion by setting \\(\Psi(\mathbf{r},t)=\psi(\mathbf{r})\exp(i\omega t)\\) giving the Time-Independent Schrödinger Equation (TISE):

$$ \left(\hat{H}-E\right)\psi=0 $$

where \\(E=\hbar\omega\\). Now we can substitute in the equation for the potential energy, which comes from Coulomb's Law:

$$ V(\mathbf{r})=-\frac{e^2}{4\pi\varepsilon_0}\cdot\frac{1}{|\mathbf{r}|} $$

Note that this potential is everywhere \\(<0\\). For a central potential like this it only makes sense to use a spherical coordinate system, meaning we now write \\(\phi(r,\phi,\theta)=Y(\phi,\theta)R(r)\\). Substituing this into the TISE gives

$$ \left(\nabla^2+l(l+1)\right)Y=0 $$

$$ \left(r^2\frac{d^2}{dr^2}+2r\frac{d}{dr}-\frac{2mr^2}{\hbar^2}(V-E)-l(l+1)\right)R=0 $$

where \\(l(l+1)\\) is the constant of separation. The first of these equations is a standard Helmholtz equation whose solution, the Spherical Harmonics \\(Y_l^m(\phi,\theta)\\), I will not be deriving.

At this point, it makes sense to start making some substitutions to start reducing the number of variables and converting the remaining equation into a more solvable form. Spefically we choose the simplifications

$$ \kappa=\frac1\hbar\sqrt{-2mE} $$

$$ \rho=\kappa r $$

$$ \rho_0=\frac{m_ee^2}{2\pi\varepsilon_0\hbar^2\kappa} $$

$$ u(\rho)=\rho R(\rho) $$

Substituting these into the equation for \\(R\\) yields

$$\frac{d^2u}{d\rho^2}=\left(1-\frac{\rho_0}{\rho}+\frac{l(l+1)}{\rho^2}\right)u $$

Unfortunately, solving this ODE in depth would take several pages of substitutions and generating functions, so I will skip to the solution: 

$$ u(\rho) = \rho^{l+1}e^{-\rho} L_{n-l-1}^{2l+1}(2\rho) $$

Where \\(L_p^q(x)\\) is an Associated Laguerre Polynomial. Putting everything together, undoing the substitutions, and normalizing gives the full expression of the wave function as

$$ \Psi_{nlm}(r,\phi,\theta,t)=\sqrt{\left(\frac{2}{na}\right)^3\frac{(n-l-1)!}{2n(n+l)!}}e^{-r/na}\left(\frac{2r}{na}\right)^lL_{n-l-1}^{2l+1}\left(\tfrac{2r}{na}\right)Y_l^m(\phi,\theta)e^{i\omega_nt} $$

$$\text{where}\quad a=\frac{4\pi\varepsilon_0\hbar^2}{m_ee^2}\approx0.529\times10^{-10}\text{m} $$

How to interpret this mess? To begin with \\(n\\) determines the total energy of the distribution. The ground state, \\(\psi_{100}\\), has energy

$$ E_1 = -\frac{m_e}{2\hbar^2}\left(\frac{e^2}{4\pi\varepsilon_0}\right)^2 = -13.6\,\text{eV} $$

and the quantized energies of other states is simply

$$ E_n = \frac{E_1}{n^2} $$

Meanwhile, \\(l\\) and \\(m\\) relate to the distribution of energy. As the former (an integer ranging from \\(0\\) to \\(n-1\\)) increases, more of the total energy is contained in angular momentum. The latter can be thought of as identifying the orientation of that rotation.