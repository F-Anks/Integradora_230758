# 🎵 Práctica 06 — Diagrama de Secuencia de Pantallas · Apple Music

## 🚀 Descripción

Esta práctica consiste en el diseño y modelado arquitectónico de un **Diagrama de Secuencia de Pantallas para una aplicación móvil**, utilizando como plataforma elegida **Apple Music**, dando continuidad directa al **Business Model Canvas de la Práctica 03**.

El proyecto representa de manera interactiva el flujo de navegación de la aplicación mediante **sketches / wireframes**, diferenciando dos roles principales dentro del ecosistema:

- 🎧 **Usuario / Oyente (Listener / Consumer):** Orientado al consumo de música en alta fidelidad (Hi-Res Lossless 24-bit/192kHz), sonido espacial inmersivo con Dolby Atmos, interacción karaoke con Apple Music Sing, reproducción infinita (Autoplay) y curaduría de playlists en iCloud.
- 🎤 **Artista / Creador Musical (Apple Music for Artists):** Orientado a auditar la discografía y entrega de másters (*Apple Digital Masters*), monitorear métricas en tiempo real (+14.2M streams, +480k Shazams), analizar audiencia por ciudades del mundo e inclusión en playlists editoriales de Apple.

El diagrama cuenta con **19 pantallas únicas**, organizadas en 10 pantallas compartidas y recorridos especializados para cada rol.

---

## 🍎 Apple Music UX Architecture Studio

La propuesta visual e interactiva utiliza el concepto **"Apple Music UX Architecture Studio"**, integrando:

- 📱 **Simulador de Dispositivo iOS (iPhone 16 Pro):** Un visor central con Dynamic Island que permite previsualizar e interactuar pantalla por pantalla con controles de paso a paso.
- ▦ **Estructura en 5 Fases Arquitectónicas de UX:** Agrupación visual en bloques bento temáticos que representan el ciclo de vida de la experiencia de usuario.
- 🔀 **Punto de Bifurcación:** Transición clara desde el Home y la Cuenta Apple hacia los roles especializados.
- 📋 **Matriz de Arquitectura y Trazabilidad al Canvas:** Cada pantalla está vinculada a los bloques clave del modelo Canvas desarrollado en la Práctica 03.

---

## 📱 Estructura del Diagrama (19 Pantallas)

### 01 · Pantallas Compartidas (Recorrido Base)
Estas 10 pantallas forman parte del recorrido común del ecosistema antes de dividirse en los roles:

1. **Splash & Dynamic Island:** Inicialización del entorno iOS, renderizado de la Dynamic Island y comprobación de sesión.
2. **Acceso con Apple ID:** Autenticación biométrica nativa mediante Face ID / Touch ID o contraseña de la cuenta de Apple.
3. **Planes de Suscripción:** Presentación de modalidades (Individual, Familiar, Estudiante) con Lossless y Dolby Atmos incluidos sin costo adicional.
4. **Preferencias & Géneros:** Calibración algorítmica y de curaduría humana según esferas interactivas de afinidad musical.
5. **Home — Escuchar Ahora:** Hub principal con Top Picks, Heavy Rotation, estaciones de radio exclusivas (Apple Music 1) y mini reproductor flotante.
6. **Buscador & Categorías:** Motor de búsqueda predictivo universal con soporte de localización por fragmento de letra y Siri.
7. **Resultados Predictivos:** Clasificación por Canciones principales, Artistas verificados, Álbumes con Spatial Audio y Playlists.
8. **Cuenta Apple & Perfil:** Perfil social de usuario, gestión de iCloud y acceso de bifurcación directa hacia Apple Music for Artists.
9. **Biblioteca Central:** Colección organizada por Playlists, Álbumes, Artistas y música descargada para escucha offline con chip Lossless.
10. **Now Playing (Spatial Audio):** Reproductor inmersivo con arte a pantalla completa, scrubber táctil, AirPlay 2 y selector de letras dinámicas.

### 02 · Usuario / Oyente (Flujo de Consumo & Karaoke)
Flujo especializado en la experiencia sonora de alta fidelidad:

11. **Detalle de Álbum / Playlist:** Cabecera animada en alta resolución, botón de reproducción aleatoria y certificación Apple Digital Master.
12. **Crear Nueva Playlist:** Diseñador de listas con portadas animadas prediseñadas, metadatos y sincronización en iCloud.
13. **Letras & Apple Music Sing:** Visualizador karaoke en tiempo real sincronizado sílaba a sílaba con control fader de volumen vocal del artista original.
14. **Cola Up Next & Autoplay:** Administración táctil reordenable drag-and-drop y modo de reproducción infinita inteligente.
15. **Ajustes Hi-Res Lossless:** Panel de configuración audiófila: códec ALAC hasta 24-bit/192kHz, Wi-Fi streaming y Dolby Atmos.

