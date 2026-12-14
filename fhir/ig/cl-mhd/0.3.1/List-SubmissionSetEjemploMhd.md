# SubmissionSet de la publicación de un informe de laboratorio - Guía de Implementación FHIR - Perfil MHD Nacional MINSAL v0.3.1

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **SubmissionSet de la publicación de un informe de laboratorio**

## Example List: SubmissionSet de la publicación de un informe de laboratorio

Perfils: [Lista SubmissionSet MINSAL (ITI-65, IHE MHD Comprehensive)](StructureDefinition-MinsalSubmissionSetMhd.md), [MHD SubmissionSet Comprehensive](https://profiles.ihe.net/ITI/MHD/4.2.5/StructureDefinition-IHE.MHD.Comprehensive.SubmissionSet.html)

| | | | |
| :--- | :--- | :--- | :--- |
| Date: 2026-12-02 10:00:00-0300 | Mode: Working List | Status: Current | Code: SubmissionSet as a FHIR List |
| Asunto:[Paciente Ejemplo Unknown, DoB Unknown ( RUN: 12345678-5 (use: official))](Patient-PacienteEjemploMhd.md) | | | |

* **Items**: [DocumentReference: masterIdentifier = OID:2.25.271828182845904523536028747135266249775; status = current; type = Reporte de laboratorio: Paciente:Punto temporal:Tipo:Documento:; category = Laboratory; date = 2026-12-02 10:00:00-0300; securityLabel = normal](Bundle-ProvideBundleEjemploMhd.md#urn-uuid-aaaaaaaa-bbbb-cccc-dddd-e00111100002)



## Resource Content

```json
{
  "resourceType" : "List",
  "id" : "SubmissionSetEjemploMhd",
  "meta" : {
    "profile" : ["https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalSubmissionSetMhd",
    "https://profiles.ihe.net/ITI/MHD/StructureDefinition/IHE.MHD.Comprehensive.SubmissionSet"]
  },
  "extension" : [{
    "url" : "https://profiles.ihe.net/ITI/MHD/StructureDefinition/ihe-sourceId",
    "valueIdentifier" : {
      "value" : "urn:oid:2.25.100000000000000000000000000000000001"
    }
  },
  {
    "url" : "https://profiles.ihe.net/ITI/MHD/StructureDefinition/ihe-designationType",
    "valueCodeableConcept" : {
      "coding" : [{
        "system" : "http://loinc.org",
        "code" : "11502-2"
      }]
    }
  }],
  "identifier" : [{
    "use" : "usual",
    "type" : {
      "coding" : [{
        "system" : "https://profiles.ihe.net/ITI/MHD/CodeSystem/IHE.MHD.MHDIdentifierType",
        "code" : "uniqueId"
      }]
    },
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.25.314159265358979323846264338327950288419"
  }],
  "status" : "current",
  "mode" : "working",
  "code" : {
    "coding" : [{
      "system" : "https://profiles.ihe.net/ITI/MHD/CodeSystem/MHDlistTypes",
      "code" : "submissionset"
    }]
  },
  "subject" : {
    "reference" : "Patient/PacienteEjemploMhd"
  },
  "date" : "2026-12-02T10:00:00-03:00",
  "entry" : [{
    "item" : {
      "reference" : "urn:uuid:aaaaaaaa-bbbb-cccc-dddd-e00111100002"
    }
  }]
}

```
