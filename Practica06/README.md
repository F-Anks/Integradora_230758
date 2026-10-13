# Práctica 06: Diagrama de Secuencia de Pantallas (Sketches) de Aplicación Móvil con 2 Roles — Apple Music

**[Ver el diagrama de secuencia interactivo en vivo (GitHub Pages)](https://F-Anks.github.io/Integradora_230758/Practica06/apple-music-screen-sequence.html)**

---

## Descripción General

En esta práctica se desarrolló un **Diagrama de Secuencia de Pantallas (Sketches / Wireflows)** interactivo para la aplicación móvil de **Apple Music**, dando continuidad directa a la **Práctica 03 (Business Model Canvas)**.

El objetivo fue modelar la arquitectura completa del flujo de experiencia de usuario (UX Architecture) para una aplicación móvil, considerando **dos roles diferenciados**:
1. **Rol 1: Usuario / Oyente (Consumer / Subscriber):** Enfocado en el descubrimiento, streaming de audio sin pérdida (Hi-Res Lossless), reproducción inmersiva con Dolby Atmos, interacción karaoke con Apple Music Sing y organización de playlists.
2. **Rol 2: Artista / Creador Musical (Apple Music for Artists / Creator):** Enfocado en la auditoría del catálogo discográfico, monitoreo de métricas globales en tiempo real (+14.2M streams, +480k Shazams), analítica geográfica de audiencia y posicionamiento en playlists editoriales de Apple.

El sistema comprende un total de **19 pantallas móviles interactivas** (10 compartidas, 5 de oyente y 4 de artista) diseñadas bajo las directrices de diseño de Apple (**Human Interface Guidelines**), incorporando la estética **Liquid Glass**, el **logo adaptativo de Apple**, y las animaciones interactivas de la Práctica 03 (**Parallax 360, Slime / Jelly 3D al scroll y 3D Tilt hover**).

---

## Arquitectura de Flujo y Secuencia (19 Pantallas)

```mermaid
flowchart TD
    subgraph Shared ["01 / Experiencia Base Compartida (Ambos Roles)"]
        S01["01. Splash & Dynamic Island"] --> S02["02. Acceso Apple ID / Face ID"]
        S02 --> S03["03. Planes de Suscripción"]
        S03 --> S04["04. Preferencias Musicales"]
        S04 --> S05["05. Home — Escuchar Ahora"]
        S05 --> S06["06. Explorar & Buscador"]
        S06 --> S07["07. Resultados de Búsqueda"]
        S05 --> S08["08. Cuenta Apple & Perfil"]
        S05 --> S09["09. Biblioteca Central"]
        S07 --> S10["10. Now Playing (Spatial Audio)"]
    end

    subgraph Bifurcation ["Punto de Bifurcación de Roles"]
        S05 -.->|Consumir / Crear| B_Oyente["Bifurcación: Rol Oyente"]
        S08 -.->|Gestionar Perfil Artístico| B_Artista["Bifurcación: Rol Artista"]
    end

    subgraph ListenerRole ["02 / Flujo de Usuario • Oyente (5 Pantallas)"]
        B_Oyente --> L11["11. Detalle de Álbum / Playlist"]
        L11 --> L12["12. Crear Nueva Playlist"]
        S10 --> L13["13. Letras & Apple Music Sing"]
        L13 --> L14["14. Cola Up Next & Autoplay"]
        S08 --> L15["15. Ajustes Hi-Res Lossless"]
    end

    subgraph ArtistRole ["03 / Flujo de Artista • Creador Musical (4 Pantallas)"]
        B_Artista --> A16["16. Perfil Público de Artista"]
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

## Tabla de Especificación Técnica de Pantallas

| No. | Pantalla | Rol | Propósito Arquitectónico | Acción Principal del Usuario | Origen | Destino |
|:---:|:---|:---:|:---|:---|:---|:---|
| **01** | **Splash / Inicio de App** | Compartida | Carga inicial, Dynamic Island y validación de sesión de Apple ID | Validar credenciales | Springboard iOS | Login (Apple ID) |
| **02** | **Acceso con Apple ID** | Compartida | Autenticación biométrica con Face ID / Touch ID en iCloud | Doble pulsación botón lateral | Splash | Planes de Suscripción |
| **03** | **Planes de Suscripción** | Compartida | Selección de plan (Individual, Familiar, Estudiante) con Lossless | Confirmar compra App Store | Login | Preferencias |
| **04** | **Preferencias & Géneros** | Compartida | Ponderación de algoritmos de curaduría humana según afinidad | Tocar esferas de géneros | Suscripción | Home — Escuchar Ahora |
| **05** | **Home — Escuchar Ahora** | Compartida | Hub principal con Top Picks, Apple Music 1 y mini reproductor | Explorar catálogo curado | Preferencias / Tab Bar | Buscador / Biblioteca |
| **06** | **Buscador & Categorías** | Compartida | Motor predictivo con búsqueda por letra de canción y Siri | Escribir consulta o dictar | Tab Bar inferior | Resultados de Búsqueda |
| **07** | **Resultados de Búsqueda** | Compartida | Tarjetas clasificadas por canciones, artistas verificados y charts | Seleccionar pista o álbum | Buscador | Now Playing / Álbum |
| **08** | **Cuenta Apple & Perfil** | Compartida | Perfil social, suscripción y enlace de acceso para creadores | Gestionar cuenta / Artistas | Home (Avatar) | Ajustes / Perfil Artista |
| **09** | **Biblioteca Central** | Compartida | Centralización de playlists, álbumes y descargas offline Lossless | Filtrar por chips | Tab Bar inferior | Detalle de Playlist |
| **10** | **Now Playing (Reproductor)** | Compartida | Reproductor inmersivo con arte dinámico, Dolby Atmos y AirPlay | Controlar audio / Abrir letras | Mini reproductor | Letras en Vivo / Cola |
| **11** | **Detalle de Álbum / Playlist** | Oyente | Cabecera animada en alta fidelidad y badge Apple Digital Master | Reproducir / Añadir a iCloud | Biblioteca / Búsqueda | Now Playing / Crear Playlist |
| **12** | **Crear Nueva Playlist** | Oyente | Diseñador de listas con portada animada y privacidad | Asignar nombre y guardar | Detalle de Playlist | Biblioteca de Música |
| **13** | **Letras & Apple Music Sing** | Oyente | Visualizador karaoke sincronizado sílaba a sílaba con fader vocal | Ajustar fader de voz (Sing) | Now Playing | Cola Up Next |
| **14** | **Cola Up Next & Autoplay** | Oyente | Cola reordenable drag-and-drop con reproducción infinita | Reorganizar temas / Autoplay | Letras / Now Playing | Now Playing |
| **15** | **Ajustes de Audio Lossless** | Oyente | Configuración ALAC 24-bit/192 kHz y activación de Dolby Atmos | Seleccionar calidad Hi-Res | Perfil / Ajustes | Reproductor |
| **16** | **Perfil Público de Artista** | Artista | Presencia oficial, banner 4K, insignia verificada y botón portal | Entrar a Apple Music for Artists | Perfil de usuario | Dashboard de Artista |
| **17** | **Panel Apple Music for Artists** | Artista | Métricas en tiempo real: reproducciones, oyentes y Shazams | Monitorear picos e hitos | Perfil de Artista | Analítica de Lugares |
| **18** | **Lugares & Playlists** | Artista | Mapa mundial de calor de escuchas y presencia en playlists | Filtrar por ciudad geográfica | Dashboard de Artista | Catálogo de Contenido |
| **19** | **Catálogo & Lanzamientos** | Artista | Auditoría discográfica y verificación Apple Digital Masters | Programar prelanzamiento | Analítica de Lugares | Dashboard de Artista |

---

## Características de Diseño y Animaciones Implementadas

Siguiendo estrictamente los estándares de la **Práctica 03**, se integraron:

1. **Estética Liquid Glass de Apple**:
   - Fondo con degradados de cristal líquido rojo, rosa y púrpura característicos de Apple Music (`#FA2D48`, `#FC5C7D`, `#AF52DE`).
   - Efecto glassmorphism ultra suave con `backdrop-filter: blur(35px) saturate(180%)`.
2. **Logo Adaptativo de Apple**:
   - Manzana oficial de Apple en la esquina superior izquierda con renderizado adaptativo (blanco en modo oscuro y negro Space Gray `#1D1D1F` en modo claro).
3. **Tipografía Oficial**:
   - Tipografía **Inter** y **SF Pro Display** para texto de interfaz, combinada con **JetBrains Mono** para metadatos y código de pantallas.
4. **Animaciones Interactivas**:
   - **Parallax 360 Mouse Repel:** Las pantallas móviles y las tarjetas académicas reaccionan y repelen suavemente la posición del cursor del mouse en todas las direcciones.
   - **Slime / Jelly 3D al Scroll:** Al hacer scroll vertical, las pistas de las pantallas se deforman elásticamente (squash, stretch y skew 3D) con rebote suave mediante `cubic-bezier(0.25, 1.5, 0.5, 1)`.
   - **3D Tilt Hover:** Efecto de inclinación tridimensional siguiendo las coordenadas exactas del ratón en las tarjetas.
   - **Scroll-Reveal Escalonado:** Aparición suave de las cards y los nodos mediante `IntersectionObserver`.
5. **Modal Inspector de Pantalla**:
   - Al pulsar cualquier pantalla, se abre una vista flotante ampliada con el sketch del móvil y una ficha técnica detallada (propósito, acciones, pantallas conectadas, atajos con flechas del teclado).
6. **Modo Interactivo y Modo Presentación**:
   - **Modo Interactivo:** Activa destellos y partículas luminosas que viajan a través de los conectores entre pantallas.
   - **Modo Presentación:** Recorrido guiado automático pantalla por pantalla con controles de pausa, avance y retroceso.
7. **Soporte Dual de Tema (Claro / Oscuro)**:
   - Alternancia instantánea mediante el botón **TEMA** con persistencia en `localStorage`.

---

## Evidencias Visuales del Resultado

### Modo Oscuro — Vista Principal y Pantallas Compartidas
<img src="./images/dark_mode_hero.png" width="800">

### Modal de Inspección Técnica — Pantalla 10: Now Playing (Dolby Atmos & Lossless)
<img src="./images/modal_screen_detail.png" width="800">

### Flujo de Usuario • Oyente (Apple Music Sing, Playlists y Ajustes)
<img src="./images/oyente_flow.png" width="800">

### Flujo de Artista • Creador Musical (Apple Music for Artists & Lugares del Mundo)
<img src="./images/artista_flow.png" width="800">

### Cards Académicas y Modo Claro
<img src="./images/academic_cards.png" width="800">

<img src="./images/light_mode_hero.png" width="800">

---

## Archivos Entregables

| Archivo | Descripción |
|---|---|
| [`apple-music-screen-sequence.html`](./apple-music-screen-sequence.html) | Aplicación web interactiva con el diagrama de secuencia, sketches móviles, animaciones y modal. |
| [`apple-music-screen-sequence.json`](./apple-music-screen-sequence.json) | Esquema de arquitectura estructurado para modelado y consumo en Archify. |
| `bg_dark.jpg` / `bg_light.jpg` | Fondos de cristal líquido para modo oscuro y claro de Apple Music. |
| `images/` | Carpeta de capturas de pantalla y evidencias visuales generadas. |
| [`README.md`](./README.md) | Documentación técnica y académica completa de la práctica. |

---

## Datos Académicos

- **Programa Educativo:** Ingeniería en Desarrollo y Gestión de Software
- **Docente:** M.T.I Marco A. Ramirez Hernández
- **Periodo:** Septiembre - Diciembre 2026
- **Alumno:** Francisco García García
- **Matrícula:** 230758
