## News
{% for item in site.data.news limit:5 %}
- **{{ item.date }}** {{ item.text }}
{% endfor %}

[See all news →](/news/)
