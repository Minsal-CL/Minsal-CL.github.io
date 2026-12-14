# Entrada del sistema de origen al nodo (MINSAL, JSON) - Guía de Implementación FHIR - Perfil MHD Nacional MINSAL v0.3.1

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Entrada del sistema de origen al nodo (MINSAL, JSON)**

## Resource Profile: Entrada del sistema de origen al nodo (MINSAL, JSON) 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalEntradaDocumentoMhd | *Versión*:0.3.1 |
| Borrador al 2026-12-14 | *Nombre computable*:MinsalEntradaDocumentoMhd |

 
Perfil para la entrada JSON de un documento clínico desde el sistema de origen (LIS, RIS, plataforma propia) hacia su nodo, cuando el origen ya produce FHIR/JSON y no tiene HL7 v2. El nodo receptor (kit del Servicio en el escenario B, o el nodo central en el escenario C) procesa este `DocumentReference` igual que procesaría un HL7 v2: verifica al paciente en el MPI (ITI-83/ITI-78), custodia el contenido y publica hacia el índice nacional con `MinsalDocumentReferenceMhd` por ITI-65. No reemplaza ITI-65 ni es una variante de publicación al índice; es la puerta de entrada previa, interna a cada nodo. El `masterIdentifier` de esta entrada identifica el envío dentro del nodo y no pasa a ser el del documento en el índice. 

**Usages:**

* Examples for this Perfil: [DocumentReference/EntradaInformeLaboratorioEjemploMhd](DocumentReference-EntradaInformeLaboratorioEjemploMhd.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/hl7.fhir.cl.minsal.mhd|current/StructureDefinition/StructureDefinition-MinsalEntradaDocumentoMhd.json)

