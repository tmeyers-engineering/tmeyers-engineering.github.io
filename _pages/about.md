---
permalink: /
title: ""
author_profile: true
---

<div class="hero-section">

<h1>
Engineering through design and fabrication
</h1>

<p class="hero-text">

I'm Thomas Meyers, a Mechanical Engineering student at the University of Waterloo.

I enjoy turning engineering analysis into practical, hands-on projects through CAD, simulation, manufacturing, and testing.

</p>

<a class="resume-button"
href="/files/Thomas_Meyers_Resume.pdf">

View Resume

</a>

</div>

<h2>Featured Projects</h2>

<div class="project-grid">

{% assign projects = site.portfolio %}

{% for post in projects %}

{% unless post.featured %}

{% include project-card.html %}

{% endunless %}

{% endfor %}

</div>

<hr>

<h2>Design. Analyse. Build.</h2>

<div class="skills-grid">

<div class="skill-block">

<h3>CAD & Design</h3>

SOLIDWORKS • Inventor • AutoCAD • GD&T

</div>

<div class="skill-block">

<h3>Simulation</h3>

ANSYS • MATLAB • Simulink • FEA

</div>

<div class="skill-block">

<h3>Manufacturing</h3>

Welding • CNC • PCB Assembly

</div>

<div class="skill-block">

<h3>Programming</h3>

MATLAB • Python • C++

</div>

</div>