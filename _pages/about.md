---
permalink: /
title: "Academic Pages is a ready-to-fork GitHub Pages template for academic personal websites"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
## News
{% for item in site.data.news limit:5 %}
- **{{ item.date }}** {{ item.text }}
{% endfor %}

[See all news →](/news/)
