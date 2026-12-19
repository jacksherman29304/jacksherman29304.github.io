---
layout: page
title: Autonomous Surgical Manipulation
description: ARISE Lab Summer Internship
img: assets/img/AMBF_third_person.png
importance: 1
category: work
related_publications: false
---


### Aims
- Develop a framework for autonomous object manipulation and control for RAMIS
- Design for use on the daVinci Research Kit (dVRK)
- Validate framework with peg transfer, a standardised surgical activity
- Design with future integration of tactile-sensing and use on tissue in mind

### What is Peg Transfer? 
- A standardised laparoscopic training exercise
- Used to evaluate surgical dexterity and coordination
- Involves transferring small blocks from one tool-hand to the other and placing them on different pegs

### What is RAMIS? 
- Minimally invasive surgery (MIS) uses small incisions to access the surgical site
- This approach can reduce patient recovery time, complications, and pain
- Robot-assisted MIS (RAMIS) enhances precision, dexterity, and repeatability
- Accurate, dexterous, and adaptive manipulation is key to effective RAMIS
- The daVinci Research Kit (dVRK) is a pivotal RAMIS research platform

### System Architecture
This ROS2 (Jazzy) framework was developed primarily with Python, with some C++ interfaces, comprising of a state-machine task control scheme run via cartesian and joint-state control of the dVRK patient-side manipulators, in partnership with a perception model. Currently, block detection operates using simulation ground-truths, however, I also designed and validated a pointcloud-based perception model, utilising onboard RGB-D cameras. This system was deliberately designed modularly for future integration of these improvements.

<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/project1/Architecture.png" title="example image" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Figure 1.1 - Surgical Peg Tranfser System Architecture [(Github)](https://github.com/jacksherman29304/dvrk_ctrl_ws)
</div>

### Target Hardware

<div class="row">
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid path="assets/project1/Translation.png" title="Left image" class="img-fluid rounded z-depth-1" %}
        <div class="caption">Figure 1.2 - Peg Transfer Simulation (Left) Translated to Reallife Peg Transfer (Right).</div>
    </div>
    <div class="col-sm-6 mt-3 mt-md-0">
        {% include figure.liquid path="assets/project1/Labelled_dVRK2.png.jpg" title="Right image" class="img-fluid rounded z-depth-1" %}
        <div class="caption">Figure 1.3 - daVinci Research Kit Hardware.</div>
    </div>
</div>

WIP, need to add the rest

{% raw %}

```html
<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/6.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm-4 mt-3 mt-md-0">
    {% include figure.liquid path="assets/img/11.jpg" title="example image" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
```

{% endraw %}