### Formal Views of Profile Content

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-MinsalEntradaDocumentoMhd.csv), [Excel](StructureDefinition-MinsalEntradaDocumentoMhd.xlsx), [Schematron](StructureDefinition-MinsalEntradaDocumentoMhd.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "MinsalEntradaDocumentoMhd",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalEntradaDocumentoMhd",
  "version" : "0.3.1",
  "name" : "MinsalEntradaDocumentoMhd",
  "title" : "Entrada del sistema de origen al nodo (MINSAL, JSON)",
  "status" : "draft",
  "date" : "2026-12-14T10:52:28-03:00",
  "publisher" : "Unidad de Interoperabilidad - MINSAL",
  "contact" : [{
    "name" : "Unidad de Interoperabilidad - MINSAL",
    "telecom" : [{
      "system" : "url",
      "value" : "https://interoperabilidad.minsal.cl"
    }]
  }],
  "description" : "Perfil para la entrada JSON de un documento clínico desde el sistema de origen (LIS, RIS, plataforma propia) hacia su nodo, cuando el origen ya produce FHIR/JSON y no tiene HL7 v2. El nodo receptor (kit del Servicio en el escenario B, o el nodo central en el escenario C) procesa este `DocumentReference` igual que procesaría un HL7 v2: verifica al paciente en el MPI (ITI-83/ITI-78), custodia el contenido y publica hacia el índice nacional con `MinsalDocumentReferenceMhd` por ITI-65. No reemplaza ITI-65 ni es una variante de publicación al índice; es la puerta de entrada previa, interna a cada nodo. El `masterIdentifier` de esta entrada identifica el envío dentro del nodo y no pasa a ser el del documento en el índice.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CL",
      "display" : "Chile"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "workflow",
    "uri" : "http://hl7.org/fhir/workflow",
    "name" : "Workflow Pattern"
  },
  {
    "identity" : "fhircomposition",
    "uri" : "http://hl7.org/fhir/composition",
    "name" : "FHIR Composition"
  },
  {
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  },
  {
    "identity" : "cda",
    "uri" : "http://hl7.org/v3/cda",
    "name" : "CDA (R2)"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  },
  {
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  },
  {
    "identity" : "xds",
    "uri" : "http://ihe.net/xds",
    "name" : "XDS metadata equivalent"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "DocumentReference",
  "baseDefinition" : "https://profiles.ihe.net/ITI/MHD/StructureDefinition/IHE.MHD.SimplifiedPublish.DocumentReference",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "DocumentReference",
      "path" : "DocumentReference"
    },
    {
      "id" : "DocumentReference.masterIdentifier",
      "path" : "DocumentReference.masterIdentifier",
      "short" : "Identificador del envío, generado por el sistema de origen: sistema urn:ietf:rfc:3986 y valor urn:uuid:<uuid>. Identifica el envío dentro del nodo; no es el masterIdentifier del documento en el índice.",
      "definition" : "Identificador con el que el sistema de origen entrega el documento a su nodo. Un reintento con el mismo identificador y el mismo contenido no duplica; el mismo identificador con otro contenido se rechaza. Una corrección referencia el identificador anterior en `relatesTo` con `code = replaces`. El nodo genera por su cuenta el `masterIdentifier` del documento que publica en el índice, así que este valor no se busca en ITI-67.",
      "constraint" : [{
        "key" : "minsal-mhd-entrada-masterid-1",
        "severity" : "error",
        "human" : "El valor del masterIdentifier de la entrada es un urn:uuid.",
        "expression" : "value.startsWith('urn:uuid:')",
        "source" : "https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalEntradaDocumentoMhd"
      }],
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.masterIdentifier.system",
      "path" : "DocumentReference.masterIdentifier.system",
      "min" : 1,
      "patternUri" : "urn:ietf:rfc:3986"
    },
    {
      "id" : "DocumentReference.status",
      "path" : "DocumentReference.status",
      "short" : "Estado del documento: current (vigente) o superseded (reemplazado).",
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.type",
      "path" : "DocumentReference.type",
      "short" : "Tipo de documento (LOINC). Cada guía de dominio fija el código que le corresponde (ej. 11502-2 para laboratorio, 18748-4 para imagenología).",
      "min" : 1
    },
    {
      "id" : "DocumentReference.category",
      "path" : "DocumentReference.category",
      "short" : "Categoría del documento (ej. v2-0074). En IHE MHD Minimal es 0..1; esta guía la fija en 1..1, la misma cardinalidad del perfil Comprehensive. Cada guía de dominio fija el código que le corresponde (ej. LAB, RAD).",
      "min" : 1
    },
    {
      "id" : "DocumentReference.subject",
      "path" : "DocumentReference.subject",
      "short" : "Paciente al que pertenece el documento. Cada guía de dominio restringe a su propio perfil de paciente (ej. PacienteLaboratorio, basado en NID).",
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.subject.reference",
      "path" : "DocumentReference.subject.reference",
      "max" : "0"
    },
    {
      "id" : "DocumentReference.subject.identifier",
      "path" : "DocumentReference.subject.identifier",
      "short" : "RUN del paciente: tipo CL Core 01, system urn:oid:2.16.840.1.113883.2.22.1.152.1 y valor con guión y dígito verificador (ej. 12345678-5).",
      "min" : 1,
      "constraint" : [{
        "key" : "minsal-mhd-entrada-run-1",
        "severity" : "error",
        "human" : "El valor del RUN lleva número, guión y dígito verificador (0-9 o K), sin puntos.",
        "expression" : "value.matches('^[0-9]{1,8}-[0-9Kk]$')",
        "source" : "https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalEntradaDocumentoMhd"
      }],
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.subject.identifier.type",
      "path" : "DocumentReference.subject.identifier.type",
      "min" : 1,
      "patternCodeableConcept" : {
        "coding" : [{
          "system" : "https://hl7chile.cl/fhir/ig/clcore/CodeSystem/CSTipoIdentificador",
          "code" : "01",
          "display" : "RUN"
        }]
      },
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.subject.identifier.system",
      "path" : "DocumentReference.subject.identifier.system",
      "min" : 1,
      "patternUri" : "urn:oid:2.16.840.1.113883.2.22.1.152.1",
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.subject.identifier.value",
      "path" : "DocumentReference.subject.identifier.value",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.date",
      "path" : "DocumentReference.date",
      "short" : "Fecha y hora en que se creó la referencia al documento.",
      "min" : 1
    },
    {
      "id" : "DocumentReference.author",
      "path" : "DocumentReference.author",
      "short" : "Quién(es) generaron el documento: profesional, rol o establecimiento. Cada guía de dominio restringe los tipos de referencia permitidos.",
      "min" : 1
    },
    {
      "id" : "DocumentReference.custodian",
      "path" : "DocumentReference.custodian",
      "short" : "Organización responsable del documento (el establecimiento), no el nodo que lo aloja. Obligatorio: la regla de autorización del reemplazo se basa en este elemento.",
      "definition" : "Organización responsable del mantenimiento y del acceso continuo al documento, según la definición de FHIR R4: el establecimiento, identificado con el sistema de identificadores que defina MINSAL. Es distinta del nodo que aloja el documento, que puede operar por delegación (por ejemplo, el nodo central en el escenario C). Cambiar de nodo no cambia el `custodian`. En IHE MHD Minimal es 0..1; esta guía lo fija en 1..1 porque el reemplazo solo se acepta del nodo que tiene la autoridad vigente sobre el `custodian` del documento.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.relatesTo",
      "path" : "DocumentReference.relatesTo",
      "short" : "Relación con otro documento (por ejemplo, el documento que este reemplaza)."
    },
    {
      "id" : "DocumentReference.relatesTo.code",
      "path" : "DocumentReference.relatesTo.code",
      "short" : "Tipo de relación: replaces (reemplaza), appends (adenda), transforms o signs.",
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.relatesTo.target",
      "path" : "DocumentReference.relatesTo.target",
      "short" : "Documento con el que se relaciona.",
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.securityLabel",
      "path" : "DocumentReference.securityLabel",
      "short" : "Etiquetas de seguridad y confidencialidad del documento."
    },
    {
      "id" : "DocumentReference.content.attachment.contentType",
      "path" : "DocumentReference.content.attachment.contentType",
      "short" : "Tipo MIME del contenido (por ejemplo, application/pdf o application/fhir+json).",
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.content.attachment.language",
      "path" : "DocumentReference.content.attachment.language",
      "short" : "Idioma del contenido (por ejemplo, es-CL)."
    },
    {
      "id" : "DocumentReference.content.attachment.data",
      "path" : "DocumentReference.content.attachment.data",
      "short" : "Contenido del documento en base64 (por ejemplo, el PDF del informe), calculado por el sistema de origen.",
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.content.attachment.size",
      "path" : "DocumentReference.content.attachment.size",
      "short" : "Tamaño en bytes del contenido decodificado, calculado por el sistema de origen.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.content.attachment.hash",
      "path" : "DocumentReference.content.attachment.hash",
      "short" : "Hash SHA-1 en base64 del contenido decodificado, calculado por el sistema de origen.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.content.attachment.title",
      "path" : "DocumentReference.content.attachment.title",
      "short" : "Título del documento para mostrar.",
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.content.attachment.creation",
      "path" : "DocumentReference.content.attachment.creation",
      "short" : "Fecha y hora en que se creó el contenido."
    },
    {
      "id" : "DocumentReference.content.format",
      "path" : "DocumentReference.content.format",
      "short" : "Código de formato IHE del documento (ej. urn:ihe:iti:xds:2017:mimeTypeSufficient para un PDF simple)."
    },
    {
      "id" : "DocumentReference.context.encounter",
      "path" : "DocumentReference.context.encounter",
      "short" : "Atención o episodio en que se generó el documento.",
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.context.period",
      "path" : "DocumentReference.context.period",
      "short" : "Período de la prestación documentada (por ejemplo, la toma de muestra o el examen).",
      "min" : 1
    },
    {
      "id" : "DocumentReference.context.period.start",
      "path" : "DocumentReference.context.period.start",
      "short" : "Inicio de la prestación documentada (por ejemplo, la toma de muestra o el examen).",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.context.facilityType",
      "path" : "DocumentReference.context.facilityType",
      "short" : "Tipo de establecimiento donde se realizó la prestación."
    },
    {
      "id" : "DocumentReference.context.practiceSetting",
      "path" : "DocumentReference.context.practiceSetting",
      "short" : "Especialidad o área clínica de la prestación."
    },
    {
      "id" : "DocumentReference.context.related",
      "path" : "DocumentReference.context.related",
      "short" : "Recurso clínico de origen del documento (ej. la solicitud que dio pie al resultado). Cada guía de dominio restringe el tipo de referencia permitido.",
      "mustSupport" : true
    }]
  }
}

```
