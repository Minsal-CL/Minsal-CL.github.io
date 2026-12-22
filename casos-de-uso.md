---
layout: portal
title: Casos de uso
nav_exclude: true
description: >-
  Casos de uso de interoperabilidad en salud: procesos clínicos concretos en
  los que se aplica la arquitectura nacional, con su estado y su Guía de
  Implementación.
---

<section class="hero">
  <div class="wrap">
    <p class="hero__eyebrow">Casos de uso</p>
    <h2>La interoperabilidad aplicada a la atención de salud</h2>
    <p class="page">
      Cada caso de uso define cómo se intercambia la información en un proceso
      clínico concreto, sobre los componentes comunes de la arquitectura
      nacional y con su propia Guía de Implementación.
    </p>
  </div>
</section>

<section class="band">
  <div class="wrap">
    <div class="filters" role="group" aria-label="Filtrar casos de uso por estado">
      <button type="button" class="filter is-active" data-filter="all">Todos</button>
      {%- for s in site.data.status -%}
      <button type="button" class="filter" data-filter="{{ s[0] }}">
        <span class="badge__dot" style="background:{{ s[1].dot }}"></span>{{ s[1].label }}
      </button>
      {%- endfor -%}
    </div>

    <div class="pcard-grid" id="pcard-grid">
      {%- for p in site.data.projects -%}
        {%- if p.tipo == 'caso' %}
        {% include portal/project_card.html p=p %}
        {%- endif -%}
      {%- endfor -%}
    </div>
    <p class="empty-msg" hidden>No hay casos de uso en ese estado.</p>

    <p class="disclaimer">
      El avance, los hitos y las fechas de cada caso de uso los aporta el
      Ministerio de Salud. Mientras tanto se muestra la versión publicada de la
      Guía de Implementación como señal de madurez.
    </p>
  </div>
</section>

<script>
(function () {
  var grid = document.getElementById('pcard-grid');
  if (!grid) return;
  var cards = [].slice.call(grid.querySelectorAll('.pcard'));
  var buttons = [].slice.call(document.querySelectorAll('.filter'));
  var empty = document.querySelector('.empty-msg');
  buttons.forEach(function (btn) {
    btn.addEventListener('click', function () {
      buttons.forEach(function (b) { b.classList.remove('is-active'); });
      btn.classList.add('is-active');
      var f = btn.getAttribute('data-filter');
      var shown = 0;
      cards.forEach(function (c) {
        var ok = f === 'all' || c.getAttribute('data-estado') === f;
        c.hidden = !ok;
        if (ok) shown++;
      });
      if (empty) empty.hidden = shown !== 0;
    });
  });
})();
</script>
