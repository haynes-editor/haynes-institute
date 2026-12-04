---
title: Written Works by Author
description: Browse the Haynes Institute's collection of sermons, poems, and historical sources by author.
layout: page
permalink: /authors/
---

# Written Works by Author

{% assign authors = site.resources | group_by: "author" | sort_natural: "name" %}
<nav class="library-jump" aria-label="Authors">
{% for author in authors %}
  {% unless author.name == empty %}<a href="#{{ author.name | slugify }}">{{ author.name | escape }}</a>{% endunless %}
{% endfor %}
</nav>

{% for author in authors %}
{% unless author.name == empty %}
<h2 id="{{ author.name | slugify }}">{{ author.name | escape }}</h2>
{% assign profile = site.data.library_authors[author.name] %}
{% if profile %}<p><a href="{{ profile | relative_url }}">Biography of {{ author.name | escape }}</a></p>{% endif %}
<ul>
  {% assign works = author.items | sort_natural: "title" %}
  {% for work in works %}
    <li><a href="{{ work.url | relative_url }}">{{ work.title | escape }}</a>{% if work.date_text %} <span>({{ work.date_text | escape }})</span>{% endif %}</li>
  {% endfor %}
</ul>
{% endunless %}
{% endfor %}
