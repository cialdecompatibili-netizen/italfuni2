---
title: "Argomenti del blog"
layout: single
permalink: /categorie/
author_profile: false
classes: wide
seo_title: "Argomenti del blog sul lavoro su fune"
seo_description: "Tutti gli argomenti del blog Italfuni: grondaie, vetri, piccioni, condomini, sicurezza e potatura. Guide sul lavoro su fune senza ponteggi."
---

{%- comment -%}
PAGINA /categorie/ (riscritta 29/11/2026). Prima elencava TUTTE le categorie del sito (servizi, progetti, guide...)
con centinaia di righe: confusa. Ora e' solo l'indice degli ARGOMENTI DEL BLOG: una scheda per ogni _pages/cat-*.md
(le pagine con il campo categoria:). Per aggiungere un argomento basta creare la sua pagina cat-*.md
(vedi istruzioni in _includes/blog-lista.html): compare qui da solo.
/categories/ (con la s) rimanda qui: non cancellare _pages/categories-redirect.md.
{%- endcomment -%}

<style>
.ag-intro{max-width:46rem;color:#555;margin:0 0 1.4rem}
.ag-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(230px,1fr));gap:.8rem;margin:0 0 2rem}
.ag-card{display:block;padding:1rem 1.2rem;border:1px solid #e3e6ea;border-radius:12px;background:#fff;color:#111;text-decoration:none!important;transition:border-color .2s,box-shadow .2s}
.ag-card:hover{border-color:#efbb20;box-shadow:0 4px 16px rgba(239,187,32,.15)}
.ag-nome{display:block;font-size:1.1rem;font-weight:600;margin:0 0 .2rem}
.ag-n{font-size:.78rem;font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:#8a6400}
.ag-altro a{margin-right:1rem}
</style>

<p class="ag-intro">Le guide del blog sono divise per argomento: scegli quello che ti interessa e leggi solo gli articoli su quel tema.</p>

<div class="ag-grid">
  {%- assign argomenti = site.pages | where_exp: "p", "p.categoria" | sort: "categoria" -%}
  {%- for a in argomenti -%}
  {%- assign n = site.posts | where_exp: "p", "p.categories contains a.categoria" | size -%}
  <a class="ag-card" href="{{ a.url | relative_url }}">
    <span class="ag-nome">{{ a.categoria }}</span>
    <span class="ag-n">{{ n }} {% if n == 1 %}articolo{% else %}articoli{% endif %}</span>
  </a>
  {%- endfor -%}
</div>

<p class="ag-altro"><a href="{{ '/blog/' | relative_url }}">Tutti gli articoli del blog &rarr;</a><a href="{{ '/servizi/' | relative_url }}">I nostri servizi &rarr;</a></p>
