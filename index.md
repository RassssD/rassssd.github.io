---
layout: default
---

<div class="hero">
  <div class="hero-text">
    <p>Hi! I am a second-year MRes/PhD student in Economics at the London School of Economics.</p>
    <p>I work on public economics and political economy, with a focus on how policies are designed and implemented.</p>
    <p>I am advised by <a href="https://katesmith.me/">Kate Smith</a>.</p>
  </div>
  <img src="/images/RasmusDuret_Portrait_2025.jpg" alt="Rasmus Duret" class="hero-photo">
</div>

{% comment %} Generated from the working papers in _research/, newest first. {% endcomment %}
{% assign current = site.research | where: "section", "working" | sort: "started" | reverse %}
<div class="current-work">
  <h3>Current work</h3>
  <ul>
    {% for p in current %}
    <li><a href="/pages/research.html#{{ p.slug }}">{{ p.title }}</a>{% if p.coauthors %}<div class="current-work-authors">with {{ p.coauthors }}</div>{% endif %}</li>
    {% endfor %}
  </ul>
  <a href="/pages/research.html" class="current-work-more">All research &rarr;</a>
</div>
