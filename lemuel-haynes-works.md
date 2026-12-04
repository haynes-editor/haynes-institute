---
title: Sermons and Works of Lemuel Haynes
description: Read sermons, excerpts, and addresses by Lemuel Haynes, including his works on regeneration, universal salvation, and true republicanism.
layout: page
permalink: /lemuel-haynes-works/
redirect_from:
  - /resources/lemuel-haynes-sermons/
---

# Sermons and Works of Lemuel Haynes

Sermons, excerpts, and addresses by Lemuel Haynes (1753-1833), a Congregational minister and Revolutionary War veteran. [Read his biography]({{ '/files/haynes/' | relative_url }}).

<div class="resource-index">
  {% assign resources = site.resources | where: "author", "Lemuel Haynes" | sort: "title" %}
  {% for resource in resources %}
    <a class="resource-index__item" href="{{ resource.url | relative_url }}">
      <span>{{ resource.category }}</span>
      {% include author-badge.html author="Lemuel Haynes" %}
      <h2>{{ resource.title }}</h2>
      <p>{{ resource.date_text | escape }} · {{ resource.status | escape }}</p>
      <p>{{ resource.description }}</p>
    </a>
  {% endfor %}
</div>
