#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Sexo Registral 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-SexoRegistral-CS | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:SexoRegistralCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.16.15 | |

 
Reúne los códigos y valores relacionados con el sexo registral explicitado por el SRCeI 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Sexo Registral](ValueSet-SexoRegistralVS.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-SexoRegistral-CS",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-SexoRegistral-CS",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.16.15"
  }],
  "version" : "1.0.0",
  "name" : "SexoRegistralCS",
  "title" : "Sexo Registral",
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
  "description" : "Reúne los códigos y valores relacionados con el sexo registral explicitado por el SRCeI",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CL",
      "display" : "Chile"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 5,
  "concept" : [{
    "code" : "M",
    "display" : "Masculino",
    "definition" : "Masculino"
  },
  {
    "code" : "F",
    "display" : "Femenino",
    "definition" : "Femenino"
  },
  {
    "code" : "X",
    "display" : "No Binario",
    "definition" : "No Binario"
  },
  {
    "code" : "I",
    "display" : "Indeterminado",
    "definition" : "Indeterminado"
  },
  {
    "code" : "D",
    "display" : "Desconocido",
    "definition" : "Desconocido"
  }]
}

```
