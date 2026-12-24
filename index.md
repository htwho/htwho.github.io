---
title: Home
permalink: /
description: "Hsuan-Ting Lai, Ph.D. student in Geophysics at National Central University, Taiwan: borehole temperature monitoring of active faults and the dynamics of small Solar System bodies."
---

<section class="hero hero-panel">
  <p class="eyebrow">Academic Homepage</p>
  <h1 class="hero-title">{{ site.title }}</h1>
  <p class="meta">Ph.D. Student in Geophysics | National Central University | Taiwan</p>
  <p class="hero-subtitle">
    I am a Ph.D. student at the Graduate Institute of Geophysics, National Central University. My current
    research focuses on borehole temperature monitoring using distributed temperature sensing, and the thermal
    structure of active faults. I also work on planetary science topics, especially the dynamics and
    long-term evolution of small bodies in the Solar System.
  </p>
</section>

## 🔍 Research Interests

<div class="citation-blocks two-column-cards">
  <article class="citation-card">
    <p class="citation-year">Geophysics</p>
    <ul class="card-list">
      <li>Borehole temperature monitoring with distributed temperature sensing (DTS)</li>
      <li>Thermal properties and structure of active faults</li>
    </ul>
  </article>
  <article class="citation-card">
    <p class="citation-year">Planetary Science</p>
    <ul class="card-list">
      <li>Small-body dynamics and long-term orbital evolution in the Solar System</li>
      <li>Planetary science data analysis</li>
    </ul>
  </article>
</div>

## 📰 News

{% comment %}Generated from the four most recent entries in _data/presentations.yml.{% endcomment %}
{% assign recent = site.data.presentations | sort: "date" | reverse %}
<div class="citation-blocks">
  <article class="citation-card">
    <ul class="news-list">
      {% for p in recent limit: 4 %}
      <li>
        <span class="news-date">{{ p.date | date: "%b %Y" }}</span>
        <span>{{ p.type }} at <strong>{{ p.short }}</strong>: <em>{{ p.title }}</em></span>
      </li>
      {% endfor %}
    </ul>
    <p class="citation-text news-more"><a href="{{ '/presentations/' | relative_url }}">All presentations →</a></p>
  </article>
</div>

## 🔬 Selected Projects

{% assign featured = "midas-fault-thermal-monitoring|themis-family-migration" | split: "|" %}
<div class="citation-blocks two-column-cards">
  {% for slug in featured %}
  {% assign project_url = "/projects/" | append: slug | append: "/" %}
  {% assign project = site.projects | where: "url", project_url | first %}
  {% if project %}
  <article class="citation-card">
    <p class="citation-year">{{ project.period }}</p>
    <h3><a href="{{ project.url | relative_url }}">{{ project.title }}</a></h3>
    <p class="citation-text">{{ project.description }}</p>
  </article>
  {% endif %}
  {% endfor %}
</div>

## Explore More

<div class="citation-blocks two-column-cards">
  <article class="citation-card compact-card">
    <p class="citation-year">About &amp; CV</p>
    <p class="citation-text">
      Background, education, work experience, and honors.
    </p>
    <p class="citation-text"><a href="{{ '/cv/' | relative_url }}">View profile</a></p>
  </article>
  <article class="citation-card compact-card">
    <p class="citation-year">Publications</p>
    <p class="citation-text">
      Journal articles and conference papers on asteroid dynamics and galaxy evolution.
    </p>
    <p class="citation-text"><a href="{{ '/publications/' | relative_url }}">View publications</a></p>
  </article>
  <article class="citation-card compact-card">
    <p class="citation-year">Projects</p>
    <p class="citation-text">
      Research projects across geophysics, applied geology, planetary science, and observational studies.
    </p>
    <p class="citation-text"><a href="{{ '/projects/' | relative_url }}">View projects</a></p>
  </article>
  <article class="citation-card compact-card">
    <p class="citation-year">Contact</p>
    <p class="citation-text">
      Email, institutional address, office information, and map location.
    </p>
    <p class="citation-text"><a href="{{ '/contact/' | relative_url }}">Get in touch</a></p>
  </article>
</div>
