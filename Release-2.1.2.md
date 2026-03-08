## Release 2.1.2 — Resumen

Esta versión añade 4 nuevos módulos de evaluación con 120 preguntas para las asignaturas de Entorno Cliente, Entorno Servidor, Despliegue de Aplicaciones Web y Digitalización Aplicada, además de corregir opciones duplicadas en preguntas existentes.

---

### Nuevos módulos de evaluación (PR #147)

- **Contenido añadido**:
  - **Entorno Cliente**: `repaso3.js` — 30 preguntas sobre DOM, fetch, Hooks avanzados de React y SPA
  - **Entorno Servidor**: `repaso3.js` — 30 preguntas sobre Node, Express, middlewares, ORM, SQLite y MVC
  - **Despliegue de Aplicaciones Web**: `testDos.js` — 30 preguntas sobre VPS, SSH, Nginx/Apache, Docker, Kubernetes y seguridad
  - **Digitalización Aplicada**: `testDos.js` — 30 preguntas sobre Industria 4.0/5.0, IoT, IA, Cloud Computing y Big Data
  - Todas las preguntas incluyen explicaciones detalladas

- **Estructura**:
  ```
  src/data/asignaturas/
  ├── despliegueDeAplicacionesWeb/
  │   ├── modulos/
  │   │   └── testDos.js              # nuevo
  │   └── index.js                    # actualizado
  ├── digitalizacion/
  │   ├── modulos/
  │   │   └── testDos.js              # nuevo
  │   └── index.js                    # actualizado
  ├── entornoCliente/
  │   ├── modulos/
  │   │   └── repaso3.js              # nuevo
  │   └── index.js                    # actualizado
  └── entornoServidor/
      ├── modulos/
      │   └── repaso3.js              # nuevo
      └── index.js                    # actualizado
  ```

---

### Corrección de opciones duplicadas (PR #148)

- **Problema corregido**:
  - Pregunta `16055` en `testDos.js`: opción `"work out"` duplicada → reemplazada por `"get in touch"`
  - Pregunta `10083` en `preguntasExamen1.js`: opción `"Administrar usuarios y grupos de IAM"` duplicada → reemplazada por `"Modificar grupos de seguridad y reglas de red en EC2"`

- **Archivos afectados**:
  ```
  src/data/asignaturas/
  ├── ingles/modulos/
  │   └── testDos.js                  # corregido
  └── moduloProfesionalOptativo2/modulos/
      └── preguntasExamen1.js         # corregido
  ```

---

## Validación

- **Nuevos módulos (PR #147)**:
  - Navegar a cada una de las 4 asignaturas y verificar que los nuevos módulos aparecen listados
  - Iniciar un quiz en cada módulo y confirmar que las 30 preguntas cargan correctamente
  - Verificar que las explicaciones se muestran tras responder cada pregunta
  - Comprobar que la validación de respuestas funciona correctamente

- **Corrección de duplicados (PR #148)**:
  - Verificar en `testDos.js` que las 4 opciones de la pregunta `16055` son distintas
  - Verificar en `preguntasExamen1.js` que las 4 opciones de la pregunta `10083` son distintas
  - Confirmar que `respuestaCorrecta` sigue apuntando a la opción válida en ambos casos

- **General**:
  - Ejecutar `npm run lint` y confirmar que no hay errores
  - Ejecutar `npm run test` y verificar que pasan
  - CI debe pasar lint, tests y build

---

## Notas

- No se han añadido nuevas dependencias externas.
- Versión actualizada de `2.1.1` a `2.1.2` en `package.json` y `package-lock.json`.
- Las correcciones de duplicados no alteran la lógica de validación de respuestas.