# Congreso NEXT 2026: Línea de Tiempo Interactiva y Bitácora Personal con Archify

**[Ver la línea de tiempo interactiva en vivo (GitHub Pages)](https://F-Anks.github.io/Integradora_230758/CongresoNEXT2026/next-2026-timeline.html)**

---

## Descripción General

Esta práctica documenta mi recorrido académico completo durante el **2.º Congreso Internacional NEXT UTXJ 2026** (23 al 27 de noviembre de 2026), integrando el modelado arquitectónico obligatorio con **Archify v2.17** (ejecutado mediante **Codex**) sobre la interfaz oficial de bitácora cronológica de aprendizaje de la UTXJ.

El proyecto consolida los **25 eventos reales** de mi boleto digital oficial (`ID: 1B81296D`), descartando los talleres no inscritos del archivo de ejemplo y conservando únicamente mis **2 talleres registrados del Jueves 26** (**«El Impulso Inteligente: cómo usar la IA a favor de tu carrera»** y **«Houston, tenemos un bug: pruebas automatizadas y observabilidad en una app real, caso de uso OrbitaKids»**), además de marcar explícitamente como **CANCELADO** el evento inaugural del **Viernes 27** (**Dr. Rafa Carbajal**, *ponente no se presentó*), incluir fotografías oficiales de ponentes, programa completo, evidencias reales y reflexiones (*Mi conclusión*, *Mis puntos de interés* y *Mi meta personal*).

---

## Cumplimiento de Requerimientos y Diseño Visual (Liquid Glass)

- **Estética Liquid Glass (Prácticas 03 y 06):** Fondos dinámicos `bg_dark.jpg` y `bg_light.jpg`, soporte dual de tema Claro / Oscuro con persistencia en `localStorage`, control segmentado superior estilo iOS, tipografía `SF Pro Display` / `Inter`, paleta luminosa (`#FA2D48`, `#FC5C7D`, `#AF52DE`, `#5AC8FA`), tarjetas glassmorphism con `backdrop-filter: blur(30px)` y las 5 tarjetas de Ficha Académica animadas al final.
- **Motor de Animaciones Interactivas:**
  - **Parallax 360:** Desplazamiento reactivo del fondo y repulsión suave en nodos del diagrama SVG de Archify y tarjetas académicas al mover el cursor.
  - **Slime / Jelly 3D al scroll:** Deformación elástica (`scale3d`, `rotateX`, `skewY`) con rebote suave al detener el desplazamiento.
  - **3D Tilt Hover & Scroll-Reveal:** Inclinación 3D siguiendo el cursor en paneles bento y aparición escalonada con `IntersectionObserver`.
- **Modelado con Archify v2.17 integrado:** Incluye la especificación IR validada (`next-2026-timeline.json`, perfil `standard`, 9/9 checks sin errores ni advertencias) y el **diagrama SVG completo con los 25 eventos individuales** organizados en 5 bloques por día más 2 nodos de síntesis (*Evidencias, Fotos y Notas* y *Conclusiones y Meta 2026*), donde hacer clic en cualquier curso salta directamente a su tarjeta en la línea de tiempo.
- **Línea de tiempo horizontal interactiva resumida (`02.8`):** Vista cronológica compacta desplazable horizontalmente (arrastre, botones `‹` / `›`, pastillas por día, trackpad y `Shift+Rueda`) con tarjetas alternadas arriba/abajo que muestran únicamente lo esencial (horario, modalidad, foto del ponente, título, ponente, sede, estado `Cancelado` en Dr. Rafa Carbajal y enlace directo **«Ver ficha ↓»** hacia la bitácora detallada inferior).
- **Prompt de Archify incluido en el archivo:** Disponible en la pestaña **⌘ Prompt Archify** y desde el botón superior **⌘ PROMPT** con copiado en un clic.
- **Documentación completa y evidencias fotográficas por día (25 eventos · 35 fotos · Boleto `1B81296D`):**
  - **Evidencias agrupadas por jornada (no por ponencia/taller):** Cada bloque diario cuenta con su propia galería **Evidencias fotográficas del día** con visor lightbox, gestor de descripciones y carga múltiple de fotografías (`14` en `./source/Lunes/`, `1` en `./source/Martes/`, `7` en `./source/Miercoles/`, `10` en `./source/Jueves/` y `3` en `./source/Viernes/`).
  - **Cinco días documentados con lenguaje claro y breve:** Las **24 sesiones realizadas** (8 virtuales el Lunes 23, 1 magistral el Martes 24, 6 presenciales el Miércoles 25, 2 talleres inscritos el Jueves 26 — con asistencia registrada en el 2.º taller — y 7 magistrales el Viernes 27) y la **sesión cancelada del Dr. Rafa Carbajal** cuentan con notas del evento, puntos de interés, conclusión y meta personal redactadas de forma directa y sin tecnicismos innecesarios.

---

## Itinerario Oficial Documentado (25 Actividades · Boleto `1B81296D`)

| # | Día | Horario | Modalidad | Actividad | Ponente / Tallerista | Sede / Estado |
|:-:|-----|---------|-----------|-----------|----------------------|---------------|
| 01 | Lun 23 | 09:00–10:00 | Conferencia | De las Palabras a la Inteligencia Artificial: PLN en Español | Dr. Victor Giovanni Morales Trujillo | Conferencia Virtual · Documentada |
| 02 | Lun 23 | 10:00–11:00 | Conferencia | Innovación digital con IA responsable e inclusiva: sesgos algorítmicos, transparencia y representación equitativa | Dra. Yenny Villuendas-Rey | Conferencia Virtual · Documentada |
| 03 | Lun 23 | 11:00–12:00 | Conferencia | No se acabó el futuro: cómo trabajar con IA, LLMs y agentes sin quedarte atrás | Mtra. Erika Vilches González | Conferencia Virtual · Documentada |
| 04 | Lun 23 | 13:00–14:00 | Conferencia | Hackeando Mentes: La ingeniería Social y su impacto en México | MGTI Ricardo Luis Ignacio Sánchez | Conferencia Virtual · Documentada |
| 05 | Lun 23 | 14:00–15:00 | Conferencia | Ask Me Anything: Pregunta lo que quieras a un Ex-Googler y emprendedor en IA Responsable | Dr. Héctor Manuel Pérez Urbina | Conferencia Virtual · Documentada |
| 06 | Lun 23 | 15:00–16:00 | Conferencia | IA en entornos de desarrollo reales | I.S.C Irving Jahir Ramírez Flores | Conferencia Virtual · Documentada |
| 07 | Lun 23 | 16:00–17:00 | Conferencia | Multimodal Architecture for Mobile Robot Navigation Combining Natural Language Commands and Learning from Demonstration | Mtro. Alexander Agudelo Cardenas | Conferencia Virtual · Documentada |
| 08 | Lun 23 | 17:00–18:00 | Conferencia | Análisis de datos para la toma de decisiones estratégicas | Dra. Lesly Katherin Herrera Riveros | Conferencia Virtual · Documentada |
| 09 | Mar 24 | 09:00–10:30 | Magistral | Qué nadie robe tu sonrisa | Francisco Xavier Callejas Ramírez | Cancha techada de la UTXJ |
| 10 | Mié 25 | 09:00–09:50 | Conferencia | Análisis de la marcha humana basado en inteligencia artificial y ambientes virtuales | Dr. Juan Carlos González Islas | Centro Cultural Xicotepec |
| 11 | Mié 25 | 09:50–10:40 | Conferencia | Estado Actual de la Inteligencia Artificial | Dr. Felix Agustín Castro Espinoza | Centro Cultural Xicotepec |
| 12 | Mié 25 | 10:40–11:30 | Conferencia | Conectar, proteger y evolucionar: seguridad informática en la era de la inteligencia artificial | Ing. Sergio Cruz Molina | Centro Cultural Xicotepec |
| 13 | Mié 25 | 12:00–12:50 | Conferencia | Machine Learning: aplicaciones en la salud | Dra. Abril Valeria Uriarte Arcia | Centro Cultural Xicotepec |
| 14 | Mié 25 | 12:50–13:40 | Conferencia | La transición hacia el diagnóstico Médico Aumentado por IA | Dr. Antonio Alarcón Paredes | Centro Cultural Xicotepec |
| 15 | Mié 25 | 13:40–14:30 | Conferencia | Descifrando el sueño: El impacto de la Inteligencia Artificial en la Apnea Obstructiva | Dr. Elías Jesús Ventura Molina | Centro Cultural Xicotepec |
| 16 | **Jue 26** | **10:00–13:00** | **Taller 1** | **El Impulso Inteligente: cómo usar la IA a favor de tu carrera** | **Ing. Fernando Alberto Aguilar Cano** | **Lab. de cómputo 6 - TI** |
| 17 | **Jue 26** | **14:00–18:00** | **Taller 2** | **Houston, tenemos un bug: pruebas automatizadas y observabilidad en una app real, caso de uso OrbitaKids** | **Ing. René Jesús Nochebuena Guerrero** | **Lab. de cómputo 1 - TI · Asistencia registrada** |
| 18 | ~~Vie 27~~ | ~~09:00–10:30~~ | ~~Magistral~~ | ~~“Sí todo está saliendo bien, algo estás haciendo mal”~~ | Dr. Rafa Carbajal | **CANCELADO (Ponente no se presentó)** |
| 19 | Vie 27 | 10:30–11:00 | Magistral | Conferencia Magistral | Atleta Duilio Jared Carrillo González | Cancha techada de la UTXJ |
| 20 | Vie 27 | 11:00–11:30 | Magistral | IA- ¿tú sabes ? | L.S.C.A. Raúl Eduardo Gonzalez Argote | Cancha techada de la UTXJ |
| 21 | Vie 27 | 11:30–12:00 | Magistral | Copilotos en el Aula: Código, Algoritmos y el Futuro de la Educación con IA | Ing. Fernando Alberto Aguilar Cano | Cancha techada de la UTXJ |
| 22 | Vie 27 | 12:45–13:30 | Magistral | ¿De qué escuela vienes? | I.T.I.C Rodolfo J. Cuevas Cabrera | Cancha techada de la UTXJ |
| 23 | Vie 27 | 13:30–14:15 | Magistral | Del Código al Dato: Construyendo la Tecnología del Futuro | Ing. Uriel Arturo Leal Romero | Cancha techada de la UTXJ |
| 24 | Vie 27 | 14:15–15:00 | Magistral | Más Allá del Producto: Personas, Procesos e Innovación | I.T.I.C. Edith Calva Pacheco | Cancha techada de la UTXJ |
| 25 | Vie 27 | 15:00–15:45 | Magistral | Ecosistemas Digitales | M.B.A. Perla Salcedo Sánchez | Cancha techada de la UTXJ |

---

## Prompt Utilizado en Codex + Archify

```text
Usa el skill archify para generar la base arquitectónica completa de mi línea de tiempo personal del "2.º Congreso Internacional NEXT UTXJ 2026" dentro de la carpeta CongresoNEXT2026/.

Archivos de salida esperados:
- Especificación IR: CongresoNEXT2026/next-2026-timeline.json
- HTML entregado por Archify: CongresoNEXT2026/next-2026-timeline.html

Datos reales y verificados del alumno e itinerario oficial:
- Alumno: Francisco García García | Matrícula: 230758 | Grado y Grupo: 10.º A | Programa: Ingeniería en Desarrollo y Gestión de Software | Docente: M.T.I. Marco A. Ramírez Hernández | Boleto ID: 1B81296D.
- Talleres inscritos: 1) El Impulso Inteligente (Jue 26 · 10:00–13:00 · Lab. 6 TI) y 2) Houston, tenemos un bug: pruebas automatizadas y observabilidad en OrbitaKids (Jue 26 · 14:00–18:00 · Lab. 1 TI · Asistencia registrada).
- Cancelación: Primera magistral de Viernes 27 ("Sí todo está saliendo bien, algo estás haciendo mal" · Dr. Rafa Carbajal) marcada como CANCELADA (ponente no se presentó).
- Usa diagram_type: "architecture", schema_version: 1, meta.quality_profile: "standard" (para mostrar los 25 eventos individuales sin colapsarlos por el límite de 12 nodos de showcase) y meta.animation: "trace", en 5 boundaries por día más 1 boundary de Bitácora y Proyección, con 5 meta.views y validación completa (0 errores, 0 warnings).
```

---

## Pruebas Visuales Automatizadas del Molde Archify (`visual-check`)

### Resolución 1440×900
| Modo Claro | Modo Oscuro |
|:---:|:---:|
| <img src="./next-2026-timeline.visual-check.1440x900.light.png" width="400"> | <img src="./next-2026-timeline.visual-check.1440x900.dark.png" width="400"> |

### Resolución Ultra-Ancha (2048×1320)
| Modo Claro | Modo Oscuro |
|:---:|:---:|
| <img src="./next-2026-timeline.visual-check.2048x1320.light.png" width="400"> | <img src="./next-2026-timeline.visual-check.2048x1320.dark.png" width="400"> |

---

## Archivos Entregables

| Archivo | Descripción |
|---------|-------------|
| `next-2026-timeline.html` | Línea de tiempo interactiva principal en estilo Liquid Glass (Prácticas 03 y 06), 25 eventos (con Rafa Carbajal cancelado y 2 talleres el jueves), fotos, notas, evidencias, reflexiones, mapa SVG completo de Archify y prompt integrado |
| `next-2026-timeline.json` | Especificación IR de 27 nodos (25 actividades + 2 síntesis) validada por Archify (`standard`, 9/9 checks) |
| `next-2026-timeline.visual-check.html` / `.json` | Reporte y recibo automatizado de contención visual del molde inicial generado por Codex + Archify |
| `source/Lunes/` … `source/Viernes/` | Carpetas organizadas por día con capturas de evidencia de participación |
| `Linea_de_Tiempo_NEXT_2026_EJEMPLO.html` | Plantilla académica de referencia proporcionada por el docente |

---

## Datos Académicos

- **Programa Educativo:** Ingeniería en Desarrollo y Gestión de Software (`10.º A`)
- **Asignatura:** Integradora
- **Docente:** M.T.I. Marco A. Ramírez Hernández
- **Periodo:** Septiembre - Diciembre 2026
- **Alumno:** Francisco García García
- **Matrícula:** 230758