### 03 · Artista / Creador Musical (Apple Music for Artists)
Flujo profesional orientado a la administración del perfil artístico, lanzamientos y métricas:

16. **Perfil Público de Artista:** Presencia oficial con banner 4K verificado, conteo de oyentes mensuales y enlace a la administración de creador.
17. **Panel Apple Music for Artists:** Dashboard analítico en tiempo real (+14.2M reproducciones, +480k Shazams, oyentes diarios e hitos alcanzados).
18. **Lugares & Playlists Globales:** Mapa de calor con las ciudades y países con mayor densidad de escuchas e inclusión en playlists editoriales.
19. **Catálogo & Lanzamientos:** Auditoría discográfica: estado de sencillos, fechas de prelanzamiento y certificación Apple Digital Masters.

> **Nota:** Las funciones del rol Artista/Creador se modelan basándose en la aplicación oficial y API de **Apple Music for Artists**.

---

## ✨ Características

La solución fue desarrollada como una experiencia web interactiva de grado profesional e incluye:

- 🎨 **Estética Liquid Glass de Apple:** Gradientes vibrantes rojo, rosa y púrpura (`#FA2D48`, `#FC5C7D`, `#AF52DE`) con `backdrop-filter: blur(30px)`.
- 🍎 **Logotipo Adaptativo de Apple:** SVG oficial de la manzana en la esquina superior izquierda con adaptación automática (blanco en modo oscuro y Space Gray en modo claro).
- 🔤 **Tipografía Oficial de Apple:** Integración de **SF Pro Display** (vía CDN oficial de Apple Webfonts) y **SF Mono** en cada texto del proyecto.
- 📱 **Simulador Virtual iPhone 16 Pro:** Dispositivo interactivo en el centro de mando con navegación paso a paso (`[ ← Ant ]`, `[ Sig → ]`, `[ Auto-play ]`).
- ▦ **Navegación Segmentada (iOS Segmented Control):** Pestañas dinámicas para alternar entre Simulador, Fases UX, Matriz de Arquitectura y Ficha Académica.
- 🌊 **Animaciones Suaves y Confortables:** Parallax 360 y Slime/Jelly 3D al scroll calibrados con atenuación del 30-40% para una lectura ergonómica y libre de mareo.
- 🔍 **Modal Inspector de Pantalla:** Ficha técnica profunda con propósito, disparador, origen, destino, bloque Canvas y atajos de teclado (flechas y escape).
- 🌓 **Soporte Dual de Tema (Claro / Oscuro):** Cambio instantáneo con persistencia en `localStorage` y fondos `bg_dark.jpg` / `bg_light.jpg`.
- 📱 **Diseño 100% Responsivo:** Adaptación fluida para smartphones, tablets y monitores de escritorio.
- ♿ **Accesibilidad y Respeto a Preferencias:** Detección de `prefers-reduced-motion` para usuarios sensibles al movimiento.

---

## 🎯 Flujo General y Diagrama de Secuencia

```text
                           APPLE MUSIC
                                │
                    PANTALLAS COMPARTIDAS
                    (01 Splash → 04 Prefs)
                                │
                       05 ESCUCHAR AHORA
                                │
                  ┌─────────────┴─────────────┐
                  ↓                           ↓
          USUARIO / OYENTE            ARTISTA / CREADOR
                  │                           │
          09 Biblioteca               08 Cuenta Apple
                  │                           │
          10 Now Playing              16 Perfil Artista
                  │                           │
          11 Álbum → 12 Playlist      17 Panel de Métricas
          13 Sing  → 14 Cola Up Next  18 Lugares Globales
          15 Ajustes Hi-Res Lossless  19 Catálogo & Lanzamientos
```

### Diagrama Arquitectónico Detallado (Mermaid)

