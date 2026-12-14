# ITI-65: publicación de un informe de laboratorio nuevo - Guía de Implementación FHIR - Perfil MHD Nacional MINSAL v0.3.1

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **ITI-65: publicación de un informe de laboratorio nuevo**

## Example Bundle: ITI-65: publicación de un informe de laboratorio nuevo



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "ProvideBundleEjemploMhd",
  "meta" : {
    "profile" : ["https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalProvideBundleMhd",
    "https://profiles.ihe.net/ITI/MHD/StructureDefinition/IHE.MHD.Comprehensive.ProvideBundle"]
  },
  "type" : "transaction",
  "timestamp" : "2026-12-02T10:00:00-03:00",
  "entry" : [{
    "fullUrl" : "urn:uuid:aaaaaaaa-bbbb-cccc-dddd-e00111100001",
    "resource" : {
      "resourceType" : "List",
      "id" : "SubmissionSetEjemploMhd",
      "meta" : {
        "profile" : ["https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalSubmissionSetMhd",
        "https://profiles.ihe.net/ITI/MHD/StructureDefinition/IHE.MHD.Comprehensive.SubmissionSet"]
      },
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"List_SubmissionSetEjemploMhd\"> </a><p class=\"res-header-id\"><b>Generated Narrative: Lista SubmissionSetEjemploMhd</b></p><a name=\"SubmissionSetEjemploMhd\"> </a><a name=\"hcSubmissionSetEjemploMhd\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Perfils: <a href=\"StructureDefinition-MinsalSubmissionSetMhd.html\">Lista SubmissionSet MINSAL (ITI-65, IHE MHD Comprehensive)</a>, <a href=\"https://profiles.ihe.net/ITI/MHD/4.2.5/StructureDefinition-IHE.MHD.Comprehensive.SubmissionSet.html\">MHD SubmissionSet Comprehensive</a></p></div><table class=\"clstu\"><tr><td>Date: 2026-12-02 10:00:00-0300 </td><td>Mode: Working List </td><td>Status: Current </td><td>Code: SubmissionSet as a FHIR List </td></tr><tr><td>Asunto: <a href=\"Patient-PacienteEjemploMhd.html\">Paciente Ejemplo  Unknown, DoB Unknown ( RUN: 12345678-5 (use: official))</a></td></tr></table><table class=\"grid\"><tr style=\"backgound-color: #eeeeee\"><td><b>Items</b></td></tr><tr><td><a href=\"Bundle-ProvideBundleEjemploMhd.html#urn-uuid-aaaaaaaa-bbbb-cccc-dddd-e00111100002\">DocumentReference: masterIdentifier = OID:2.25.271828182845904523536028747135266249775; status = current; type = Reporte de laboratorio: Paciente:Punto temporal:Tipo:Documento:; category = Laboratory; date = 2026-12-02 10:00:00-0300; securityLabel = normal</a></td></tr></table></div>"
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
    },
    "request" : {
      "method" : "POST",
      "url" : "List"
    }
  },
  {
    "fullUrl" : "urn:uuid:aaaaaaaa-bbbb-cccc-dddd-e00111100002",
    "resource" : {
      "resourceType" : "DocumentReference",
      "id" : "InformeLaboratorioPublicacionEjemploMhd",
      "meta" : {
        "profile" : ["https://interoperabilidad.minsal.cl/fhir/ig/mhd/StructureDefinition/MinsalDocumentReferenceMhd",
        "https://profiles.ihe.net/ITI/MHD/StructureDefinition/IHE.MHD.Comprehensive.DocumentReference"]
      },
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"DocumentReference_InformeLaboratorioPublicacionEjemploMhd\"> </a><p class=\"res-header-id\"><b>Generated Narrative: ReferenciaDocumento InformeLaboratorioPublicacionEjemploMhd</b></p><a name=\"InformeLaboratorioPublicacionEjemploMhd\"> </a><a name=\"hcInformeLaboratorioPublicacionEjemploMhd\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Perfils: <a href=\"StructureDefinition-MinsalDocumentReferenceMhd.html\">Referencia documental MINSAL (IHE MHD, forma almacenada)</a>, <a href=\"https://profiles.ihe.net/ITI/MHD/4.2.5/StructureDefinition-IHE.MHD.Comprehensive.DocumentReference.html\">MHD DocumentReference Comprehensive</a></p></div><p><b>masterIdentifier</b>: Identifier type for XDS UniqueId/urn:oid:2.25.271828182845904523536028747135266249775</p><p><b>status</b>: Current</p><p><b>type</b>: <span title=\"Codes:{http://loinc.org 11502-2}\">Reporte de laboratorio: Paciente:Punto temporal:Tipo:Documento:</span></p><p><b>category</b>: <span title=\"Codes:{http://terminology.hl7.org/CodeSystem/v2-0074 LAB}\">Laboratory</span></p><p><b>subject</b>: <a href=\"Patient-PacienteEjemploMhd.html\">Paciente Ejemplo  Unknown, DoB Unknown ( RUN: 12345678-5 (use: official))</a></p><p><b>date</b>: 2026-12-02 10:00:00-0300</p><p><b>author</b>: <a href=\"#hcInformeLaboratorioPublicacionEjemploMhd/ProfesionalEjemploMhd\">Ejemplo Profesional (https://ejemplo.cl/run-profesional#11111111-1)</a></p><p><b>custodian</b>: <a href=\"Organization-LaboratorioEjemploMhd.html\">Laboratorio Clínico de Ejemplo</a></p><p><b>securityLabel</b>: <span title=\"Codes:{http://terminology.hl7.org/CodeSystem/v3-Confidentiality N}\">normal</span></p><blockquote><p><b>content</b></p><h3>Attachments</h3><table class=\"grid\"><tr><td style=\"display: none\">-</td><td><b>ContentType</b></td><td><b>Language</b></td><td><b>Url</b></td><td><b>Size</b></td><td><b>Hash</b></td><td><b>Title</b></td><td><b>Creation</b></td></tr><tr><td style=\"display: none\">*</td><td>application/pdf</td><td>Español (Chile)</td><td><a href=\"https://bus.minsal.cl/red/fhir/Binary/2d4f6a8c-1e3b-4d5f-8a7c-9b0e1d2f3a4b\">https://bus.minsal.cl/red/fhir/Binary/2d4f6a8c-1e3b-4d5f-8a7c-9b0e1d2f3a4b</a></td><td>65</td><td><code>1fBXCNsPxjFsQywX7JJOYNvywmc=</code></td><td>Informe de laboratorio (ejemplo de publicación)</td><td>2026-12-02 09:45:00-0300</td></tr></table><p><b>format</b>: <a href=\"https://profiles.ihe.net/fhir/ihe.formatcode.fhir/1.6.0/CodeSystem-formatcode.html#formatcode-urn.58ihe.58iti.58xds.582017.58mimeTypeSufficient\">IHE Format Code set for use with Document Sharing: urn:ihe:iti:xds:2017:mimeTypeSufficient</a> (mimeType Sufficient)</p></blockquote><h3>Contexts</h3><table class=\"grid\"><tr><td style=\"display: none\">-</td><td><b>Period</b></td><td><b>FacilityType</b></td><td><b>PracticeSetting</b></td><td><b>SourcePatientInfo</b></td></tr><tr><td style=\"display: none\">*</td><td>2026-12-02 09:30:00-0300 --&gt; (ongoing)</td><td><span title=\"Codes:\">Laboratorio</span></td><td><span title=\"Codes:\">Laboratorio</span></td><td><a href=\"#hcInformeLaboratorioPublicacionEjemploMhd/PacienteContenidoEjemploMhd\">Paciente Ejemplo  Unknown, DoB Unknown ( RUN: 12345678-5 (use: official))</a></td></tr></table><hr/><blockquote><p class=\"res-header-id\"><b>Generated Narrative: Paciente #PacienteContenidoEjemploMhd</b></p><a name=\"InformeLaboratorioPublicacionEjemploMhd/PacienteContenidoEjemploMhd\"> </a><a name=\"hcInformeLaboratorioPublicacionEjemploMhd/PacienteContenidoEjemploMhd\"> </a><p style=\"border: 1px #661aff solid; background-color: #e6e6ff; padding: 10px;\">Paciente Ejemplo  Unknown, DoB Unknown ( RUN: 12345678-5 (use: official))</p><hr/></blockquote><hr/><blockquote><p class=\"res-header-id\"><b>Generated Narrative: Practicante / Profesional #ProfesionalEjemploMhd</b></p><a name=\"InformeLaboratorioPublicacionEjemploMhd/ProfesionalEjemploMhd\"> </a><a name=\"hcInformeLaboratorioPublicacionEjemploMhd/ProfesionalEjemploMhd\"> </a><p style=\"border: 1px #661aff solid; background-color: #e6e6ff; padding: 10px;\">Ejemplo Profesional (https://ejemplo.cl/run-profesional#11111111-1)</p><hr/></blockquote></div>"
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
        "value" : "urn:oid:2.25.271828182845904523536028747135266249775"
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
      "date" : "2026-12-02T10:00:00-03:00",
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
          "contentType" : "application/pdf",
          "language" : "es-CL",
          "url" : "https://bus.minsal.cl/red/fhir/Binary/2d4f6a8c-1e3b-4d5f-8a7c-9b0e1d2f3a4b",
          "size" : 65,
          "hash" : "1fBXCNsPxjFsQywX7JJOYNvywmc=",
          "title" : "Informe de laboratorio (ejemplo de publicación)",
          "creation" : "2026-12-02T09:45:00-03:00"
        },
        "format" : {
          "system" : "http://ihe.net/fhir/ihe.formatcode.fhir/CodeSystem/formatcode",
          "code" : "urn:ihe:iti:xds:2017:mimeTypeSufficient"
        }
      }],
      "context" : {
        "period" : {
          "start" : "2026-12-02T09:30:00-03:00"
        },
        "facilityType" : {
          "text" : "Laboratorio"
        },
        "practiceSetting" : {
          "text" : "Laboratorio"
        },
        "sourcePatientInfo" : {
          "reference" : "#PacienteContenidoEjemploMhd"
        }
      }
    },
    "request" : {
      "method" : "POST",
      "url" : "DocumentReference"
    }
  }]
}

```
