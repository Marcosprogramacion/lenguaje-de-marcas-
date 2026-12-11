# All Anime - Catálogo de Anime y Manga

Proyecto web dedicado a presentar un catálogo estructurado de series de anime y mangas destacados, extrayendo y organizando datos desde la API oficial de **MyAnimeList**.

---

## 1. Integración con la API y Estructura de Datos (JSON)

Los datos mostrados en la plataforma han sido obtenidos utilizando la **API de MyAnimeList**. Para facilitar su consumo en la interfaz web, los datos se han estructurado en un archivo JSON siguiendo el esquema que se describe a continuación.

### Tabla de Campos del JSON

| Campo | Tipo de Dato | Descripción | Ejemplo / Valores posibles |
| :--- | :--- | :--- | :--- |
| `titulo` | `String` | Nombre principal del anime o manga. | `"Fullmetal Alchemist: Brotherhood"` |
| `puntuacion` | `Float` | Calificación media del título en MyAnimeList (sobre 10). | `9.10` |
| `episodios` | `Integer` | Número total de episodios (exclusivo de anime). | `64` |
| `capitulos` | `Integer` / `String` | Número total de capítulos publicados (exclusivo de manga). | `162` o `"380+"` |
| `estado` | `String` | Estado de emisión o publicación del título. | `"Finalizado"`, `"En publicación"`, `"Pausado"` |
| `imagen` | `String` | Ruta local o URL hacia la portada del título. | `"assets/imagenes/fullmetal.webp"` |
| `ficha` | `String` / `Null` | Ruta a la página de detalle individual (si está disponible). | `"fichas/fullmetal_Alchemist.html"` o `null` |

---

## 2. Estructura y Contenido del Sitio Web

El proyecto se divide en las siguientes páginas, estilos y componentes principales:

* **Página Principal (`index.html`)**: Página de bienvenida e introducción general al portal, bloque visual destacado y accesos a información y secciones principales.
* **Catálogo (`catálogo.html`)**: Página principal del catálogo que agrupa:
  * **Encabezado (`<header>`)**: Navegación principal, enlace a inicio e iconos de perfil, ajustes y contacto.
  * **Sección Informativa (`<article>`)**: Breve descripción del objetivo del catálogo.
  * **Sección "Animes Destacados" (`<article>`)**: Tarjetas (`<section>`) con la información resumida de cada serie (puntuación, episodios, estado) y enlaces a fichas detalladas.
  * **Sección "Mangas Destacados" (`<article>`)**: Tarjetas de obras impresas destacadas (puntuación, capítulos, estado).
  * **Pie de página (`<footer>`)**: Derechos de autor e información legal.
* **Tabla Comparativa (`comparativa.html`)**: Tabla estructurada (`<caption>`, `<thead>`, `<tbody>`, `<tfoot>`) para comparar puntuación, número de episodios/capítulos y estado de varias obras.
* **Formulario de Propuesta (`propuesta.html`)**: Formulario con validación nativa HTML5 (`required`, `minlength`, `maxlength`, `min`, `max`, `step`, `type="url"`, `type="date"`) organizado en `fieldset` y `legend` para proponer nuevas obras.
* **Sobre los Datos (`sobre-los-datos.html`)**: Atribución de la fuente de datos (Jikan API v4 / MyAnimeList), ejemplos de peticiones `GET` y transformación de un fragmento JSON a marcado HTML.
* **Fichas de Detalle (`fichas/*.html`)**: Páginas individuales (como `fichas/fullmetal_Alchemist.html`, `fichas/Frieren.html`, `fichas/Berserk.html`) con portada, información general, datos de publicación, autores/editorial y sinopsis.
* **Hoja de Estilos (`css/estilos.css`)**: Estilos globales, maquetación flexible (`flexbox`), diseño adaptativo y soporte para `@media (prefers-color-scheme: dark)`.

---

## 3. Decisiones de Marcado HTML

Durante el desarrollo de la estructura semántica se evaluaron distintas alternativas antes de tomar las decisiones finales:

1.  **Agrupación de títulos (`<article>` vs `<section>`)**:
    *   *Duda*: Dudaba entre usar `<section>` para toda la página o `<article>` para los bloques contenedores.
    *   *Elección*: Se optó por usar `<article>` para agrupar las grandes temáticas ("Animes destacados" y "Mangas destacados") ya que cada bloque representa una unidad temática autocontenida, y dentro de ellos usar `<section>` para representar la ficha o tarjeta individual de cada obra.

