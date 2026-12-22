---
layout: academic
title: "Talks and presentations"
permalink: /talks/
---

<div class="academic-records">
  {% for talk in site.data.profile.talks %}
    <article class="academic-record" id="{{ talk.id | default: talk.title | slugify }}">
      <div class="academic-record__date">{{ talk.date | escape }}</div>
      <div>
        <h2>{{ talk.title | escape }}</h2>
        <p>{{ talk.event | escape }}{% if talk.event_type %} {{ talk.event_type | escape }}{% endif %} · {{ talk.location | escape }}</p>
      </div>
    </article>
  {% endfor %}
</div>
