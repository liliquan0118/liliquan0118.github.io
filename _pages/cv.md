---
layout: site
title: "CV"
permalink: /cv/
excerpt: "Curriculum vitae of Lili Quan."
redirect_from:
  - /resume
---
{%- assign profile = site.data.profile -%}

<header class="pagehead">
  <h1>Curriculum Vitae</h1>
  <p class="lede">{{ profile.role }} · {{ profile.affiliation }}</p>
  <ul class="links">
    <li><a class="link link--primary" href="{{ profile.cv_pdf | relative_url }}">{% include site/icon.html name="download" %}Download CV (PDF, in Chinese)</a></li>
  </ul>
</header>

<section class="block" aria-labelledby="experience">
  <h2 class="block__title" id="experience">Experience</h2>
  <div class="block__body">
    {% include site/timeline.html items=profile.experience %}
  </div>
</section>

<section class="block" aria-labelledby="education">
  <h2 class="block__title" id="education">Education</h2>
  <div class="block__body">
    {% include site/timeline.html items=profile.education %}
  </div>
</section>

<section class="block" aria-labelledby="research">
  <h2 class="block__title" id="research">Research Interests</h2>
  <div class="block__body">
    {% include site/interests.html %}
  </div>
</section>

<section class="block" aria-labelledby="awards">
  <h2 class="block__title" id="awards">Awards</h2>
  <div class="block__body">
    {% include site/timeline.html items=profile.awards %}
  </div>
</section>

<section class="block" aria-labelledby="service">
  <h2 class="block__title" id="service">Academic Service</h2>
  <div class="block__body">
    {% include site/service.html %}
  </div>
</section>
