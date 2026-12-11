---
layout: default
title: CV
---

{% assign me = site.data.profile %}{% if me.cv_pdf and me.cv_pdf != "" %}<p class="cv-download">{% assign raw = me.cv_pdf %}{% include fix-path.html %}<a class="button" href="{{ src }}">Download my CV (PDF)</a></p>{% endif %}

## Education

{% assign rows = site.data.cv.education %}{% include cv-rows.html %}

## Research experience

{% assign rows = site.data.cv.experience %}{% include cv-rows.html %}

## Publications

{% assign pub_mode = "papers" %}{% include pub-list.html %}

## Talks

{% include talks.html %}

## Teaching experience

{% assign groups = site.data.teaching.teaching %}{% include teaching-list.html %}

## Mentoring

{% assign groups = site.data.teaching.mentoring %}{% include teaching-list.html %}

## Awards and grants

{% include awards.html %}

## Skills

{% assign rows = site.data.cv.skills %}{% include cv-rows.html %}
