---
layout: default
title: Publications
---

{% assign show_desc = true %}

{% assign pub_mode = "papers" %}{% include pub-list.html %}

{% assign n_progress = 0 %}{% for p in site.data.publications %}{% if p.status and p.status != "" %}{% assign n_progress = n_progress | plus: 1 %}{% endif %}{% endfor %}
{% if n_progress > 0 %}
## In progress

{% assign pub_mode = "progress" %}{% include pub-list.html %}
{% endif %}
