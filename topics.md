---
title: Written Works by Topic
description: Browse recovered sermons, poetry, and primary sources by theological and historical topic.
layout: page
permalink: /topics/
---

# Written Works by Topic

{% assign topics = '' | split: ',' %}
{% for work in site.resources %}
  {% if work.topics %}{% assign topics = topics | concat: work.topics %}{% endif %}
{% endfor %}
{% assign topics = topics | uniq | sort_natural %}
<nav class="library-jump" aria-label="Topics">
{% for topic in topics %}
  <a href="#{{ topic | slugify }}">{{ topic | escape }}</a>
{% endfor %}
</nav>

{% assign sorted_works = site.resources | sort_natural: "title" %}
{% for topic in topics %}
<h2 id="{{ topic | slugify }}">{{ topic | escape }}</h2>
<ul>
  {% assign works = sorted_works | where_exp: "work", "work.topics contains topic" %}
  {% for work in works %}
    <li><a href="{{ work.url | relative_url }}">{{ work.title | escape }}</a>{% if work.author %} <span>({{ work.author | escape }})</span>{% endif %}</li>
  {% endfor %}
</ul>
{% endfor %}
