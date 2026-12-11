---
layout: about
title: about
permalink: /
subtitle: PhD Candidate | Missouri University of Science and Technology

selected_papers: true
social: false

announcements:
  enabled: false

latest_posts:
  enabled: false
---

{% assign photo_paths = site.static_files | map: "path" %}
{% assign profile_photo = "/assets/img/SIAM individual.JPG" %}
{% if photo_paths contains profile_photo %}
<figure style="float:right; width:min(36%, 240px); margin:0 0 1rem 1.25rem;">
  <a href="{{ profile_photo | relative_url | replace: " ", "%20" }}"><img src="{{ profile_photo | relative_url | replace: " ", "%20" }}" alt="Jack Coleman in a suit at Jackson State University" style="display:block; width:100%; height:auto; border-radius:0.35rem;"></a>
</figure>
{% endif %}

I am a PhD candidate in the Department of Mathematics and Statistics at Missouri University of Science and Technology (Missouri S&T).

My research interests lie in numerical analysis, scientific computing, and dynamical systems. In particular, I am interested in the development and analysis of stable and efficient numerical schemes for differential equations, long-time statistical properties of numerical solutions, and computational fluid dynamics.

I teach MATH 3304: Elementary Differential Equations at Missouri S&T.

**Email:** [jlcc7w@mst.edu](mailto:jlcc7w@mst.edu)  
**LinkedIn:** [Jack Coleman](https://www.linkedin.com/in/jack-coleman-a9184232a/)  
**YouTube:** [Jack Coleman MST](https://www.youtube.com/@JackColemanMST)  
**Office:** Room 303, Rolla Building  
Department of Mathematics and Statistics  
Missouri University of Science and Technology  
400 W. 12th Street  
Rolla, MO 65409, USA

<div style="clear:both;"></div>

## Beyond Mathematics

Outside of mathematics, golf has been a major part of my life. I played collegiate golf for four years at Davis & Elkins College and for two years at Missouri S&T. I also served as an assistant coach for the Missouri S&T men's golf program during the 2025–2026 academic year.

{% assign gallery = "Team Photos.JPG|Missouri S&T men's golf — 2025 GLVC champions;Award Individula.JPG|Golf recognition at Missouri S&T;Golf adam photo 1.JPG|Coaching on the golf course;Golf adam photo 2.JPG|Working with a golfer at Missouri S&T;Celebration of nations.JPG|Celebration of Nations — representing England;Me NY.jpg|New York City" | split: ";" %}
{% assign gallery_count = 0 %}
{% for entry in gallery %}
  {% assign parts = entry | split: "|" %}
  {% assign photo_path = parts[0] | prepend: "/assets/img/" %}
  {% if photo_paths contains photo_path %}{% assign gallery_count = gallery_count | plus: 1 %}{% endif %}
{% endfor %}
{% if gallery_count > 0 %}
<div style="display:grid; grid-template-columns:repeat(auto-fit,minmax(min(100%,220px),1fr)); gap:1rem; align-items:start; margin:1rem 0;">
{% for entry in gallery %}
  {% assign parts = entry | split: "|" %}
  {% assign photo_path = parts[0] | prepend: "/assets/img/" %}
  {% if photo_paths contains photo_path %}
  <figure style="margin:0;">
    <a href="{{ photo_path | relative_url | replace: " ", "%20" }}"><img src="{{ photo_path | relative_url | replace: " ", "%20" }}" alt="{{ parts[1] | escape }}" loading="lazy" style="display:block; width:100%; height:auto; border-radius:0.35rem;"></a>
    <figcaption style="font-size:0.9em; margin-top:0.35rem;">{{ parts[1] | escape }}</figcaption>
  </figure>
  {% endif %}
{% endfor %}
</div>
{% endif %}
