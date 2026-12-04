---
title: Written Library
description: Browse historical sermons, Christian poetry, addresses, and other sources in Black American Reformed history by author and topic.
layout: page
page_class: wide-page
---

# Written Library

<nav class="library-jump" aria-label="Browse the written library">
  <a href="{{ '/authors/' | relative_url }}">Authors</a>
  <a href="{{ '/topics/' | relative_url }}">Topics</a>
  <a href="{{ '/books/' | relative_url }}">Books</a>
  <a href="{{ '/reformed-history-timeline/' | relative_url }}">Timeline</a>
</nav>

<div class="resource-index resource-index--grid">
  {% assign resources = site.resources | sort: "title" %}
  {% for resource in resources %}
    {% assign resource_link = resource.url %}
    {% if resource.title == "Great Men and Their Deeds" %}
      {% assign resource_link = '/files/' %}
    {% endif %}
    <a class="resource-index__item" href="{{ resource_link | relative_url }}">
      <span>{{ resource.category }}</span>
      {% assign badge_name = resource.author %}
      {% if badge_name == "The Haynes Institute" and resource.people %}
        {% assign badge_name = resource.people | first %}
      {% endif %}
      {% include author-badge.html author=badge_name %}
      <h2>{{ resource.title }}</h2>
      {% if resource.status %}<p>{{ resource.status | escape }}</p>{% endif %}
      <p>{{ resource.description }}</p>
    </a>
  {% endfor %}
</div>
