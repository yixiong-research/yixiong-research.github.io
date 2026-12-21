---
layout: academic
title: "Working papers"
heading: "Working Papers & Work in Progress"
permalink: /working-papers/
---

<div class="research-section">
  {% for paper in site.data.profile.working_papers %}
    {% include research-paper.html paper=paper %}
  {% endfor %}
</div>
