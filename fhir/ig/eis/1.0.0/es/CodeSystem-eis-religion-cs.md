#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Religiones y Cultos 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-religion-cs | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:ReligionCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.16.33 | |

 
La religión o credo corresponde a un sistema de creencias y prácticas, de carácter individual o colectivo, relacionadas con lo que la persona considera sagrado o divino, y que se vinculan a su dimensión espiritual, existencial y cultural. 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Religiones y Cultos](ValueSet-eis-religion-vs.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-religion-cs",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-religion-cs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.16.33"
  }],
  "version" : "1.0.0",
  "name" : "ReligionCS",
  "title" : "Religiones y Cultos",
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
  "description" : "La religión o credo corresponde a un sistema de creencias y prácticas, de carácter individual o colectivo, relacionadas con lo que la persona considera sagrado o divino, y que se vinculan a su dimensión espiritual, existencial y cultural.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CL",
      "display" : "Chile"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 9,
  "concept" : [{
    "code" : "1",
    "display" : "Católica",
    "definition" : "Católica"
  },
  {
    "code" : "2",
    "display" : "Evangélica",
    "definition" : "Evangélica"
  },
  {
    "code" : "3",
    "display" : "Testigo de Jehová",
    "definition" : "Testigo de Jehová"
  },
  {
    "code" : "4",
    "display" : "Judaica",
    "definition" : "Judaica"
  },
  {
    "code" : "5",
    "display" : "Mormón",
    "definition" : "Mormón"
  },
  {
    "code" : "6",
    "display" : "Musulmana",
    "definition" : "Musulmana"
  },
  {
    "code" : "7",
    "display" : "Ortodoxa",
    "definition" : "Ortodoxa"
  },
  {
    "code" : "8",
    "display" : "Otra religión o credo",
    "definition" : "Otra religión o credo"
  },
  {
    "code" : "9",
    "display" : "Ninguna",
    "definition" : "Ninguna"
  }]
}

```
