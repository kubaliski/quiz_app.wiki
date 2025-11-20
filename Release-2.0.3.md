# Versión 2.0.3 — 19-11-2025

## Resumen
Estandarización visual completa con la nueva paleta de marca (`#1EA896`) y ampliación del contenido educativo con 4 módulos nuevos (40 preguntas) en asignaturas clave. Se corrigen respuestas y explicaciones erróneas detectadas en la app oficial.

## Cambios

### Producto / UX/UI (PR #125)
- Sustitución de todos los tonos indigo/morado por el color principal de marca en botones, enlaces, bloques destacados, banners, fondos y bordes.
- Mejor contraste y legibilidad en modo claro y oscuro.
- Refactorización de utilidades CSS, migración a Tailwind y variables CSS, unificación de tokens de color.
- Tailwind extendido para soportar la paleta `brand` y variantes de opacidad.
- Limpieza de reglas redundantes y eliminación de `!important` innecesarios.
- Componentes afectados: botones, enlaces, breadcrumbs, banners, tarjetas, formularios, toasts, configuración global de Tailwind y tokens.

### Contenido educativo (PR #126 | PR #128)
- Añadidos 5 módulos nuevos en:
  - Entorno Servidor (U5): MVC y APIs Restful
  - Entorno Cliente (U5): Servicios web, integración y APIs
  - Diseño de Interfaces (U5): Informes, documentación y contenido multimedia
  - Despliegue de Aplicaciones Web (U5): Servidores y aplicaciones de despliegue
  - Módulo Profesional Optativo II (U5): Servicios de Computo
- Total preguntas añadidas: 55
- Todas las preguntas incluyen explicación detallada.
- Corrección de respuestas y explicaciones que estaban mal en la app oficial:
  - Ejemplo:  
    - **¿Por qué se usa Nginx junto a Node.js?**  
      Respuesta correcta: d) Como proxy inverso y balanceador  
      Explicación: Nginx se usa para actuar como proxy inverso y balanceador de carga frente a Node.js, mejorando rendimiento y escalabilidad.
    - **¿Qué ventaja tiene centralizar las llamadas API?**  
      Respuesta correcta: d) Facilita mantenimiento y reutilización  
      Explicación: Centralizar las llamadas API permite un mantenimiento más sencillo y reutilización del código.
    - **¿Qué principio mejora la accesibilidad de contenido multimedia?**  
      Respuesta correcta: d) Incluir subtítulos o texto alternativo  
      Explicación: Incluir subtítulos y texto alternativo es esencial para la accesibilidad de personas con discapacidad.
- Las explicaciones han sido revisadas y corregidas para mayor claridad y precisión.

### Cómo validar rápido
- CI: debe pasar lint, tests y build.
- UI: Navegar por la app y comprobar que todos los elementos usan el color de marca y mantienen buen contraste en ambos temas.
- Contenido: Verificar que los nuevos módulos y preguntas aparecen correctamente y muestran sus explicaciones.
- Revisar que las respuestas y explicaciones corregidas se muestran correctamente en la interfaz.

## Notas
- Sin nuevas dependencias.
- Cambios en configuración de Tailwind y tokens de color.
- Si algún componente usaba clases personalizadas de color, podría requerir ajuste manual.
- La estructura de archivos y convenciones se mantienen según el estándar del proyecto.

## Enlaces útiles
- PRs destacados: #125, #126 , #128