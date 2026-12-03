#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Tipo de Identificador 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-tipo-identificador-cs | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:TipoIdentificadorCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.16.37 | |

 
Define el tipo de documento de identificación del usuario, paciente o prestador de salud individual 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Tipo de Identificador](ValueSet-eis-tipo-identificador-vs.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-tipo-identificador-cs",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-tipo-identificador-cs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.16.37"
  }],
  "version" : "1.0.0",
  "name" : "TipoIdentificadorCS",
  "title" : "Tipo de Identificador",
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
  "description" : "Define el tipo de documento de identificación del usuario, paciente o prestador de salud individual",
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
    "display" : "RUN",
    "definition" : "RUN"
  },
  {
    "code" : "2",
    "display" : "RUN Materno / Progenitor (a)",
    "definition" : "RUN Materno / Progenitor (a)"
  },
  {
    "code" : "4",
    "display" : "Número de Pasaporte",
    "definition" : "Número de Pasaporte"
  },
  {
    "code" : "5",
    "display" : "Número de Documento Identificador de País de Origen",
    "definition" : "Número de Documento Identificador de País de Origen"
  },
  {
    "code" : "6",
    "display" : "Número de Identificador Provisorio (NIP)",
    "definition" : "Número de Identificador Provisorio (NIP)"
  },
  {
    "code" : "7",
    "display" : "Número de Historia Clínica",
    "definition" : "Número de Historia Clínica"
  },
  {
    "code" : "8",
    "display" : "Identificación Provisoria del Estudiante (IPE)",
    "definition" : "Identificación Provisoria del Estudiante (IPE)"
  }]
}

```
