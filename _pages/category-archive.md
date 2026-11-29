---
title: "Blog"
layout: single
permalink: /categorie/
author_profile: false
sitemap: false
robots: noindex
---

{%- comment -%}
29/11/2026: /categorie/ era un elenco di argomenti ridondante (le stesse pillole sono gia' in cima a /blog/).
Ora rimanda al blog. Per ripristinare la vecchia pagina: backup in claudetemp\backup_italfuni_categorie\category-archive.md.bak
{%- endcomment -%}
<meta http-equiv="refresh" content="0; url={{ '/blog/' | relative_url }}">
<link rel="canonical" href="{{ '/blog/' | absolute_url }}">
<script>location.replace("{{ '/blog/' | relative_url }}" + location.hash);</script>
<p>Vai al <a href="{{ '/blog/' | relative_url }}">blog</a>.</p>