---
layout: default
title: 日常 · py886666
---

{% for post in site.posts %}
<article>
  <h2>{{ post.title }}</h2>
  <p class="when">{{ post.date | date: "%Y年%-m月%-d日" }} · {{ post.date | date: "%A" | replace: "Monday", "星期一" | replace: "Tuesday", "星期二" | replace: "Wednesday", "星期三" | replace: "Thursday", "星期四" | replace: "Friday", "星期五" | replace: "Saturday", "星期六" | replace: "Sunday", "星期日" }}</p>
  {{ post.content }}
</article>
{% endfor %}
