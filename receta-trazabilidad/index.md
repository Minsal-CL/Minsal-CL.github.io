---
layout: portal
title: Receta Nacional y Trazabilidad de Medicamentos
nav_exclude: true
description: >-
  Segunda línea estratégica de la Estrategia Nacional de Interoperabilidad:
  enlazar de forma confiable lo recetado con lo dispensado y conocer el
  origen de cada medicamento que recibe un usuario.
---

<section class="hero">
  <div class="wrap">
    <p class="hero__eyebrow">Receta Nacional y Trazabilidad de Medicamentos</p>
    <h2>Saber qué se recetó, qué se entregó y de dónde vino</h2>
    <p class="page">
      La segunda línea estratégica de la Estrategia Nacional de
      Interoperabilidad. Conecta la prescripción y la dispensación de
      medicamentos, y reconstruye el origen de cada lote que llega a un
      usuario.
    </p>
  </div>
</section>

<section class="band prose-band">
  <div class="wrap wrap--narrow">
    <header class="sec-head">
      <p class="kicker">Por qué existe</p>
      <h2>Hacia una trazabilidad de extremo a extremo del medicamento</h2>
    </header>
    <div class="step">
      <p class="step__n">El problema</p>
      <p>
        Hoy existen brechas para conectar el ciclo completo del medicamento: desde que un profesional lo prescribe hasta que es dispensado al paciente.<br>
        No es posible relacionar de forma confiable qué se prescribió con qué se dispensó, ni reconstruir sistemáticamente qué medicamento recibió cada paciente, de qué lote provino y cuál fue su recorrido a través de la cadena de abastecimiento.
      </p>
    </div>
    <div class="step">
      <p class="step__n">La respuesta</p>
      <p>
        Dos proyectos complementarios permiten abordar este desafío: <br><strong>Receta Nacional</strong><br>
        Estandariza e interoperabiliza la prescripción y dispensación, permitiendo conectar lo indicado por el profesional con lo efectivamente dispensado.<br><strong>Trazabilidad de Medicamentos</strong><br>Permite reconstruir la traza logística del medicamento, desde su origen y lote hasta su entrega al paciente, fortaleciendo la identificación y seguimiento a lo largo de la cadena de abastecimiento.
      </p>
    </div>
    <div class="step">
      <p class="step__n">El objetivo</p>
      <p>
        Construir una visión continua y trazable del medicamento, conectando la dimensión clínica de la prescripción con la dimensión logística de su dispensación y abastecimiento.</p>
    </div>
  </div>
</section>

<section class="band band--tint">
  <div class="wrap">
    <header class="sec-head">
      <p class="kicker">Proyectos</p>
      <h2>Dos proyectos, un mismo objetivo</h2>
    </header>
    <div class="doc-grid">
      <a class="doc-card" href="{{ '/receta-trazabilidad/receta-nacional.html' | relative_url }}">
        <span class="doc-card__label">01</span>
        <strong>Receta Nacional</strong>
        <span>
          Enlaza la prescripción con la dispensación entre prescriptor,
          farmacia y paciente, usando un modelo común basado en FHIR.
        </span>
      </a>
      <a class="doc-card" href="{{ '/receta-trazabilidad/trazabilidad.html' | relative_url }}">
        <span class="doc-card__label">02</span>
        <strong>Trazabilidad de Medicamentos</strong>
        <span>
          Reconstruye qué lote recibió cada paciente y de dónde proviene,
          desde el registro sanitario hasta la entrega.
        </span>
      </a>
    </div>
  </div>
</section>

