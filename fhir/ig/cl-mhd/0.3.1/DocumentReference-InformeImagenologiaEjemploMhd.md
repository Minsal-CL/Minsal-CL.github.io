# Referencia documental de un informe de imagenología (forma almacenada) - Guía de Implementación FHIR - Perfil MHD Nacional MINSAL v0.3.1

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Referencia documental de un informe de imagenología (forma almacenada)**

## Example DocumentReference: Referencia documental de un informe de imagenología (forma almacenada)



## Resource Content

```json
{
  "resourceType" : "DocumentReference",
  "id" : "InformeImagenologiaEjemploMhd",
  "meta" : {
    "profile" : ["https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalDocumentReferenceMhd",
    "https://profiles.ihe.net/ITI/MHD/StructureDefinition/IHE.MHD.Comprehensive.DocumentReference"]
  },
  "contained" : [{
    "resourceType" : "Patient",
    "id" : "PacienteContenidoEjemploMhd",
    "identifier" : [{
      "use" : "official",
      "type" : {
        "coding" : [{
          "system" : "https://hl7chile.cl/fhir/ig/clcore/CodeSystem/CSTipoIdentificador",
          "code" : "01",
          "display" : "RUN"
        }]
      },
      "system" : "urn:oid:2.16.840.1.113883.2.22.1.152.1",
      "value" : "12345678-5"
    }],
    "name" : [{
      "family" : "Ejemplo",
      "given" : ["Paciente"]
    }],
    "gender" : "unknown"
  },
  {
    "resourceType" : "Practitioner",
    "id" : "ProfesionalEjemploMhd",
    "identifier" : [{
      "system" : "https://ejemplo.cl/run-profesional",
      "value" : "11111111-1"
    }],
    "name" : [{
      "family" : "Profesional",
      "given" : ["Ejemplo"]
    }]
  }],
  "masterIdentifier" : {
    "type" : {
      "coding" : [{
        "system" : "https://profiles.ihe.net/ITI/MHD/CodeSystem/IHE.MHD.MHDIdentifierType",
        "code" : "uniqueId"
      }]
    },
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.203947561829304756182930475618293047561"
  },
  "status" : "current",
  "type" : {
    "coding" : [{
      "system" : "http://loinc.org",
      "code" : "18748-4",
      "display" : "Diagnostic imaging study"
    }]
  },
  "category" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v2-0074",
      "code" : "RAD",
      "display" : "Radiology"
    }]
  }],
  "subject" : {
    "reference" : "Patient/PacienteEjemploMhd"
  },
  "date" : "2026-11-02T11:00:00-03:00",
  "author" : [{
    "reference" : "#ProfesionalEjemploMhd"
  }],
  "custodian" : {
    "reference" : "Organization/CentroImagenologiaEjemploMhd"
  },
  "securityLabel" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-Confidentiality",
      "code" : "N",
      "display" : "normal"
    }]
  }],
  "content" : [{
    "attachment" : {
      "contentType" : "application/pdf",
      "language" : "es-CL",
      "url" : "https://bus.minsal.cl/red/fhir/Binary/7c9d1a52-8e3b-4f60-b2a4-1d5e6f708192",
      "size" : 65,
      "hash" : "1fBXCNsPxjFsQywX7JJOYNvywmc=",
      "title" : "Informe de imagenología (ejemplo)",
      "creation" : "2026-11-02T10:45:00-03:00"
    },
    "format" : {
      "system" : "http://ihe.net/fhir/ihe.formatcode.fhir/CodeSystem/formatcode",
      "code" : "urn:ihe:iti:xds:2017:mimeTypeSufficient"
    }
  }],
  "context" : {
    "period" : {
      "start" : "2026-11-02T10:30:00-03:00"
    },
    "facilityType" : {
      "text" : "Imagenología"
    },
    "practiceSetting" : {
      "text" : "Imagenología"
    },
    "sourcePatientInfo" : {
      "reference" : "#PacienteContenidoEjemploMhd"
    }
  }
}

```
