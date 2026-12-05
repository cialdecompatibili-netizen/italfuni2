---
title: "Articoli per tag"
permalink: /tags/
layout: single
author_profile: false
classes: wide
share: false
---

<style>
.tag-idx{display:flex;flex-wrap:wrap;gap:.5rem;margin:0 0 1.5rem;padding:0;list-style:none}
.tag-idx a{display:inline-block;padding:.35rem .9rem;border:1px solid #e3e6ea;border-radius:999px;font-size:.85rem;color:#111;text-decoration:none!important}
.tag-idx a:hover{border-color:#efbb20;color:#8a6400}
.tag-sec{margin:0 0 1.6rem;scroll-margin-top:90px}
.tag-sec h2{margin:0 0 .5rem;font-size:1.15rem}
.tag-sec ul{list-style:none;margin:0;padding:0}
.tag-sec li{margin:0 0 .5rem;padding:.7rem 1rem;border:1px solid #e8e8e8;border-radius:12px;background:#fff}
.tag-sec li a{font-weight:600;color:#111;text-decoration:none!important}
.tag-sec li a:hover{color:#8a6400;text-decoration:underline!important}
.tag-sec li p{margin:.2rem 0 0;font-size:.9rem;color:#777}
</style>

<ul class="tag-idx">
{%- assign tag_ordinati = site.tags | sort -%}
{%- for tag in tag_ordinati -%}
  <li><a href="#{{ tag[0] | slugify }}">{{ tag[0] }} ({{ tag[1].size }})</a></li>
{%- endfor -%}
</ul>

{%- for tag in tag_ordinati %}
<section class="tag-sec" id="{{ tag[0] | slugify }}">
  <h2>{{ tag[0] }}</h2>
  <ul>
  {%- for post in tag[1] %}
    <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <p>{{ post.excerpt | strip_html | truncate: 160 }}</p></li>
  {%- endfor %}
  </ul>
</section>
{%- endfor %}
