#  - EIS - Guía de Estándares de Información de Salud

## ValueSet: Sexo Registral 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/ValueSet/SexoRegistralVS | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:SexoRegistralVS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.48.3 | |

 
Reúne los códigos y valores relacionados con el sexo registral explicitado por el SRCeI 

 **References** 

This value set is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)

### Logical Definition (CLD)

 

### Expansión

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "SexoRegistralVS",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/ValueSet/SexoRegistralVS",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.48.3"
  }],
  "version" : "1.0.0",
  "name" : "SexoRegistralVS",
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
  "compose" : {
    "include" : [{
      "system" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-SexoRegistral-CS",
      "version" : "1.0.0"
    }]
  }
}

```