2.  **Menú de navegación del encabezado (`<ul>` con imágenes vs enlaces directos `<a href>` con iconos)**:
    *   *Duda*: No estaba seguro de si incluir las imágenes del menú dentro de una lista no ordenada `<ul>` o dejarlas como elementos flotantes o enlaces simples.
    *   *Elección*: Se seleccionó `nav > ul > li > img` para cumplir con los estándares semánticos de navegación en HTML5, estructurando las opciones de usuario (perfil, ajustes, contacto) como una lista ordenada de elementos interactivos.

3.  **Encabezados jerárquicos (`<h2>` vs `<h3>`)**:
    *   *Duda*: Existía la duda de si los nombres de cada anime/manga debían llevar `<h2>` o `<h3>`.
    *   *Elección*: Se reservó el `<h2>` para los títulos de sección principal (*"Animes destacados"*, *"Mangas destacados"*) y se asignó `<h3>` a cada obra individual, garantizando un árbol semántico y accesible sin saltos de nivel jerárquico.

---

## 4. Validación del Código

El marcado HTML ha sido verificado mediante el servicio de validación oficial **W3C Markup Validation Service**.

*   **Resultado de la validación**: Aprobado sin errores sintácticos severos.
*   **Correcciones aplicadas durante la validación**:
    *   Inclusión y verificación de atributos `alt` descriptivos en todas las etiquetas `<img>` para garantizar el cumplimiento de las pautas de accesibilidad (WCAG).
    *   Verificación del cierre correcto de etiquetas semánticas y codificación `UTF-8`.

---

## 5. Historial de Commits (Fase 1)

Para asegurar la trazabilidad del desarrollo, se han realizado los siguientes commits mínimos requeridos antes de etiquetar la entrega:

1. `feat: estructura inicial del HTML y encabezado de la pagina`
2. `feat: anadida seccion de animes destacados con datos de la API`
3. `feat: anadida seccion de mangas destacados y enlaces a fichas`
4. `docs: creacion del archivo JSON con los datos extraidos de MyAnimeList`
5. `fix: correccion de semantica HTML y validacion W3C`
6. `docs: finalizacion del archivo README con documentacion completa`

> **Entrega y Etiquetado:**
> El último commit ha sido marcado con la etiqueta **`fase-1`** y subido al repositorio remoto de GitHub:
> ```bash
> git tag fase-1
> git push origin fase-1
> ```

---

## 6. Paleta de Colores y Tipografías

### Paleta de Colores

* **Modo claro (por defecto)**:
  * Cabecera y pie de página (`.cabecera`, `.pie-de-pagina`): fondo `aqua` con borde inferior de `5px solid black`.
  * Fondo general del cuerpo (`.cuerpo`): `rgba(245, 61, 184, 0.514)` con borde inferior de `5px solid black`.
  * Tarjetas, bloques y contenedores (`.primera-seccion__titulo`, `.seccion__info`, `.info__lista-desordenada`, `.tabla`, `.formulario`, `.seccion__lista`, `.seccion__codigo`): fondo `aliceblue` y bordes negros (`2px` o `5px solid black`).
  * Botones y enlaces destacados (`.lista__boton`, `.titulo-enlace__enlace`, `.info__enlace`, `.botones`): fondo `azure` con borde `2px solid black` y cambio de estado en `:hover` (fondo gris y borde actualizado).
  * Indicador obligatorio en formulario (`.parrafo__asterisco`): `crimson`.
* **Modo oscuro (`@media (prefers-color-scheme: dark)`)**:
  * Fondo de `body`: `#121212` con texto `#f5f5f5`.
  * Cabecera y pie de página: fondo `#0d3b4c` con texto `#ffffff`.
  * Cuerpo principal: fondo `#2b1426` con texto `#f5f5f5`.
  * Contenedores, tablas, formularios y bloques de código: fondo `#1e1e24`, texto `#f5f5f5` y bordes `#444444`.
  * Botones y enlaces: fondo `#2a2a35`, texto `#9ecbff` y bordes `#666666`.

### Tipografías

* Se utiliza la tipografía predeterminada del sistema (`sans-serif` / fuente base del navegador) con escalas relativas en `rem` y tamaños ajustados según el elemento (`2.5rem` en títulos de sección principales, `1.2rem` en párrafos descriptivos y `1.25rem` en la información de las tarjetas del catálogo).

