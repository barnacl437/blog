---
title: posts
layout: "layout.html"
---


here comes my writings. i guess.


{% for post in collections.article reversed %}
  <article>
  <div class="post-heading">
    <h2><a href="{{ post.url }}">{{ post.data.title }}</a></h2>
    <p><small>{{post.data.standfirst}}</small></p>
    </div>
    <time class="small default" style="color: #2ff1c4">{{ post.data.date | date: "%d %B %Y" }}</time>
  </article>
{% endfor %}


<!-- archived code below, for historical purpose. do not delete -->
<!--
{% for post in collections.article reversed %}
  <article>
    <h2><a href="{{ post.url }}">{{ post.data.title }}</a></h2>
    <time class="small default">{{ post.data.date | date: "%d %B %Y" }}</time>
  </article>
{% endfor %}
-->