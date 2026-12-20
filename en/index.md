---
title: Home
ref: home
---

{% assign t = site.data.i18n[page.lang] %}
{% assign posts = site.posts | where: "lang", page.lang %}

## {{ t.posts }}

<ul class="post-list">
{% for post in posts %}
  <li>{{ post.date | date: "%Y-%m-%d" }} - <a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>
