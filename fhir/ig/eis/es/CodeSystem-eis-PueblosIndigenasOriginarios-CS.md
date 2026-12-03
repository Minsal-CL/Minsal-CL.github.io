#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Pueblos Indígenas u Originarios 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-PueblosIndigenasOriginarios-CS | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:PueblosIndigenasOriginariosCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.40.1.16.43 | |

 
Los Pueblos Indígenas u Originarios en Chile corresponden a los descendientes de agrupaciones humanas que habitaban el territorio nacional en tiempos precolombinos, y que conservan manifestaciones culturales, sociales y étnicas propias, o parte de ellas, teniendo para estos pueblos la tierra un rol fundamental en su existencia y desarrollo cultural. 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Pueblos Indígenas u Originarios](ValueSet-eis-PueblosIndigenasOriginarios-VS.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-PueblosIndigenasOriginarios-CS",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-PueblosIndigenasOriginarios-CS",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.40.1.16.43"
  }],
  "version" : "1.0.0",
  "name" : "PueblosIndigenasOriginariosCS",
  "title" : "Pueblos Indígenas u Originarios",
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
  "description" : "Los Pueblos Indígenas u Originarios en Chile corresponden a los descendientes de agrupaciones humanas que habitaban el territorio nacional en tiempos precolombinos, y que conservan manifestaciones culturales, sociales y étnicas propias, o parte de ellas, teniendo para estos pueblos la tierra un rol fundamental en su existencia y desarrollo cultural.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CL",
      "display" : "Chile"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 13,
  "concept" : [{
    "code" : "1",
    "display" : "Mapuche",
    "definition" : "Mapuche"
  },
  {
    "code" : "2",
    "display" : "Aymara",
    "definition" : "Aymara"
  },
  {
    "code" : "3",
    "display" : "Rapa Nui o Pascuense",
    "definition" : "Rapa Nui o Pascuense"
  },
  {
    "code" : "4",
    "display" : "Lickanantay",
    "definition" : "Lickanantay"
  },
  {
    "code" : "5",
    "display" : "Quechua",
    "definition" : "Quechua"
  },
  {
    "code" : "6",
    "display" : "Colla",
    "definition" : "Colla"
  },
  {
    "code" : "7",
    "display" : "Diaguita",
    "definition" : "Diaguita"
  },
  {
    "code" : "8",
    "display" : "Kawésqar",
    "definition" : "Kawésqar"
  },
  {
    "code" : "9",
    "display" : "Yagán",
    "definition" : "Yagán"
  },
  {
    "code" : "10",
    "display" : "Otro (Especificar)",
    "definition" : "Otro (Especificar)"
  },
  {
    "code" : "11",
    "display" : "Chango",
    "definition" : "Chango"
  },
  {
    "code" : "12",
    "display" : "Selk'nam",
    "definition" : "Selk'nam"
  },
  {
    "code" : "99",
    "display" : "Desconocido",
    "definition" : "Desconocido"
  }]
}

```
