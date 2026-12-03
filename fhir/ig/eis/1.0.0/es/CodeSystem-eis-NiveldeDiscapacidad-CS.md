#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Nivel de Discapacidad 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-NiveldeDiscapacidad-CS | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:NiveldeDiscapacidadCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.16.7 | |

 
Las personas en situación de discapacidad son aquellas que, en relación con condiciones de salud de carácter físico, psíquico, intelectual, sensorial u otras, y al interactuar con diversas barreras contextuales, actitudinales y ambientales, presentan restricciones en su participación plena y efectiva en la sociedad, en igualdad de condiciones con las demás personas. 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Nivel de Discapacidad](ValueSet-eis-NiveldeDiscapacidad-VS.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-NiveldeDiscapacidad-CS",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-NiveldeDiscapacidad-CS",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.16.7"
  }],
  "version" : "1.0.0",
  "name" : "NiveldeDiscapacidadCS",
  "title" : "Nivel de Discapacidad",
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
  "description" : "Las personas en situación de discapacidad son aquellas que, en relación con condiciones de salud de carácter físico, psíquico, intelectual, sensorial u otras, y al interactuar con diversas barreras contextuales, actitudinales y ambientales, presentan restricciones en su participación plena y efectiva en la sociedad, en igualdad de condiciones con las demás personas.",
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
    "code" : "1",
    "display" : "Sin Discapacidad",
    "definition" : "Sin Discapacidad"
  },
  {
    "code" : "2",
    "display" : "Discapacidad Leve",
    "definition" : "Discapacidad Leve"
  },
  {
    "code" : "3",
    "display" : "Discapacidad Moderada",
    "definition" : "Discapacidad Moderada"
  },
  {
    "code" : "4",
    "display" : "Discapacidad Severa",
    "definition" : "Discapacidad Severa"
  },
  {
    "code" : "5",
    "display" : "Discapacidad Profunda",
    "definition" : "Discapacidad Profunda"
  }]
}

```
