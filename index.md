---
layout: default
---

<div class="hero">
  <div class="hero-text">
    <p>Hi! I am a second-year MRes/PhD student in Economics at the London School of Economics.</p>
    <p>I work on public economics and political economy, with a focus on how policies are designed and implemented. I am advised by Kate Smith.</p>
  </div>
  <img src="/images/RasmusDuret_Portrait_2025.jpg" alt="Rasmus Duret" class="hero-photo">
</div>

{% comment %} Generated from the working papers in _research/, newest first. {% endcomment %}
{% assign current = site.research | where: "section", "working" | sort: "started" | reverse %}
<div class="current-work">
  <h3>Current work</h3>
  <ul>
    {% for p in current %}{% assign coauthors = p.authors | remove_first: "Rasmus Duret, " | remove_first: "Rasmus Duret" | strip %}
    <li><a href="/pages/research.html#{{ p.slug }}">{{ p.title }}</a>{% if coauthors != "" %} <span class="current-work-authors">({{ coauthors }})</span>{% endif %}</li>
    {% endfor %}
  </ul>
  <a href="/pages/research.html" class="current-work-more">All research &rarr;</a>
</div>
