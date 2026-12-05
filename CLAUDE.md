# Web de Cauchos Caucagua S.A.

Web corporativa de Cauchos Caucagua S.A. (venta y servicio de cauchos/neumáticos).
Todo lo que se instale o configure es a nivel de proyecto, no global, salvo que Alejandro diga lo contrario.

## Roles de las skills
- **Taste** (plugin `taste-skill`): dirección estética general.
- **Impeccable** (`.claude/skills/impeccable`): maquetación, jerarquía visual y auditoría final. Antes de dar algo por terminado, pasa `audit` y `polish` de Impeccable y corrige lo que salga.
- **Emil Kowalski** (`animate`, `improve-animations`, `review-animations`, `find-animation-opportunities`, `choreograph`, `gestures`, `mobile-native`…): solo animaciones y microinteracciones.
- Si se contradicen: manda **Taste** en estética e **Impeccable** en usabilidad.

## Figma
- Si Alejandro pasa un enlace de Figma, úsalo (MCP `figma`) como fuente de verdad del diseño.

## Bucle de verificación obligatorio
Tras cada cambio relevante:
1. Abre la web con el MCP de Playwright en escritorio (1440px de ancho) y en móvil (390px).
2. Revisa errores de consola, enlaces rotos, imágenes que no cargan y elementos descolocados.
3. Haz capturas, corrige y repite hasta que no haya errores.

No des ninguna tarea por terminada sin pasar este bucle.

## Estructura
- Todo lo que se publica vive en `public/` (Netlify publica solo esa carpeta, según `netlify.toml`). La configuración del proyecto se queda fuera.
- Web de varias páginas. Por ahora solo la Home, con estilo scrolling: secciones animadas al hacer scroll (reveals, secciones sticky, parallax suave).
- Las demás páginas se añadirán más adelante con un diseño más sencillo, compartiendo cabecera, menú, pie y estilos con la Home.
- Prepara desde ya el menú y la estructura de carpetas para añadir páginas fácilmente (estilos y scripts comunes compartidos; los de la Home, aparte).
- Animaciones fluidas en móvil (anima solo `transform` y `opacity`) y que respeten `prefers-reduced-motion`.

## Publicación (Netlify desde un repositorio de GitHub)
- Usa solo rutas relativas en enlaces, imágenes, CSS y scripts.
- Nombres de archivos y carpetas del sitio en minúsculas, sin espacios ni acentos (usa guiones: `sobre-nosotros.html`).
- Nada que dependa de este ordenador: ni rutas absolutas locales, ni archivos fuera del repositorio, ni herramientas instaladas solo aquí para que la web funcione o se construya.

## Diseño y SEO
- Mobile-first: diseña primero para móvil y amplía después para pantallas grandes.
- Cada página lleva un `<title>` y una `<meta name="description">` propios.
- Datos estructurados de negocio local (JSON-LD `LocalBusiness`, o un subtipo más preciso como `TireShop` / `AutoPartsStore`) con nombre, dirección, teléfono, horario y ubicación reales.
- Mantén un `sitemap.xml` con todas las páginas públicas y un `robots.txt` que lo enlace.