---

---

## 7. Decisiones de Diseño Adaptable (incluida la Tabla)

* **Caja global y prevención de desbordamiento horizontal**: se aplica `* { padding: 0; margin: 0; box-sizing: border-box; }`, `img { width: 100%; }` y `body { overflow-x: clip; }` para evitar desbordes horizontales no deseados en pantallas estrechas.
* **Contenedores flexibles (`flexbox` y `flex-wrap: wrap`)**: la cabecera, el menú superior, las tarjetas de animes y mangas (`.animes-destacados__seccion` con `flex: 1 1 320px`, `.seccion__portada` con `flex: 1 1 140px` y `.seccion__info` con `flex: 1 1 180px`), las fichas (`.articulo__div`, `.info`, `.info2` con `flex: 1 1 280px` y `min-width: 0`) y las secciones del formulario se adaptan envolviendo elementos cuando no cabe el ancho mínimo.
* **Diseño adaptable de la tabla (`comparativa.html`)**: se envuelve `.tabla` dentro de `.tabla__contenedor` con `width: 100%; max-width: 100%; min-width: 0; overflow-x: auto;` y `table-layout: auto;`, junto con `overflow-wrap: break-word;` en cabeceras y celdas para que la tabla siga siendo legible y desplazable horizontalmente en móvil sin romper el ancho de la página.
* **Modo oscuro automático**: mediante `@media (prefers-color-scheme: dark)` se ajustan fondos, textos y bordes según la preferencia del sistema operativo o navegador.

---

## 8. Capturas del Sitio (Móvil, Escritorio, Modo Claro y Modo Oscuro)

### Escritorio - Modo claro
* **Inicio (`index.html`)**: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura.jpg` — Cabecera en fila con menú de opciones a la derecha, título `"Información página"`, párrafo introductorio y recuadro central con la imagen y los selectores `<` y `>`.
* **Catálogo (`catálogo.html`)**: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura3.jpg` — Bloques de `"Información"` y `"Animes destacados"` con las portadas y tarjetas dispuestas en varias columnas.
* **Ficha (`fichas/fullmetal_Alchemist.html`)**: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura5.jpg` — Portada a la izquierda, información general a la derecha y bloques inferiores de `"Datos de Publicación"` y `"Autores y Editorial"` en dos columnas.
* **Tabla comparativa (`comparativa.html`)**: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura7.PNG` — Cabecera con enlace de vuelta y menú superior, tabla completa de 4 columnas (`Puntuacion`, `Episodios`, `Estado`) con pie y caption inferior, y pie de página.
* **Formulario de propuesta (`propuesta.html`)**: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura9.PNG` — Cabecera con enlace y título, y formulario dividido en `fieldset` (`Información Básica`, `Métricas y Datos Clave`, `Detalles Adicionales`).
* **Sobre los datos (`sobre-los-datos.html`)**: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura11.PNG` — Cabecera con enlace y título, y secciones `"Información de la API y Atribución"` y `"Peticiones HTTP Realizadas"` en formato escritorio.

### Móvil - Modo claro
* **Inicio (`index.html`)**: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura2.PNG` — Menú superior envuelto en varias filas, título y párrafo ajustados al ancho estrecho y recuadro central escalado.
* **Catálogo (`catálogo.html`)**: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura4.jpg` — Secciones e ítems apilados en columna única (`Información`, `"Animes destacados"`, portada y tarjeta de información).
* **Ficha (`fichas/fullmetal_Alchemist.html`)**: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura6.jpg` — Portada ocupando el ancho disponible seguida en vertical por `"Información General de la API"` y sus datos.
* **Tabla comparativa (`comparativa.html`)**: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura8.PNG` — Cabecera reordenada en vertical con menú envuelto y tabla desplazable en contenedor adaptable con ajuste de texto en celdas.
* **Formulario de propuesta (`propuesta.html`)**: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura10.PNG` — Cabecera apilada y campos del formulario adaptados al ancho de pantalla estrecho.
* **Sobre los datos (`sobre-los-datos.html`)**: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura12.PNG` — Cabecera con enlace y título en columna y bloques de información adaptados a pantalla estrecha.

