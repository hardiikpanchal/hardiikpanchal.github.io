---
layout: single
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

A list of all pages and projects available on this site. An [XML version]({{ base_path }}/sitemap.xml) is also available.

## Pages
{% for p in site.pages %}
  {% if p.title and p.title != "" and p.sitemap != false %}
- [{{ p.title }}]({{ base_path }}{{ p.url }})
  {% endif %}
{% endfor %}
- [About Me]({{ base_path }}/)

## Projects
{% assign sorted_projects = site.portfolio | sort: "order" %}
{% for project in sorted_projects %}
- [{{ project.title }}]({{ base_path }}{{ project.url }})
{% endfor %}
