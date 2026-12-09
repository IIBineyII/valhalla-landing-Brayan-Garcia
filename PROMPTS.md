# Registro de prompts — Valhalla

## Herramienta utilizada

ChatGPT.

## Propósito

Utilicé la inteligencia artificial como herramienta de apoyo para comprender los requisitos del proyecto, resolver dudas, revisar el código, complementar funcionalidades y agilizar el desarrollo.

Los siguientes prompts son reformulaciones organizadas de las consultas realizadas durante el desarrollo. No corresponden a transcripciones literales de los mensajes originales.

---

## Prompt 1 — Análisis y revisión del HTML

### Prompt reformulado

> Actúa como un tutor de desarrollo frontend y analiza las instrucciones de la prueba técnica de Valhalla. Ayúdame a identificar los requisitos obligatorios, organizar las etapas de desarrollo y definir una estructura HTML semántica. Revisa el código que vaya realizando, señala los errores y explica las etiquetas que sean necesarias, evitando agregar elementos innecesarios o utilizar JavaScript personalizado.

**Objetivo:** comprender los requisitos y construir una estructura HTML organizada.

**Técnica utilizada:** asignación de rol, contexto, restricciones y revisión progresiva.

**Resumen de la respuesta:** la IA propuso una organización de las secciones, explicó el uso de etiquetas semánticas y orientó la creación de formularios, preguntas frecuentes y testimonios. También sugirió una estrategia de ramas y commits.

**Qué conservé:** la organización de las secciones, las etiquetas semánticas y las recomendaciones de accesibilidad.

**Qué cambié y por qué:** adapté la estructura a las clases, imágenes y archivos de mi proyecto, evitando agregar elementos innecesarios.

---

## Prompt 2 — Desarrollo y organización del CSS

### Prompt reformulado

> Revisa el CSS que estoy desarrollando para Valhalla y ayúdame a complementar los estilos utilizando las variables del sistema de diseño. Explícame de manera sencilla el funcionamiento de clamp(), span, position, Flexbox y CSS Grid. Identifica propiedades duplicadas, selectores innecesarios y estilos incompletos. Organiza el código mediante comentarios por sección, manteniendo las clases existentes y utilizando CSS vanilla.

**Objetivo:** desarrollar los estilos de la página y comprender las propiedades utilizadas.

**Técnica utilizada:** revisión de código, aprendizaje mediante ejemplos y establecimiento de restricciones.

**Resumen de la respuesta:** la IA explicó las propiedades consultadas, propuso estilos para las diferentes secciones y ayudó a organizar los componentes reutilizables y eliminar declaraciones duplicadas.

**Qué conservé:** las variables CSS, los componentes reutilizables, la distribución mediante Flexbox y Grid y el uso de clamp().

**Qué cambié y por qué:** incorporé los estilos progresivamente y posteriormente consolidé las declaraciones compartidas para reducir la repetición de código.

---

## Prompt 3 — Diseño responsive e interacciones

### Prompt reformulado

> Teniendo en cuenta el HTML y CSS existentes de Valhalla, ayúdame a implementar el diseño responsive mediante un enfoque mobile-first. Explica cómo crear un menú hamburguesa, un carrusel de testimonios con indicadores y diferentes distribuciones para móviles, tablets y computadores sin utilizar JavaScript personalizado. Prioriza la accesibilidad, evita desbordamientos y conserva el sistema de diseño establecido.

**Objetivo:** adaptar la página a diferentes dispositivos e incorporar interacciones mediante HTML y CSS.

**Técnica utilizada:** contexto del proyecto, restricciones técnicas y solicitud de una solución específica.

**Resumen de la respuesta:** la IA explicó cómo utilizar un checkbox para controlar el menú móvil, media queries para adaptar la distribución y Scroll Snap junto con enlaces internos para navegar entre testimonios.

**Qué conservé:** las media queries, el control del menú mediante CSS, los indicadores de testimonios y los estilos de accesibilidad.

**Qué cambié y por qué:** incorporé ajustes de tamaños y espaciados para mejorar la distribución en pantallas pequeñas y evitar que los formularios y otros elementos ocuparan demasiado espacio.

---

## Prompt 4 — Implementación del Plus A con Tailwind

### Prompt reformulado

> Ayúdame a incorporar una sección de precios en Valhalla utilizando Tailwind CSS v3.4.17 mediante CDN. Configura los colores y la tipografía del sistema de diseño y desactiva Preflight para evitar conflictos con el CSS vanilla. La sección debe contener los planes Básico, Pro y Empresa, con precios de 40, 70 y 110 USD respectivamente, tres beneficios por plan y enlaces hacia las preguntas frecuentes. Destaca visualmente el plan Pro, utiliza clases responsive y conserva el resto del HTML existente. Explica las principales clases utilizadas.

**Objetivo:** implementar el Plus A y comprender la integración de Tailwind con CSS tradicional.

**Técnica utilizada:** instrucciones específicas, contexto, restricciones y definición del resultado esperado.

**Resumen de la respuesta:** la IA proporcionó la configuración del framework, una estructura responsive para las tarjetas, propuestas de beneficios y explicaciones sobre las principales clases. También ayudó a consolidar el HTML completo.

**Qué conservé:** la configuración de Tailwind, la distribución de los planes, los colores personalizados y las clases responsive.

**Qué cambié y por qué:** incorporé la sección de precios al HTML existente y conservé el CSS vanilla para las demás secciones, evitando aplicar el framework innecesariamente en todo el proyecto.

---

## Reflexión sobre el uso de inteligencia artificial

La inteligencia artificial fue útil para resolver dudas y agilizar diferentes etapas del proyecto, especialmente aquellas relacionadas con propiedades CSS que desconocía.

También me permitió identificar errores, eliminar código repetido y conocer alternativas para implementar funcionalidades sin JavaScript personalizado.

Durante el desarrollo recibí explicaciones, fragmentos de código y asistencia para complementar y consolidar los archivos.

Considero importante comprender las soluciones propuestas por la IA, ya que una respuesta generada puede contener errores o no ajustarse completamente a los requisitos del proyecto. Por esta razón, es necesario revisar el código y comprobar su funcionamiento antes de utilizarlo en una entrega.