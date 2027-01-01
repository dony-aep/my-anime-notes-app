# MyAnimeNotes

Lleva la cuenta de los animes que ves: por qué episodio vas, cuáles terminaste y cuáles tienes pendientes. Los añades desde un catálogo, con su portada y sus episodios, y la lista se sincroniza con tu Google Drive y con la [versión web](https://m3myanimenotes.vercel.app/).

## Capturas de pantalla

<p align="center">
  <img src="screenshots/01_inicio.png" width="250" alt="Inicio"/>
  <img src="screenshots/02_biblioteca.png" width="250" alt="Biblioteca"/>
  <img src="screenshots/03_detalle.png" width="250" alt="Ficha de un anime"/>
</p>

| Inicio | Biblioteca | Ficha de un anime |
|:------:|:----------:|:-----------------:|
| Qué seguir viendo y el próximo episodio | Tus animes en pósters, con su progreso | Los episodios de cada temporada en una rejilla |

<p align="center">
  <img src="screenshots/04_estadisticas.png" width="250" alt="Estadísticas"/>
  <img src="screenshots/05_destacados.png" width="250" alt="Destacados"/>
  <img src="screenshots/06_anadir.png" width="250" alt="Añadir un anime"/>
</p>

| Estadísticas | Destacados | Añadir un anime |
|:------------:|:----------:|:---------------:|
| Episodios vistos y lo que te queda por ver | Los que marcaste con la estrella | Lo eliges en el catálogo y se añade con su portada |

Las capturas usan datos de demostración.

## Características

- **Portada como protagonista**: Inicio propone qué seguir viendo en una tarjeta teñida del color de su portada, y Biblioteca es una cuadrícula de pósters con su progreso
- **Seguimiento de progreso**: Marca el último episodio que viste en la rejilla de cada temporada, o pulsa «Episodio 6 visto» para dar por visto el que toca
- **Añadir desde el catálogo**: Busca el anime en el catálogo de portadas y se añade con su portada, tipo, géneros y episodios, sin rellenar la ficha
- **Búsqueda y filtros**: Busca dentro de tu biblioteca, marca varios géneros a la vez y filtra por estado, tipo y demografía
- **Estadísticas**: Cuántos episodios llevas vistos y cuántos te quedan, por estado y por género
- **Destacados**: Marca tus animes con la estrella para tenerlos a mano
- **Copia en Google Drive**: Tu lista se sincroniza sola con Drive, y lo que cambias en la [versión web](https://m3myanimenotes.vercel.app/) o en otro teléfono llega sin hacer nada
- **Temas personalizables**: Modo claro, oscuro y automático según el sistema
- **Importar/Exportar**: Guarda tu lista en un archivo JSON, el mismo formato que usa la web, y júntala con otra al importarla

## Requisitos

- Android 8.0 (API 26) o superior

## Instalación

Descarga el APK desde la sección de [Releases](../../releases) e instálalo en tu dispositivo Android.

## Tecnologías

- Kotlin
- Jetpack Compose
- Material 3 Expressive
- Hilt (Dependency Injection)
- Jetpack DataStore
- Google Credential Manager
- Google Drive API
- Coil (Image Loading)

## Licencia

Copyright © 2026 dony-aep. Todos los derechos reservados. Consulta el archivo [LICENSE](LICENSE) para más detalles.
