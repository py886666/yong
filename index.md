---
layout: default
title: 日常 · py886666
---

{% for post in site.posts %}
<article class="post-card">
  <h2>{{ post.title }}</h2>
  <p class="when">{{ post.date | date: "%Y年%-m月%-d日" }} · {{ post.date | date: "%A" | replace: "Monday", "星期一" | replace: "Tuesday", "星期二" | replace: "Wednesday", "星期三" | replace: "Thursday", "星期四" | replace: "Friday", "星期五" | replace: "Saturday", "星期六" | replace: "Sunday", "星期日" }}</p>
  {{ post.content }}
</article>
{% endfor %}

<nav class="pager" id="pager" style="display:none;">
  <button class="pager-btn" id="prevBtn" onclick="goPage(-1)">← 上一页</button>
  <span class="pager-info" id="pageInfo"></span>
  <span class="pager-jump">
    跳转到第 <input type="number" id="jumpInput" min="1" class="pager-input" /> 页
    <button class="pager-btn" onclick="jumpPage()">跳转</button>
  </span>
  <button class="pager-btn" id="nextBtn" onclick="goPage(1)">下一页 →</button>
</nav>

<script>
(function(){
  var PER_PAGE = 3;
  var cards = document.querySelectorAll('.post-card');
  var total = cards.length;
  var totalPages = Math.ceil(total / PER_PAGE);
  var currentPage = 1;
  function show(){
    cards.forEach(function(c, i){
      var page = Math.floor(i / PER_PAGE) + 1;
      c.style.display = (page === currentPage) ? '' : 'none';
    });
    var info = document.getElementById('pageInfo');
    if(info) info.textContent = '第 ' + currentPage + ' / ' + totalPages + ' 页 · 共 ' + total + ' 条';
    var prev = document.getElementById('prevBtn');
    var next = document.getElementById('nextBtn');
    if(prev) prev.disabled = (currentPage <= 1);
    if(next) next.disabled = (currentPage >= totalPages);
    var pager = document.getElementById('pager');
    if(pager) pager.style.display = (totalPages > 1) ? 'flex' : 'none';
    var jumpInput = document.getElementById('jumpInput');
    if(jumpInput){ jumpInput.max = totalPages; jumpInput.value = currentPage; }
  }
  window.jumpPage = function(){
    var input = document.getElementById('jumpInput');
    if(!input) return;
    var p = parseInt(input.value, 10);
    if(isNaN(p) || p < 1 || p > totalPages){
      input.value = currentPage;
      return;
    }
    currentPage = p;
    show();
    window.scrollTo({top:0, behavior:'smooth'});
  };
  // Enter key support
  document.addEventListener('DOMContentLoaded', function(){
    var input = document.getElementById('jumpInput');
    if(input){
      input.addEventListener('keydown', function(e){
        if(e.key === 'Enter'){ jumpPage(); }
      });
    }
  });
  window.goPage = function(delta){
    var np = currentPage + delta;
    if(np < 1 || np > totalPages) return;
    currentPage = np;
    show();
    window.scrollTo({top:0, behavior:'smooth'});
  };
  if(totalPages > 1) show();
})();
</script>
