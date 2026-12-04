---
title: Sermons and Works of Lemuel Haynes
description: Read sermons and excerpts by Lemuel Haynes, including his works on regeneration and universal salvation.
layout: page
page_class: library-catalog
permalink: /lemuel-haynes-works/
redirect_from:
  - /resources/lemuel-haynes-sermons/
---

# Sermons and Works of Lemuel Haynes

Sermons, excerpts, and addresses by Lemuel Haynes (1753-1833), a Congregational minister and Revolutionary War veteran. [Read his biography]({{ '/files/haynes/' | relative_url }}).

<ul class="catalog-list" aria-label="Works by Lemuel Haynes">
  {% assign resources = site.resources | where: "author", "Lemuel Haynes" | sort: "title" %}
  {% for resource in resources %}
    {% include catalog-work.html work=resource url=resource.url %}
  {% endfor %}
</ul>
