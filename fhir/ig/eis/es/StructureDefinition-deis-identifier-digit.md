#  - EIS - Guía de Estándares de Información de Salud

## Perfil del tipo de datos: DEIS Identificador Paciente con digito 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/StructureDefinition/deis-identifier-digit | *Versión*:1.0.0 |
| Active a partir de 2026-12-03 . | *Nombre computable*:DEISIdentificadorDigito |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.40.1.42.14 | |

 
Forma de identificar a un paciente en Chile 

**Usages:**

* This DataType Profile is not used by any profiles in this Specification

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/hl7.fhir.cl.minsal.eis|current/StructureDefinition/StructureDefinition-deis-identifier-digit.json)

### Vistas formales del contenido del perfil

 [Descripción de perfiles, diferenciales, instantáneas y sus representaciones](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabla de elementos clave](#tabs-key) 
*  [Tabla diferencial](#tabs-diff) 
*  [Tabla de instantáneas](#tabs-snap) 
*  [Estadísticas/Referencias](#tabs-summ) 
*  [Todos](#tabs-all) 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Identifier](http://hl7.org/fhir/R4/datatypes.html#Identifier) .

#### Terminology Bindings (Differential)

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Identifier](http://hl7.org/fhir/R4/datatypes.html#Identifier) .

 **Vista de elementos clave** 

#### Terminology Bindings

#### Constraints

 **Vista diferencial** 

Esta estructura se deriva de [Identifier](http://hl7.org/fhir/R4/datatypes.html#Identifier) .

#### Terminology Bindings (Differential)

 **Vista instantáneaView** 

#### Terminology Bindings

#### Constraints

Esta estructura se deriva de [Identifier](http://hl7.org/fhir/R4/datatypes.html#Identifier) .

 

Otras representaciones de perfil: [CSV](../StructureDefinition-deis-identifier-digit.csv), [Excel](../StructureDefinition-deis-identifier-digit.xlsx), [Schematron](../StructureDefinition-deis-identifier-digit.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "deis-identifier-digit",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/StructureDefinition/deis-identifier-digit",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.40.1.42.14"
  }],
  "version" : "1.0.0",
  "name" : "DEISIdentificadorDigito",
  "title" : "DEIS Identificador Paciente con digito",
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
  "description" : "Forma de identificar a un paciente en Chile",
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
  "type" : "Identifier",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Identifier|4.0.1",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Identifier",
      "path" : "Identifier",
      "short" : "Tipo de dato para identificar un paciente en Chile",
      "comment" : "Variable de identificación"
    },
    {
      "id" : "Identifier.extension:digitoVerificador",
      "path" : "Identifier.extension",
      "sliceName" : "digitoVerificador",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["http://hl7.org/fhir/StructureDefinition/identifier-checkDigit|5.4.1"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Identifier.use",
      "path" : "Identifier.use",
      "definition" : "De contar el Paciente con una Cédula de Identidad Nacional, se sugiere el uso de esta como identificador",
      "comment" : "Se definirá como official pues en una primera etapa solo se considerarán los identidicadores en esa categoría. Para una segunda etapa se abrirá este elemento para cualquier clase de identificador",
      "binding" : {
        "strength" : "required",
        "valueSet" : "http://hl7.org/fhir/ValueSet/identifier-use|4.0.1"
      }
    },
    {
      "id" : "Identifier.type",
      "path" : "Identifier.type",
      "mustSupport" : true,
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/ValueSet/eis-tipo-identificador-vs|1.0.0"
      }
    },
    {
      "id" : "Identifier.value",
      "path" : "Identifier.value",
      "mustSupport" : true
    }]
  }
}

```
