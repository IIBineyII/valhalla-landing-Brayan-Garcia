# Bitácora de desarrollo — Valhalla

**Coder:** Brayan Garcia Ruiz

**Fecha:** 9 de diciembre de 2026.

## Etapa 1 — Análisis e inicialización

Comencé leyendo las instrucciones de la prueba técnica para identificar los requisitos obligatorios, las restricciones y los elementos adicionales que podía implementar.

Posteriormente, organicé las carpetas y archivos del proyecto, inicialicé el repositorio y establecí una estrategia de trabajo mediante ramas de Git.

Utilicé la inteligencia artificial como apoyo para organizar las etapas de desarrollo y comprender mejor los requisitos.

## Etapa 2 — Desarrollo del HTML

Construí la estructura principal de la página utilizando etiquetas semánticas como `header`, `nav`, `main`, `section`, `article` y `footer`.

Dividí el contenido en las siguientes secciones:

- Encabezado y Hero.
- Nosotros.
- Servicios.
- Preguntas frecuentes y boletín.
- Testimonios.
- Footer.

Durante esta etapa utilicé la inteligencia artificial para revisar la estructura, identificar posibles errores y comprender el uso de etiquetas como `details`, `summary` y `blockquote`.

También incorporé etiquetas asociadas a los formularios, textos alternativos para las imágenes y atributos de accesibilidad.

## Etapa 3 — Desarrollo del CSS

Comencé definiendo las variables correspondientes al sistema de diseño, incluyendo colores, tipografía y bordes redondeados.

Posteriormente, desarrollé los estilos generales y los componentes reutilizables, como botones, formularios y etiquetas de sección.

Utilicé Flexbox y CSS Grid para distribuir los elementos de las diferentes secciones.

Durante esta etapa tuve dudas sobre el funcionamiento de `clamp()`, `span`, el posicionamiento de elementos y la distribución del espacio mediante Flexbox. Utilicé ChatGPT para comprender estos conceptos mediante explicaciones y ejemplos.

También recibí asistencia para identificar y eliminar estilos duplicados, completar propiedades pendientes y reorganizar el archivo CSS.

## Etapa 4 — Diseño responsive e interacciones

Trabajé con un enfoque mobile-first, incorporando media queries para adaptar la página a diferentes tamaños de pantalla.

Implementé un menú móvil mediante un checkbox y selectores CSS, evitando el uso de JavaScript personalizado.

Para los testimonios utilicé Scroll Snap, enlaces internos y selectores que permiten destacar una tarjeta al seleccionarla.

Durante esta etapa recibí asistencia para comprender propiedades como `calc()`, `minmax()` y selectores como `:checked`, `:target` y `:has()`.

También incorporé estilos de accesibilidad para mantener visible el foco del teclado y respetar las preferencias de reducción de animaciones.

## Etapa 5 — Implementación de Tailwind CSS

Decidí implementar el Plus A utilizando Tailwind CSS v3 mediante CDN.

Configuré los colores y la tipografía del proyecto y desactivé Preflight para evitar interferencias con los estilos anteriores.

Incorporé una sección de precios con tres planes, destacando visualmente el plan Pro.

Utilicé la inteligencia artificial para comprender la configuración de Tailwind, conocer las equivalencias entre sus clases y CSS tradicional y complementar las tarjetas de precios.

Finalmente, recibí asistencia para consolidar y organizar el código HTML completo.

## Etapa 6 — Documentación y entrega

Preparé la documentación del proyecto mediante el README, la bitácora y el registro de consultas realizadas a la inteligencia artificial.

Como parte de la entrega, quedan por comprobar la visualización en diferentes resoluciones, la validación del HTML mediante W3C y el funcionamiento de la página desplegada en GitHub Pages.

## Reflexión final

Durante el desarrollo pude comprender mejor la importancia de organizar el código, reutilizar estilos y separar las diferentes etapas mediante Git.

La inteligencia artificial me permitió resolver dudas, agilizar el desarrollo, revisar errores y comprender propiedades que anteriormente desconocía. Su participación también incluyó propuestas de código y la consolidación de archivos.

El principal aprendizaje fue comprender cómo combinar HTML semántico, CSS vanilla y un framework como Tailwind sin generar conflictos entre los estilos.