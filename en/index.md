---
layout: default
title: "Home"
lang: "en"
permalink: /en/
---
<h2>{% include t.html key="latest_tools" %}</h2>
<div class="grid">
  {% for t in site.tools reversed %}
    {% include tool_card.html item=t lang="en" base="/en" %}
  {% endfor %}
</div>
