# Referencia documental de un informe de laboratorio atomizado (Bundle documento FHIR) - Guía de Implementación FHIR - Perfil MHD Nacional MINSAL v0.3.1

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Referencia documental de un informe de laboratorio atomizado (Bundle documento FHIR)**

## Example DocumentReference: Referencia documental de un informe de laboratorio atomizado (Bundle documento FHIR)



## Resource Content

```json
{
  "resourceType" : "DocumentReference",
  "id" : "InformeLaboratorioAtomizadoEjemploMhd",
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
    "value" : "urn:oid:2.25.112233445566778899001122334455667788990"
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
    "reference" : "Patient/PacienteEjemploMhd"
  },
  "date" : "2026-11-04T10:00:00-03:00",
  "author" : [{
    "reference" : "#ProfesionalEjemploMhd"
  }],
  "custodian" : {
    "reference" : "Organization/LaboratorioEjemploMhd"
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
      "contentType" : "application/fhir+json",
      "language" : "es-CL",
      "url" : "https://bus.minsal.cl/red/fhir/Binary/5e6f7a8b-9c0d-4e1f-a2b3-c4d5e6f70819",
      "title" : "Informe de laboratorio atomizado (ejemplo)",
      "creation" : "2026-11-04T09:45:00-03:00"
    },
    "format" : {
      "system" : "http://ihe.net/fhir/ihe.formatcode.fhir/CodeSystem/formatcode",
      "code" : "urn:ihe:iti:xds:2017:mimeTypeSufficient"
    }
  }],
  "context" : {
    "period" : {
      "start" : "2026-11-04T09:30:00-03:00"
    },
    "facilityType" : {
      "text" : "Laboratorio"
    },
    "practiceSetting" : {
      "text" : "Laboratorio"
    },
    "sourcePatientInfo" : {
      "reference" : "#PacienteContenidoEjemploMhd"
    },
    "related" : [{
      "reference" : "ServiceRequest/SolicitudEjemploMhd"
    }]
  }
}

```
