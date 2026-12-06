{% include meetings.html %}
{% if next %}
## Upcoming meeting
{: .open}

### {{ next.title }}: {{ next.question }}
{: .open}
{{ next.date | date: "%A, %B %-d" }}, {{ site.meeting.where }}
{: .tagline}

{% unless site.meeting.place == "To be confirmed" %}**Add to calendar:** [Google / Android]({{ google }}) · [Apple / other](meeting.ics)

{% endunless %}**Optional pre-reading:** [{{ next.reading.title }}]({{ next.reading.url }})

**Agenda:**
{% for item in next.agenda %}- {{ item }}
{% endfor %}
{% endif %}
{% if past.size > 0 %}
[Meeting archive](meetings/)
{% endif %}
