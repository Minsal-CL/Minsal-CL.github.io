#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Tipo de Prestador 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-tipo-prestador-cs | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:TipoPrestadorCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.16.38 | |

 
Tipo de Prestador 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Tipo de Prestador](ValueSet-eis-tipo-prestador-vs.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-tipo-prestador-cs",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-tipo-prestador-cs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.16.38"
  }],
  "version" : "1.0.0",
  "name" : "TipoPrestadorCS",
  "title" : "Tipo de Prestador",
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
  "description" : "Tipo de Prestador",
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
    "display" : "Individuales",
    "definition" : "Individuales"
  },
  {
    "code" : "2",
    "display" : "Institucionales",
    "definition" : "Institucionales"
  }]
}

```
