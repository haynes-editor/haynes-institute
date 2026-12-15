---
title: Written Library
description: Browse historical sermons, Christian poetry, addresses, and other sources in Black American Reformed history by author and topic.
layout: page
page_class: wide-page library-catalog
---

# Written Library

<nav class="library-jump" aria-label="Browse the written library">
  <a href="{{ '/authors/' | relative_url }}">Authors</a>
  <a href="{{ '/topics/' | relative_url }}">Topics</a>
  <a href="{{ '/books/' | relative_url }}">Books</a>
  <a href="{{ '/reformed-history-timeline/' | relative_url }}">Timeline</a>
</nav>

<p><a href="{{ '/guides/lowcountry-reformed-episcopalians/' | relative_url }}">Guide to the Lowcountry Reformed Episcopalians</a></p>

<ul class="catalog-list" aria-label="Written works">
  {% assign resources = site.resources | sort: "title" %}
  {% for resource in resources %}
    {% assign resource_link = resource.url %}
    {% if resource.title == "Faithful Men and Their Deeds" %}
      {% assign resource_link = '/files/' %}
    {% endif %}
    {% include catalog-work.html work=resource url=resource_link %}
  {% endfor %}
</ul>
