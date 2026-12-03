#  - EIS - Guía de Estándares de Información de Salud

## CodeSystem: Ocupaciones Desagregadas 

| | |
| :--- | :--- |
| *URL oficial*:https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-OcupacionesDesagregadas-CS | *Versión*:1.0.0 |
| Active a partir de 2026-03-01 . | *Nombre computable*:OcupacionesDesagregadasCS |
| *Otros identificadores:*OID:2.16.840.1.113883.2.22.16.9 | |

 
Código asociados a el detalle de las ocupaciones de un paciente 

Se hace referencia a este sistema de códigos en la definición de los siguientes conjuntos de valores:

* [Ocupaciones Desagregadas](ValueSet-eis-OcupacionesDesagregadas-VS.md)

-------

 [Descripción de los cuadros anteriores](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "eis-OcupacionesDesagregadas-CS",
  "language" : "es",
  "url" : "https://interoperabilidad.minsal.cl/fhir/ig/eis/CodeSystem/eis-OcupacionesDesagregadas-CS",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:2.16.840.1.113883.2.22.16.9"
  }],
  "version" : "1.0.0",
  "name" : "OcupacionesDesagregadasCS",
  "title" : "Ocupaciones Desagregadas",
  "status" : "active",
  "experimental" : false,
  "date" : "2026-03-01T00:00:00-03:00",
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
  "description" : "Código asociados a el detalle de las ocupaciones de un paciente",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "CL",
      "display" : "Chile"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 444,
  "concept" : [{
    "code" : "110",
    "display" : "Oficiales de las Fuerzas Armadas",
    "definition" : "Oficiales de las Fuerzas Armadas"
  },
  {
    "code" : "210",
    "display" : "Suboficiales de las Fuerzas Armadas",
    "definition" : "Suboficiales de las Fuerzas Armadas"
  },
  {
    "code" : "310",
    "display" : "Otros miembros de las Fuerzas Armadas",
    "definition" : "Otros miembros de las Fuerzas Armadas"
  },
  {
    "code" : "1111",
    "display" : "Miembros del poder ejecutivo y legislativo",
    "definition" : "Miembros del poder ejecutivo y legislativo"
  },
  {
    "code" : "1112",
    "display" : "Personal directivo de la administración pública",
    "definition" : "Personal directivo de la administración pública"
  },
  {
    "code" : "1113",
    "display" : "Jefes de comunidades indígenas",
    "definition" : "Jefes de comunidades indígenas"
  },
  {
    "code" : "1114",
    "display" : "Dirigentes de organizaciones sociales y/o políticas (sindicatos, organizaciones sociales, partidos políticos, entre otras)",
    "definition" : "Dirigentes de organizaciones sociales y/o políticas (sindicatos, organizaciones sociales, partidos políticos, entre otras)"
  },
  {
    "code" : "1120",
    "display" : "Directores y gerentes generales de empresas",
    "definition" : "Directores y gerentes generales de empresas"
  },
  {
    "code" : "1211",
    "display" : "Directores, gerentes y administradores de finanzas",
    "definition" : "Directores, gerentes y administradores de finanzas"
  },
  {
    "code" : "1212",
    "display" : "Directores, gerentes y administradores de recursos humanos",
    "definition" : "Directores, gerentes y administradores de recursos humanos"
  },
  {
    "code" : "1213",
    "display" : "Directores, gerentes y administradores de políticas empresariales y planificación",
    "definition" : "Directores, gerentes y administradores de políticas empresariales y planificación"
  },
  {
    "code" : "1219",
    "display" : "Otros directores, gerentes y administradores de servicios administrativos no clasificados previamente",
    "definition" : "Otros directores, gerentes y administradores de servicios administrativos no clasificados previamente"
  },
  {
    "code" : "1221",
    "display" : "Directores, gerentes y administradores comercialización",
    "definition" : "Directores, gerentes y administradores comercialización"
  },
  {
    "code" : "1222",
    "display" : "Directores, gerentes y administradores de publicidad y relaciones públicas",
    "definition" : "Directores, gerentes y administradores de publicidad y relaciones públicas"
  },
  {
    "code" : "1223",
    "display" : "Directores, gerentes y administradores de investigación y desarrollo",
    "definition" : "Directores, gerentes y administradores de investigación y desarrollo"
  },
  {
    "code" : "1311",
    "display" : "Directores, gerentes y administradores de producción y operaciones agropecuarias y de silvicultura",
    "definition" : "Directores, gerentes y administradores de producción y operaciones agropecuarias y de silvicultura"
  },
  {
    "code" : "1312",
    "display" : "Directores, gerentes y administradores de producción y operaciones de acuicultura y pesca",
    "definition" : "Directores, gerentes y administradores de producción y operaciones de acuicultura y pesca"
  },
  {
    "code" : "1321",
    "display" : "Directores, gerentes y administradores de industrias manufactureras",
    "definition" : "Directores, gerentes y administradores de industrias manufactureras"
  },
  {
    "code" : "1322",
    "display" : "Directores, gerentes y administradores de explotaciones mineras",
    "definition" : "Directores, gerentes y administradores de explotaciones mineras"
  },
  {
    "code" : "1323",
    "display" : "Directores, gerentes y administradores de construcción",
    "definition" : "Directores, gerentes y administradores de construcción"
  },
  {
    "code" : "1324",
    "display" : "Directores, gerentes y administradores de empresas de abastecimiento, almacenamiento y distribución",
    "definition" : "Directores, gerentes y administradores de empresas de abastecimiento, almacenamiento y distribución"
  },
  {
    "code" : "1330",
    "display" : "Directores, gerentes y administradores de servicios de tecnología de la información y las comunicaciones",
    "definition" : "Directores, gerentes y administradores de servicios de tecnología de la información y las comunicaciones"
  },
  {
    "code" : "1341",
    "display" : "Directores, gerentes y administradores de servicios de cuidados infantiles",
    "definition" : "Directores, gerentes y administradores de servicios de cuidados infantiles"
  },
  {
    "code" : "1342",
    "display" : "Directores, gerentes y administradores de servicios de salud",
    "definition" : "Directores, gerentes y administradores de servicios de salud"
  },
  {
    "code" : "1343",
    "display" : "Directores, gerentes y administradores de servicios de cuidado de adultos mayores",
    "definition" : "Directores, gerentes y administradores de servicios de cuidado de adultos mayores"
  },
  {
    "code" : "1344",
    "display" : "Directores, generales y administradores de servicios de bienestar social",
    "definition" : "Directores, generales y administradores de servicios de bienestar social"
  },
  {
    "code" : "1345",
    "display" : "Directores, gerentes y administradores de servicios de educación",
    "definition" : "Directores, gerentes y administradores de servicios de educación"
  },
  {
    "code" : "1346",
    "display" : "Directores, gerentes y administradores de servicios financieros",
    "definition" : "Directores, gerentes y administradores de servicios financieros"
  },
  {
    "code" : "1349",
    "display" : "Directores, gerentes y administradores de otros servicios profesionales no clasificados previamente",
    "definition" : "Directores, gerentes y administradores de otros servicios profesionales no clasificados previamente"
  },
  {
    "code" : "1411",
    "display" : "Directores, gerentes y administradores de hoteles",
    "definition" : "Directores, gerentes y administradores de hoteles"
  },
  {
    "code" : "1412",
    "display" : "Directores, gerentes y administradores de restaurantes",
    "definition" : "Directores, gerentes y administradores de restaurantes"
  },
  {
    "code" : "1420",
    "display" : "Directores, gerentes y administradores de comercios al por mayor y al por menor",
    "definition" : "Directores, gerentes y administradores de comercios al por mayor y al por menor"
  },
  {
    "code" : "1431",
    "display" : "Directores, gerentes y administradores de centros deportivos, de esparcimiento y culturales",
    "definition" : "Directores, gerentes y administradores de centros deportivos, de esparcimiento y culturales"
  },
  {
    "code" : "1439",
    "display" : "Directores, gerentes y administradores de otros servicios no clasificados previamente",
    "definition" : "Directores, gerentes y administradores de otros servicios no clasificados previamente"
  },
  {
    "code" : "2111",
    "display" : "Físicos y astrónomos",
    "definition" : "Físicos y astrónomos"
  },
  {
    "code" : "2112",
    "display" : "Meteorólogos",
    "definition" : "Meteorólogos"
  },
  {
    "code" : "2113",
    "display" : "Químicos",
    "definition" : "Químicos"
  },
  {
    "code" : "2114",
    "display" : "Geólogos y geofísicos",
    "definition" : "Geólogos y geofísicos"
  },
  {
    "code" : "2120",
    "display" : "Matemáticos y estadísticos",
    "definition" : "Matemáticos y estadísticos"
  },
  {
    "code" : "2131",
    "display" : "Biólogos, botánicos, zoólogos, genetista y farmacólogos",
    "definition" : "Biólogos, botánicos, zoólogos, genetista y farmacólogos"
  },
  {
    "code" : "2132",
    "display" : "Agrónomos y profesionales del ámbito forestal y pesquero",
    "definition" : "Agrónomos y profesionales del ámbito forestal y pesquero"
  },
  {
    "code" : "2133",
    "display" : "Profesionales de la protección medioambiental",
    "definition" : "Profesionales de la protección medioambiental"
  },
  {
    "code" : "2134",
    "display" : "Bioquímicos",
    "definition" : "Bioquímicos"
  },
  {
    "code" : "2141",
    "display" : "Ingenieros industriales y de producción",
    "definition" : "Ingenieros industriales y de producción"
  },
  {
    "code" : "2142",
    "display" : "Ingenieros civiles, ingenieros en construcción y constructores civiles",
    "definition" : "Ingenieros civiles, ingenieros en construcción y constructores civiles"
  },
  {
    "code" : "2143",
    "display" : "Ingenieros mediambientales",
    "definition" : "Ingenieros mediambientales"
  },
  {
    "code" : "2144",
    "display" : "Ingenieros mecánicos",
    "definition" : "Ingenieros mecánicos"
  },
  {
    "code" : "2145",
    "display" : "Ingenieros químicos",
    "definition" : "Ingenieros químicos"
  },
  {
    "code" : "2146",
    "display" : "Ingenieros en minas y metalúrgicos",
    "definition" : "Ingenieros en minas y metalúrgicos"
  },
  {
    "code" : "2147",
    "display" : "Ingenieros biomédicos",
    "definition" : "Ingenieros biomédicos"
  },
  {
    "code" : "2149",
    "display" : "Otros ingenieros no clasificados previamente",
    "definition" : "Otros ingenieros no clasificados previamente"
  },
  {
    "code" : "2151",
    "display" : "Ingenieros eléctricos",
    "definition" : "Ingenieros eléctricos"
  },
  {
    "code" : "2152",
    "display" : "Ingenieros electrónicos",
    "definition" : "Ingenieros electrónicos"
  },
  {
    "code" : "2153",
    "display" : "Ingenieros en telecomunicaciones",
    "definition" : "Ingenieros en telecomunicaciones"
  },
  {
    "code" : "2161",
    "display" : "Arquitectos",
    "definition" : "Arquitectos"
  },
  {
    "code" : "2162",
    "display" : "Arquitectos paisajistas",
    "definition" : "Arquitectos paisajistas"
  },
  {
    "code" : "2163",
    "display" : "Diseñadores de productos y de vestuario",
    "definition" : "Diseñadores de productos y de vestuario"
  },
  {
    "code" : "2164",
    "display" : "Urbanistas e ingenieros de transporte y tránsito",
    "definition" : "Urbanistas e ingenieros de transporte y tránsito"
  },
  {
    "code" : "2165",
    "display" : "Cartógrafos y agrimensores",
    "definition" : "Cartógrafos y agrimensores"
  },
  {
    "code" : "2166",
    "display" : "Diseñadores gráficos y de multimedia",
    "definition" : "Diseñadores gráficos y de multimedia"
  },
  {
    "code" : "2211",
    "display" : "Médicos generales",
    "definition" : "Médicos generales"
  },
  {
    "code" : "2212",
    "display" : "Médicos especialistas",
    "definition" : "Médicos especialistas"
  },
  {
    "code" : "2221",
    "display" : "Enfermeros profesionales",
    "definition" : "Enfermeros profesionales"
  },
  {
    "code" : "2222",
    "display" : "Profesionales de matronería",
    "definition" : "Profesionales de matronería"
  },
  {
    "code" : "2230",
    "display" : "Veterinarios",
    "definition" : "Veterinarios"
  },
  {
    "code" : "2241",
    "display" : "Dentistas",
    "definition" : "Dentistas"
  },
  {
    "code" : "2242",
    "display" : "Químicos farmaceúticos",
    "definition" : "Químicos farmaceúticos"
  },
  {
    "code" : "2243",
    "display" : "Ingenieros en prevención de riesgos y otros profesionales de la seguridad e higiene laboral y ambiental",
    "definition" : "Ingenieros en prevención de riesgos y otros profesionales de la seguridad e higiene laboral y ambiental"
  },
  {
    "code" : "2244",
    "display" : "Kinesiólogos",
    "definition" : "Kinesiólogos"
  },
  {
    "code" : "2245",
    "display" : "Dietistas y nutricionistas",
    "definition" : "Dietistas y nutricionistas"
  },
  {
    "code" : "2246",
    "display" : "Fonoaudiólogos",
    "definition" : "Fonoaudiólogos"
  },
  {
    "code" : "2247",
    "display" : "Tecnólogos médicos",
    "definition" : "Tecnólogos médicos"
  },
  {
    "code" : "2248",
    "display" : "Terapeutas ocupacionales",
    "definition" : "Terapeutas ocupacionales"
  },
  {
    "code" : "2249",
    "display" : "Otros profesionales de la salud no clasificados previamente",
    "definition" : "Otros profesionales de la salud no clasificados previamente"
  },
  {
    "code" : "2310",
    "display" : "Profesores de la educación superior",
    "definition" : "Profesores de la educación superior"
  },
  {
    "code" : "2320",
    "display" : "Profesores de educación media técnico profesional (especialidades) y de formación laboral",
    "definition" : "Profesores de educación media técnico profesional (especialidades) y de formación laboral"
  },
  {
    "code" : "2330",
    "display" : "Profesores de educación media",
    "definition" : "Profesores de educación media"
  },
  {
    "code" : "2341",
    "display" : "Profesores de educación básica",
    "definition" : "Profesores de educación básica"
  },
  {
    "code" : "2342",
    "display" : "Educadores de párvulos",
    "definition" : "Educadores de párvulos"
  },
  {
    "code" : "2351",
    "display" : "Especialistas en métodos pedagógicos",
    "definition" : "Especialistas en métodos pedagógicos"
  },
  {
    "code" : "2352",
    "display" : "Educadores para necesidades especiales",
    "definition" : "Educadores para necesidades especiales"
  },
  {
    "code" : "2353",
    "display" : "Otros profesores de idiomas",
    "definition" : "Otros profesores de idiomas"
  },
  {
    "code" : "2354",
    "display" : "Otros profesores de música",
    "definition" : "Otros profesores de música"
  },
  {
    "code" : "2355",
    "display" : "otros profesores de artes",
    "definition" : "otros profesores de artes"
  },
  {
    "code" : "2356",
    "display" : "Instructores en tecnologías de la información",
    "definition" : "Instructores en tecnologías de la información"
  },
  {
    "code" : "2359",
    "display" : "Otros profesionales de la educación no clasificados previamente",
    "definition" : "Otros profesionales de la educación no clasificados previamente"
  },
  {
    "code" : "2411",
    "display" : "Contadores",
    "definition" : "Contadores"
  },
  {
    "code" : "2412",
    "display" : "Asesores financieros y en inversiones",
    "definition" : "Asesores financieros y en inversiones"
  },
  {
    "code" : "2413",
    "display" : "Analistas financieros",
    "definition" : "Analistas financieros"
  },
  {
    "code" : "2421",
    "display" : "Especialistas y asesores de gestión",
    "definition" : "Especialistas y asesores de gestión"
  },
  {
    "code" : "2422",
    "display" : "Especialistas en políticas de administración",
    "definition" : "Especialistas en políticas de administración"
  },
  {
    "code" : "2423",
    "display" : "Especialistas en políticas y servicios de personal",
    "definition" : "Especialistas en políticas y servicios de personal"
  },
  {
    "code" : "2424",
    "display" : "Especialistas en formación del personal",
    "definition" : "Especialistas en formación del personal"
  },
  {
    "code" : "2431",
    "display" : "Profesionales de la publicidad y la comercialización",
    "definition" : "Profesionales de la publicidad y la comercialización"
  },
  {
    "code" : "2432",
    "display" : "Profesionales de las relaciones públicas",
    "definition" : "Profesionales de las relaciones públicas"
  },
  {
    "code" : "2433",
    "display" : "Profesionales de ventas técnicas y médicas (excluyendo las TIC)",
    "definition" : "Profesionales de ventas técnicas y médicas (excluyendo las TIC)"
  },
  {
    "code" : "2434",
    "display" : "Profesionales de ventas de tecnología de la información y las comunicaciones (TIC)",
    "definition" : "Profesionales de ventas de tecnología de la información y las comunicaciones (TIC)"
  },
  {
    "code" : "2511",
    "display" : "Analistas de sistemas",
    "definition" : "Analistas de sistemas"
  },
  {
    "code" : "2512",
    "display" : "Desarrolladores de software",
    "definition" : "Desarrolladores de software"
  },
  {
    "code" : "2513",
    "display" : "Desarrolladores web y multimedia",
    "definition" : "Desarrolladores web y multimedia"
  },
  {
    "code" : "2514",
    "display" : "Programadores de aplicaciones",
    "definition" : "Programadores de aplicaciones"
  },
  {
    "code" : "2519",
    "display" : "Otros desarrolladores y analistas de software y multimedia no clasificados previamente",
    "definition" : "Otros desarrolladores y analistas de software y multimedia no clasificados previamente"
  },
  {
    "code" : "2521",
    "display" : "Diseñadores y administradores de bases de datos",
    "definition" : "Diseñadores y administradores de bases de datos"
  },
  {
    "code" : "2522",
    "display" : "Administradores de sistemas",
    "definition" : "Administradores de sistemas"
  },
  {
    "code" : "2523",
    "display" : "Profesionales en redes de computadores",
    "definition" : "Profesionales en redes de computadores"
  },
  {
    "code" : "2529",
    "display" : "Otros especialistas en bases de datos y en redes de computadores no clasificados previamente",
    "definition" : "Otros especialistas en bases de datos y en redes de computadores no clasificados previamente"
  },
  {
    "code" : "2611",
    "display" : "Abogados",
    "definition" : "Abogados"
  },
  {
    "code" : "2612",
    "display" : "Jueces",
    "definition" : "Jueces"
  },
  {
    "code" : "2619",
    "display" : "Otros profesionales del derecho no clasificados previamente",
    "definition" : "Otros profesionales del derecho no clasificados previamente"
  },
  {
    "code" : "2621",
    "display" : "Archivistas y curadores de museos",
    "definition" : "Archivistas y curadores de museos"
  },
  {
    "code" : "2622",
    "display" : "Bibliotecarios y documentalistas de archivos",
    "definition" : "Bibliotecarios y documentalistas de archivos"
  },
  {
    "code" : "2631",
    "display" : "Economistas",
    "definition" : "Economistas"
  },
  {
    "code" : "2632",
    "display" : "Sociólogos, antropólogos, geógrafos y arqueólogos",
    "definition" : "Sociólogos, antropólogos, geógrafos y arqueólogos"
  },
  {
    "code" : "2633",
    "display" : "Filósofos, historiadores y especialistas en ciencias políticas",
    "definition" : "Filósofos, historiadores y especialistas en ciencias políticas"
  },
  {
    "code" : "2634",
    "display" : "Psicólogos",
    "definition" : "Psicólogos"
  },
  {
    "code" : "2635",
    "display" : "Profesionales del trabajo social",
    "definition" : "Profesionales del trabajo social"
  },
  {
    "code" : "2636",
    "display" : "Profesionales religiosos",
    "definition" : "Profesionales religiosos"
  },
  {
    "code" : "2641",
    "display" : "Autores y otros escritores",
    "definition" : "Autores y otros escritores"
  },
  {
    "code" : "2642",
    "display" : "Periodistas",
    "definition" : "Periodistas"
  },
  {
    "code" : "2643",
    "display" : "Traductores, intérpretes de lengua de señas y lingüistas",
    "definition" : "Traductores, intérpretes de lengua de señas y lingüistas"
  },
  {
    "code" : "2651",
    "display" : "Artistas de artes plásticas",
    "definition" : "Artistas de artes plásticas"
  },
  {
    "code" : "2652",
    "display" : "Músicos, cantantes y compositores",
    "definition" : "Músicos, cantantes y compositores"
  },
  {
    "code" : "2653",
    "display" : "Bailarines y coreógrafos",
    "definition" : "Bailarines y coreógrafos"
  },
  {
    "code" : "2654",
    "display" : "Directores de cine, radio y teatro",
    "definition" : "Directores de cine, radio y teatro"
  },
  {
    "code" : "2655",
    "display" : "Actores",
    "definition" : "Actores"
  },
  {
    "code" : "2656",
    "display" : "Locutores de radio, televisión y otros medios de comunicación",
    "definition" : "Locutores de radio, televisión y otros medios de comunicación"
  },
  {
    "code" : "2659",
    "display" : "Otros artistas creativos e interpretativos no clasificados previamente",
    "definition" : "Otros artistas creativos e interpretativos no clasificados previamente"
  },
  {
    "code" : "3111",
    "display" : "Técnicos en ciencias físicas y químicas",
    "definition" : "Técnicos en ciencias físicas y químicas"
  },
  {
    "code" : "3112",
    "display" : "Técnicos en construcción y topógrafos",
    "definition" : "Técnicos en construcción y topógrafos"
  },
  {
    "code" : "3113",
    "display" : "Técnicos en electricidad",
    "definition" : "Técnicos en electricidad"
  },
  {
    "code" : "3114",
    "display" : "Técnicos en electrónica",
    "definition" : "Técnicos en electrónica"
  },
  {
    "code" : "3115",
    "display" : "Técnicos en ingeniería mecánica",
    "definition" : "Técnicos en ingeniería mecánica"
  },
  {
    "code" : "3116",
    "display" : "Técnicos en química industrial",
    "definition" : "Técnicos en química industrial"
  },
  {
    "code" : "3117",
    "display" : "Técnicos en ingeniería de minas y metalurgia",
    "definition" : "Técnicos en ingeniería de minas y metalurgia"
  },
  {
    "code" : "3118",
    "display" : "Delineantes y dibujantes técnicos",
    "definition" : "Delineantes y dibujantes técnicos"
  },
  {
    "code" : "3119",
    "display" : "Otros técnicos en ciencias físicas y en ingeniería no clasificados previamente",
    "definition" : "Otros técnicos en ciencias físicas y en ingeniería no clasificados previamente"
  },
  {
    "code" : "3121",
    "display" : "Supervisores de minas",
    "definition" : "Supervisores de minas"
  },
  {
    "code" : "3122",
    "display" : "Supervisores de industrias manufactureras",
    "definition" : "Supervisores de industrias manufactureras"
  },
  {
    "code" : "3123",
    "display" : "Supervisores de la construcción",
    "definition" : "Supervisores de la construcción"
  },
  {
    "code" : "3131",
    "display" : "Operadores de instalaciones de producción de energía",
    "definition" : "Operadores de instalaciones de producción de energía"
  },
  {
    "code" : "3132",
    "display" : "Operadores de incineradores y de instalaciones de tratamiento de agua",
    "definition" : "Operadores de incineradores y de instalaciones de tratamiento de agua"
  },
  {
    "code" : "3133",
    "display" : "Controladores de instalaciones de procesamiento de productos químicos",
    "definition" : "Controladores de instalaciones de procesamiento de productos químicos"
  },
  {
    "code" : "3134",
    "display" : "Operadores de instalaciones de refinación de petróleo y gas natural",
    "definition" : "Operadores de instalaciones de refinación de petróleo y gas natural"
  },
  {
    "code" : "3135",
    "display" : "Controladores de procesos de producción de metales",
    "definition" : "Controladores de procesos de producción de metales"
  },
  {
    "code" : "3139",
    "display" : "Técnicos en control de procesos no clasificados previamente",
    "definition" : "Técnicos en control de procesos no clasificados previamente"
  },
  {
    "code" : "3141",
    "display" : "Técnicos en ciencias biológicas (excluyendo la medicina)",
    "definition" : "Técnicos en ciencias biológicas (excluyendo la medicina)"
  },
  {
    "code" : "3142",
    "display" : "Técnicos agropecuarios (incluyendo acuícolas)",
    "definition" : "Técnicos agropecuarios (incluyendo acuícolas)"
  },
  {
    "code" : "3143",
    "display" : "Técnicos forestales",
    "definition" : "Técnicos forestales"
  },
  {
    "code" : "3151",
    "display" : "Oficiales maquinistas en navegación",
    "definition" : "Oficiales maquinistas en navegación"
  },
  {
    "code" : "3152",
    "display" : "Capitanes y oficiales de cubierta",
    "definition" : "Capitanes y oficiales de cubierta"
  },
  {
    "code" : "3153",
    "display" : "Pilotos de aviación",
    "definition" : "Pilotos de aviación"
  },
  {
    "code" : "3154",
    "display" : "Controladores de tráfico aéreo",
    "definition" : "Controladores de tráfico aéreo"
  },
  {
    "code" : "3155",
    "display" : "Técnicos electrónicos aeronáuticos",
    "definition" : "Técnicos electrónicos aeronáuticos"
  },
  {
    "code" : "3211",
    "display" : "Técnicos y auxiliares paramédicos de radiología e imagenología y otros aparatos de diagnóstico y tratamiento médico",
    "definition" : "Técnicos y auxiliares paramédicos de radiología e imagenología y otros aparatos de diagnóstico y tratamiento médico"
  },
  {
    "code" : "3212",
    "display" : "Técnicos de laboratorios clínicos y servicios de sangre",
    "definition" : "Técnicos de laboratorios clínicos y servicios de sangre"
  },
  {
    "code" : "3213",
    "display" : "Técnicos y asistentes farmacéuticos",
    "definition" : "Técnicos y asistentes farmacéuticos"
  },
  {
    "code" : "3214",
    "display" : "Técnicos de prótesis médicas",
    "definition" : "Técnicos de prótesis médicas"
  },
  {
    "code" : "3215",
    "display" : "Laboratoristas dentales o técnicos en prótesis dentales",
    "definition" : "Laboratoristas dentales o técnicos en prótesis dentales"
  },
  {
    "code" : "3216",
    "display" : "Auxiliares paramédicos de anatomía patológica",
    "definition" : "Auxiliares paramédicos de anatomía patológica"
  },
  {
    "code" : "3221",
    "display" : "Técnicos y auxiliares paramédicos de enfermería",
    "definition" : "Técnicos y auxiliares paramédicos de enfermería"
  },
  {
    "code" : "3222",
    "display" : "Técnicos y auxiliares paramédicos de esterilización",
    "definition" : "Técnicos y auxiliares paramédicos de esterilización"
  },
  {
    "code" : "3223",
    "display" : "Ayudantes de ambulancia",
    "definition" : "Ayudantes de ambulancia"
  },
  {
    "code" : "3231",
    "display" : "Profesionales y técnicos de las terapias complementarias",
    "definition" : "Profesionales y técnicos de las terapias complementarias"
  },
  {
    "code" : "3232",
    "display" : "Practicantes de la medicina tradicional",
    "definition" : "Practicantes de la medicina tradicional"
  },
  {
    "code" : "3240",
    "display" : "Técnicos y asistentes veterinarios",
    "definition" : "Técnicos y asistentes veterinarios"
  },
  {
    "code" : "3251",
    "display" : "Técnicos y auxiliares paramédicos en odontología",
    "definition" : "Técnicos y auxiliares paramédicos en odontología"
  },
  {
    "code" : "3252",
    "display" : "Técnicos en documentación e información sanitaria",
    "definition" : "Técnicos en documentación e información sanitaria"
  },
  {
    "code" : "3253",
    "display" : "Podólogos",
    "definition" : "Podólogos"
  },
  {
    "code" : "3254",
    "display" : "Técnicos ópticos y contactólogos",
    "definition" : "Técnicos ópticos y contactólogos"
  },
  {
    "code" : "3255",
    "display" : "Técnicos y asistentes fisioterapeutas",
    "definition" : "Técnicos y asistentes fisioterapeutas"
  },
  {
    "code" : "3256",
    "display" : "Técnicos y auxiliares paramédicos de alimentación",
    "definition" : "Técnicos y auxiliares paramédicos de alimentación"
  },
  {
    "code" : "3257",
    "display" : "Inspectores de la salud y técnicos en prevención de riesgos",
    "definition" : "Inspectores de la salud y técnicos en prevención de riesgos"
  },
  {
    "code" : "3258",
    "display" : "Quiroprácticos y osteópatas",
    "definition" : "Quiroprácticos y osteópatas"
  },
  {
    "code" : "3259",
    "display" : "Otros técnicos de la salud no clasificados previamente",
    "definition" : "Otros técnicos de la salud no clasificados previamente"
  },
  {
    "code" : "3311",
    "display" : "Agentes de bolsa y otros servicios financieros",
    "definition" : "Agentes de bolsa y otros servicios financieros"
  },
  {
    "code" : "3312",
    "display" : "Ejecutivos de préstamos y créditos",
    "definition" : "Ejecutivos de préstamos y créditos"
  },
  {
    "code" : "3313",
    "display" : "Técnicos y asistentes en contabilidad",
    "definition" : "Técnicos y asistentes en contabilidad"
  },
  {
    "code" : "3314",
    "display" : "Técnicos de servicios estadísticos y metamáticos",
    "definition" : "Técnicos de servicios estadísticos y metamáticos"
  },
  {
    "code" : "3315",
    "display" : "Tasadores",
    "definition" : "Tasadores"
  },
  {
    "code" : "3321",
    "display" : "Agentes de seguros y ejecutivos de fondos de pensiones",
    "definition" : "Agentes de seguros y ejecutivos de fondos de pensiones"
  },
  {
    "code" : "3322",
    "display" : "Representantes comerciales (excepto venta de productos y servicios industriales, farmacéuticos y de tecnologías de la información y las comunicaciones)",
    "definition" : "Representantes comerciales (excepto venta de productos y servicios industriales, farmacéuticos y de tecnologías de la información y las comunicaciones)"
  },
  {
    "code" : "3323",
    "display" : "Agentes responsables de adquisiciones",
    "definition" : "Agentes responsables de adquisiciones"
  },
  {
    "code" : "3324",
    "display" : "Corredores comerciales y consignatarios",
    "definition" : "Corredores comerciales y consignatarios"
  },
  {
    "code" : "3331",
    "display" : "Agentes de aduana",
    "definition" : "Agentes de aduana"
  },
  {
    "code" : "3332",
    "display" : "Organizadores de conferencias y eventos",
    "definition" : "Organizadores de conferencias y eventos"
  },
  {
    "code" : "3333",
    "display" : "Agentes de empleo y contratistas de personal",
    "definition" : "Agentes de empleo y contratistas de personal"
  },
  {
    "code" : "3334",
    "display" : "Agentes inmobiliarios",
    "definition" : "Agentes inmobiliarios"
  },
  {
    "code" : "3339",
    "display" : "Otros agentes de servicios comerciales no clasificados previamente",
    "definition" : "Otros agentes de servicios comerciales no clasificados previamente"
  },
  {
    "code" : "3341",
    "display" : "Supervisores de oficina",
    "definition" : "Supervisores de oficina"
  },
  {
    "code" : "3342",
    "display" : "Secretarios jurídicos",
    "definition" : "Secretarios jurídicos"
  },
  {
    "code" : "3343",
    "display" : "Secretarios administrativos y ejecutivos",
    "definition" : "Secretarios administrativos y ejecutivos"
  },
  {
    "code" : "3344",
    "display" : "Secretarios médicos",
    "definition" : "Secretarios médicos"
  },
  {
    "code" : "3351",
    "display" : "Inspectores de aduana",
    "definition" : "Inspectores de aduana"
  },
  {
    "code" : "3352",
    "display" : "Agentes de la administración tributaria",
    "definition" : "Agentes de la administración tributaria"
  },
  {
    "code" : "3353",
    "display" : "Agentes de servicios de prestaciones sociales",
    "definition" : "Agentes de servicios de prestaciones sociales"
  },
  {
    "code" : "3354",
    "display" : "Agentes de servicios de tramitación y entrega de licencias y permisos",
    "definition" : "Agentes de servicios de tramitación y entrega de licencias y permisos"
  },
  {
    "code" : "3355",
    "display" : "Inspectores y detectives de la Policía de Investigaciones (PDI)",
    "definition" : "Inspectores y detectives de la Policía de Investigaciones (PDI)"
  },
  {
    "code" : "3359",
    "display" : "Agentes de la administración pública para la aplicación de la ley no clasificados previamente",
    "definition" : "Agentes de la administración pública para la aplicación de la ley no clasificados previamente"
  },
  {
    "code" : "3411",
    "display" : "Técnicos de los servicios jurídicos",
    "definition" : "Técnicos de los servicios jurídicos"
  },
  {
    "code" : "3412",
    "display" : "Técnico en trabajo social",
    "definition" : "Técnico en trabajo social"
  },
  {
    "code" : "3413",
    "display" : "Técnicos de los servicios religiosos",
    "definition" : "Técnicos de los servicios religiosos"
  },
  {
    "code" : "3421",
    "display" : "Atletas y deportistas",
    "definition" : "Atletas y deportistas"
  },
  {
    "code" : "3422",
    "display" : "Entrenadores, instructores y árbitros de actividades deportivas",
    "definition" : "Entrenadores, instructores y árbitros de actividades deportivas"
  },
  {
    "code" : "3423",
    "display" : "Instructores de acondicionamiento físico y actividades recreativas",
    "definition" : "Instructores de acondicionamiento físico y actividades recreativas"
  },
  {
    "code" : "3431",
    "display" : "Fotógrafos",
    "definition" : "Fotógrafos"
  },
  {
    "code" : "3432",
    "display" : "Diseñadores y decorador de interior",
    "definition" : "Diseñadores y decorador de interior"
  },
  {
    "code" : "3433",
    "display" : "Técnicos en galerías de arte, museos y bibliotecas",
    "definition" : "Técnicos en galerías de arte, museos y bibliotecas"
  },
  {
    "code" : "3434",
    "display" : "Chefs",
    "definition" : "Chefs"
  },
  {
    "code" : "3435",
    "display" : "Tatuadores",
    "definition" : "Tatuadores"
  },
  {
    "code" : "3439",
    "display" : "Otros técnicos en actividades culturales y artísticas no clasificados previamente",
    "definition" : "Otros técnicos en actividades culturales y artísticas no clasificados previamente"
  },
  {
    "code" : "3511",
    "display" : "Técnicos en operaciones de tecnología de la información y las comunicaciones",
    "definition" : "Técnicos en operaciones de tecnología de la información y las comunicaciones"
  },
  {
    "code" : "3512",
    "display" : "Técnicos en asistencia al usuario de tecnología de la información y las comunicaciones",
    "definition" : "Técnicos en asistencia al usuario de tecnología de la información y las comunicaciones"
  },
  {
    "code" : "3513",
    "display" : "Técnicos en redes y sistemas de computadores",
    "definition" : "Técnicos en redes y sistemas de computadores"
  },
  {
    "code" : "3514",
    "display" : "Técnicos de la web",
    "definition" : "Técnicos de la web"
  },
  {
    "code" : "3521",
    "display" : "Técnicos de radiodifusión y grabación audiovisual",
    "definition" : "Técnicos de radiodifusión y grabación audiovisual"
  },
  {
    "code" : "3522",
    "display" : "Técnicos de ingeniería de las telecomunicaciones",
    "definition" : "Técnicos de ingeniería de las telecomunicaciones"
  },
  {
    "code" : "3611",
    "display" : "Técnicos en educación parvularia",
    "definition" : "Técnicos en educación parvularia"
  },
  {
    "code" : "3612",
    "display" : "Técnicos en educación diferencial",
    "definition" : "Técnicos en educación diferencial"
  },
  {
    "code" : "4110",
    "display" : "Trabajadores de tareas administrativas generales",
    "definition" : "Trabajadores de tareas administrativas generales"
  },
  {
    "code" : "4120",
    "display" : "Secretarios generales",
    "definition" : "Secretarios generales"
  },
  {
    "code" : "4131",
    "display" : "Oeradores de equipo de procesamiento de texto y mecanógrafos",
    "definition" : "Oeradores de equipo de procesamiento de texto y mecanógrafos"
  },
  {
    "code" : "4132",
    "display" : "Digitadores de datos",
    "definition" : "Digitadores de datos"
  },
  {
    "code" : "4211",
    "display" : "Cajeros de bancos y de oficinas de correo",
    "definition" : "Cajeros de bancos y de oficinas de correo"
  },
  {
    "code" : "4212",
    "display" : "Receptores de apuestas",
    "definition" : "Receptores de apuestas"
  },
  {
    "code" : "4213",
    "display" : "Empleados de casa de empeño y prestamistas",
    "definition" : "Empleados de casa de empeño y prestamistas"
  },
  {
    "code" : "4214",
    "display" : "Cobradores",
    "definition" : "Cobradores"
  },
  {
    "code" : "4221",
    "display" : "Empleados de agencias de viajes",
    "definition" : "Empleados de agencias de viajes"
  },
  {
    "code" : "4222",
    "display" : "Empleados de centros de llamadas de informaciones",
    "definition" : "Empleados de centros de llamadas de informaciones"
  },
  {
    "code" : "4223",
    "display" : "Telefonistas",
    "definition" : "Telefonistas"
  },
  {
    "code" : "4224",
    "display" : "Recepcionistas de hoteles",
    "definition" : "Recepcionistas de hoteles"
  },
  {
    "code" : "4225",
    "display" : "Empleados de informaciones, reclamos o sugerencias",
    "definition" : "Empleados de informaciones, reclamos o sugerencias"
  },
  {
    "code" : "4226",
    "display" : "Recepcionistas (funciones generales)",
    "definition" : "Recepcionistas (funciones generales)"
  },
  {
    "code" : "4227",
    "display" : "Entrevistadores de investigaciones de mercado, estudios de opinión pública y encuestadores",
    "definition" : "Entrevistadores de investigaciones de mercado, estudios de opinión pública y encuestadores"
  },
  {
    "code" : "4229",
    "display" : "Otros empleados de servicios de información al cliente no clasificados previamente",
    "definition" : "Otros empleados de servicios de información al cliente no clasificados previamente"
  },
  {
    "code" : "4311",
    "display" : "Auxiliares y ayudantes de registros de contabilidad y cálculo de costos",
    "definition" : "Auxiliares y ayudantes de registros de contabilidad y cálculo de costos"
  },
  {
    "code" : "4312",
    "display" : "Auxiliares y ayudantes de servicios estadísticos, financieros y de seguros",
    "definition" : "Auxiliares y ayudantes de servicios estadísticos, financieros y de seguros"
  },
  {
    "code" : "4313",
    "display" : "Empleados encargados de nóminas o registros de remuneraciones",
    "definition" : "Empleados encargados de nóminas o registros de remuneraciones"
  },
  {
    "code" : "4321",
    "display" : "Empleados encargados del control de abastecimiento e inventario",
    "definition" : "Empleados encargados del control de abastecimiento e inventario"
  },
  {
    "code" : "4322",
    "display" : "Empleados de cálculo de los insumos y materiales para la producción",
    "definition" : "Empleados de cálculo de los insumos y materiales para la producción"
  },
  {
    "code" : "4323",
    "display" : "Empleados de servicios de transporte",
    "definition" : "Empleados de servicios de transporte"
  },
  {
    "code" : "4411",
    "display" : "Asistentes y ayudantes de bibliotecas",
    "definition" : "Asistentes y ayudantes de bibliotecas"
  },
  {
    "code" : "4412",
    "display" : "Carteros y empleados de servicios de correos y encomiendas",
    "definition" : "Carteros y empleados de servicios de correos y encomiendas"
  },
  {
    "code" : "4413",
    "display" : "Codificadores de datos y correctores de pruebas de imprenta",
    "definition" : "Codificadores de datos y correctores de pruebas de imprenta"
  },
  {
    "code" : "4414",
    "display" : "Escribientes públicos",
    "definition" : "Escribientes públicos"
  },
  {
    "code" : "4415",
    "display" : "Empleados administrativos de archivos",
    "definition" : "Empleados administrativos de archivos"
  },
  {
    "code" : "4416",
    "display" : "Empleados y asistentes de recursos humanos",
    "definition" : "Empleados y asistentes de recursos humanos"
  },
  {
    "code" : "4419",
    "display" : "Otro personal de apoyo administrativo no clasificado previamente",
    "definition" : "Otro personal de apoyo administrativo no clasificado previamente"
  },
  {
    "code" : "5111",
    "display" : "Auxiliares de servicio a bordo de aeronaves y barcos",
    "definition" : "Auxiliares de servicio a bordo de aeronaves y barcos"
  },
  {
    "code" : "5112",
    "display" : "Revisores y cobradores de los transportes públicos",
    "definition" : "Revisores y cobradores de los transportes públicos"
  },
  {
    "code" : "5113",
    "display" : "Guías de turismo",
    "definition" : "Guías de turismo"
  },
  {
    "code" : "5120",
    "display" : "Cocineros",
    "definition" : "Cocineros"
  },
  {
    "code" : "5131",
    "display" : "Garzones de mesa",
    "definition" : "Garzones de mesa"
  },
  {
    "code" : "5132",
    "display" : "bármanes",
    "definition" : "bármanes"
  },
  {
    "code" : "5141",
    "display" : "Peluqueros",
    "definition" : "Peluqueros"
  },
  {
    "code" : "5142",
    "display" : "Cosmetólogos y especialistas en tratamiento de belleza",
    "definition" : "Cosmetólogos y especialistas en tratamiento de belleza"
  },
  {
    "code" : "5151",
    "display" : "Supervisores de mantenimiento y limpieza en oficinas, hoteles y otros establecimientos",
    "definition" : "Supervisores de mantenimiento y limpieza en oficinas, hoteles y otros establecimientos"
  },
  {
    "code" : "5152",
    "display" : "Amas de llaves, mayordomos domésticos y dueños/administradores de pequeños establecimientos de alojamiento",
    "definition" : "Amas de llaves, mayordomos domésticos y dueños/administradores de pequeños establecimientos de alojamiento"
  },
  {
    "code" : "5153",
    "display" : "Conserjes",
    "definition" : "Conserjes"
  },
  {
    "code" : "5161",
    "display" : "Astrólogos y adivinadores",
    "definition" : "Astrólogos y adivinadores"
  },
  {
    "code" : "5162",
    "display" : "Acompañantes",
    "definition" : "Acompañantes"
  },
  {
    "code" : "5163",
    "display" : "Personal de pompas fúnebres y embalsamadores",
    "definition" : "Personal de pompas fúnebres y embalsamadores"
  },
  {
    "code" : "5164",
    "display" : "Cuidadores de animales",
    "definition" : "Cuidadores de animales"
  },
  {
    "code" : "5165",
    "display" : "Instructores de manejo",
    "definition" : "Instructores de manejo"
  },
  {
    "code" : "5169",
    "display" : "Otros trabajadores de servicios a las personas no clasificados previamente",
    "definition" : "Otros trabajadores de servicios a las personas no clasificados previamente"
  },
  {
    "code" : "5211",
    "display" : "Vendedores en quioscos o puestos de feria",
    "definition" : "Vendedores en quioscos o puestos de feria"
  },
  {
    "code" : "5212",
    "display" : "Vendedores ambulantes de productos comestibles de consumo inmediato (elaboración propia)",
    "definition" : "Vendedores ambulantes de productos comestibles de consumo inmediato (elaboración propia)"
  },
  {
    "code" : "5221",
    "display" : "Comerciantes y dueños - operadores de locales comerciales, tiendas, almacenes y mercados",
    "definition" : "Comerciantes y dueños - operadores de locales comerciales, tiendas, almacenes y mercados"
  },
  {
    "code" : "5222",
    "display" : "Supervisores de locales comerciales, tiendas y almacenes",
    "definition" : "Supervisores de locales comerciales, tiendas y almacenes"
  },
  {
    "code" : "5223",
    "display" : "Vendedores y asistentes de venta de tiendas, almacenes y puestos de mercado",
    "definition" : "Vendedores y asistentes de venta de tiendas, almacenes y puestos de mercado"
  },
  {
    "code" : "5230",
    "display" : "Vendedores de entrada (entretenciones y eventos deportivos) y cajeros de comercio",
    "definition" : "Vendedores de entrada (entretenciones y eventos deportivos) y cajeros de comercio"
  },
  {
    "code" : "5241",
    "display" : "Modelos de moda, arte y publicidad",
    "definition" : "Modelos de moda, arte y publicidad"
  },
  {
    "code" : "5242",
    "display" : "Promotores de tiendas",
    "definition" : "Promotores de tiendas"
  },
  {
    "code" : "5243",
    "display" : "Representantes de ventas de puerta a puerta (venta a hogares)",
    "definition" : "Representantes de ventas de puerta a puerta (venta a hogares)"
  },
  {
    "code" : "5244",
    "display" : "Vendedores por internet y otros medios de comunicación",
    "definition" : "Vendedores por internet y otros medios de comunicación"
  },
  {
    "code" : "5245",
    "display" : "Bomberos de gasolineras",
    "definition" : "Bomberos de gasolineras"
  },
  {
    "code" : "5246",
    "display" : "Vendedores de comida al mostrador",
    "definition" : "Vendedores de comida al mostrador"
  },
  {
    "code" : "5249",
    "display" : "Otros vendedores no clasificados previamente",
    "definition" : "Otros vendedores no clasificados previamente"
  },
  {
    "code" : "5311",
    "display" : "Cuidadores de niños en instituciones y a domicilios",
    "definition" : "Cuidadores de niños en instituciones y a domicilios"
  },
  {
    "code" : "5312",
    "display" : "Asistentes de aulas e inspectores de patio",
    "definition" : "Asistentes de aulas e inspectores de patio"
  },
  {
    "code" : "5321",
    "display" : "Trabajadores de los cuidados personales en instituciones",
    "definition" : "Trabajadores de los cuidados personales en instituciones"
  },
  {
    "code" : "5322",
    "display" : "Trabajadores de los cuidados personales a domicilio",
    "definition" : "Trabajadores de los cuidados personales a domicilio"
  },
  {
    "code" : "5329",
    "display" : "Otros trabajadores de los cuidados personales en instituciones y a domicilio no clasificados previamente",
    "definition" : "Otros trabajadores de los cuidados personales en instituciones y a domicilio no clasificados previamente"
  },
  {
    "code" : "5411",
    "display" : "Bomberos",
    "definition" : "Bomberos"
  },
  {
    "code" : "5412",
    "display" : "Carabineros",
    "definition" : "Carabineros"
  },
  {
    "code" : "5413",
    "display" : "Gendarmes",
    "definition" : "Gendarmes"
  },
  {
    "code" : "5414",
    "display" : "Guardias de seguridad",
    "definition" : "Guardias de seguridad"
  },
  {
    "code" : "5419",
    "display" : "Otro personal de los servicios de protección no clasificados previamente",
    "definition" : "Otro personal de los servicios de protección no clasificados previamente"
  },
  {
    "code" : "6111",
    "display" : "Agricultores y trabajadores calificados de cultivos extensivos",
    "definition" : "Agricultores y trabajadores calificados de cultivos extensivos"
  },
  {
    "code" : "6112",
    "display" : "Agricultores y trabajadores calificados de plantaciones de árboles y arbustos",
    "definition" : "Agricultores y trabajadores calificados de plantaciones de árboles y arbustos"
  },
  {
    "code" : "6113",
    "display" : "Agricultores y trabajadores calificados de huertas, invernaderos, viveros y jardines",
    "definition" : "Agricultores y trabajadores calificados de huertas, invernaderos, viveros y jardines"
  },
  {
    "code" : "6114",
    "display" : "Agricultores y trabajadores calificados de cultivos mixtos",
    "definition" : "Agricultores y trabajadores calificados de cultivos mixtos"
  },
  {
    "code" : "6121",
    "display" : "Criadores de ganado",
    "definition" : "Criadores de ganado"
  },
  {
    "code" : "6122",
    "display" : "Avicultores y trabajadores calificados de la avicultura",
    "definition" : "Avicultores y trabajadores calificados de la avicultura"
  },
  {
    "code" : "6123",
    "display" : "Trabajadores calificados de la apicultura y la sericultura",
    "definition" : "Trabajadores calificados de la apicultura y la sericultura"
  },
  {
    "code" : "6129",
    "display" : "Otros criadores y trabajadores calificados de la cría de animales no clasificados previamente",
    "definition" : "Otros criadores y trabajadores calificados de la cría de animales no clasificados previamente"
  },
  {
    "code" : "6130",
    "display" : "Productores y trabajadores calificados de explotaciones agropecuarias mixtas",
    "definition" : "Productores y trabajadores calificados de explotaciones agropecuarias mixtas"
  },
  {
    "code" : "6210",
    "display" : "Trabajadores forestales calificados",
    "definition" : "Trabajadores forestales calificados"
  },
  {
    "code" : "6221",
    "display" : "Trabajadores de explotaciones de acuicultura",
    "definition" : "Trabajadores de explotaciones de acuicultura"
  },
  {
    "code" : "6222",
    "display" : "Pescadores en agua dulce y en aguas costeras",
    "definition" : "Pescadores en agua dulce y en aguas costeras"
  },
  {
    "code" : "6223",
    "display" : "Pescadores de alta mar",
    "definition" : "Pescadores de alta mar"
  },
  {
    "code" : "6224",
    "display" : "Cazadores y tramperos",
    "definition" : "Cazadores y tramperos"
  },
  {
    "code" : "6310",
    "display" : "Trabajadores agrícolas de subsistencia",
    "definition" : "Trabajadores agrícolas de subsistencia"
  },
  {
    "code" : "6320",
    "display" : "Criadores de subsistencia",
    "definition" : "Criadores de subsistencia"
  },
  {
    "code" : "6330",
    "display" : "Trabajadores agropecuarios de subsitencia",
    "definition" : "Trabajadores agropecuarios de subsitencia"
  },
  {
    "code" : "6340",
    "display" : "Pescadores, cazadores, tramperos y recolectores de subsistencia",
    "definition" : "Pescadores, cazadores, tramperos y recolectores de subsistencia"
  },
  {
    "code" : "7111",
    "display" : "Constructores de casas",
    "definition" : "Constructores de casas"
  },
  {
    "code" : "7112",
    "display" : "Albañiles",
    "definition" : "Albañiles"
  },
  {
    "code" : "7113",
    "display" : "Tronzadores, labrantes y grabadores de piedra",
    "definition" : "Tronzadores, labrantes y grabadores de piedra"
  },
  {
    "code" : "7114",
    "display" : "Operarios en cemento armado",
    "definition" : "Operarios en cemento armado"
  },
  {
    "code" : "7115",
    "display" : "Carpinteros de obra",
    "definition" : "Carpinteros de obra"
  },
  {
    "code" : "7119",
    "display" : "Otros operarios de la construcción (obra gruesa) no clasificados previamente",
    "definition" : "Otros operarios de la construcción (obra gruesa) no clasificados previamente"
  },
  {
    "code" : "7121",
    "display" : "Instaladores o reparadores de techos",
    "definition" : "Instaladores o reparadores de techos"
  },
  {
    "code" : "7122",
    "display" : "Instaladores de parqué, cerámicas, baldosas y alfombras",
    "definition" : "Instaladores de parqué, cerámicas, baldosas y alfombras"
  },
  {
    "code" : "7123",
    "display" : "Yeseros, estucadores y revocadores",
    "definition" : "Yeseros, estucadores y revocadores"
  },
  {
    "code" : "7124",
    "display" : "Instaladores de material aislante y de insonorización",
    "definition" : "Instaladores de material aislante y de insonorización"
  },
  {
    "code" : "7125",
    "display" : "Cristaleros",
    "definition" : "Cristaleros"
  },
  {
    "code" : "7126",
    "display" : "Gásfiter e instaladores de tuberías",
    "definition" : "Gásfiter e instaladores de tuberías"
  },
  {
    "code" : "7127",
    "display" : "Mecánicos de instalaciones de refrigeración y aire acondicionado",
    "definition" : "Mecánicos de instalaciones de refrigeración y aire acondicionado"
  },
  {
    "code" : "7131",
    "display" : "Pintores y empapeladores de paredes",
    "definition" : "Pintores y empapeladores de paredes"
  },
  {
    "code" : "7132",
    "display" : "Barnizadores y pulverizadores de productos manufacturados",
    "definition" : "Barnizadores y pulverizadores de productos manufacturados"
  },
  {
    "code" : "7133",
    "display" : "Limpiadores de fachadas y deshollinadores",
    "definition" : "Limpiadores de fachadas y deshollinadores"
  },
  {
    "code" : "7211",
    "display" : "Moldeadores y macheros",
    "definition" : "Moldeadores y macheros"
  },
  {
    "code" : "7212",
    "display" : "Soldadores y oxicortadores",
    "definition" : "Soldadores y oxicortadores"
  },
  {
    "code" : "7213",
    "display" : "Chapistas y caldereros",
    "definition" : "Chapistas y caldereros"
  },
  {
    "code" : "7214",
    "display" : "Montadores de estructuras metálicas",
    "definition" : "Montadores de estructuras metálicas"
  },
  {
    "code" : "7215",
    "display" : "Aparejadores y empalmadores de cables no eléctricos",
    "definition" : "Aparejadores y empalmadores de cables no eléctricos"
  },
  {
    "code" : "7221",
    "display" : "Herreros y forjadores",
    "definition" : "Herreros y forjadores"
  },
  {
    "code" : "7222",
    "display" : "Herramentistas",
    "definition" : "Herramentistas"
  },
  {
    "code" : "7223",
    "display" : "Reguladores y operarios de máquinas herramientas",
    "definition" : "Reguladores y operarios de máquinas herramientas"
  },
  {
    "code" : "7224",
    "display" : "Pulidores de metales y afiladores de herramientas",
    "definition" : "Pulidores de metales y afiladores de herramientas"
  },
  {
    "code" : "7231",
    "display" : "Mecánicos y reparadores de vehículos de motor",
    "definition" : "Mecánicos y reparadores de vehículos de motor"
  },
  {
    "code" : "7232",
    "display" : "Mecánicos y reparadores de motores de avión",
    "definition" : "Mecánicos y reparadores de motores de avión"
  },
  {
    "code" : "7233",
    "display" : "Mecánicos y reparadores de máquinas agrícolas e industriales",
    "definition" : "Mecánicos y reparadores de máquinas agrícolas e industriales"
  },
  {
    "code" : "7234",
    "display" : "Reparadores de bicicletas",
    "definition" : "Reparadores de bicicletas"
  },
  {
    "code" : "7311",
    "display" : "mecánicos y reparadores de instrumentos de precisión",
    "definition" : "mecánicos y reparadores de instrumentos de precisión"
  },
  {
    "code" : "7312",
    "display" : "Fabricantes y afinadores de instrumentos musicales",
    "definition" : "Fabricantes y afinadores de instrumentos musicales"
  },
  {
    "code" : "7313",
    "display" : "Joyeros, orfebres y plateros",
    "definition" : "Joyeros, orfebres y plateros"
  },
  {
    "code" : "7314",
    "display" : "Alfareros (barro, arcilla y abrasivos)",
    "definition" : "Alfareros (barro, arcilla y abrasivos)"
  },
  {
    "code" : "7315",
    "display" : "Sopladores, modeladores, laminadores, cortadores y pulidores de vidrio",
    "definition" : "Sopladores, modeladores, laminadores, cortadores y pulidores de vidrio"
  },
  {
    "code" : "7316",
    "display" : "Pintores de carteles, pintores decorativos y grabadores",
    "definition" : "Pintores de carteles, pintores decorativos y grabadores"
  },
  {
    "code" : "7317",
    "display" : "Artesanos en madera, cestería y materiales similares",
    "definition" : "Artesanos en madera, cestería y materiales similares"
  },
  {
    "code" : "7318",
    "display" : "Artesanos de los tejidos, el cuero y materiales similares",
    "definition" : "Artesanos de los tejidos, el cuero y materiales similares"
  },
  {
    "code" : "7319",
    "display" : "Artesanos no clasificados previamente",
    "definition" : "Artesanos no clasificados previamente"
  },
  {
    "code" : "7321",
    "display" : "Tipógrafos",
    "definition" : "Tipógrafos"
  },
  {
    "code" : "7322",
    "display" : "Impresores",
    "definition" : "Impresores"
  },
  {
    "code" : "7323",
    "display" : "Encuadernadores",
    "definition" : "Encuadernadores"
  },
  {
    "code" : "7411",
    "display" : "Electricistas de obras",
    "definition" : "Electricistas de obras"
  },
  {
    "code" : "7412",
    "display" : "Mecánicos y ajustadores electricistas",
    "definition" : "Mecánicos y ajustadores electricistas"
  },
  {
    "code" : "7413",
    "display" : "Instaladores y reparadores de líneas eléctricas",
    "definition" : "Instaladores y reparadores de líneas eléctricas"
  },
  {
    "code" : "7421",
    "display" : "Mecánicos y reparadores en electrónica",
    "definition" : "Mecánicos y reparadores en electrónica"
  },
  {
    "code" : "7422",
    "display" : "Instaladores y reparadores en tecnología de la información y las comunicaciones",
    "definition" : "Instaladores y reparadores en tecnología de la información y las comunicaciones"
  },
  {
    "code" : "7511",
    "display" : "Carniceros y pescaderos",
    "definition" : "Carniceros y pescaderos"
  },
  {
    "code" : "7512",
    "display" : "Panaderos, pasteleros y confíteros",
    "definition" : "Panaderos, pasteleros y confíteros"
  },
  {
    "code" : "7513",
    "display" : "Operarios de la elaboración de productos lácteos",
    "definition" : "Operarios de la elaboración de productos lácteos"
  },
  {
    "code" : "7514",
    "display" : "Operarios de la conservación de frutas, legumbres y verduras",
    "definition" : "Operarios de la conservación de frutas, legumbres y verduras"
  },
  {
    "code" : "7515",
    "display" : "Catadores, clasificadores y controladores de calidad de alimentos y bebidas",
    "definition" : "Catadores, clasificadores y controladores de calidad de alimentos y bebidas"
  },
  {
    "code" : "7516",
    "display" : "Elaboradores de tabaco y sus productos",
    "definition" : "Elaboradores de tabaco y sus productos"
  },
  {
    "code" : "7521",
    "display" : "Operarios del tratamiento de la madera",
    "definition" : "Operarios del tratamiento de la madera"
  },
  {
    "code" : "7522",
    "display" : "Ebanistas y mueblistas",
    "definition" : "Ebanistas y mueblistas"
  },
  {
    "code" : "7523",
    "display" : "Operadores y reguladores de máquinas para trabajar la madera",
    "definition" : "Operadores y reguladores de máquinas para trabajar la madera"
  },
  {
    "code" : "7531",
    "display" : "Sastres, modistos, peleteros y sombrereros",
    "definition" : "Sastres, modistos, peleteros y sombrereros"
  },
  {
    "code" : "7532",
    "display" : "Patronistas y cortadores de telas",
    "definition" : "Patronistas y cortadores de telas"
  },
  {
    "code" : "7533",
    "display" : "Costureros y bordadores",
    "definition" : "Costureros y bordadores"
  },
  {
    "code" : "7534",
    "display" : "Tapiceros",
    "definition" : "Tapiceros"
  },
  {
    "code" : "7535",
    "display" : "Apelambradores, pellejeros y curtidores",
    "definition" : "Apelambradores, pellejeros y curtidores"
  },
  {
    "code" : "7536",
    "display" : "Zapateros",
    "definition" : "Zapateros"
  },
  {
    "code" : "7541",
    "display" : "Buzos",
    "definition" : "Buzos"
  },
  {
    "code" : "7542",
    "display" : "Dinamiteros y pegadores",
    "definition" : "Dinamiteros y pegadores"
  },
  {
    "code" : "7543",
    "display" : "Clasificadores, probadores de productos e inspectores de calidad (excluyendo alimentos y bebidas)",
    "definition" : "Clasificadores, probadores de productos e inspectores de calidad (excluyendo alimentos y bebidas)"
  },
  {
    "code" : "7544",
    "display" : "Fumigadores y otros controladores de plagas y malezas",
    "definition" : "Fumigadores y otros controladores de plagas y malezas"
  },
  {
    "code" : "7549",
    "display" : "Operarios de otros oficios no clasificados previamente",
    "definition" : "Operarios de otros oficios no clasificados previamente"
  },
  {
    "code" : "8111",
    "display" : "Mineros y operadores de instalaciones mineras",
    "definition" : "Mineros y operadores de instalaciones mineras"
  },
  {
    "code" : "8112",
    "display" : "Operadores de instalaciones de procesamiento de minerales y rocas",
    "definition" : "Operadores de instalaciones de procesamiento de minerales y rocas"
  },
  {
    "code" : "8113",
    "display" : "Perforadores y sondistas de pozos",
    "definition" : "Perforadores y sondistas de pozos"
  },
  {
    "code" : "8114",
    "display" : "Operadores de máquinas para fabricar cemento y otros productos minerales",
    "definition" : "Operadores de máquinas para fabricar cemento y otros productos minerales"
  },
  {
    "code" : "8121",
    "display" : "Operadores de instalaciones de procesamiento de metales",
    "definition" : "Operadores de instalaciones de procesamiento de metales"
  },
  {
    "code" : "8122",
    "display" : "Operadores de máquinas de acabado de metales (pulidores, galvanizadores y recubridores de metales)",
    "definition" : "Operadores de máquinas de acabado de metales (pulidores, galvanizadores y recubridores de metales)"
  },
  {
    "code" : "8131",
    "display" : "Operadores de plantas y máquinas para fabricar productos químicos",
    "definition" : "Operadores de plantas y máquinas para fabricar productos químicos"
  },
  {
    "code" : "8132",
    "display" : "Operadores de máquinas para fabricar productos fotográficos",
    "definition" : "Operadores de máquinas para fabricar productos fotográficos"
  },
  {
    "code" : "8141",
    "display" : "Operadores de máquinas para fabricar productos de caucho",
    "definition" : "Operadores de máquinas para fabricar productos de caucho"
  },
  {
    "code" : "8142",
    "display" : "Operadores de máquinas para fabricar productos de material plástico",
    "definition" : "Operadores de máquinas para fabricar productos de material plástico"
  },
  {
    "code" : "8143",
    "display" : "Operadores de máquinas para fabricar productos de papel",
    "definition" : "Operadores de máquinas para fabricar productos de papel"
  },
  {
    "code" : "8151",
    "display" : "Operadores de máquinas de preparación de fibras, hilado y devanado",
    "definition" : "Operadores de máquinas de preparación de fibras, hilado y devanado"
  },
  {
    "code" : "8152",
    "display" : "Operadores de telares y otras máquinas tejedoras",
    "definition" : "Operadores de telares y otras máquinas tejedoras"
  },
  {
    "code" : "8153",
    "display" : "Operadores de máquinas de coser",
    "definition" : "Operadores de máquinas de coser"
  },
  {
    "code" : "8154",
    "display" : "Operadores de máquinas de blanqueamiento, teñido y limpieza de tejidos",
    "definition" : "Operadores de máquinas de blanqueamiento, teñido y limpieza de tejidos"
  },
  {
    "code" : "8155",
    "display" : "Operadores de máquinas de tratamiento de pieles y cueros",
    "definition" : "Operadores de máquinas de tratamiento de pieles y cueros"
  },
  {
    "code" : "8156",
    "display" : "Operadores de máquinas para la fabricación de calzado, bolsos y accesorios de talabartería",
    "definition" : "Operadores de máquinas para la fabricación de calzado, bolsos y accesorios de talabartería"
  },
  {
    "code" : "8157",
    "display" : "Operadores de máquinas de lavanderías",
    "definition" : "Operadores de máquinas de lavanderías"
  },
  {
    "code" : "8159",
    "display" : "Operadores de máquinas para fabricar productos textiles y artículos de piel y cuero no clasificados previamente",
    "definition" : "Operadores de máquinas para fabricar productos textiles y artículos de piel y cuero no clasificados previamente"
  },
  {
    "code" : "8160",
    "display" : "Operadores de máquinas para elaborar alimentos, bebidas y cigarrillos",
    "definition" : "Operadores de máquinas para elaborar alimentos, bebidas y cigarrillos"
  },
  {
    "code" : "8171",
    "display" : "Operadores de instalaciones para la preparación de papel y de pasta para papel",
    "definition" : "Operadores de instalaciones para la preparación de papel y de pasta para papel"
  },
  {
    "code" : "8172",
    "display" : "Operadores de instalaciones de procesamiento de la madera",
    "definition" : "Operadores de instalaciones de procesamiento de la madera"
  },
  {
    "code" : "8181",
    "display" : "Operadores de instalaciones de vidrieriía y cerámica",
    "definition" : "Operadores de instalaciones de vidrieriía y cerámica"
  },
  {
    "code" : "8182",
    "display" : "Operadores de máquinas de vapor y calderas",
    "definition" : "Operadores de máquinas de vapor y calderas"
  },
  {
    "code" : "8183",
    "display" : "Operadores de máquinas de embalaje, embotellamiento y etiquetado",
    "definition" : "Operadores de máquinas de embalaje, embotellamiento y etiquetado"
  },
  {
    "code" : "8189",
    "display" : "Operadores de máquinas y de instalaciones fijas no clasificados previamente",
    "definition" : "Operadores de máquinas y de instalaciones fijas no clasificados previamente"
  },
  {
    "code" : "8211",
    "display" : "Ensambladores de maquinaria mecánica",
    "definition" : "Ensambladores de maquinaria mecánica"
  },
  {
    "code" : "8212",
    "display" : "Ensambladores de equipos eléctricos y electrónicos",
    "definition" : "Ensambladores de equipos eléctricos y electrónicos"
  },
  {
    "code" : "8219",
    "display" : "Ensambladores no clasificados previamente",
    "definition" : "Ensambladores no clasificados previamente"
  },
  {
    "code" : "8311",
    "display" : "Maquinistas de locomotoras",
    "definition" : "Maquinistas de locomotoras"
  },
  {
    "code" : "8312",
    "display" : "Guardafrenos, guardagujas y agentes de maniobras",
    "definition" : "Guardafrenos, guardagujas y agentes de maniobras"
  },
  {
    "code" : "8321",
    "display" : "Conductores de motocicletas",
    "definition" : "Conductores de motocicletas"
  },
  {
    "code" : "8322",
    "display" : "Conductores de automóviles, taxis y camionetas",
    "definition" : "Conductores de automóviles, taxis y camionetas"
  },
  {
    "code" : "8331",
    "display" : "Conductores de buses y trolebuses",
    "definition" : "Conductores de buses y trolebuses"
  },
  {
    "code" : "8332",
    "display" : "Conductores de camiones pesados y de alto tonelaje",
    "definition" : "Conductores de camiones pesados y de alto tonelaje"
  },
  {
    "code" : "8341",
    "display" : "Operadores de maquinaria agrícola y forestal móvil",
    "definition" : "Operadores de maquinaria agrícola y forestal móvil"
  },
  {
    "code" : "8342",
    "display" : "Operadores de máquinas de movimiento de tierras",
    "definition" : "Operadores de máquinas de movimiento de tierras"
  },
  {
    "code" : "8343",
    "display" : "Operadores de grúas y aparatos elevadores",
    "definition" : "Operadores de grúas y aparatos elevadores"
  },
  {
    "code" : "8344",
    "display" : "Operadores de autoelevadoras y montacargas",
    "definition" : "Operadores de autoelevadoras y montacargas"
  },
  {
    "code" : "8350",
    "display" : "Tripulantes de cubierta de barco",
    "definition" : "Tripulantes de cubierta de barco"
  },
  {
    "code" : "9111",
    "display" : "Trabajadores de casa particular y asistentes domésticos",
    "definition" : "Trabajadores de casa particular y asistentes domésticos"
  },
  {
    "code" : "9112",
    "display" : "Auxiliares de aseo de oficinas, hoteles y otros establecimientos",
    "definition" : "Auxiliares de aseo de oficinas, hoteles y otros establecimientos"
  },
  {
    "code" : "9121",
    "display" : "Lavadores y planchadores manuales",
    "definition" : "Lavadores y planchadores manuales"
  },
  {
    "code" : "9122",
    "display" : "Limpiadores de vehículos",
    "definition" : "Limpiadores de vehículos"
  },
  {
    "code" : "9123",
    "display" : "Limpiadores de ventanas",
    "definition" : "Limpiadores de ventanas"
  },
  {
    "code" : "9129",
    "display" : "Otro personal de limpieza no clasificado previamente",
    "definition" : "Otro personal de limpieza no clasificado previamente"
  },
  {
    "code" : "9211",
    "display" : "Obreros de explotaciones agrícolas",
    "definition" : "Obreros de explotaciones agrícolas"
  },
  {
    "code" : "9212",
    "display" : "Obreros de explotaciones ganaderas",
    "definition" : "Obreros de explotaciones ganaderas"
  },
  {
    "code" : "9213",
    "display" : "Obreros de explotaciones agropecuarias",
    "definition" : "Obreros de explotaciones agropecuarias"
  },
  {
    "code" : "9214",
    "display" : "Ayudantes de jardinería y horticultura",
    "definition" : "Ayudantes de jardinería y horticultura"
  },
  {
    "code" : "9215",
    "display" : "Obreros forestales",
    "definition" : "Obreros forestales"
  },
  {
    "code" : "9216",
    "display" : "Obreros de pesca y acuicultura",
    "definition" : "Obreros de pesca y acuicultura"
  },
  {
    "code" : "9311",
    "display" : "Obreros de la minería",
    "definition" : "Obreros de la minería"
  },
  {
    "code" : "9312",
    "display" : "Obreros de obras públicas",
    "definition" : "Obreros de obras públicas"
  },
  {
    "code" : "9313",
    "display" : "Obreros de la construcción de edificios",
    "definition" : "Obreros de la construcción de edificios"
  },
  {
    "code" : "9321",
    "display" : "Empacadores manuales",
    "definition" : "Empacadores manuales"
  },
  {
    "code" : "9329",
    "display" : "Obreros de la industria manufacturera no clasificados previamente",
    "definition" : "Obreros de la industria manufacturera no clasificados previamente"
  },
  {
    "code" : "9331",
    "display" : "Conductores de vehículos accionados a pedal o a brazo (no motorizados)",
    "definition" : "Conductores de vehículos accionados a pedal o a brazo (no motorizados)"
  },
  {
    "code" : "9332",
    "display" : "Conductores de vehículos y máquinas de tracción animal",
    "definition" : "Conductores de vehículos y máquinas de tracción animal"
  },
  {
    "code" : "9333",
    "display" : "Obreros de carga",
    "definition" : "Obreros de carga"
  },
  {
    "code" : "9334",
    "display" : "Reponedores de estanterías",
    "definition" : "Reponedores de estanterías"
  },
  {
    "code" : "9411",
    "display" : "Cocineros de comida rápida",
    "definition" : "Cocineros de comida rápida"
  },
  {
    "code" : "9412",
    "display" : "Ayudantes de cocina",
    "definition" : "Ayudantes de cocina"
  },
  {
    "code" : "9510",
    "display" : "Trabajadores ambulantes de servicios",
    "definition" : "Trabajadores ambulantes de servicios"
  },
  {
    "code" : "9520",
    "display" : "Vendedores ambulantes (excluyendo comida de consumo inmediato)",
    "definition" : "Vendedores ambulantes (excluyendo comida de consumo inmediato)"
  },
  {
    "code" : "9611",
    "display" : "Recolectores de basura y material reciclable",
    "definition" : "Recolectores de basura y material reciclable"
  },
  {
    "code" : "9612",
    "display" : "Clasificadores de desechos",
    "definition" : "Clasificadores de desechos"
  },
  {
    "code" : "9613",
    "display" : "Barrenderos",
    "definition" : "Barrenderos"
  },
  {
    "code" : "9621",
    "display" : "Mensajeros, estafetas, maleteros y repartidores de folletos y diarios a domicilio",
    "definition" : "Mensajeros, estafetas, maleteros y repartidores de folletos y diarios a domicilio"
  },
  {
    "code" : "9622",
    "display" : "Auxiliares de mantenimiento (pequeñas reparaciones)",
    "definition" : "Auxiliares de mantenimiento (pequeñas reparaciones)"
  },
  {
    "code" : "9623",
    "display" : "Recolectores de dinero en máquinas expendedoras de venta automática y lectores de medidores",
    "definition" : "Recolectores de dinero en máquinas expendedoras de venta automática y lectores de medidores"
  },
  {
    "code" : "9624",
    "display" : "Acarreadores de agua y recolectores de leña",
    "definition" : "Acarreadores de agua y recolectores de leña"
  },
  {
    "code" : "9629",
    "display" : "Otras ocupaciones elementales no clasificadas previamente",
    "definition" : "Otras ocupaciones elementales no clasificadas previamente"
  }]
}

```
