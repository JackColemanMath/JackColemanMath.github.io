---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 2
description: Academic curriculum vitae.
toc:
  sidebar: left
---

{% assign cv = site.data.cv.cv %}

<div class="cv">
<div class="card mt-3 p-3" markdown="1">

**{{ cv.name }}**  
PhD Candidate, Applied & Computational Mathematics  
{{ cv.location }}  
[{{ cv.email }}](mailto:{{ cv.email }}) · [LinkedIn](https://www.linkedin.com/in/jack-coleman-a9184232a/)

</div>

<div class="card mt-3 p-3" markdown="1">

## Education

{% for item in cv.sections.Education %}
<div class="row mb-3">
<div class="col-md-3 text-muted">{% assign start_display = item.start_date | append: "-01" %}{{ start_display | date: "%b %Y" }} – {% if item.end_date == "present" %}Present{% else %}{% assign end_display = item.end_date | append: "-01" %}{{ end_display | date: "%b %Y" }}{% endif %}</div>
<div class="col-md-9" markdown="1">

**{{ item.degree }} — {{ item.area }}**  
{{ item.institution }}  
{{ item.location }}

{% for highlight in item.highlights %}
- {{ highlight }}
{% endfor %}

</div>
</div>
{% endfor %}
</div>

<div class="card mt-3 p-3" markdown="1">

## Experience

{% for item in cv.sections.Experience %}
<div class="row mb-3">
<div class="col-md-3 text-muted">{% assign start_display = item.start_date | append: "-01" %}{{ start_display | date: "%b %Y" }} – {% if item.end_date == "present" %}Present{% else %}{% assign end_display = item.end_date | append: "-01" %}{{ end_display | date: "%b %Y" }}{% endif %}</div>
<div class="col-md-9" markdown="1">

**{{ item.position }}**  
{{ item.company }}  
{{ item.location }}

{% for highlight in item.highlights %}
- {{ highlight }}
{% endfor %}

</div>
</div>
{% endfor %}
</div>

<div class="card mt-3 p-3" markdown="1">

## Publications

{% for item in cv.sections.Publications %}
<div class="row mb-3">
<div class="col-md-3 text-muted">{{ item.date }}</div>
<div class="col-md-9" markdown="1">

**[{{ item.title }}]({{ item.url }})**  
{{ item.authors | join: ", " }}  
*{{ item.journal }}*, {{ item.summary }}

</div>
</div>
{% endfor %}
</div>

<div class="card mt-3 p-3" markdown="1">

## Presentations

{% for item in cv.sections.Presentations %}
<div class="row mb-3">
<div class="col-md-3 text-muted">{% assign date_display = item.date | append: "" %}{% if date_display.size == 7 %}{% assign date_display = date_display | append: "-01" %}{% endif %}{{ date_display | date: "%B %Y" }}</div>
<div class="col-md-9" markdown="1">

**{{ item.name }}**  
{{ item.summary }}

</div>
</div>
{% endfor %}
</div>

<div class="card mt-3 p-3" markdown="1">

## Awards

{% for item in cv.sections.Awards %}
<div class="row mb-3">
<div class="col-md-3 text-muted">{{ item.date }}</div>
<div class="col-md-9" markdown="1">

**{{ item.name }}**{% if item.summary %}  
{{ item.summary }}{% endif %}

</div>
</div>
{% endfor %}
</div>

<div class="card mt-3 p-3" markdown="1">

## Certificates

{% for item in cv.sections.Certificates %}
<div class="row mb-3">
<div class="col-md-3 text-muted">{% assign date_display = item.date | append: "" %}{% if date_display.size == 7 %}{% assign date_display = date_display | append: "-01" %}{% endif %}{{ date_display | date: "%B %Y" }}</div>
<div class="col-md-9" markdown="1">

**{{ item.name }}**  
{{ item.issuer }}

</div>
</div>
{% endfor %}
</div>

<div class="card mt-3 p-3" markdown="1">

## Skills

{% for item in cv.sections.Skills %}
**{{ item.label }}:** {{ item.details }}

{% endfor %}
</div>
</div>