<section class="band prose-band">
  <div class="wrap">
    <header class="sec-head">
      <p class="kicker">Cómo encajan las piezas</p>
      <h2>El ecosistema del medicamento</h2>
    </header>
    <div class="diagram">
      <p class="diagram__lead">
        Este diagrama muestra, de forma simplificada, cómo se relacionan los
        componentes que participan en la vida de un medicamento: quién lo
        regula, dónde se define su significado clínico, cómo llega a la
        farmacia, cómo se receta y se dispensa, y dónde queda registrada esa
        información para el paciente.
      </p>
      <a class="diagram__img" href="{{ '/assets/images/receta-trazabilidad/ecosistema-medicamento.jpg' | relative_url }}" target="_blank" rel="noopener">
        <img src="{{ '/assets/images/receta-trazabilidad/ecosistema-medicamento.jpg' | relative_url }}" width="1536" height="1024" loading="lazy"
             alt="Trazabilidad de Medicamentos. El ISP, fuente oficial del registro sanitario, alimenta tres áreas. Información clínica y terminología: Terminología (OCL / Semánticos: SNOMED, LOINC, CIE10/11), Receta Electrónica Nacional (prescripción, validación, trazabilidad) e Historia Clínica Compartida (resumen clínico, eventos, documentos). Dispensación: la Farmacia valida, registra y dispensa al Paciente para un uso seguro y oportuno de su tratamiento. Abastecimiento y logística: CENABAST (compra, distribución, stock) abastece a la farmacia. Todo confluye en la Trazabilidad de Medicamentos (lotes, fechas, movimientos, alertas). Beneficios: mayor seguridad para el paciente, uso eficiente de los medicamentos, gestión y fiscalización más efectiva y un sistema integrado para todo el país.">
      </a>
    </div>
  </div>
</section>

<section class="band band--tint prose-band" id="fases">
  <div class="wrap">
    <header class="sec-head">
      <p class="kicker">Etapas del proyecto</p>
      <h2>Tres fases: regulatoria, logística y clínica</h2>
    </header>
    <div class="diagram">
      <p class="diagram__lead">
        El Modelo Nacional de Trazabilidad sigue al medicamento a lo largo de
        tres fases. Cada una tiene sus propios actores y su propio estándar.
      </p>
      <ul class="diagram__list">
        <li><strong>Fase 1, regulatoria.</strong> Registro y autorización sanitaria del producto farmacéutico ante el ISP, hasta la liberación del lote. Se vincula con ISO IDMP, WHODrug y el modelo TFC.</li>
        <li><strong>Fase 2, logística.</strong> Movimiento físico del producto entre actores autorizados: titulares, droguerías, CENABAST y establecimientos de salud. Cada movimiento se registra como un evento GS1 EPCIS (commissioning, shipping, receiving).</li>
        <li><strong>Fase 3, clínica.</strong> Prescripción, dispensación y registro en la ficha clínica, con HL7 FHIR y la terminología SNOMED CT.</li>
      </ul>
      <a class="diagram__img" href="{{ '/assets/images/receta-trazabilidad/tres-fases.jpg' | relative_url }}" target="_blank" rel="noopener">
        <img src="{{ '/assets/images/receta-trazabilidad/tres-fases.jpg' | relative_url }}" width="2400" height="1345" loading="lazy"
             alt="Modelo Nacional de Trazabilidad en tres fases, por institución o actor. Fase 1, regulatoria (registro y autorización sanitaria, vinculada con ISO IDMP, WHODrug y el modelo TFC): el fabricante o importador desarrolla, fabrica o importa el producto farmacéutico; el ISP evalúa y aprueba el registro sanitario o la autorización excepcional; si es nacional pasa a liberación de lote y si es importado a CDA / uso y disposición. Fase 2, logística (cadena de distribución con eventos EPCIS): almacenamiento en bodega sanitariamente autorizada y distribución a establecimientos públicos por titulares y droguerías; intermediación y gestión de la distribución por CENABAST; recepción y distribuciones internas en los establecimientos de salud. Fase 3, clínica (prescripción, dispensación y registro clínico con FHIR y SNOMED CT): emisión de la prescripción y registro clínico, dispensación o uso interno del producto farmacéutico y registro en la ficha electrónica médica.">
      </a>
    </div>
  </div>
