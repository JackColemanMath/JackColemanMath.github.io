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
{% assign photo_paths = site.static_files | map: "path" %}
{% assign cv_months = "Jan,Feb,Mar,Apr,May,Jun,Jul,Aug,Sep,Oct,Nov,Dec" | split: "," %}

<style>
.cv .cv-entry {
  display: grid;
  grid-template-columns: max-content minmax(0, 1fr);
  column-gap: 1.25rem;
  align-items: start;
  margin-bottom: 1rem;
}
.cv .cv-entry-date {
  white-space: nowrap;
  min-width: 0;
}
.cv .cv-entry-body {
  min-width: 0;
  overflow-wrap: anywhere;
}
@media (max-width: 767px) {
  .cv .cv-entry {
    grid-template-columns: minmax(0, 1fr);
    row-gap: 0.25rem;
  }
}
</style>

<div class="cv">
<div class="card mt-3 p-3" markdown="1">

**{{ cv.name }}**  
PhD Candidate, Applied & Computational Mathematics  
{{ cv.location }}  
[{{ cv.email }}](mailto:{{ cv.email }}) · [LinkedIn](https://www.linkedin.com/in/jack-coleman-a9184232a/) · [YouTube](https://www.youtube.com/@JackColemanMST)

</div>

<div class="card mt-3 p-3" markdown="1">

## Education

{% for item in cv.sections.Education %}
<div class="cv-entry">
<div class="cv-entry-date text-muted">{% assign cv_date = item.start_date | append: "" %}{% if cv_date.size >= 7 %}{% assign cv_month_index = cv_date | slice: 5, 2 | minus: 1 %}{{ cv_months[cv_month_index] }} {{ cv_date | slice: 0, 4 }}{% else %}{{ cv_date }}{% endif %} – {% if item.end_date == "present" %}Present{% else %}{% assign cv_date = item.end_date | append: "" %}{% if cv_date.size >= 7 %}{% assign cv_month_index = cv_date | slice: 5, 2 | minus: 1 %}{{ cv_months[cv_month_index] }} {{ cv_date | slice: 0, 4 }}{% else %}{{ cv_date }}{% endif %}{% endif %}</div>
<div class="cv-entry-body" markdown="1">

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
<div class="cv-entry">
<div class="cv-entry-date text-muted">{% assign cv_date = item.start_date | append: "" %}{% if cv_date.size >= 7 %}{% assign cv_month_index = cv_date | slice: 5, 2 | minus: 1 %}{{ cv_months[cv_month_index] }} {{ cv_date | slice: 0, 4 }}{% else %}{{ cv_date }}{% endif %} – {% if item.end_date == "present" %}Present{% else %}{% assign cv_date = item.end_date | append: "" %}{% if cv_date.size >= 7 %}{% assign cv_month_index = cv_date | slice: 5, 2 | minus: 1 %}{{ cv_months[cv_month_index] }} {{ cv_date | slice: 0, 4 }}{% else %}{{ cv_date }}{% endif %}{% endif %}</div>
<div class="cv-entry-body" markdown="1">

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
<div class="cv-entry">
<div class="cv-entry-date text-muted">{% assign cv_date = item.date | append: "" %}{% if cv_date.size >= 7 %}{% assign cv_month_index = cv_date | slice: 5, 2 | minus: 1 %}{{ cv_months[cv_month_index] }} {{ cv_date | slice: 0, 4 }}{% else %}{{ cv_date }}{% endif %}</div>
<div class="cv-entry-body" markdown="1">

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
<div class="cv-entry">
<div class="cv-entry-date text-muted">{% assign cv_date = item.date | append: "" %}{% if cv_date.size >= 7 %}{% assign cv_month_index = cv_date | slice: 5, 2 | minus: 1 %}{{ cv_months[cv_month_index] }} {{ cv_date | slice: 0, 4 }}{% else %}{{ cv_date }}{% endif %}</div>
<div class="cv-entry-body" markdown="1">

**{{ item.name }}**  
{{ item.summary }}{% for photo in item.photos %}{% assign photo_path = photo.file | prepend: "/assets/img/" %}{% if photo_paths contains photo_path %} · <a href="{{ photo_path | relative_url | replace: " ", "%20" }}">{{ photo.label | escape }}</a>{% endif %}{% endfor %}

</div>
</div>
{% endfor %}
</div>

<div class="card mt-3 p-3" markdown="1">

## Awards

{% for item in cv.sections.Awards %}
<div class="cv-entry">
<div class="cv-entry-date text-muted">{% assign cv_date = item.date | append: "" %}{% if cv_date.size >= 7 %}{% assign cv_month_index = cv_date | slice: 5, 2 | minus: 1 %}{{ cv_months[cv_month_index] }} {{ cv_date | slice: 0, 4 }}{% else %}{{ cv_date }}{% endif %}</div>
<div class="cv-entry-body" markdown="1">

**{{ item.name }}**{% if item.summary %}  
{{ item.summary }}{% endif %}{% for photo in item.photos %}{% assign photo_path = photo.file | prepend: "/assets/img/" %}{% if photo_paths contains photo_path %} · <a href="{{ photo_path | relative_url | replace: " ", "%20" }}">{{ photo.label | escape }}</a>{% endif %}{% endfor %}

</div>
</div>
{% endfor %}
</div>

<div class="card mt-3 p-3" markdown="1">

## Certificates

{% for item in cv.sections.Certificates %}
<div class="cv-entry">
<div class="cv-entry-date text-muted">{% assign cv_date = item.date | append: "" %}{% if cv_date.size >= 7 %}{% assign cv_month_index = cv_date | slice: 5, 2 | minus: 1 %}{{ cv_months[cv_month_index] }} {{ cv_date | slice: 0, 4 }}{% else %}{{ cv_date }}{% endif %}</div>
<div class="cv-entry-body" markdown="1">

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