```mermaid
flowchart TD
    subgraph Phase1 ["Fase 01: Onboarding & Autenticación Biométrica"]
        S01["01. Splash & Dynamic Island"] --> S02["02. Acceso con Apple ID / Face ID"]
        S02 --> S03["03. Planes de Suscripción"]
        S03 --> S04["04. Preferencias Musicales"]
    end

    subgraph Phase2 ["Fase 02: Core Discovery & Ecosistema de Búsqueda"]
        S04 --> S05["05. Home — Escuchar Ahora"]
        S05 --> S06["06. Buscador & Categorías"]
        S06 --> S07["07. Resultados Predictivos"]
        S05 --> S08["08. Cuenta Apple & Perfil"]
    end

    subgraph Phase3 ["Fase 03: Centro de Reproducción & Biblioteca Hi-Fi"]
        S05 --> S09["09. Biblioteca Central iCloud"]
        S07 --> S10["10. Now Playing (Dolby Atmos)"]
    end

    subgraph Phase4 ["Fase 04: Ramal Especializado • Rol Oyente (5 Pantallas)"]
        S09 --> L11["11. Detalle de Álbum / Playlist"]
        L11 --> L12["12. Crear Nueva Playlist"]
        S10 --> L13["13. Letras & Apple Music Sing"]
        L13 --> L14["14. Cola Up Next & Autoplay"]
        S08 --> L15["15. Ajustes Hi-Res Lossless"]
    end

    subgraph Phase5 ["Fase 05: Ramal Especializado • Rol Artista (4 Pantallas)"]
        S08 -.->|Bifurcación Creadores| A16["16. Perfil Público de Artista"]
        A16 --> A17["17. Panel Apple Music for Artists"]
        A17 --> A18["18. Lugares & Playlists Globales"]
        A18 --> A19["19. Catálogo & Lanzamientos"]
    end

    classDef shared fill:#FA2D48,stroke:#fff,stroke-width:1px,color:#fff;
    classDef listener fill:#FF375F,stroke:#fff,stroke-width:1px,color:#fff;
    classDef artist fill:#AF52DE,stroke:#fff,stroke-width:1px,color:#fff;
    class S01,S02,S03,S04,S05,S06,S07,S08,S09,S10 shared;
    class L11,L12,L13,L14,L15 listener;
    class A16,A17,A18,A19 artist;
```

---

## 📊 Matriz de Arquitectura y Trazabilidad al Canvas (Práctica 03)

| ID | Pantalla | Rol | Fase Arquitectónica | Acción / Disparador del Usuario | Enlace al Canvas (Práctica 03) |
|:---:|:---|:---:|:---|:---|:---|
| **01** | Splash & Dynamic Island | Compartida | Fase 1: Onboarding | Inicializar y verificar sesión | Value Propositions / Ecosistema Apple |
| **02** | Acceso con Apple ID | Compartida | Fase 1: Onboarding | Doble pulsación botón Face ID | Customer Relationships / Privacidad |
| **03** | Planes de Suscripción | Compartida | Fase 1: Onboarding | Seleccionar plan y confirmar | Revenue Streams / Sin Tier Gratuito |
| **04** | Preferencias & Géneros | Compartida | Fase 1: Onboarding | Pulsar burbujas musicales | Key Activities / Curaduría Humana |
| **05** | Home — Escuchar Ahora | Compartida | Fase 2: Discovery | Explorar Top Picks o radio | Channels / iOS App & Apple Music 1 |
| **06** | Buscador & Categorías | Compartida | Fase 2: Discovery | Buscar por fragmento de letra | Key Resources / Catálogo 100M+ |
| **07** | Resultados Predictivos | Compartida | Fase 2: Discovery | Tocar track para reproducir | Value Propositions / Spatial Audio |
| **08** | Cuenta Apple & Perfil | Compartida | Fase 2: Discovery | Acceder a gestión de creador | Customer Segments / Creadores |
| **09** | Biblioteca Central | Compartida | Fase 3: Reproducción | Filtrar por música descargada | Key Resources / Nube iCloud |
| **10** | Now Playing (Spatial) | Compartida | Fase 3: Reproducción | Activar Dolby Atmos / Sing | Value Propositions / Lossless & Atmos |
| **11** | Detalle Álbum / Playlist | Oyente | Fase 4: Rol Oyente | Reproducir álbum completo | Key Partners / Sellos Discográficos |
| **12** | Crear Nueva Playlist | Oyente | Fase 4: Rol Oyente | Definir carátula y guardar | Customer Relationships / Ecosistema |
| **13** | Letras & Apple Music Sing | Oyente | Fase 4: Rol Oyente | Deslizar fader vocal karaoke | Value Propositions / Apple Music Sing |
| **14** | Cola Up Next & Autoplay | Oyente | Fase 4: Rol Oyente | Reordenar drag-and-drop | Key Activities / Algoritmo Autoplay |
| **15** | Ajustes Hi-Res Lossless | Oyente | Fase 4: Rol Oyente | Configurar ALAC 24-bit/192kHz | Customer Segments / Audiófilos |
| **16** | Perfil Público Artista | Artista | Fase 5: Rol Artista | Pulsar panel de creador | Key Partners / Artistas Independientes |
| **17** | Panel Music for Artists | Artista | Fase 5: Rol Artista | Auditar streams y Shazams | Key Activities / Analítica en Tiempo Real |
| **18** | Lugares & Playlists Globales | Artista | Fase 5: Rol Artista | Filtrar por ciudad (CDMX, LA) | Channels / Curaduría Editorial Apple |
| **19** | Catálogo & Lanzamientos | Artista | Fase 5: Rol Artista | Auditar entrega de másters | Cost Structure / Infraestructura Master |

