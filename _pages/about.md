---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

Hello! I am a PhD student working on 2D materials such as MoS2.
（ここに自己紹介を書く）

## News
{% for item in site.data.news limit:5 %}
- **{{ item.date }}** {{ item.text }}
{% endfor %}

[See all news →](/news/)
