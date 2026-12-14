# Referencia documental MINSAL (IHE MHD, forma almacenada) - Guía de Implementación FHIR - Perfil MHD Nacional MINSAL v0.3.1

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Referencia documental MINSAL (IHE MHD, forma almacenada)**

## Resource Profile: Referencia documental MINSAL (IHE MHD, forma almacenada) 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalDocumentReferenceMhd | *Versión*:0.3.1 |
| Borrador al 2026-12-14 | *Nombre computable*:MinsalDocumentReferenceMhd |

 
Perfil transversal de DocumentReference (IHE MHD, perfil Comprehensive) para la forma almacenada y consultable de un documento clínico publicado en el Bus de Interoperabilidad: contiene los metadatos y la URL (`content.attachment.url`) desde la cual se recupera el contenido (transacciones ITI-67 y ITI-68). El contenido no va inline (`content.attachment.data` 0..0, heredado de IHE MHD Minimal). Las guías de dominio del portafolio (laboratorio, imagenología, etc.) heredan de este perfil y fijan lo específico de su documento; no reemplaza el perfil de dominio, lo complementa con la parte común a todas las guías. 

**Usages:**

* Use this Perfil: [Bundle de publicación de documentos MINSAL (ITI-65, IHE MHD Comprehensive)](StructureDefinition-MinsalProvideBundleMhd.md)
* Examples for this Perfil: [DocumentReference/InformeImagenologiaBajoDemandaEjemploMhd](DocumentReference-InformeImagenologiaBajoDemandaEjemploMhd.md), [DocumentReference/InformeImagenologiaEjemploMhd](DocumentReference-InformeImagenologiaEjemploMhd.md), [DocumentReference/InformeLaboratorioAtomizadoEjemploMhd](DocumentReference-InformeLaboratorioAtomizadoEjemploMhd.md), [DocumentReference/InformeLaboratorioEjemploMhd](DocumentReference-InformeLaboratorioEjemploMhd.md)... Show 2 more, [DocumentReference/InformeLaboratorioPublicacionEjemploMhd](DocumentReference-InformeLaboratorioPublicacionEjemploMhd.md) and [DocumentReference/InformeLaboratorioReemplazoEjemploMhd](DocumentReference-InformeLaboratorioReemplazoEjemploMhd.md)

