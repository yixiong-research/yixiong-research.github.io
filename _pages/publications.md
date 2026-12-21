---
layout: academic
title: "Publications"
heading: "Published Papers"
permalink: /publications/
---

<div class="research-section">
  {% for paper in site.data.profile.publications %}
    {% include research-paper.html paper=paper %}
  {% endfor %}
</div>
