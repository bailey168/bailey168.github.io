---
layout: page
permalink: /publications/
title: publications
description: Journal manuscripts first, then conference abstracts and presentations. Click a figure to enlarge it.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<div class="publications">

<h2 class="bibliography">Journal publications</h2>

{% bibliography --query @*[category=journal] --group_by none %}

<h2 class="bibliography">Conference abstracts and presentations</h2>

{% bibliography --query @*[category=conference] %}

</div>
