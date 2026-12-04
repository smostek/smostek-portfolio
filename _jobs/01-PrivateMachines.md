---
layout: project
title: Private Machines
job-title: Junior Mechanical Engineer
description: DFM for high security rack-mounted server chassis and blades; Thermal R&D
banner: /assets/images/banners/PrivateMachines_banner.png
banner-alt: Simulation of airflow though the Private Machines server chassis
banner-offset: 0px
date-text: "April - September 2026"
---
Private Machines is a Brooklyn-based startup that designs and manufactures specialty servers to meet the highest standard of data security (NIST FIPS 140-3 Level 4), which requires the server blades be tamper-proof physically as well as digitally. To achieve this degree of security, all of the critical components are placed in a sealed box, inside another sealed box, with a proprietary tamper-detecting membrane in between. 

#### The Startup Mentality
Though it was over ten years old by the time I joined, with established relations to clients and manufacturers, the company remained small (about 20 people) and confusingly managed. The CEO, for instance, worked remotely from Estonia, mandated daily full-company meetings, and also managed another cybersecurity firm, Virtalica, based in Romania, whose relationship to Private Machines was never made clear to me. It was a strange company.

Of course, no startup is normal. The more experience and responsibility I gained, the more it seemed that every day brought some kind of crisis. Every day something new would break, hit a deadline, run out of stock, or otherwise demand attention and rapid adaptation. I had to learn very quickly to juggle multiple simultaneous tasks and think on my feet as new problems appeared and changed my list of priorities. As exhausting as it often was, it could be incredibly rewarding.

#### Design Overhaul
Sometimes the crisis atmosphere was a lot less fun. One day, only about a month after I first joined, I would be preparing a server blade for final testing, placing it in our custom designed chassis, only to discover that the lid didn't fit. It turns out someone had moved where the blade mounts in the chassis forward 2mm, just enough that it now interfered with the clinch nut used to screw the lid to the chassis base. OK, that’s not too big a problem, just fix that in the CAD for future orders and make a quick workaround for the existing chassis. Keep moving forward; tomorrow will bring another crisis. But the implications would stick with me: a design flaw like that shouldn’t make it to production.

Then again, that was why I was hired in the first place. I was the only mechanical engineer on staff and the role had been vacant for months by the time I joined. There was a lot to do and I quickly set my sights on what I deemed the culprit for the ill-fitting lid: our awful CAD management. 

Every version of every component was designed separately in its own file, often comprised of a long, redundant sequence of modifications to a base feature seemingly imported as a step file in the distant past. Components that needed to interface with one another had no inherent means of sharing dimensions, and the assembly files in which one might check for tolerances and interference were always out of date because of the chaotic version control. It’s a miracle anything ever fit at all.

So I began my overhaul. Often working on weekends to avoid distraction, I began reconstructing everything from scratch, putting everything together in a more comprehensible and editable manner. This forced me to critically examine parts of the design I had taken for granted; suddenly all the idiosyncrasies snapped into focus and were within my power to raitonalize. I began researching DFM, and discovered that our servers were almost a perfect example of what *not* to do: small milled interior radii in deep channels; holes in sheet metal too close to bend lines; extraneous elements that increased machining operations. In the end, I would reduce the manufacturing cost of our chassis components by rouhgly 25%.

<img src="{{'/assets/images/chassisFusion.png' | relative_url}}" alt="View of the design window of Fusion for the file I made to design all sheet metal components of the chassis together" width="100%" style="border: 1px solid #303030;">
<p style="text-align: center; font-size: 0.9rem;">The Fusion file in which I redesigned the entire server chassis.</p>

#### Thermal R&D
Simultaneous to my chassis redesigns, I began researching something far more complicated. Inherent to the high security design of our server blades is an imposing heat transfer problem: the cpu is at least two thermal interfaces and four inches of metal away from the outside air. At TDP, the cpu would just barely remain below its maximum operating temperature. And then we tried sourcing a more powerful motherboard. 

There was definitely no way to get 25% more heat flow without a significant redesign, but the investigation would prove revelatory. Some simple math suggested that the temperature difference between the cpu and the outside surface, given the conductances of the thermal pads we were using, should have been about 17&deg;C. We were getting more like 45. Somehow, our thermal interfaces were conducting at 10% of their nominal capacity.

Weirder still, the test blade I built to experiment on and to help identify the source of this thermal contact problem was somehow achieving much better cooling than any production blade. Unfortunately, this was not a puzzle I could solve before I was fired.

#### Fired?
I don't understand it either. The full story would require a lot of seemingly irrelevant detail (the immediate context was sourcing stickers) and more than a little extrapolation: I was never told exactly why I was being let go, just that it was due to "general feedback." Feedback apparently not provided by the only superior I had (beyond the CEO), the Hardware Team Lead -- he didn't know I was fired until I called him.

It turns out I wasn't the first employee dropped by the CEO without so much as a warning. Apparently it happened to the mechanical engineer two before me. That's why my official story is that my reason for termination is "personality conflict with the CEO." If you want more detail, I guess you'll have to interview me.