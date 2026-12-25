---
layout: page
title: Articles
permalink: /articles/
description: Long-form research, technical explanations, and independent studies.
---

Browse the library's published articles. New publications will appear here automatically.

{% if site.posts.size > 0 %}
<ul class="article-list">
{% for post in site.posts %}
  <li>
    <p class="meta-small"><time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%d %B %Y" }}</time>{% if post.categories %} · {{ post.categories | join: ", " }}{% endif %}</p>
    <h2><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h2>
    {% if post.description %}<p>{{ post.description | escape }}</p>{% else %}<p>{{ post.excerpt | strip_html | truncate: 180 }}</p>{% endif %}
  </li>
{% endfor %}
</ul>
{% else %}
<p>No articles have been published yet. New research will appear here as it is published.</p>
{% endif %}
