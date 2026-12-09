# Valhalla | Auditoría de software

## Información del proyecto

- **Coder:** Brayan Garcia Ruiz
- **Clan:** Nakamoto
- **Cohorte:**  8


## Descripción

Valhalla es una landing page para una empresa dedicada a la auditoría de software, cuyo objetivo es ofrecer servicios que permitan identificar errores, vulnerabilidades y oportunidades de mejora en aplicaciones.

El proyecto busca presentar los servicios de la empresa mediante una interfaz moderna, accesible y adaptable a diferentes dispositivos.

## Tecnologías utilizadas

- HTML5.
- CSS3.
- Tailwind CSS v3.4.17 mediante CDN.
- Google Fonts (Inter).
- Git y GitHub.
- GitHub Pages.

## Funcionalidades

- Navegación entre las diferentes secciones de la página.
- Menú adaptable a dispositivos móviles sin JavaScript personalizado.
- Formularios con validación nativa de correo electrónico.
- Preguntas frecuentes desplegables.
- Carrusel horizontal de testimonios.
- Sección de planes y precios.
- Diseño adaptable a celulares, tablets y computadores.

Los formularios son demostrativos y no están conectados a un servicio de almacenamiento de información.

## Estructura del proyecto

- `index.html`: estructura y contenido de la página.
- `css/styles.css`: estilos generales y diseño responsive.
- `assets/img/`: imágenes utilizadas.
- `assets/icons/`: iconos de los servicios.
- `README.md`: documentación general.
- `PROMPTS.md`: registro de asistencia mediante IA.
- `bitacora.md`: registro del proceso de desarrollo.

## Decisiones técnicas

### 1. Variables CSS

Utilicé variables CSS para almacenar los colores, la tipografía y los bordes redondeados del sistema de diseño. Esto me permitió reutilizar los mismos valores y mantener una identidad visual consistente.

### 2. Diseño mobile-first

Comencé desarrollando los estilos para dispositivos móviles y posteriormente incorporé media queries para adaptar la distribución a pantallas más grandes. Utilicé Flexbox y CSS Grid para organizar los elementos.

### 3. Interacciones sin JavaScript

Utilicé las etiquetas `details` y `summary` para las preguntas frecuentes, un checkbox para controlar el menú móvil y Scroll Snap junto con enlaces internos para los testimonios.

Estas herramientas permitieron incorporar interacciones sin depender de JavaScript personalizado.

## Plus A: Tailwind CSS

Se incorporó Tailwind CSS v3 exclusivamente para la sección de precios.

Se configuraron los colores y la tipografía correspondientes al sistema de diseño, desactivando Preflight para evitar que los estilos base del framework interfirieran con el CSS desarrollado anteriormente.

La sección contiene tres planes:

- Básico: 40 USD.
- Pro: 70 USD.
- Empresa: 110 USD.

El plan Pro se destaca visualmente y cada plan contiene tres beneficios y un enlace hacia la sección de preguntas frecuentes.

## Plus B: Uso de inteligencia artificial

Durante el desarrollo utilicé ChatGPT como herramienta de apoyo para comprender conceptos, revisar el código, identificar errores, reducir estilos duplicados y complementar algunas funcionalidades.

También recibí asistencia para consolidar el HTML, organizar el CSS e implementar la sección de precios con Tailwind.

Las consultas y el aprendizaje obtenido se encuentran documentados en `PROMPTS.md`.

## Principales dificultades

Una de las principales dificultades fue comprender cómo adaptar los elementos a diferentes resoluciones sin generar desbordamientos.

También fue necesario investigar el funcionamiento de propiedades como `clamp()`, `minmax()`, `position` y Scroll Snap, además de selectores como `:target`, `:has()` y `:checked`.

Otra dificultad fue incorporar Tailwind sin afectar los estilos que ya estaban desarrollados con CSS vanilla.

## Capturas de pantalla

### Versión móvil — 375 px

![Versión móvil](./assets/screenshots/mobile.png)

### Versión escritorio — 1440 px

![Versión escritorio](./assets/screenshots/desktop.png)

### Validación HTML — W3C

![Validación HTML](./assets/screenshots/validation.png)

## Conclusión

Este proyecto me permitió fortalecer mis conocimientos en HTML y CSS, comprender mejor el diseño responsive y aplicar herramientas que facilitan el desarrollo de interfaces sin necesidad de utilizar JavaScript personalizado.

Además, pude practicar el uso de ramas, commits y Pull Requests para organizar las diferentes etapas del desarrollo.