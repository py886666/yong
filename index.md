---
layout: default
title: 日常 · py886666
---

{% for post in site.posts %}
<article class="post-card" data-id="{{ post.id }}">
  <div class="post-head">
    <h2>{{ post.title }}</h2>
    <button class="del-btn" onclick="deletePost('{{ post.id }}')" title="删除这条记录">✕</button>
  </div>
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
  <button class="pager-btn danger" id="clearBtn" onclick="clearAll()">清空记录</button>
</nav>

<script>
(function(){
  var PER_PAGE = 3;
  var STORAGE_KEY = 'yong_deleted_posts';
  function getDeleted(){
    try { return JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]'); }
    catch(e){ return []; }
  }
  function setDeleted(arr){ localStorage.setItem(STORAGE_KEY, JSON.stringify(arr)); }
  // Hide deleted posts
  var deleted = getDeleted();
  var allCards = Array.from(document.querySelectorAll('.post-card'));
  allCards.forEach(function(c){
    if(deleted.indexOf(c.dataset.id) !== -1){ c.style.display = 'none'; c.dataset.deleted = '1'; }
  });
  var cards = allCards.filter(function(c){ return c.dataset.deleted !== '1'; });
  var total = cards.length;
  var totalPages = Math.max(1, Math.ceil(total / PER_PAGE));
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
    if(pager) pager.style.display = (totalPages > 1 || total < allCards.length) ? 'flex' : 'none';
    var jumpInput = document.getElementById('jumpInput');
    if(jumpInput){ jumpInput.max = totalPages; jumpInput.value = currentPage; }
  }
  window.goPage = function(delta){
    var np = currentPage + delta;
    if(np < 1 || np > totalPages) return;
    currentPage = np;
    show();
    window.scrollTo({top:0, behavior:'smooth'});
  };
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
  document.addEventListener('DOMContentLoaded', function(){
    var input = document.getElementById('jumpInput');
    if(input){
      input.addEventListener('keydown', function(e){
        if(e.key === 'Enter'){ jumpPage(); }
      });
    }
  });
  window.deletePost = function(id){
    if(!confirm('确定删除这条记录？（仅本浏览器隐藏，清空浏览器数据后恢复；真正删除请联系我删文件）')) return;
    var d = getDeleted();
    if(d.indexOf(id) === -1){ d.push(id); setDeleted(d); }
    var card = document.querySelector('.post-card[data-id="' + CSS.escape(id) + '"]');
    if(card){ card.style.display = 'none'; card.dataset.deleted = '1'; }
    // rebuild cards
    cards = allCards.filter(function(c){ return c.dataset.deleted !== '1'; });
    total = cards.length;
    totalPages = Math.max(1, Math.ceil(total / PER_PAGE));
    if(currentPage > totalPages) currentPage = totalPages;
    show();
  };
  window.clearAll = function(){
    if(!confirm('确定清空所有记录？（仅本浏览器隐藏）')) return;
    var ids = allCards.map(function(c){ return c.dataset.id; });
    setDeleted(ids);
    allCards.forEach(function(c){ c.style.display = 'none'; c.dataset.deleted = '1'; });
    cards = [];
    total = 0;
    totalPages = 1;
    currentPage = 1;
    show();
  };
  if(totalPages > 1 || total < allCards.length) show();
  else show();
})();
</script>
