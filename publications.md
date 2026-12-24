---
title: Publications
permalink: /publications/
description: "Journal articles and conference papers by Hsuan-Ting Lai on near-Earth asteroid dynamics and brightest cluster galaxies."
---

# 📚 Publications

Journal articles and conference papers are listed below by year.

{% assign by_year = site.publications | sort: "title" | group_by: "year" | sort: "name" | reverse %}
{% for year in by_year %}
<section class="home-section">
  <h2>{{ year.name }}</h2>
  <div class="presentation-year-grid">
    {% for pub in year.items %}
    <article class="presentation-card citation-entry-card">
      <h3><a href="{{ pub.url | relative_url }}">{{ pub.title }}</a></h3>
      <p class="presentation-authors">{% include authors.html authors=pub.authors %} ({{ pub.year }}).</p>
      <p class="presentation-meta"><em>{{ pub.venue }}</em></p>
      <p class="presentation-location inline-actions">
        <a href="{{ pub.url | relative_url }}">Details</a>
        {% if pub.doi %}<a href="https://doi.org/{{ pub.doi }}">DOI</a>{% endif %}
        {% if pub.pdf %}<a href="{{ pub.pdf }}">PDF</a>{% endif %}
      </p>
    </article>
    {% endfor %}
  </div>
</section>
{% endfor %}
