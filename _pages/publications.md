---
layout: page
permalink: /publications/
title: Publications
description: Newest first. Workshop papers and preprints are listed separately.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->
<p><a href="#conferences-and-journals">Conferences and journals</a> | <a href="#workshops-and-short-papers">Workshops and short papers</a> | <a href="#preprints">Preprints</a> | <a href="https://scholar.google.com/citations?user=U8AyzLIAAAAJ">Google Scholar</a></p>

<h2 id="conferences-and-journals">Conferences and journals</h2>
<div class="publications">
{% bibliography --query @*[kind=main] %}
</div>

<h2 id="workshops-and-short-papers">Workshops and short papers</h2>
<div class="publications">
{% bibliography --query @*[kind=work] %}
</div>

<h2 id="preprints">Preprints</h2>
<div class="publications">
{% bibliography --query @*[kind=pre] %}
</div>
