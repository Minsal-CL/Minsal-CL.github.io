#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Identidad de Género 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-identidadgenero-cs | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:IdentidadGeneroCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.16.24 | |

 
De acuerdo con la Ley 21.120, la identidad de género se entiende como la convicción personal e interna de ser hombre, mujer u otra identidad de género, tal como la persona se percibe a sí misma. Esta puede o no corresponder con el sexo y nombre de pila consignadas en la inscripción de nacimiento. 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Identidad de Género](ValueSet-eis-identidad-genero-vs.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-identidadgenero-cs",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-identidadgenero-cs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.16.24"
  }],
  "version" : "1.0.0",
  "name" : "IdentidadGeneroCS",
  "title" : "Identidad de Género",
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
  "description" : "De acuerdo con la Ley 21.120, la identidad de género se entiende como la convicción personal e interna de ser hombre, mujer u otra identidad de género, tal como la persona se percibe a sí misma. Esta puede o no corresponder con el sexo y nombre de pila consignadas en la inscripción de nacimiento.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CL",
      "display" : "Chile"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 7,
  "concept" : [{
    "code" : "1",
    "display" : "Masculino",
    "definition" : "Masculino"
  },
  {
    "code" : "2",
    "display" : "Femenina",
    "definition" : "Femenina"
  },
  {
    "code" : "4",
    "display" : "Transgénero masculino",
    "definition" : "Transgénero masculino"
  },
  {
    "code" : "5",
    "display" : "Transgénero femenina",
    "definition" : "Transgénero femenina"
  },
  {
    "code" : "6",
    "display" : "No binario",
    "definition" : "No binario"
  },
  {
    "code" : "7",
    "display" : "Otra",
    "definition" : "Otra"
  },
  {
    "code" : "8",
    "display" : "No revelado",
    "definition" : "No revelado"
  }]
}

```
