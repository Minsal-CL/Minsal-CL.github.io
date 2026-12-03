#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Nivel de Instrucción 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-NiveldeInstruccion-CS | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:NiveldeInstruccionCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.16.8 | |

 
Código del último nivel aprobado 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Nivel de Instrucción](ValueSet-eis-NiveldeInstruccion-VS.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-NiveldeInstruccion-CS",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-NiveldeInstruccion-CS",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.16.8"
  }],
  "version" : "1.0.0",
  "name" : "NiveldeInstruccionCS",
  "title" : "Nivel de Instrucción",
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
  "description" : "Código del último nivel aprobado",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CL",
      "display" : "Chile"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 8,
  "concept" : [{
    "code" : "1",
    "display" : "Preescolar",
    "definition" : "Preescolar"
  },
  {
    "code" : "2",
    "display" : "Especial o Diferencial",
    "definition" : "Especial o Diferencial"
  },
  {
    "code" : "3",
    "display" : "Básica o Primaria",
    "definition" : "Básica o Primaria"
  },
  {
    "code" : "4",
    "display" : "Media o Secundaria",
    "definition" : "Media o Secundaria"
  },
  {
    "code" : "5",
    "display" : "Educación Superior",
    "definition" : "Educación Superior"
  },
  {
    "code" : "6",
    "display" : "Sin Instrucción",
    "definition" : "Sin Instrucción"
  },
  {
    "code" : "97",
    "display" : "No Recuerda",
    "definition" : "No Recuerda"
  },
  {
    "code" : "98",
    "display" : "No Responde",
    "definition" : "No Responde"
  }]
}

```
