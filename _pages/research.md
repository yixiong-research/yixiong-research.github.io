---
layout: academic
title: Research
permalink: /research/
---

<section class="research-section" aria-labelledby="working-papers">
    <h2 id="working-papers">Working Papers &amp; Work in Progress</h2>
    {% for paper in site.data.profile.working_papers %}
      {% include research-paper.html paper=paper %}
    {% endfor %}
</section>

<section class="research-section" aria-labelledby="publications">
    <h2 id="publications">Published Papers</h2>
    {% for paper in site.data.profile.publications %}
      {% include research-paper.html paper=paper %}
    {% endfor %}
</section>