You can also check for [usages in the FHIR IG Statistics](https://packages2.fhir.org/xig/resource/hl7.fhir.cl.minsal.mhd|current/StructureDefinition/StructureDefinition-MinsalDocumentReferenceMhd.json)

### Formal Views of Profile Content

 [Description of Profiles, Differentials, Snapshots and how the different presentations work](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

 

Other representations of profile: [CSV](StructureDefinition-MinsalDocumentReferenceMhd.csv), [Excel](StructureDefinition-MinsalDocumentReferenceMhd.xlsx), [Schematron](StructureDefinition-MinsalDocumentReferenceMhd.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "MinsalDocumentReferenceMhd",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalDocumentReferenceMhd",
  "version" : "0.3.1",
  "name" : "MinsalDocumentReferenceMhd",
  "title" : "Referencia documental MINSAL (IHE MHD, forma almacenada)",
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
  "description" : "Perfil transversal de DocumentReference (IHE MHD, perfil Comprehensive) para la forma almacenada y consultable de un documento clínico publicado en el Bus de Interoperabilidad: contiene los metadatos y la URL (`content.attachment.url`) desde la cual se recupera el contenido (transacciones ITI-67 y ITI-68). El contenido no va inline (`content.attachment.data` 0..0, heredado de IHE MHD Minimal). Las guías de dominio del portafolio (laboratorio, imagenología, etc.) heredan de este perfil y fijan lo específico de su documento; no reemplaza el perfil de dominio, lo complementa con la parte común a todas las guías.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CL",
      "display" : "Chile"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "DocumentEntry-Mapping",
    "uri" : "urn:ihe:iti:xds:documententry",
    "name" : "XDS and MHD Mapping"
  },
  {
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
  "baseDefinition" : "https://profiles.ihe.net/ITI/MHD/StructureDefinition/IHE.MHD.Comprehensive.DocumentReference",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "DocumentReference",
      "path" : "DocumentReference"
    },
    {
      "id" : "DocumentReference.masterIdentifier",
      "path" : "DocumentReference.masterIdentifier",
      "short" : "Identificador del documento en el índice. Lo genera el nodo para cada documento y para cada versión: sistema urn:ietf:rfc:3986 y valor urn:oid:2.25.{entero}, derivado de un UUID aleatorio.",
      "definition" : "Identificador único del documento y de su versión en el índice nacional. Convención de la red: `system` = `urn:ietf:rfc:3986` y `value` = `urn:oid:2.25.{entero}`, donde el entero es el UUID aleatorio que el nodo genera para cada documento, expresado en decimal (arco 2.25 de ISO/IEC 9834-8). Cada versión de un documento lleva el suyo. XDS exige unicidad global, no un OID de un nodo ni un número local. El identificador que el sistema de origen usa para entregar el documento a su nodo es otro y no se publica como `masterIdentifier` del índice (ver `MinsalEntradaDocumentoMhd`).",
      "mustSupport" : true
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
      "short" : "Tipo de documento (LOINC). Cada guía de dominio fija el código que le corresponde (ej. 11502-2 para laboratorio, 18748-4 para imagenología)."
    },
    {
      "id" : "DocumentReference.category",
      "path" : "DocumentReference.category",
      "short" : "Categoría del documento (ej. v2-0074). En IHE MHD Minimal es 0..1; esta guía la fija en 1..1, la misma cardinalidad del perfil Comprehensive. Cada guía de dominio fija el código que le corresponde (ej. LAB, RAD)."
    },
    {
      "id" : "DocumentReference.subject",
      "path" : "DocumentReference.subject",
      "short" : "Referencia al paciente en el MPI nacional ({base del MPI}/Patient/{id}), sin identifier. El RUN va en context.sourcePatientInfo."
    },
    {
      "id" : "DocumentReference.subject.reference",
      "path" : "DocumentReference.subject.reference",
      "min" : 1
    },
    {
      "id" : "DocumentReference.subject.identifier",
      "path" : "DocumentReference.subject.identifier",
      "max" : "0"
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
      "short" : "Etiqueta de confidencialidad del documento. Obligatoria, como en el perfil Comprehensive de IHE MHD.",
      "definition" : "Etiqueta de seguridad y confidencialidad del documento. Se exige al menos una. El vocabulario base es la clasificación de confidencialidad de HL7 v3 (por ejemplo `N` normal, `R` restringida, `V` muy restringida), con binding extensible. El nodo asigna `N` por omisión cuando el origen no informa otra. MINSAL puede acotar el catálogo.",
      "binding" : {
        "strength" : "extensible",
        "valueSet" : "http://terminology.hl7.org/ValueSet/v3-ConfidentialityClassification"
      }
    },
    {
      "id" : "DocumentReference.content",
      "path" : "DocumentReference.content",
      "constraint" : [{
        "key" : "minsal-mhd-hash-size-1",
        "severity" : "error",
        "human" : "attachment.hash y attachment.size van juntos o faltan juntos: con su valor real en un documento fijo, o ausentes en un documento generado en cada consulta (On-Demand, ITI-65 sección 2:3.65.4.1.2.1).",
        "expression" : "attachment.hash.exists() = attachment.size.exists()",
        "source" : "https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalDocumentReferenceMhd"
      },
      {
        "key" : "minsal-mhd-hash-size-2",
        "severity" : "error",
        "human" : "Si el contenido es un Bundle documento FHIR (contentType application/fhir+json o application/fhir+xml), attachment.hash y attachment.size deben faltar (ITI-65 sección 2:3.65.4.1.2.1).",
        "expression" : "(attachment.contentType.startsWith('application/fhir+json') or attachment.contentType.startsWith('application/fhir+xml')).not() or (attachment.hash.empty() and attachment.size.empty())",
        "source" : "https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalDocumentReferenceMhd"
      }]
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
      "id" : "DocumentReference.content.attachment.url",
      "path" : "DocumentReference.content.attachment.url",
      "short" : "URL de recuperación del documento en el nodo central (ITI-68), con el patrón {base de la red}/fhir/Binary/{uuid}.",
      "definition" : "URL del endpoint de recuperación del nodo central para este documento: `{base de la red}/fhir/Binary/{uuid}`, donde `{uuid}` es un UUID v4 en minúsculas. No lleva el nodo, así que un traspaso de custodia no obliga a reescribir el índice. El nodo custodio publica esa URL en el ITI-65, y no la suya. El nodo central la exige exacta y toma la identidad del nodo de la credencial con que se conecta, no del cuerpo. ITI-67 la devuelve sin reescribirla. Solo el nodo del consultante cambia la base por la suya, para que el sistema consumidor hable únicamente con su nodo. Al recuperarla, el mediador entrega el PDF por omisión y el recurso Binary en JSON si se pide con `Accept: application/fhir+json` o `_format=json`. Esta regla se describe en `Arquitectura y flujos`.",
      "constraint" : [{
        "key" : "minsal-mhd-url-1",
        "severity" : "error",
        "human" : "content.attachment.url sigue el patrón del endpoint de recuperación del nodo central: {base de la red}/fhir/Binary/{uuid v4 en minúsculas}.",
        "expression" : "matches('^https?://[^/]+(/[^/]+)*/fhir/Binary/[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$')",
        "source" : "https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalDocumentReferenceMhd"
      }],
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.content.attachment.size",
      "path" : "DocumentReference.content.attachment.size",
      "short" : "Tamaño en bytes del contenido. Obligatorio junto con el hash, salvo que el contenido sea un Bundle documento FHIR o un documento generado en cada consulta (en ambos casos debe faltar).",
      "definition" : "Tamaño en bytes del contenido que se recupera con el contentType indicado. ITI-65 sección 2:3.65.4.1.2.1: el Document Source informa .hash y .size exactos. Deben faltar en dos casos: un Bundle documento FHIR, y un documento generado en cada consulta (On-Demand, ITI-65 sección 2:3.65.4.1.2.1), que el origen arma desde un registro cerrado. En ese segundo caso el índice no tiene el tamaño real y la red registra en la auditoría el tamaño de cada entrega. Esta guía no usa Delayed Document Assembly. Los dos elementos van juntos o faltan juntos (invariantes minsal-mhd-hash-size-1 y -2).",
      "mustSupport" : true
    },
    {
      "id" : "DocumentReference.content.attachment.hash",
      "path" : "DocumentReference.content.attachment.hash",
      "short" : "Hash SHA-1 en base64 del contenido. Obligatorio junto con el tamaño, salvo que el contenido sea un Bundle documento FHIR o un documento generado en cada consulta (en ambos casos debe faltar).",
      "definition" : "Hash SHA-1 en base64 del contenido que se recupera con el contentType indicado. Debe faltar en un Bundle documento FHIR y en un documento generado en cada consulta (On-Demand). En un documento fijo, el origen conserva el PDF emitido o lo regenera idéntico, y el mediador verifica el hash en cada recuperación. En un documento generado en cada consulta, el origen garantiza que el registro publicado no cambia (toda corrección es una versión nueva con `relatesTo.code = replaces`) y la red registra el SHA-256 de cada entrega. La red no puede verificar el contenido contra el índice en ese caso: esa integridad descansa en el emisor. Esta guía no usa Delayed Document Assembly.",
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
      "short" : "Código de formato IHE del documento (ej. urn:ihe:iti:xds:2017:mimeTypeSufficient para un PDF simple). IHE MHD declara binding preferred al ValueSet formatcode; este perfil no aprieta esa fuerza."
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
      "short" : "Período de la prestación documentada (por ejemplo, la toma de muestra o el examen)."
    },
    {
      "id" : "DocumentReference.context.facilityType",
      "path" : "DocumentReference.context.facilityType",
      "short" : "Tipo de establecimiento donde se realizó la prestación. MINSAL aún no define el conjunto de valores."
    },
    {
      "id" : "DocumentReference.context.practiceSetting",
      "path" : "DocumentReference.context.practiceSetting",
      "short" : "Especialidad o área clínica de la prestación. MINSAL aún no define el conjunto de valores."
    },
    {
      "id" : "DocumentReference.context.sourcePatientInfo",
      "path" : "DocumentReference.context.sourcePatientInfo",
      "short" : "Paciente contenido en el DocumentReference, con el RUN (tipo CL Core 01, system urn:oid:2.16.840.1.113883.2.22.1.152.1, valor con dígito verificador) y los datos demográficos mínimos."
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
