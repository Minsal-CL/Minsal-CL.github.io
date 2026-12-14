# Paciente de ejemplo (transversal, sin perfilar) - Guía de Implementación FHIR - Perfil MHD Nacional MINSAL v0.3.1

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **Paciente de ejemplo (transversal, sin perfilar)**

## Example Patient: Paciente de ejemplo (transversal, sin perfilar)

Paciente Ejemplo Unknown, DoB Unknown ( RUN: 12345678-5 (use: official))

-------



## Resource Content

```json
{
  "resourceType" : "Patient",
  "id" : "PacienteEjemploMhd",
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
}

```
