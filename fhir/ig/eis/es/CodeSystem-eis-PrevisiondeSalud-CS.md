#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Previsión de Salud 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-PrevisiondeSalud-CS | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:PrevisiondeSaludCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.16.11 | |

 
La previsión corresponde a la variable que identifica el sistema de aseguramiento de salud vigente al que se encuentra adscrita la persona, el cual define la cobertura para acciones de promoción, prevención, tratamiento y control de las enfermedades. 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Previsión de Salud](ValueSet-eis-PrevisiondeSalud-VS.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-PrevisiondeSalud-CS",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-PrevisiondeSalud-CS",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.16.11"
  }],
  "version" : "1.0.0",
  "name" : "PrevisiondeSaludCS",
  "title" : "Previsión de Salud",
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
  "description" : "La previsión corresponde a la variable que identifica el sistema de aseguramiento de salud vigente al que se encuentra adscrita la persona, el cual define la cobertura para acciones de promoción, prevención, tratamiento y control de las enfermedades.",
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
    "display" : "FONASA",
    "definition" : "FONASA"
  },
  {
    "code" : "2",
    "display" : "ISAPRE",
    "definition" : "ISAPRE"
  },
  {
    "code" : "3",
    "display" : "CAPREDENA",
    "definition" : "CAPREDENA"
  },
  {
    "code" : "4",
    "display" : "DIPRECA",
    "definition" : "DIPRECA"
  },
  {
    "code" : "6",
    "display" : "SISAE",
    "definition" : "SISAE"
  },
  {
    "code" : "7",
    "display" : "SISAN",
    "definition" : "SISAN"
  },
  {
    "code" : "8",
    "display" : "SISAF",
    "definition" : "SISAF"
  },
  {
    "code" : "96",
    "display" : "Ninguna",
    "definition" : "Ninguna"
  },
  {
    "code" : "99",
    "display" : "Desconocido",
    "definition" : "Desconocido"
  }]
}

```
