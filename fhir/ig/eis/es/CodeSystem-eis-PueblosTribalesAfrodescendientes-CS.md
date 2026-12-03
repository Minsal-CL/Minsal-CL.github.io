#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Pueblo Tribales o Afrodescendientes Chilenos 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-PueblosTribalesAfrodescendientes-CS | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:PueblosTribalesAfrodescendientesCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.40.1.16.44 | |

 
Se entiende por pueblo tribal o afrodescendiente chileno al grupo humano que, teniendo nacionalidad chilena conforme a la Constitución Política de la República, comparte una historia, cultura, tradiciones y costumbres comunes, unidas por la conciencia de identidad y reconocimiento colectivo. 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Pueblo Tribales o Afrodescendientes Chilenos](ValueSet-eis-PueblosTribalesAfrodescendientes-VS.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-PueblosTribalesAfrodescendientes-CS",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-PueblosTribalesAfrodescendientes-CS",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.40.1.16.44"
  }],
  "version" : "1.0.0",
  "name" : "PueblosTribalesAfrodescendientesCS",
  "title" : "Pueblo Tribales o Afrodescendientes Chilenos",
  "status" : "active",
  "experimental" : false,
  "date" : "2026-03-01T00:00:00-03:00",
  "publisher" : "Unidad de Interoperabilidad - MINSAL",
  "contact" : [{
    "name" : "Unidad de Interoperabilidad - MINSAL",
    "telecom" : [{
      "system" : "url",
      "value" : "https://interoperabilidad.minsal.cl"
    }]
  },
  {
    "name" : "Jorge Mansilla",
    "telecom" : [{
      "system" : "email",
      "value" : "jorge.mansilla@minsal.cl",
      "use" : "work"
    }]
  },
  {
    "name" : "Franco Ulloa",
    "telecom" : [{
      "system" : "email",
      "value" : "franco.ulloa@minsal.cl",
      "use" : "work"
    }]
  }],
  "description" : "Se entiende por pueblo tribal o afrodescendiente chileno al grupo humano que, teniendo nacionalidad chilena conforme a la Constitución Política de la República, comparte una historia, cultura, tradiciones y costumbres comunes, unidas por la conciencia de identidad y reconocimiento colectivo.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CL",
      "display" : "Chile"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 2,
  "concept" : [{
    "code" : "1",
    "display" : "Afrodescendiente Chileno",
    "definition" : "Afrodescendiente Chileno"
  },
  {
    "code" : "2",
    "display" : "No Afrodescendiente Chileno",
    "definition" : "No Afrodescendiente Chileno"
  }]
}

```
