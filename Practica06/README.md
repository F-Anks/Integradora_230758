# Práctica 06: Diagrama de Secuencia de Pantallas (Sketches) de Aplicación Móvil con 2 Roles — Apple Music

**[Ver el diagrama de secuencia interactivo en vivo (GitHub Pages)](https://F-Anks.github.io/Integradora_230758/Practica06/apple-music-screen-sequence.html)**

---

## Descripción General

En esta práctica se diseñó e implementó la plataforma interactiva **Apple Music UX Architecture Studio**, la cual modela el **Diagrama de Secuencia de Pantallas (Sketches & Wireflows)** para la aplicación móvil de **Apple Music**, dando continuidad directa al **Business Model Canvas de la Práctica 03**.

A diferencia de diagramas estáticos tradicionales, esta solución presenta una arquitectura de estudio profesional con:
1. **Simulador de Dispositivo iOS (iPhone 16 Pro):** Renderizado en tiempo real de pantallas con Dynamic Island, controles de navegación paso a paso y modal de inspección técnica profunda.
2. **Estructura en 5 Fases Arquitectónicas de UX:** Agrupación lógica de las 19 pantallas por etapas del ciclo de vida del usuario.
3. **2 Roles Clave de la Plataforma:**
   - **Rol 1: Usuario / Oyente (Consumer Experience):** Consumo de audio sin pérdida (Hi-Res Lossless hasta 24-bit/192kHz), sonido espacial con Dolby Atmos, interacción karaoke con Apple Music Sing, reproducción infinita (Autoplay) y gestión de playlists en iCloud.
   - **Rol 2: Artista / Creador Musical (Apple Music for Artists):** Auditoría de discografía y másters (*Apple Digital Masters*), panel de métricas en tiempo real (+14.2M streams, +480k Shazams), mapa de calor por ciudades geográficas y colocación en playlists editoriales globales.
4. **Matriz de Conectividad y Trazabilidad al Canvas (Práctica 03):** Mapeo de cada pantalla con los bloques correspondientes del Business Model Canvas (Propuesta de Valor, Segmentos de Clientes, Canales, Socios Clave, etc.).
5. **Animaciones Suaves y Confortables:** Se atenuó la intensidad de las animaciones interactivas (*Parallax 360, Slime 3D al scroll y 3D Tilt hover*) en más de un 30% respecto a la versión anterior para garantizar una navegación ergonómica y libre de fatiga visual.

---

## Arquitectura de Flujo y Secuencia (19 Pantallas en 5 Fases)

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

## Matriz de Arquitectura y Trazabilidad al Canvas (Práctica 03)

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

## Mejoras de Diseño y Ergonomía Visual

1. **Atenuación del Movimiento en un 30% - 40%:**
   - **Parallax 360 Mouse Repel:** El desplazamiento máximo (`maxOffset`) se redujo de `22px` a `10px`, y el movimiento del fondo se redujo a la mitad, eliminando cualquier sensación de mareo.
   - **Slime / Jelly 3D al Scroll:** Se redujo el factor elástico de estiramiento e inclinación en un 40% (`stretch` a `1 + |v| * 0.0016`, `skew` a `v * -0.05`), manteniendo el rebote elástico suave sin deformaciones excesivas.
   - **3D Tilt Hover:** La inclinación máxima en las tarjetas se redujo de `8°` a `4°`.
2. **Nueva Estructura de Estudio:**
   - Se eliminaron las pistas horizontales genéricas y se sustituyeron por un **Panel Central de Control** con simulador virtual de iPhone 16 Pro y bloques bento temáticos por fases.
   - **Navegación Segmentada (iOS Segmented Control):** Barra superior con tabs dinámicos para alternar entre Simulador, Fases UX, Matriz de Arquitectura y Ficha Académica.
3. **Consistencia de Identidad:**
   - Integración nativa del logotipo oficial de Apple adaptable en la esquina superior izquierda.
   - Modo oscuro y modo claro con persistencia en `localStorage`.

---

## Evidencias Visuales del Sistema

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

## Archivos Entregables

| Archivo | Descripción |
|---|---|
| [`apple-music-screen-sequence.html`](./apple-music-screen-sequence.html) | Aplicación web interactiva con el simulador iPhone 16 Pro, bloques de fases UX, matriz y animaciones ergonómicas. |
| [`apple-music-screen-sequence.json`](./apple-music-screen-sequence.json) | Esquema técnico estructurado para modelado de arquitectura de software en Archify. |
| `bg_dark.jpg` / `bg_light.jpg` | Fondos de cristal líquido de Apple Music para modo oscuro y claro. |
| `images/` | Evidencias visuales y capturas del funcionamiento de la plataforma. |
| [`README.md`](./README.md) | Documentación técnica y académica completa de la práctica. |

---

## Datos Académicos

- **Programa Educativo:** Ingeniería en Desarrollo y Gestión de Software
- **Docente:** M.T.I Marco A. Ramirez Hernández
- **Periodo:** Septiembre - Diciembre 2026
- **Alumno:** Francisco García García
- **Matrícula:** 230758
