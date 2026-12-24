---
title: Presentations
permalink: /presentations/
description: "Conference talks and posters by Hsuan-Ting Lai on fault-zone thermal monitoring, asteroid dynamics and cometary science."
---

# 📜 Presentations

Conference papers, oral presentations, and posters are listed below by year.

{% comment %}The list lives in _data/presentations.yml.{% endcomment %}
{% assign by_year = site.data.presentations | sort: "date" | reverse | group_by_exp: "p", "p.date | date: '%Y'" %}
{% for year in by_year %}
<section class="home-section">
  <h2>{{ year.name }}</h2>
  <div class="presentation-year-grid">
    {% for p in year.items %}
    <article class="presentation-card">
      <h3>{{ p.title }}</h3>
      <p class="presentation-authors">{% include authors.html authors=p.authors %} ({{ year.name }}).</p>
      <p class="presentation-meta"><em>{{ p.type }} at {{ p.event }}</em></p>
      <p class="presentation-location">{{ p.dates }}, {{ p.location }}{% if p.links %} <span class="inline-actions">{% for link in p.links %}<a href="{{ link.url }}">{{ link.label }}</a>{% endfor %}</span>{% endif %}</p>
    </article>
    {% endfor %}
  </div>
</section>
{% endfor %}
