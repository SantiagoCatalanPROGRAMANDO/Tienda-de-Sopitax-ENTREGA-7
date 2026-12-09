TIENDA DE TCG DE SOPITAX – ENTREGA 7

Descripción del proyecto

Desarrollo de un sitio web para una tienda ficticia especializada en Trading Card Games (TCG), con temática de Yu-Gi-Oh!, como parte del proyecto integrador del curso de Desarrollo Web.

En esta séptima entrega se realizó una refactorización completa de los estilos del proyecto mediante SCSS, implementando una arquitectura modular con variables, mixins, partials y un archivo principal de compilación.

Tecnologías utilizadas

HTML5.

CSS3.

SCSS / Sass.

Bootstrap 5.3.8.

Google Fonts (tipografía Abel).

Node.js y npm.

Git y GitHub.

GitHub Pages.

Estructura del proyecto

index.html: página principal.

pages/historia.html: historia de la tienda.

pages/productos.html: productos y categorías.

pages/contacto.html: información de contacto.

pages/faq.html: preguntas frecuentes.

scss/: directorio principal de estilos SCSS.

scss/utilities/: variables y mixins.

scss/base/: estilos generales y tipografía.

scss/layout/: header, navegación y footer.

scss/components/: botones y tarjetas.

scss/main.scss: archivo principal que importa los partials.

styles/styles.css: hoja CSS compilada mediante Sass.

assets/: imágenes y recursos gráficos.

package.json: configuración del proyecto y scripts de npm.

.gitignore: exclusión de archivos y carpetas que no deben subirse al repositorio.

Implementaciones de la Entrega 7

Refactorización de la hoja de estilos original mediante SCSS.

Organización modular de los estilos utilizando partials.

Creación de variables para colores, tipografías, medidas, espaciados, sombras y breakpoints.

Creación de mixins reutilizables.

Implementación de nesting y selectores anidados.

Utilización de @use para importar los módulos SCSS.

Centralización de las importaciones en scss/main.scss.

Configuración de Sass mediante npm.

Generación automática de styles/styles.css a partir del archivo principal SCSS.

Incorporación de los comandos npm run build y npm run watch.

Exclusión de node_modules/ mediante .gitignore.

Mantenimiento de las cinco páginas HTML y sus enlaces a la hoja de estilos.

Conservación de Bootstrap y del diseño responsive del proyecto.

Compilación de SCSS

Para instalar las dependencias:

npm install

Para compilar SCSS a CSS:

npm run build

Para observar los cambios y recompilar automáticamente:

npm run watch

Publicación

El sitio web se encuentra publicado mediante GitHub Pages:

https://santiagocatalanprogramando.github.io/Tienda-de-Sopitax-ENTREGA-7/

Repositorio

https://github.com/SantiagoCatalanPROGRAMANDO/Tienda-de-Sopitax-ENTREGA-7

Autor

Santiago Daniel Catalán

Proyecto académico – Desarrollo Web.