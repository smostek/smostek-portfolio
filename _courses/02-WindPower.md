---
layout: project
title: "MAE 4021: Wind Power"
description: Wind turbine engineering, from structural and fluid mechanics to maintenance, siting, and economics.
banner: /assets/images/banners/WindPower_banner.png
banner-alt: simulated distribution of pressure on a cross-section of a wind turbine blade
banner-offset: -50px
date-text: "Fall 2025 | Semester 7"
---

This course served as a broad survey of the many engineering challenges associated with wind power, featuring lectures on subjects as varied as meteorology, leading-edge corrosion, economic and environmental factors and more. However, the bulk of the course content was dedicated to the structural and fluid-mechanical modelling of wind turbine blades. The final project would reflect this focus: we were given data on the geometry of a real blade and its performance in a wind tunnel and were tasked with using this data to evaluate the predictive power of simulation and analytical modelling. Surprisingly, through a clever and unique model, I was able to achieve better agreement with the latter.

#### Simulation
Admittedly, much of the simulation portion of this assignment portion amounted to simply following a tutorial. However, beyond the useful exposure to the whole process of setting-up, running, and analyzing a CFD simulation in Ansys, I would also learn some additional tricks. In particular, because simulations needed to be run at different pitch angles (necessitating remeshing), I found it very useful to parameterize that angle in Space Claim.

The results of the CFD simulations compared to the reference wind turbine data is shown. As you can see, it's not a great fit.

<img src="{{'/assets/images/AnsysVsRefData.png' | relative_url}}" alt="Ansys data vs reference" height="400">

For more on my experience with Ansys, look to my more recent tenure at [Private Machines]({{ '/jobs/01-PrivateMachines/' | relative_url }}).

#### Design
Somewhere during the process of writing the program to evaluate a blade's coefficient of power, I started to think that the algorithm presented in class was over-complicating something. This hunch would lead me to rederive all of the equations from scratch, not only resulting in a faster and simpler algorithm but also in me disproving my textbook. The blade performance predictions show a better (though admittedly not amazing) fit with the experimental data:

<img src="{{'/assets/images/MatlabVsRefData.png' | relative_url}}" alt="my code vs reference" height="400">

If you are curious about the algorithm I used and how it disproved the textbook, it's all in the report.

<div style="display: block; height: 800px; margin-bottom: 20px;">
  <object data="{{ '/assets/Wind_Power_Final_Project.pdf' | relative_url }}" type="application/pdf" width="100%" height="100%">
    <p>If the embedded pdf doesn't work, click <a href="{{ '/assets/Wind_Power_Final_Project.pdf' | relative_url }}">here</a> to open it.</p>
  </object>
</div>