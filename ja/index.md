---
layout: default
title: "ホーム"
lang: "ja"
permalink: /ja/
---
<h2>{% include t.html key="latest_tools" %}</h2>
<div class="grid">
  {% for t in site.tools reversed %}
    {% include tool_card.html item=t lang="ja" base="/ja" %}
  {% endfor %}
</div>
