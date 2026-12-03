#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Grupos de Ocupaciones 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-GruposdeOcupaciones-CS | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:GruposdeOcupacionesCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.16.5 | |

 
La ocupación corresponde al conjunto de tareas y funciones asociadas al empleo que la persona desempeña o ha desempeñado. Una persona puede estar vinculada a una ocupación a través de su empleo principal, un empleo secundario o un empleo desempeñado anteriormente. 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Grupos de Ocupaciones](ValueSet-eis-GruposdeOcupaciones-VS.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-GruposdeOcupaciones-CS",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-GruposdeOcupaciones-CS",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.16.5"
  }],
  "version" : "1.0.0",
  "name" : "GruposdeOcupacionesCS",
  "title" : "Grupos de Ocupaciones",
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
  "description" : "La ocupación corresponde al conjunto de tareas y funciones asociadas al empleo que la persona desempeña o ha desempeñado. Una persona puede estar vinculada a una ocupación a través de su empleo principal, un empleo secundario o un empleo desempeñado anteriormente.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CL",
      "display" : "Chile"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 11,
  "concept" : [{
    "code" : "1",
    "display" : "Miembro del Poder Ejecutivo de los Cuerpos Legislativos, Personal Directivo de la Administración Pública y de Empresa",
    "definition" : "Miembro del Poder Ejecutivo de los Cuerpos Legislativos, Personal Directivo de la Administración Pública y de Empresa"
  },
  {
    "code" : "2",
    "display" : "Profesionales Científicos o Intelectuales",
    "definition" : "Profesionales Científicos o Intelectuales"
  },
  {
    "code" : "3",
    "display" : "Técnicos y Profesionales de Nivel Medio",
    "definition" : "Técnicos y Profesionales de Nivel Medio"
  },
  {
    "code" : "4",
    "display" : "Empleados de Oficina",
    "definition" : "Empleados de Oficina"
  },
  {
    "code" : "5",
    "display" : "Trabajadores de los Servicios y Vendedores de Comercio y Mercado",
    "definition" : "Trabajadores de los Servicios y Vendedores de Comercio y Mercado"
  },
  {
    "code" : "6",
    "display" : "Agricultores y Trabajadores Calificados Agropecuarios y Pesqueros",
    "definition" : "Agricultores y Trabajadores Calificados Agropecuarios y Pesqueros"
  },
  {
    "code" : "7",
    "display" : "Oficiales, Operarios y Artesanos de Artes Mecánicas y de Otros Oficios",
    "definition" : "Oficiales, Operarios y Artesanos de Artes Mecánicas y de Otros Oficios"
  },
  {
    "code" : "8",
    "display" : "Operadores de Instalaciones y Máquinas y Montadoras",
    "definition" : "Operadores de Instalaciones y Máquinas y Montadoras"
  },
  {
    "code" : "9",
    "display" : "Trabajadores No Calificados",
    "definition" : "Trabajadores No Calificados"
  },
  {
    "code" : "10",
    "display" : "Fuerzas Armadas",
    "definition" : "Fuerzas Armadas"
  },
  {
    "code" : "99",
    "display" : "Desconocido",
    "definition" : "Desconocido"
  }]
}

```