### Modo oscuro
* **Escritorio - Modo oscuro (Inicio `index.html`)**: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura13.jpg` — Vista de inicio con paleta oscura aplicada en cabecera (`#0d3b4c`), cuerpo (`#2b1426`) y bloques (`#1e1e24`). *(La versión móvil hereda el comportamiento adaptable de la hoja de estilos).*

---

---

## 9. Validación, Análisis de Accesibilidad y Sitio Publicado

* **Validación CSS (W3C)**: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura14.PNG` — Resultado del Validador CSS del W3C para `estilos.css` (CSS versión 3 + SVG): sin errores encontrados (`¡Enhorabuena! No error encontrado.`).
* **Validación HTML**: La validación HTML corresponde a la fase 1 del proyecto.
* **Análisis de accesibilidad y correcciones**: Durante la revisión de accesibilidad se comprobaron textos alternativos (`alt`) en imágenes, contraste en textos y etiquetas asociadas en controles de formulario. Se revisaron descripciones `alt` de las portadas e iconos para que aporten contexto, se reforzó el contraste de los botones y enlaces en modo oscuro (`#9ecbff` sobre `#2a2a35`) y se mantuvieron los `<label for="...">` vinculados a sus respectivos campos en `propuesta.html`.
* **URL del sitio publicado**: [https://marcosprogramacion.github.io/lenguaje_de_marcas/](https://marcosprogramacion.github.io/lenguaje_de_marcas/)

---

## 10. Historial de Commits

En esta fase había que realizar un mínimo de 40 commits, por lo que la trazabilidad ha resultado muy difícil.

---

## 11. Separar Contenido y Presentación: Un Cambio Concreto

Al añadir el bloque `@media (prefers-color-scheme: dark)` dentro de `css/estilos.css` y ajustar allí los fondos y colores de texto de clases compartidas como `.cabecera`, `.cuerpo`, `.seccion__info`, `.tabla`, `.formulario` y `.pie-de-pagina`, el cambio se aplicó de una sola vez en `index.html`, `catálogo.html`, `comparativa.html`, `propuesta.html`, `sobre-los-datos.html` y las fichas sin tener que modificar el marcado ni añadir estilos inline en cada archivo HTML.

---

## Cierre

* **Lenguajes y estándares**: En este repositorio conviven cinco lenguajes y formatos principales: **HTML** para la estructura de las páginas, siguiendo el *HTML Living Standard* mantenido por el WHATWG; **CSS** para la presentación visual, el diseño adaptativo y el modo oscuro, basado en las especificaciones de *CSS Level 3+* mantenidas por el W3C; **JSON** tanto en `datos.json` como en los datos consultados desde la Jikan API v4 (MyAnimeList), regido por el estándar *RFC 8259 / ECMA-404* mantenido por el IETF y Ecma International; **XML (RSS 2.0)** en `rss.xml` para la sindicación del catálogo, apoyado en *XML 1.0* (W3C) y la especificación *RSS 2.0* mantenida por el RSS Advisory Board; y **Markdown** para esta documentación, siguiendo la especificación *CommonMark / GitHub Flavored Markdown*.

* **HTML de antes y de ahora**: Para estructurar la portada (`index.html`), el catálogo (`catálogo.html`) y las fichas se han empleado etiquetas semánticas nativas de HTML5 como `<header>`, `<nav>`, `<main>`, `<article>`, `<section>` y `<footer>`, además de atributos nativos de validación en `propuesta.html` (`type="url"`, `type="date"`, `type="number"`, `required`). En **HTML 4.01** o **XHTML 1.0** toda esta estructura habría tenido que resolverse mediante contenedores genéricos (`<div id="cabecera">`, `<div class="seccion">`) y comprobaciones manuales en JavaScript para validar formatos como URLs o fechas. Con el estándar actual se gana claridad en el código, mejor interpretación por parte de lectores de pantalla y buscadores, y validación directa en el navegador sin código adicional.

* **Sindicación**: Se ha elegido **RSS 2.0** por su sencillez estructural, amplia compatibilidad con cualquier agregador y facilidad para representar cada obra del catálogo mediante etiquetas `<item>` con título, enlace, resumen y fecha de publicación. Evidencia en el lector de feeds: `C:\Users\marco\1DAW\lenguaje_marcas\capturas proyecto\Captura15.PNG`. Suscribirse a este canal tiene sentido para seguidores del anime y del manga que quieran recibir avisos automáticos cada vez que se incorporen nuevas obras, puntuaciones o fichas completas al catálogo sin tener que entrar manualmente a revisar la web.