---

## 🖥️ Tecnologías Utilizadas

| Tecnología | Uso en el Proyecto |
|---|---|
| ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) | Estructura semántica, accesibilidad y contenedores de las 19 pantallas móviles. |
| ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white) | Diseño visual Apple Liquid Glass, glassmorphism y estilización de sketches de smartphones. |
| ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) | Lógica interactiva del simulador iPhone 16 Pro, renderizado dinámico de fases y modales. |
| ![Apple Typography](https://img.shields.io/badge/SF_Pro_Display-000000?style=for-the-badge&logo=apple&logoColor=white) | Tipografía oficial de Apple integrada en cada texto del proyecto vía CDN webfont. |
| ![Canvas API](https://img.shields.io/badge/Canvas_API-000000?style=for-the-badge&logo=html5&logoColor=white) | Fondo interactivo de partículas luminosas con degradados ambientales de Apple Music. |
| ![CSS Animations](https://img.shields.io/badge/CSS_Animations-1572B6?style=for-the-badge&logo=css3&logoColor=white) | Efectos elásticos de Slime 3D al scroll, Parallax 360 y micro-interacciones suaves. |
| ![CSS Grid & Flexbox](https://img.shields.io/badge/CSS_Grid_%26_Flexbox-1572B6?style=for-the-badge&logo=css3&logoColor=white) | Arquitectura bento-grid modular por fases y distribución responsive. |
| ![JSON](https://img.shields.io/badge/JSON_Schema-000000?style=for-the-badge&logo=json&logoColor=white) | Especificación de esquema de arquitectura para modelado en Archify. |

---

## 📸 Evidencias Visuales del Sistema

### Modo Oscuro — Apple Music Studio & Simulador iPhone 16 Pro
<img src="./images/dark_mode_hero.png" width="800">

### Simulación de Pantalla en Dispositivo Móvil (Detalle Paso a Paso)
<img src="./images/simulator_screen_detail.png" width="800">

### Fases Arquitectónicas de UX en Bloques Bento
<img src="./images/phase_blocks.png" width="800">

### Matriz de Conectividad con el Modelo CANVAS y Ficha Académica
<img src="./images/matrix_academic.png" width="800">

<img src="./images/academic_cards.png" width="800">

---

## 🌐 GitHub Pages

### Ver el diagrama interactivo en vivo:

👉 **[🚀 Abrir Apple Music UX Architecture Studio](https://F-Anks.github.io/Integradora_230758/Practica06/apple-music-screen-sequence.html)**

El enlace permite visualizar directamente la plataforma interactiva publicada mediante GitHub Pages con soporte para cambio de tema (claro/oscuro), simulador y navegación por fases.

---

## 📂 Estructura del Directorio

```text
Practica06/
├── apple-music-screen-sequence.html    # Aplicación web interactiva principal con simulador y fases
├── apple-music-screen-sequence.json    # Esquema técnico de arquitectura para Archify
├── bg_dark.jpg                         # Fondo de cristal líquido en modo oscuro
├── bg_light.jpg                        # Fondo de cristal líquido en modo claro
├── images/                             # Capturas de evidencia en alta resolución
│   ├── dark_mode_hero.png
│   ├── simulator_screen_detail.png
│   ├── phase_blocks.png
│   ├── matrix_academic.png
│   ├── academic_cards.png
│   └── light_mode_hero.png
└── README.md                           # Documentación técnica completa
```

---

## 🎓 Datos de la Práctica

- **Práctica:** Práctica 06 — Diagrama de Secuencia de Pantallas (Sketches)
- **Plataforma Elegida:** Apple Music (iOS & Apple Music for Artists)
- **Modalidad:** Individual
- **Roles Modelados:** 2 (Usuario / Oyente y Artista / Creador Musical)
- **Pantallas Totales:** 19 bocetos interactivos
- **Tipo de Sistema:** Aplicación móvil multiplataforma
- **Representación:** Sketches / Wireframes interactivos en simulador virtual
- **Programa Educativo:** Ingeniería en Desarrollo y Gestión de Software
- **Docente:** M.T.I Marco A. Ramirez Hernández
- **Periodo:** Septiembre - Diciembre 2026
- **Alumno:** Francisco García García
- **Matrícula:** 230758

---

## 👨‍💻 Proyecto

**Apple Music UX Architecture Studio — Diagrama de Secuencia de Pantallas**

Una representación arquitectónica e interactiva del flujo de experiencia de usuario de Apple Music, mostrando el recorrido base compartido y los ramales especializados para el Usuario/Oyente y el Artista/Creador a través de Apple Music for Artists.
