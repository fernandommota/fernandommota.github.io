---
layout: page
lang: pt-br
permalink: /talks/
title: palestras
description: Palestras, tutoriais e vídeos de demonstração de Fernando Maia da Mota sobre engenharia de dados, business intelligence e ferramentas open source de análise.
nav: true
nav_order: 3
---

<style>
  .yt-facade { position: relative; display: block; aspect-ratio: 16 / 9; overflow: hidden; background: #000; cursor: pointer; }
  .yt-facade img, .yt-facade iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; object-fit: cover; }
  .yt-facade::after { content: ""; position: absolute; left: 50%; top: 50%; width: 68px; height: 48px; transform: translate(-50%, -50%);
    border-radius: 12px; background: rgba(23, 23, 23, 0.8) url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 68 48'%3E%3Cpath d='M27 15v18l16-9z' fill='%23fff'/%3E%3C/svg%3E") center / 100% no-repeat;
    transition: background-color 0.15s; }
  .yt-facade:hover::after, .yt-facade:focus-visible::after { background-color: #f00; }
  .yt-facade.playing::after { display: none; }
</style>

Mais vídeos no meu [canal do YouTube](https://www.youtube.com/@fernandommota). A demonstração do PBI Grid é em inglês; as palestras e os tutoriais, em português.

## Demonstrações

<div class="row">
  <div class="col-sm-6 mb-4">
    <a class="yt-facade rounded z-depth-1" href="https://www.youtube.com/watch?v=3WtDYCx9z-k" data-id="3WtDYCx9z-k" target="_blank" rel="noopener" aria-label="Assistir ao vídeo: Demonstração do PBI Grid" data-title="Demonstração do PBI Grid"><img src="{{ '/assets/img/videos/pbi-grid-demo.jpg' | relative_url }}" loading="lazy" width="640" height="360" alt="Demonstração do PBI Grid: relatório do Power BI com o tema GovBR gerado a partir de um layout em YAML"></a>
    <p class="mt-2 mb-0"><a href="https://www.youtube.com/watch?v=3WtDYCx9z-k" target="_blank" rel="noopener"><b>PBI Grid: A DaC Tool for Enhancing Maintainability and govbr Compliance in Power BI Reports</b></a></p>
    <p class="small text-muted mb-0">novembro de 2026 · demonstração da ferramenta · em inglês</p>
    <p class="small mb-0">De um layout em YAML a um relatório do Power BI: o grid de 12 colunas, o grid de depuração, o comando <code>extract</code> e o tema GovBR. Acompanha o <a href="{{ '/publications/' | relative_url }}">artigo do SBES 2026</a>; também arquivado no <a href="https://zenodo.org/records/21462034" target="_blank" rel="noopener">Zenodo</a>.</p>
  </div>
</div>

## Palestras

<div class="row">
  <div class="col-sm-6 mb-4">
    <a class="yt-facade rounded z-depth-1" href="https://www.youtube.com/watch?v=NoguDEdvF-4" data-id="NoguDEdvF-4" target="_blank" rel="noopener" aria-label="Assistir ao vídeo: Inteligência na Tomada de Decisão e Agronegócio" data-title="Inteligência na Tomada de Decisão e Agronegócio"><img src="{{ '/assets/img/videos/uems-agribusiness-talk.jpg' | relative_url }}" loading="lazy" width="640" height="360" alt="Palestra: Inteligência na Tomada de Decisão e Agronegócio"></a>
    <p class="mt-2 mb-0"><a href="https://www.youtube.com/watch?v=NoguDEdvF-4" target="_blank" rel="noopener"><b>Inteligência na Tomada de Decisão e Agronegócio: um estudo de caso no setor da pecuária</b></a></p>
    <p class="small text-muted mb-0">agosto de 2020 · palestra online para estudantes de Administração, UEMS Ponta Porã</p>
    <p class="small mb-0">Business intelligence para a tomada de decisão no agronegócio, com um estudo de caso na pecuária de corte.</p>
  </div>
</div>

## Tutoriais

<div class="row">
  <div class="col-sm-6 mb-4">
    <a class="yt-facade rounded z-depth-1" href="https://www.youtube.com/watch?v=KumP833f5LQ" data-id="KumP833f5LQ" target="_blank" rel="noopener" aria-label="Assistir ao vídeo: Dashboards com Pentaho, parte 1" data-title="Dashboards com Pentaho, parte 1"><img src="{{ '/assets/img/videos/pentaho-dashboards-1.jpg' | relative_url }}" loading="lazy" width="640" height="360" alt="Dashboards com Pentaho, parte 1"></a>
    <p class="mt-2 mb-0"><a href="https://www.youtube.com/watch?v=KumP833f5LQ" target="_blank" rel="noopener"><b>Dashboards com Pentaho – do zero ao avançado</b></a></p>
    <p class="small text-muted mb-0">maio de 2020 · tutorial ao vivo, parte 1</p>
  </div>
  <div class="col-sm-6 mb-4">
    <a class="yt-facade rounded z-depth-1" href="https://www.youtube.com/watch?v=MU-vGrWce3k" data-id="MU-vGrWce3k" target="_blank" rel="noopener" aria-label="Assistir ao vídeo: Dashboards com Pentaho, parte 2" data-title="Dashboards com Pentaho, parte 2"><img src="{{ '/assets/img/videos/pentaho-dashboards-2.jpg' | relative_url }}" loading="lazy" width="640" height="360" alt="Dashboards com Pentaho, parte 2"></a>
    <p class="mt-2 mb-0"><a href="https://www.youtube.com/watch?v=MU-vGrWce3k" target="_blank" rel="noopener"><b>Dashboards com Pentaho – do zero ao avançado, parte 2</b></a></p>
    <p class="small text-muted mb-0">agosto de 2020 · tutorial ao vivo, parte 2</p>
  </div>
  <div class="col-sm-6 mb-4">
    <a class="yt-facade rounded z-depth-1" href="https://www.youtube.com/watch?v=2dpNhCOVt7A" data-id="2dpNhCOVt7A" target="_blank" rel="noopener" aria-label="Assistir ao vídeo: Autenticação no Pentaho Server baseada em token" data-title="Autenticação no Pentaho Server baseada em token"><img src="{{ '/assets/img/videos/pentaho-token-auth.jpg' | relative_url }}" loading="lazy" width="640" height="360" alt="Autenticação no Pentaho Server baseada em token"></a>
    <p class="mt-2 mb-0"><a href="https://www.youtube.com/watch?v=2dpNhCOVt7A" target="_blank" rel="noopener"><b>Autenticação no Pentaho Server baseada em token</b></a></p>
    <p class="small text-muted mb-0">janeiro de 2021 · tutorial</p>
    <p class="small mb-0">Como incorporar o Pentaho BA Server em uma aplicação web com autenticação por token. Código: <a href="https://github.com/fernandommota/embed-pentaho-server" target="_blank" rel="noopener">embed-pentaho-server</a>.</p>
  </div>
</div>

<script>
  // Click-to-play: swap the self-hosted thumbnail for the YouTube player only when the visitor asks for it.
  document.querySelectorAll(".yt-facade").forEach((el) => {
    el.addEventListener("click", (event) => {
      if (el.classList.contains("playing")) return;
      event.preventDefault();
      const iframe = document.createElement("iframe");
      iframe.src = `https://www.youtube-nocookie.com/embed/${el.dataset.id}?autoplay=1&rel=0`;
      iframe.title = el.dataset.title;
      iframe.allow = "accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share";
      iframe.allowFullscreen = true;
      el.classList.add("playing");
      el.removeAttribute("href");
      el.replaceChildren(iframe);
      iframe.focus();
    });
  });
</script>
