---
layout: default
title: Help
permalink: /help/
---

# MacServ Help

Common tasks, step by step. The same help is in the app, under **Help › MacServ Help**.

<ul class="topics">
{% for topic in site.help %}
  <li><a href="{{ topic.url | relative_url }}">{{ topic.title }}</a></li>
{% endfor %}
</ul>
