---
redirect_from:
  - /servizio/edilizia-su-fune-latina/
layout: single
title: "Servizi a Latina e provincia"
permalink: /servizi/provincia/latina/
description: "Tutti i servizi su fune a Latina e provincia: pulizia vetri, grondaie, tetti, facciate e altro. Sopralluogo e preventivo gratuito."
seo_title: "Edilizia su fune e acrobatica a Latina: senza ponteggi"
seo_description: "Edilizia su fune (acrobatica) a Latina e provincia: grondaie, tetti, facciate, vetri e potatura senza ponteggi. Sopralluogo gratuito e preventivo chiaro."
author_profile: false
classes: wide
---

{%- assign pg = site.servizi | where: "citta", "Latina" | sort: "title" -%}
{%- assign lista = pg | where_exp: "s", "s.slug contains 'pulizia-vetri'" -%}
{%- assign resto = "" | split: "" -%}
{%- for s in pg -%}{%- unless s.slug contains 'pulizia-vetri' -%}{%- assign resto = resto | push: s -%}{%- endunless -%}{%- endfor -%}
{%- assign lista = lista | concat: resto -%}

Lavoriamo a **Latina e in tutta la provincia**, su fune e senza ponteggi. Scegli il servizio che ti serve, oppure mandaci su WhatsApp due foto e l'indirizzo: ti diciamo se serve un sopralluogo e ti diamo un preventivo gratuito.

{% include ex-lista.html items=lista vista="riga" cta="Scopri il servizio" %}

[Tutti i servizi]({{ '/servizi/' | relative_url }})