#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Provincias 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-provincias-cs | *Versión*:1.0.0 |
| Active a partir de 2023-01-15 . | *Nombre computable*:ProvinciasCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.16.31 | |

 
Provincias 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Provincias](ValueSet-eis-provincias-vs.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-provincias-cs",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-provincias-cs",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.16.31"
  }],
  "version" : "1.0.0",
  "name" : "ProvinciasCS",
  "title" : "Provincias",
  "status" : "active",
  "experimental" : false,
  "date" : "2023-01-15",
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
  "description" : "Provincias",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CL",
      "display" : "Chile"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 56,
  "concept" : [{
    "code" : "11",
    "display" : "Iquique",
    "definition" : "Iquique"
  },
  {
    "code" : "14",
    "display" : "Tamarugal",
    "definition" : "Tamarugal"
  },
  {
    "code" : "21",
    "display" : "Antofagasta",
    "definition" : "Antofagasta"
  },
  {
    "code" : "22",
    "display" : "El Loa",
    "definition" : "El Loa"
  },
  {
    "code" : "23",
    "display" : "Tocopilla",
    "definition" : "Tocopilla"
  },
  {
    "code" : "31",
    "display" : "Copiapó",
    "definition" : "Copiapó"
  },
  {
    "code" : "32",
    "display" : "Chañaral",
    "definition" : "Chañaral"
  },
  {
    "code" : "33",
    "display" : "Huasco",
    "definition" : "Huasco"
  },
  {
    "code" : "41",
    "display" : "Elqui",
    "definition" : "Elqui"
  },
  {
    "code" : "42",
    "display" : "Choapa",
    "definition" : "Choapa"
  },
  {
    "code" : "43",
    "display" : "Limarí",
    "definition" : "Limarí"
  },
  {
    "code" : "51",
    "display" : "Valparaíso",
    "definition" : "Valparaíso"
  },
  {
    "code" : "52",
    "display" : "Isla de Pascua",
    "definition" : "Isla de Pascua"
  },
  {
    "code" : "53",
    "display" : "Los Andes",
    "definition" : "Los Andes"
  },
  {
    "code" : "54",
    "display" : "Petorca",
    "definition" : "Petorca"
  },
  {
    "code" : "55",
    "display" : "Quillota",
    "definition" : "Quillota"
  },
  {
    "code" : "56",
    "display" : "San Antonio",
    "definition" : "San Antonio"
  },
  {
    "code" : "57",
    "display" : "San Felipe de Aconcagua",
    "definition" : "San Felipe de Aconcagua"
  },
  {
    "code" : "58",
    "display" : "Marga Marga",
    "definition" : "Marga Marga"
  },
  {
    "code" : "61",
    "display" : "Cachapoal",
    "definition" : "Cachapoal"
  },
  {
    "code" : "62",
    "display" : "Cardenal Caro",
    "definition" : "Cardenal Caro"
  },
  {
    "code" : "63",
    "display" : "Colchagua",
    "definition" : "Colchagua"
  },
  {
    "code" : "71",
    "display" : "Talca",
    "definition" : "Talca"
  },
  {
    "code" : "72",
    "display" : "Cauquenes",
    "definition" : "Cauquenes"
  },
  {
    "code" : "73",
    "display" : "Curicó",
    "definition" : "Curicó"
  },
  {
    "code" : "74",
    "display" : "Linares",
    "definition" : "Linares"
  },
  {
    "code" : "81",
    "display" : "Concepción",
    "definition" : "Concepción"
  },
  {
    "code" : "82",
    "display" : "Arauco",
    "definition" : "Arauco"
  },
  {
    "code" : "83",
    "display" : "Biobío",
    "definition" : "Biobío"
  },
  {
    "code" : "91",
    "display" : "Cautín",
    "definition" : "Cautín"
  },
  {
    "code" : "92",
    "display" : "Malleco",
    "definition" : "Malleco"
  },
  {
    "code" : "101",
    "display" : "Llanquihue",
    "definition" : "Llanquihue"
  },
  {
    "code" : "102",
    "display" : "Chiloé",
    "definition" : "Chiloé"
  },
  {
    "code" : "103",
    "display" : "Osorno",
    "definition" : "Osorno"
  },
  {
    "code" : "104",
    "display" : "Palena",
    "definition" : "Palena"
  },
  {
    "code" : "111",
    "display" : "Coyhaique",
    "definition" : "Coyhaique"
  },
  {
    "code" : "112",
    "display" : "Capitán Prat",
    "definition" : "Capitán Prat"
  },
  {
    "code" : "113",
    "display" : "Aysén",
    "definition" : "Aysén"
  },
  {
    "code" : "114",
    "display" : "General Carrera",
    "definition" : "General Carrera"
  },
  {
    "code" : "121",
    "display" : "Magallanes",
    "definition" : "Magallanes"
  },
  {
    "code" : "122",
    "display" : "Antártica Chilena",
    "definition" : "Antártica Chilena"
  },
  {
    "code" : "123",
    "display" : "Tierra del Fuego",
    "definition" : "Tierra del Fuego"
  },
  {
    "code" : "124",
    "display" : "Última Esperanza",
    "definition" : "Última Esperanza"
  },
  {
    "code" : "131",
    "display" : "Santiago",
    "definition" : "Santiago"
  },
  {
    "code" : "132",
    "display" : "Cordillera",
    "definition" : "Cordillera"
  },
  {
    "code" : "133",
    "display" : "Chacabuco",
    "definition" : "Chacabuco"
  },
  {
    "code" : "134",
    "display" : "Maipo",
    "definition" : "Maipo"
  },
  {
    "code" : "135",
    "display" : "Melipilla",
    "definition" : "Melipilla"
  },
  {
    "code" : "136",
    "display" : "Talagante",
    "definition" : "Talagante"
  },
  {
    "code" : "141",
    "display" : "Valdivia",
    "definition" : "Valdivia"
  },
  {
    "code" : "142",
    "display" : "Ranco",
    "definition" : "Ranco"
  },
  {
    "code" : "151",
    "display" : "Arica",
    "definition" : "Arica"
  },
  {
    "code" : "152",
    "display" : "Parinacota",
    "definition" : "Parinacota"
  },
  {
    "code" : "161",
    "display" : "Diguillín",
    "definition" : "Diguillín"
  },
  {
    "code" : "162",
    "display" : "Itata",
    "definition" : "Itata"
  },
  {
    "code" : "163",
    "display" : "Punilla",
    "definition" : "Punilla"
  }]
}

```
