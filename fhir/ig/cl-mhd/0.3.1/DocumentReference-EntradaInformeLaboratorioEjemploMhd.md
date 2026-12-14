# Entrada de un informe de laboratorio desde el sistema de origen (JSON, sin HL7 v2) - Guía de Implementación FHIR - Perfil MHD Nacional MINSAL v0.3.1

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Entrada de un informe de laboratorio desde el sistema de origen (JSON, sin HL7 v2)**

## Example DocumentReference: Entrada de un informe de laboratorio desde el sistema de origen (JSON, sin HL7 v2)

Perfil: [Entrada del sistema de origen al nodo (MINSAL, JSON)](StructureDefinition-MinsalEntradaDocumentoMhd.md)

**masterIdentifier**: Identifier type for XDS UniqueId/urn:uuid:7b1f4c2e-5a3d-4e8f-9c6b-2d1a0e9f8b7c

**status**: Current

**type**: Reporte de laboratorio: Paciente:Punto temporal:Tipo:Documento:

**category**: Laboratory

**subject**: Identifier: RUN/12345678-5

**date**: 2026-11-28 10:00:00-0300

**author**: [Ejemplo Profesional (https://ejemplo.cl/run-profesional#11111111-1)](Practitioner-ProfesionalEjemploMhd.md)

**custodian**: [Laboratorio Clínico de Ejemplo](Organization-LaboratorioEjemploMhd.md)

> **content**

### Attachments

| | | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| - | **ContentType** | **Language** | **Data** | **Size** | **Hash** | **Title** | **Creation** |
| * | application/pdf | Español (Chile) | `JVBERi0xLjQgRUpFTVBMTyBNSEQgVFJBTlNWRVJTQUwgTUlOU0FMIC0gbm8gZXMgdW4gZG9jdW1lbnRvIHJlYWw=` | 65 | `1fBXCNsPxjFsQywX7JJOYNvywmc=` | Informe de laboratorio (entrada JSON del sistema de origen) | 2026-11-28 09:45:00-0300 |

**format**: [IHE Format Code set for use with Document Sharing: urn:ihe:iti:xds:2017:mimeTypeSufficient](https://profiles.ihe.net/fhir/ihe.formatcode.fhir/1.6.0/CodeSystem-formatcode.html#formatcode-urn.58ihe.58iti.58xds.582017.58mimeTypeSufficient) (mimeType Sufficient)

### Contexts

| | | |
| :--- | :--- | :--- |
| - | **Period** | **Related** |
| * | 2026-11-28 09:30:00-0300 --> (ongoing) | [ServiceRequest Hemograma (código de prestación FONASA de la solicitud; no se fija un `system`/código concreto en este ejemplo transversal, ya que el arancel vigente lo define la guía de dominio de Laboratorio, no este repo)](ServiceRequest-SolicitudEjemploMhd.md) |



## Resource Content

```json
{
  "resourceType" : "DocumentReference",
  "id" : "EntradaInformeLaboratorioEjemploMhd",
  "meta" : {
    "profile" : ["https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalEntradaDocumentoMhd"]
  },
  "masterIdentifier" : {
    "type" : {
      "coding" : [{
        "system" : "https://profiles.ihe.net/ITI/MHD/CodeSystem/IHE.MHD.MHDIdentifierType",
        "code" : "uniqueId"
      }]
    },
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:uuid:7b1f4c2e-5a3d-4e8f-9c6b-2d1a0e9f8b7c"
  },
  "status" : "current",
  "type" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "11502-2"
    }]
  },
  "category" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v2-0074",
      "code" : "LAB",
      "display" : "Laboratory"
    }]
  }],
  "subject" : {
    "identifier" : {
      "type" : {
        "coding" : [{
          "system" : "https://hl7chile.cl/fhir/ig/clcore/CodeSystem/CSTipoIdentificador",
          "code" : "01",
          "display" : "RUN"
        }]
      },
      "system" : "urn:oid:2.16.840.1.113883.2.22.1.152.1",
      "value" : "12345678-5"
    }
  },
  "date" : "2026-11-28T10:00:00-03:00",
  "author" : [{
    "reference" : "Practitioner/ProfesionalEjemploMhd"
  }],
  "custodian" : {
    "reference" : "Organization/LaboratorioEjemploMhd"
  },
  "content" : [{
    "attachment" : {
      "contentType" : "application/pdf",
      "language" : "es-CL",
      "data" : "JVBERi0xLjQgRUpFTVBMTyBNSEQgVFJBTlNWRVJTQUwgTUlOU0FMIC0gbm8gZXMgdW4gZG9jdW1lbnRvIHJlYWw=",
      "size" : 65,
      "hash" : "1fBXCNsPxjFsQywX7JJOYNvywmc=",
      "title" : "Informe de laboratorio (entrada JSON del sistema de origen)",
      "creation" : "2026-11-28T09:45:00-03:00"
    },
    "format" : {
      "system" : "http://ihe.net/fhir/ihe.formatcode.fhir/CodeSystem/formatcode",
      "code" : "urn:ihe:iti:xds:2017:mimeTypeSufficient"
    }
  }],
  "context" : {
    "period" : {
      "start" : "2026-11-28T09:30:00-03:00"
    },
    "related" : [{
      "reference" : "ServiceRequest/SolicitudEjemploMhd"
    }]
  }
}

```
