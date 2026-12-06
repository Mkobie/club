---
layout: default
title: Meeting archive
---

[Co-Motion](../)
{: .back}

# Meeting archive

{% include meetings.html %}
{% for m in past reversed %}
- [{{ m.title }}]({{ m.slug }}/) · {{ m.date | date: "%-d %B %Y" }}
{% endfor %}
{% if past.size == 0 %}No meetings yet.{% endif %}
