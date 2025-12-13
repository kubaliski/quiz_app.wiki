## Versión 2.0.4 — 13-12-2025

### Resumen

Esta versión amplía significativamente el contenido educativo con **9 módulos nuevos** y **125 preguntas** adicionales en asignaturas clave, además de actualizar de forma rutinaria las dependencias y la versión del proyecto a **2.0.4**. Se mantienen las convenciones de estructura y numeración, y todas las preguntas incluyen explicación detallada.

---

### Cambios

#### Producto / Mantenimiento (PR #130)

- Actualización de la versión del proyecto a **2.0.4** en `package.json`.
- Actualización rutinaria de dependencias para mejorar seguridad y compatibilidad.
- Sin cambios visuales ni estructurales en la interfaz.
- No se han añadido nuevas librerías externas.

#### Contenido educativo (PR #129)

- **Módulos añadidos:** 9  
  - **Diseño de Interfaces:** unidad6, unidad7
  - **Entorno Cliente:** unidad6, repaso1
  - **Entorno Servidor:** repaso1
  - **Despliegue de Aplicaciones Web:** unidad6, unidad7
  - **Sostenibilidad:** unidad6, unidad7, unidad8
  - **Digitalización:** unidad6
- **Preguntas añadidas:** 125  
  - DI: 20 (10+10)
  - EC: 15
  - Despliegue: 15 (10+5)
  - Sostenibilidad: 25 (10+5+5)
  - Digitalización: 9
- **Recursos:** Todas las preguntas incluyen explicación detallada; se han añadido dos bloques de código JS.
- **Estructura:** Los módulos siguen la convención de carpetas y numeración de IDs del proyecto.
- **Ejemplos de contenido:**
  - Accesibilidad (DI U7):  
    - Pregunta: “¿Qué herramienta valida accesibilidad automáticamente?”  
      Opciones: Docker, Postman, WAVE, Nmap  
      Correcta: WAVE  
      Explicación: WAVE analiza páginas web para detectar problemas de accesibilidad de forma automática.
  - Seguridad (Despliegue U7):  
    - Pregunta: “¿Qué herramienta configura reglas de acceso en Ubuntu?”  
      Opciones: wget, ssh, cron, ufw  
      Correcta: ufw  
      Explicación: UFW simplifica la gestión de reglas de firewall en Ubuntu.

---

### Cómo validar rápido

- **Dependencias:** Ejecutar `npm install` y comprobar funcionamiento general y tests.
- **Contenido:** Navegar por las asignaturas y confirmar la presencia de los nuevos módulos y preguntas, así como sus explicaciones.
- **Estructura:** Verificar que la numeración y organización de los módulos sigue la convención del proyecto.
- **CI:** Debe pasar lint, tests y build.

---

### Notas

- No se han añadido nuevas dependencias externas.
- La estructura de archivos y convenciones se mantienen según el estándar del proyecto.
- Cambios en dependencias y versión no afectan la experiencia de usuario ni la interfaz.

---

### Enlaces útiles

- PRs destacados: [#129](https://github.com/kubaliski/quiz_app/pull/129), [#130](https://github.com/kubaliski/quiz_app/pull/130)