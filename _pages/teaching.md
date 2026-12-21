---
layout: academic
title: "Teaching & Industry"
permalink: /teaching/
---

<section class="experience-section" aria-labelledby="industry">
  <h2 id="industry">Industry</h2>
  {% assign internships = site.data.profile.experience | where: 'internship', true %}
  {% for job in internships %}
    <article class="academic-record">
      <div class="academic-record__date">{{ job.dates | escape }}</div>
      <div>
        <h3>{% include named-link.html name=job.organization %} <span class="role">{{ job.role | escape }}</span></h3>
        <p>{% if job.partner %}{% include named-link.html name=job.partner %} {% endif %}{{ job.summary | escape }}</p>
      </div>
    </article>
  {% endfor %}
</section>

<section class="experience-section" aria-labelledby="teaching">
  <h2 id="teaching">Teaching</h2>
  <p>Teaching Assistant at {% include named-link.html name='McMaster University' %} since September 2025</p>
  {% assign teaching_terms = site.data.profile.teaching | group_by: 'term' %}
  {% for term in teaching_terms %}
    <section class="academic-record">
      <h3 class="academic-record__date">{{ term.name | escape }}</h3>
      <ul>
        {% for item in term.items %}
          <li>{{ item.course | escape }}{% if item.level != '' %} <span class="level">({{ item.level | escape }})</span>{% endif %}</li>
        {% endfor %}
      </ul>
    </section>
  {% endfor %}
</section>
