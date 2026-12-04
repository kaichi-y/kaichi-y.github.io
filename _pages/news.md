---
permalink: /news/
title: "News"
author_profile: true
---

{% for item in site.data.news %}
- **{{ item.date }}** {{ item.text }}
{% endfor %}
