---
layout: academic
title: "Awards"
permalink: /awards/
---

<div class="academic-records">
  {% assign awards = site.data.profile.awards | where: 'featured', true %}
  {% for award in awards %}
    <article class="academic-record">
      <div class="academic-record__date">{{ award.date | escape }}</div>
      <div>
        <h2>{% if award.url %}<a href="{{ award.url | escape }}">{{ award.name | escape }}</a>{% else %}{{ award.name | escape }}{% endif %}</h2>
        {% if award.detail %}<p>{{ award.detail | escape }}</p>{% endif %}
      </div>
    </article>
  {% endfor %}
</div>
