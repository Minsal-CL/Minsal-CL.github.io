---
layout: portal
title: Comunidad y soporte
nav_exclude: true
description: >-
  Preguntas frecuentes, comentarios sobre las Guías de Implementación,
  solicitud de accesos y contacto con la Unidad de Interoperabilidad del
  Ministerio de Salud.
---

<section class="hero">
  <div class="wrap">
    <p class="hero__eyebrow">Comunidad y soporte</p>
    <h2>Te acompañamos en la implementación</h2>
    <p class="page">
      Respuestas a las dudas más comunes, canales para comentar las Guías de
      Implementación, solicitud de accesos y contacto con la Unidad de
      Interoperabilidad.
    </p>
  </div>
</section>

<section class="band cx-faq" id="faq">
  <div class="wrap wrap--narrow">
    <p class="kicker">Preguntas frecuentes</p>
    <h2>Lo que más nos preguntan</h2>
    <details>
      <summary>¿Qué es una Guía de Implementación FHIR?</summary>
      <p>Es la especificación técnica que define cómo se intercambia la información en un caso de uso: qué recursos HL7 FHIR se usan, con qué perfiles, qué terminología y qué reglas deben cumplir los sistemas. Cada guía se publica con un número de versión.</p>
    </details>
    <details>
      <summary>¿Dónde encuentro las guías vigentes?</summary>
      <p>En el <a href="{{ '/fhir/ig/' | relative_url }}" target="_blank" rel="noopener">Catálogo de Guías FHIR</a>. Los enlaces a la versión vigente de cada guía también están en <a href="{{ '/recursos.html' | relative_url }}">Recursos técnicos</a> y en las fichas de <a href="{{ '/proyectos.html' | relative_url }}">Proyectos</a> y <a href="{{ '/casos-de-uso.html' | relative_url }}">Casos de uso</a>.</p>
    </details>
    <details>
      <summary>¿Qué estándares utiliza la arquitectura nacional?</summary>
      <p>HL7 FHIR R4 para el intercambio, y SNOMED CT, LOINC y CIE-10/CIE-11 para la terminología, entre otros. El detalle está en <a href="{{ '/docs/especificacion-de-la-arquitectura/estandares-perfiles.html' | relative_url }}">Estándares y perfiles</a>.</p>
    </details>
    <details>
      <summary>¿Cómo obtengo acceso a los Servicios Terminológicos?</summary>
      <p>Mediante una solicitud formal. Ver <a href="#accesos">Solicitud de accesos</a> más abajo.</p>
    </details>
    <details>
      <summary>¿Cómo hago llegar comentarios sobre una guía?</summary>
      <p>Desde la página de <a href="{{ '/comentarios.html' | relative_url }}">Comentarios de guías</a>. Cada comentario queda registrado y lo revisa el equipo responsable de la guía.</p>
    </details>
    <details>
      <summary>¿Qué es la Conectatón?</summary>
      <p>Una jornada técnica y colaborativa, en mayo de 2027, en la que los Servicios de Salud y los proveedores tecnológicos prueban juntos el intercambio de información. Más información en <a href="{{ '/conectaton-2027/' | relative_url }}">Conectatón 2027</a>.</p>
    </details>
  </div>
</section>

<section class="band band--tint" id="comentarios">
  <div class="wrap">
    <header class="sec-head">
      <p class="kicker">Comentarios de guías</p>
      <h2>¿Implementaste una guía? Cuéntanos cómo te fue</h2>
      <p class="sec-intro">
        Tus comentarios ayudan a mejorar las próximas versiones de las Guías de
        Implementación.
      </p>
    </header>
    <div class="routes">
      <a class="route" href="{{ '/comentarios.html' | relative_url }}">
        <b>Comentar una Guía de Implementación</b>
        <span>Qué funciona, qué no y qué falta →</span>
      </a>
    </div>
  </div>
</section>

<section class="band" id="accesos">
  <div class="wrap">
    <header class="sec-head">
      <p class="kicker">Solicitud de accesos</p>
      <h2>Accesos para integrar tu sistema</h2>
    </header>
    <div class="routes">
      <a class="route" href="https://forms.office.com/r/E7AaQWZMUc" target="_blank" rel="noopener">
        <b>Servicios Terminológicos</b>
        <span>Formulario de solicitud de acceso ↗</span>
      </a>
      <a class="route" href="{{ '/docs/componentes-de-la-arquitectura/terminologicos.html' | relative_url }}">
        <b>Colección Postman</b>
        <span>Ejemplos de consulta a los Servicios Terminológicos →</span>
      </a>
    </div>
  </div>
</section>

<section class="band band--tint" id="contacto">
  <div class="wrap">
    <header class="sec-head">
      <p class="kicker">Contacto y soporte técnico</p>
      <h2>Unidad de Interoperabilidad</h2>
      <p class="sec-intro">
        Departamento de Transformación Digital, Ministerio de Salud.
      </p>
    </header>
    <ul class="doc-links">
      <li><a href="https://maps.app.goo.gl/NetTm9sHzKyjwEA76" target="_blank" rel="noopener">Enrique Mac Iver 541, Santiago, Chile</a><span>Dirección</span></li>
      <li><a href="tel:+56225740100">(+56 2) 2 5740 100</a><span>Mesa central del Ministerio de Salud</span></li>
      <li><a href="mailto:conectaton@minsal.cl?subject=Conectat%C3%B3n%20MINSAL%202027">conectaton@minsal.cl</a><span>Consultas sobre la Conectatón 2027</span></li>
      <li><a href="https://oirs.minsal.cl/" target="_blank" rel="noopener">OIRS</a><span>Consultas, reclamos y sugerencias ciudadanas</span></li>
    </ul>
  </div>
</section>
