#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Título Profesional 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-titulo-profesional-cs | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:TituloProfesionalCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.16.41 | |

 
El título profesional corresponde al documento oficial que acredita que una persona ha completado un programa formal de estudios y ha aprobado las evaluaciones, pruebas o exámenes requeridos para el ejercicio de una determinada profesión, certificando las competencias generales, científicas y técnicas necesarias para su adecuado desempeño profesional. 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Título Profesional](ValueSet-eis-titulo-profesional-vs.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-titulo-profesional-cs",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-titulo-profesional-cs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.16.41"
  }],
  "version" : "1.0.0",
  "name" : "TituloProfesionalCS",
  "title" : "Título Profesional",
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
  "description" : "El título profesional corresponde al documento oficial que acredita que una persona ha completado un programa formal de estudios y ha aprobado las evaluaciones, pruebas o exámenes requeridos para el ejercicio de una determinada profesión, certificando las competencias generales, científicas y técnicas necesarias para su adecuado desempeño profesional.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CL",
      "display" : "Chile"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 26,
  "concept" : [{
    "code" : "1",
    "display" : "Médico/as Cirujano/as",
    "definition" : "Médico/as Cirujano/as"
  },
  {
    "code" : "2",
    "display" : "Cirujano/as Dentistas",
    "definition" : "Cirujano/as Dentistas"
  },
  {
    "code" : "3",
    "display" : "Enfermeros/as",
    "definition" : "Enfermeros/as"
  },
  {
    "code" : "4",
    "display" : "Enfermeros/as Matrones/Matronas",
    "definition" : "Enfermeros/as Matrones/Matronas"
  },
  {
    "code" : "5",
    "display" : "Matrones/as",
    "definition" : "Matrones/as"
  },
  {
    "code" : "6",
    "display" : "Tecnólogos/as Médicos/as",
    "definition" : "Tecnólogos/as Médicos/as"
  },
  {
    "code" : "7",
    "display" : "Psicólogos/as",
    "definition" : "Psicólogos/as"
  },
  {
    "code" : "8",
    "display" : "Kinesiólogos/as",
    "definition" : "Kinesiólogos/as"
  },
  {
    "code" : "9",
    "display" : "Farmacéuticos/as y Químico Farmacéuticos/as",
    "definition" : "Farmacéuticos/as y Químico Farmacéuticos/as"
  },
  {
    "code" : "10",
    "display" : "Bioquímicos/as",
    "definition" : "Bioquímicos/as"
  },
  {
    "code" : "11",
    "display" : "Nutricionistas",
    "definition" : "Nutricionistas"
  },
  {
    "code" : "12",
    "display" : "Fonoaudiólogos/as",
    "definition" : "Fonoaudiólogos/as"
  },
  {
    "code" : "13",
    "display" : "Terapeutas Ocupacionales",
    "definition" : "Terapeutas Ocupacionales"
  },
  {
    "code" : "31",
    "display" : "Técnicos/as y Auxiliares Paramédicos/as en Alimentación y Nutrición",
    "definition" : "Técnicos/as y Auxiliares Paramédicos/as en Alimentación y Nutrición"
  },
  {
    "code" : "32",
    "display" : "Técnicos/as y Auxiliares Paramédicos/as en Diagnóstico y Servicios Médicos (Radiología, Radioterapia, Laboratorio Clínico y Banco de Sangre)",
    "definition" : "Técnicos/as y Auxiliares Paramédicos/as en Diagnóstico y Servicios Médicos (Radiología, Radioterapia, Laboratorio Clínico y Banco de Sangre)"
  },
  {
    "code" : "33",
    "display" : "Técnicos/as y Auxiliares Paramédicos/as en Odontología y Salud Oral",
    "definition" : "Técnicos/as y Auxiliares Paramédicos/as en Odontología y Salud Oral"
  },
  {
    "code" : "34",
    "display" : "Técnicos/as y Auxiliares Paramédicos/as en Farmacia",
    "definition" : "Técnicos/as y Auxiliares Paramédicos/as en Farmacia"
  },
  {
    "code" : "35",
    "display" : "Técnicos/as en Enfermería, Ginecobstetricia y Pabellones Quirúrgicos",
    "definition" : "Técnicos/as en Enfermería, Ginecobstetricia y Pabellones Quirúrgicos"
  },
  {
    "code" : "36",
    "display" : "Técnicos/as en Salud de Prevención y Rehabilitación",
    "definition" : "Técnicos/as en Salud de Prevención y Rehabilitación"
  },
  {
    "code" : "37",
    "display" : "Naturópatas y Técnicos/as en Naturopatía",
    "definition" : "Naturópatas y Técnicos/as en Naturopatía"
  },
  {
    "code" : "38",
    "display" : "Podólogos/as y Técnicos/as en Podología Clínica",
    "definition" : "Podólogos/as y Técnicos/as en Podología Clínica"
  },
  {
    "code" : "39",
    "display" : "Cosmetólogos/as y Técnicos/as en Cosmetología",
    "definition" : "Cosmetólogos/as y Técnicos/as en Cosmetología"
  },
  {
    "code" : "40",
    "display" : "Contactólogos/as y Técnicos/as en Contactología",
    "definition" : "Contactólogos/as y Técnicos/as en Contactología"
  },
  {
    "code" : "41",
    "display" : "Ópticos/as y Técnicos/as en Óptica",
    "definition" : "Ópticos/as y Técnicos/as en Óptica"
  },
  {
    "code" : "42",
    "display" : "Acupunturistas, Homeópatas y Naturópatas",
    "definition" : "Acupunturistas, Homeópatas y Naturópatas"
  },
  {
    "code" : "99",
    "display" : "Desconocida",
    "definition" : "Desconocida"
  }]
}

```
