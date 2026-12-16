---
layout: default
title: Research
wide: true
---

{% comment %}
Projects live in _research/, one file each (see _research/_TEMPLATE.md.txt).
Within each section they are sorted newest first by their `started` date.
{% endcomment %}

### Working papers

{% assign papers = site.research | where: "section", "working" | sort: "started" | reverse %}
{% for paper in papers %}{% include paper.html paper=paper %}
{% endfor %}

### Older papers

{% assign papers = site.research | where: "section", "older" | sort: "started" | reverse %}
{% for paper in papers %}{% include paper.html paper=paper %}
{% endfor %}
