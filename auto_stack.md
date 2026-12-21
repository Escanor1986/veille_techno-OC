---
title: "Veille auto : Stack Java / Angular"
layout: page
permalink: /auto_stack/
---

# 🌐 Veille automatique – Stack Java / Angular

🕒 *Dernière mise à jour : lundi 21 décembre 2026*

<div class="search-container">
  <input type="text" id="article-search" placeholder="Rechercher un article...">
  <div class="tag-filters" id="tag-filters">
    <!-- Les filtres par tag seront générés dynamiquement -->
  </div>
</div>

- <span data-article='{"title":"A Guide to TodoWriteTool in Spring AI","link":"https://feeds.feedblitz.com/~/977363855/0/baeldung","date":"Mon, 21 Dec 2026 00:50:47 +0000","tags":["java","angular","spring","backend","frontend"]}'>[A Guide to TodoWriteTool in Spring AI](https://feeds.feedblitz.com/~/977363855/0/baeldung) – *Mon, 21 Dec 2026 00:50:47 +0000* `#java` `#angular` `#spring` `#backend` `#frontend`</span>
- <span data-article='{"title":"Java Weekly, Issue 676","link":"https://feeds.feedblitz.com/~/977334029/0/baeldung","date":"Sat, 19 Dec 2026 17:28:02 +0000","tags":["java","angular","spring","backend","frontend"]}'>[Java Weekly, Issue 676](https://feeds.feedblitz.com/~/977334029/0/baeldung) – *Sat, 19 Dec 2026 17:28:02 +0000* `#java` `#angular` `#spring` `#backend` `#frontend`</span>
- <span data-article='{"title":"Intro to Koog Integration for Spring AI","link":"https://feeds.feedblitz.com/~/977321825/0/baeldung","date":"Sat, 19 Dec 2026 05:20:26 +0000","tags":["java","angular","spring","backend","frontend"]}'>[Intro to Koog Integration for Spring AI](https://feeds.feedblitz.com/~/977321825/0/baeldung) – *Sat, 19 Dec 2026 05:20:26 +0000* `#java` `#angular` `#spring` `#backend` `#frontend`</span>
- <span data-article='{"title":"Exploring Spring AI Agent","link":"https://feeds.feedblitz.com/~/977321828/0/baeldung","date":"Sat, 19 Dec 2026 05:16:29 +0000","tags":["java","angular","spring","backend","frontend"]}'>[Exploring Spring AI Agent](https://feeds.feedblitz.com/~/977321828/0/baeldung) – *Sat, 19 Dec 2026 05:16:29 +0000* `#java` `#angular` `#spring` `#backend` `#frontend`</span>
- <span data-article='{"title":"Java Weekly, Issue 675","link":"https://feeds.feedblitz.com/~/976632608/0/baeldung","date":"Sat, 12 Dec 2026 10:14:30 +0000","tags":["java","angular","spring","backend","frontend"]}'>[Java Weekly, Issue 675](https://feeds.feedblitz.com/~/976632608/0/baeldung) – *Sat, 12 Dec 2026 10:14:30 +0000* `#java` `#angular` `#spring` `#backend` `#frontend`</span>
- <span data-article='{"title":"A Guide to AskUserQuestionTool in Spring AI","link":"https://feeds.feedblitz.com/~/976106042/0/baeldung","date":"Mon, 07 Dec 2026 01:01:11 +0000","tags":["java","angular","spring","backend","frontend"]}'>[A Guide to AskUserQuestionTool in Spring AI](https://feeds.feedblitz.com/~/976106042/0/baeldung) – *Mon, 07 Dec 2026 01:01:11 +0000* `#java` `#angular` `#spring` `#backend` `#frontend`</span>
- <span data-article='{"title":"Java Weekly, Issue 674","link":"https://feeds.feedblitz.com/~/976075757/0/baeldung","date":"Sun, 06 Dec 2026 11:20:01 +0000","tags":["java","angular","spring","backend","frontend"]}'>[Java Weekly, Issue 674](https://feeds.feedblitz.com/~/976075757/0/baeldung) – *Sun, 06 Dec 2026 11:20:01 +0000* `#java` `#angular` `#spring` `#backend` `#frontend`</span>
- <span data-article='{"title":"Share Consumer Support in Spring Boot for Apache Kafka","link":"https://feeds.feedblitz.com/~/975095336/0/baeldung","date":"Tue, 01 Dec 2026 01:47:43 +0000","tags":["java","angular","spring","backend","frontend"]}'>[Share Consumer Support in Spring Boot for Apache Kafka](https://feeds.feedblitz.com/~/975095336/0/baeldung) – *Tue, 01 Dec 2026 01:47:43 +0000* `#java` `#angular` `#spring` `#backend` `#frontend`</span>
- <span data-article='{"title":"Java Weekly, Issue 673","link":"https://feeds.feedblitz.com/~/974394263/0/baeldung","date":"Sat, 28 Nov 2026 13:06:20 +0000","tags":["java","angular","spring","backend","frontend"]}'>[Java Weekly, Issue 673](https://feeds.feedblitz.com/~/974394263/0/baeldung) – *Sat, 28 Nov 2026 13:06:20 +0000* `#java` `#angular` `#spring` `#backend` `#frontend`</span>
- <span data-article='{"title":"Guide to Palantir Code Formatter","link":"https://feeds.feedblitz.com/~/974043803/0/baeldung","date":"Thu, 26 Nov 2026 05:29:02 +0000","tags":["java","angular","spring","backend","frontend"]}'>[Guide to Palantir Code Formatter](https://feeds.feedblitz.com/~/974043803/0/baeldung) – *Thu, 26 Nov 2026 05:29:02 +0000* `#java` `#angular` `#spring` `#backend` `#frontend`</span>


<script>
document.addEventListener('DOMContentLoaded', function() {
  function filterArticles() {
    const input = document.getElementById('article-search');
    const filter = input.value.toLowerCase();
    const items = document.getElementsByTagName('li');
    
    for (let i = 0; i < items.length; i++) {
      const item = items[i];
      const text = item.textContent.toLowerCase();
      if (text.indexOf(filter) > -1) {
        item.style.display = "";
      } else {
        item.style.display = "none";
      }
    }
  }

  // Extraction de tous les tags présents dans les articles
  const tagElements = document.querySelectorAll('code');
  const tags = new Set();
  
  tagElements.forEach(el => {
    if (el.textContent.startsWith('#')) {
      tags.add(el.textContent.substring(1));
    }
  });
  
  // Génération des filtres par tag
  const tagFiltersContainer = document.getElementById('tag-filters');
  if (tagFiltersContainer) {
    tags.forEach(tag => {
      const tagBtn = document.createElement('button');
      tagBtn.className = 'tag-filter-btn';
      tagBtn.textContent = '#' + tag;
      tagBtn.onclick = function() {
        document.getElementById('article-search').value = tag;
        filterArticles();
      };
      tagFiltersContainer.appendChild(tagBtn);
    });
  }
  
  // Attacher l'événement de filtrage au champ de recherche
  const searchInput = document.getElementById('article-search');
  if (searchInput) {
    searchInput.addEventListener('input', filterArticles);
  }
});
</script>