</section>

<section class="band prose-band" id="epcis">
  <div class="wrap">
    <header class="sec-head">
      <p class="kicker">Eventos EPCIS y mecanismo de interoperabilidad</p>
      <h2>Flujo de trazabilidad con EPCIS 2.0, perfil MINSAL v0.4</h2>
    </header>
    <div class="diagram">
      <p class="diagram__lead">
        En la fase logística, cada actor de la cadena informa lo que ocurre con
        el medicamento mediante eventos del estándar GS1 EPCIS 2.0. Cada evento
        identifica el producto por su GTIN y su lote, de modo que se puede
        reconstruir el recorrido completo desde la primera disposición en el
        mercado hasta la recepción en el establecimiento.
      </p>
      <ul class="diagram__list">
        <li><strong>Sistemas integrados.</strong> Los sistemas de cada actor (ERP de titulares y laboratorios, WMS de droguerías, sistemas de los establecimientos) envían sus eventos con un identificador local (<code>localEventID</code>).</li>
        <li><strong>Bus de integración MINSAL.</strong> Valida y enriquece cada evento, le asigna un identificador único (<code>eventID</code>) y conserva las extensiones nacionales del perfil.</li>
        <li><strong>Repositorio EPCIS.</strong> Guarda los eventos y sus datos asociados para consultas, reportes y fiscalización, y deja la cadena preparada para un eventual retiro (recall).</li>
      </ul>
      <a class="diagram__img" href="{{ '/assets/images/receta-trazabilidad/eventos-epcis.jpg' | relative_url }}" target="_blank" rel="noopener">
        <img src="{{ '/assets/images/receta-trazabilidad/eventos-epcis.jpg' | relative_url }}" width="2400" height="1600" loading="lazy"
             alt="Flujo exitoso de trazabilidad con EPCIS 2.0, perfil MINSAL v0.4, en cinco pasos con su evento EPCIS (ObjectEvent): 1, primera disposición en el mercado por el titular o importador (action ADD, bizStep commissioning, 10.000 unidades); 2, despacho desde laboratorio o droguería (OBSERVE, shipping, in_transit, 1.000); 3, recepción en droguería u operador logístico (OBSERVE, receiving, active, 1.000); 4, despacho a establecimiento (shipping, 500); 5, recepción en el establecimiento autorizado, como bodega hospitalaria, farmacia o botiquín (receiving, 500). Los sistemas integrados (ERP, WMS, sistemas de establecimientos) envían los eventos con localEventID al bus de integración MINSAL, que valida y enriquece, genera el eventID (UUID) y preserva las extensiones nacionales; los eventos se guardan en el repositorio EPCIS. Identificadores del perfil: producto (GTIN), clase trazable (GTIN + lote), fecha de vencimiento del lote, establecimiento (location), identidad del evento y recall opcional. Resultado: trazabilidad completa, interoperable y auditable a nivel GTIN + lote.">
      </a>
    </div>
  </div>
</section>

<section class="band band--tint next-band">
  <div class="wrap">
    <h2>Contenido relacionado</h2>
    <p>Esta línea se apoya en la arquitectura común y alimenta la continuidad del cuidado.</p>
    <div class="routes">
      <a class="route" href="{{ '/arquitectura.html' | relative_url }}">
        <b>Arquitectura Nacional de Interoperabilidad</b>
        <span>El marco común de componentes y estándares →</span>
      </a>
      <a class="route" href="{{ '/receta-trazabilidad/glosario.html' | relative_url }}">
        <b>Glosario</b>
        <span>Siglas y términos de este dominio →</span>
      </a>
    </div>
    <p class="disclaimer">
      Esta línea se coordina con la <a href="{{ '/arquitectura.html#hcc' | relative_url }}">Historia Clínica Compartida (HCC)</a>, la tercera capacidad de la consolidación 2026+.
    </p>
  </div>
</section>
