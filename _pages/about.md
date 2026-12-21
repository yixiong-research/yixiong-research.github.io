---
layout: academic
title: null
permalink: /
home: true
redirect_from:
  - /about/
  - /about.html
---

<header class="profile">
  <div>
    <h1>{{ site.name | escape }}</h1>
    <p>PhD student in {% include named-link.html name='Computational Science and Engineering' %}<br>
      {% include named-link.html name='McMaster University' %}</p>
    <div class="contact">
      <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a>
      <span>{{ site.author.location | escape }}</span>
    </div>
  </div>
  {% include lakeshore.svg %}
</header>

<div class="bio">
  <p>At McMaster, I work with my advisor, {% include named-link.html name='Dr. Elkafi Hassini' %}, on optimization under uncertainty and machine learning. I apply these methods to sustainable logistics, renewable energy, and telecommunications.</p>
  <p>I am particularly interested in working with companies, government agencies, and nonprofits to solve real-world operational problems.</p>
  <p>Before joining McMaster, I earned an MSc in Management Science and Engineering (2025) and a BEng in Safety Engineering (2022) at Zhongnan University of Economics and Law in Wuhan, China.</p>
</div>
