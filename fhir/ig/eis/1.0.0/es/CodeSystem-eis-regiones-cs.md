#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Regiones 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-regiones-cs | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:RegionesCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.16.32 | |

 
Regiones 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Regiones](ValueSet-eis-regiones-vs.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-regiones-cs",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-regiones-cs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.16.32"
  }],
  "version" : "1.0.0",
  "name" : "RegionesCS",
  "title" : "Regiones",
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
  "description" : "Regiones",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CL",
      "display" : "Chile"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 16,
  "concept" : [{
    "code" : "1",
    "display" : "Tarapacá",
    "definition" : "Tarapacá"
  },
  {
    "code" : "2",
    "display" : "Antofagasta",
    "definition" : "Antofagasta"
  },
  {
    "code" : "3",
    "display" : "Atacama",
    "definition" : "Atacama"
  },
  {
    "code" : "4",
    "display" : "Coquimbo",
    "definition" : "Coquimbo"
  },
  {
    "code" : "5",
    "display" : "Valparaíso",
    "definition" : "Valparaíso"
  },
  {
    "code" : "6",
    "display" : "Libertador General Bernardo O'Higgins",
    "definition" : "Libertador General Bernardo O'Higgins"
  },
  {
    "code" : "7",
    "display" : "Maule",
    "definition" : "Maule"
  },
  {
    "code" : "8",
    "display" : "Biobío",
    "definition" : "Biobío"
  },
  {
    "code" : "9",
    "display" : "La Araucanía",
    "definition" : "La Araucanía"
  },
  {
    "code" : "10",
    "display" : "Los Lagos",
    "definition" : "Los Lagos"
  },
  {
    "code" : "11",
    "display" : "Aysén del General Carlos Ibáñez del Campo",
    "definition" : "Aysén del General Carlos Ibáñez del Campo"
  },
  {
    "code" : "12",
    "display" : "Magallanes y Antártica Chilena",
    "definition" : "Magallanes y Antártica Chilena"
  },
  {
    "code" : "13",
    "display" : "Metropolitana de Santiago",
    "definition" : "Metropolitana de Santiago"
  },
  {
    "code" : "14",
    "display" : "Los Ríos",
    "definition" : "Los Ríos"
  },
  {
    "code" : "15",
    "display" : "Arica y Parinacota",
    "definition" : "Arica y Parinacota"
  },
  {
    "code" : "16",
    "display" : "Ñuble",
    "definition" : "Ñuble"
  }]
}

```
