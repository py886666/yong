---
layout: default
title: 日常 · py886666
---

{% for post in paginator.posts %}
<article>
  <h2>{{ post.title }}</h2>
  <p class="when">{{ post.date | date: "%Y年%-m月%-d日" }} · {{ post.date | date: "%A" | replace: "Monday", "星期一" | replace: "Tuesday", "星期二" | replace: "Wednesday", "星期三" | replace: "Thursday", "星期四" | replace: "Friday", "星期五" | replace: "Saturday", "星期六" | replace: "Sunday", "星期日" }}</p>
  {{ post.content }}
</article>
{% endfor %}

{% if paginator.total_pages > 1 %}
<nav class="pager">
  {% if paginator.previous_page %}
    <a class="pager-btn" href="{{ paginator.previous_page_path | relative_url }}">← 上一页</a>
  {% else %}
    <span class="pager-btn disabled">← 上一页</span>
  {% endif %}

  <span class="pager-info">第 {{ paginator.page }} / {{ paginator.total_pages }} 页 · 共 {{ paginator.total_posts }} 条</span>

  {% if paginator.next_page %}
    <a class="pager-btn" href="{{ paginator.next_page_path | relative_url }}">下一页 →</a>
  {% else %}
    <span class="pager-btn disabled">下一页 →</span>
  {% endif %}
</nav>
{% endif %}
