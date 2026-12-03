#  - EIS - Guía de Estándares de Información de Salud

## Perfil del tipo de datos: Nombre Oficial 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/StructureDefinition/eis-nombre-oficial | *Versión*:1.0.0 |
| Active a partir de 2026-12-03 . | *Nombre computable*:EISNombreOficial |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.42.8 | |

 
Tipo relacionado con el formato en que se define un nombre oficial según Deis. Se recomienda agregar use para la definición del tipo de nombre 

**Usages:**

* This DataType Profile is not used by any profiles in this Specification

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/hl7.fhir.cl.minsal.eis|current/StructureDefinition/StructureDefinition-eis-nombre-oficial.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, instantáneas y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de instantáneas](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [HumanName](http://hl7.org/fhir/R4/datatypes.html#HumanName) .

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [HumanName](http://hl7.org/fhir/R4/datatypes.html#HumanName) .

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [HumanName](http://hl7.org/fhir/R4/datatypes.html#HumanName) .

 **Vista instantáneaView** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [HumanName](http://hl7.org/fhir/R4/datatypes.html#HumanName) .

 

Otras representaciones de perfil: [CSV](../StructureDefinition-eis-nombre-oficial.csv), [Excel](../StructureDefinition-eis-nombre-oficial.xlsx), [Schematron](../StructureDefinition-eis-nombre-oficial.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "eis-nombre-oficial",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/StructureDefinition/eis-nombre-oficial",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.42.8"
  }],
  "version" : "1.0.0",
  "name" : "EISNombreOficial",
  "title" : "Nombre Oficial",
  "status" : "active",
  "date" : "2026-12-03T10:06:56-03:00",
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
  "description" : "Tipo relacionado con el formato en que se define un nombre oficial según Deis. Se recomienda agregar use para la definición del tipo de nombre",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CL",
      "display" : "Chile"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  },
  {
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  },
  {
    "identity" : "servd",
    "uri" : "http://www.omg.org/spec/ServD/1.0/",
    "name" : "ServD"
  }],
  "kind" : "complex-type",
  "abstract" : false,
  "type" : "HumanName",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/HumanName|4.0.1",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "HumanName",
      "path" : "HumanName",
      "short" : "Tipo de dato para determinar el nombre de un paciente según norma técnica",
      "comment" : "Tipo de dato para el nombre del Paciente"
    },
    {
      "id" : "HumanName.use",
      "path" : "HumanName.use",
      "short" : "uso del nombre del paciente",
      "definition" : "este slice corresponde al nombre registrado al momento de nacer, por lo que se fuerza el valor \"official\"",
      "comment" : "Para ser considerado como el slice determinado para el uso de nombre completo, el use DEBE ser de valor de código \"official\"",
      "min" : 1,
      "patternCode" : "official",
      "mustSupport" : true
    },
    {
      "id" : "HumanName.family",
      "path" : "HumanName.family",
      "short" : "1er Apellido",
      "definition" : "Se define el primer apellido registrado al momento de nacer o aquel que se ha inscrito legalmente en el Registro Civil",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "HumanName.family.extension",
      "path" : "HumanName.family.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      },
      "short" : "Extensión para el segundo apellido",
      "definition" : "Extensión para la declaración de un segundo apellido"
    },
    {
      "id" : "HumanName.family.extension:segundoApellido",
      "path" : "HumanName.family.extension",
      "sliceName" : "segundoApellido",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://interoperabilidad.minsal.cl/fhir/ig/eis/StructureDefinition/SegundoApellido|1.0.0"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "HumanName.given",
      "path" : "HumanName.given",
      "short" : "Primer nombre y nombres del Paciente",
      "definition" : "Todos los nombres de los pacientes no necesariamente solo el Primer Nombre",
      "min" : 1,
      "mustSupport" : true
    }]
  }
}

```
