---
layout: layout-vi.html
title: viết lách
---

trang web log nơi tôi viết về mọi thứ ~~trừ thứ hai~~. bờ lăn blog.


{% for post in collections.article_vi reversed %}
    <article>
    <div class="post-heading">
    <h2><a href="{{ post.url }}">{{ post.data.title }}</a></h2>
    <time class="small default">{{ post.data.date | date: "%d/%m/%Y" }}</time>
    </div>
  </article>
{% endfor %}
