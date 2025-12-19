## Versión 2.0.5 — 19-12-2025

### Resumen

Esta versión añade **4 módulos nuevos** con **116 preguntas** y actualiza **4 módulos existentes** para marcarlos como examen. Las asignaturas afectadas son MP02 - Fundamentos de AWS, Diseño de Interfaces Web, Entorno Cliente y Entorno Servidor.

---

### Cambios

#### Contenido educativo (PR #132, #133, #134)

- **Módulos añadidos:** 4
  - **MP02 - Fundamentos de AWS:** Preguntas de Examen 1
  - **Diseño de Interfaces:** Simulacro 1 (CSS3)
  - **Entorno Cliente:** Repaso 2 (JavaScript y React)
  - **Entorno Servidor:** Repaso 2 (Node.js y Express)

- **Módulos actualizados:** 4 (marcados como `esExamen: true`)
  - Entorno Cliente: Repaso 1, Repaso 2
  - Entorno Servidor: Repaso 1, Repaso 2

- **Preguntas añadidas:** 116
  - AWS Examen 1: 26
  - DI Simulacro 1: 30
  - EC Repaso 2: 30
  - ES Repaso 2: 30

- **Recursos:** 1 imagen (diagrama IAM en AWS Examen 1)

- **Temas cubiertos:**
  - **AWS Examen 1:** Migración a la nube, modelos SaaS/PaaS/IaaS, regiones y AZs, servicios core (EC2, S3, VPC), IAM, modelo de responsabilidad compartida, fundamentos IPv4.
  - **CSS3 Simulacro 1:** Selectores, especificidad, cascada, pseudoclases, pseudoelementos, metodología BEM, herencia, variables CSS, unidades, box model.
  - **EC Repaso 2:** JavaScript vanilla, eventos DOM, React con Vite, useState, useEffect, JSX, componentes controlados, servicios API.
  - **ES Repaso 2:** Node.js, Express, EJS, middlewares, cookies, sesiones, arquitectura cliente-servidor.

- **Estructura:** Los módulos siguen la convención de carpetas y numeración de IDs del proyecto.

- **Ejemplos de contenido:**
  - Modelos de servicio cloud (AWS Examen 1):
    - Pregunta: "¿Cuál es la principal diferencia entre los modelos SaaS, PaaS e IaaS?"  
      Correcta: El nivel de control y gestión que tiene el usuario sobre la infraestructura y el software  
      Explicación: IaaS ofrece máximo control, PaaS nivel medio, y SaaS mínimo control.
  - React hooks (EC Repaso 2):
    - Pregunta: "¿Qué hace useState en React?"  
      Correcta: Permite crear estado reactivo  
      Explicación: useState es un hook que permite crear estado reactivo en componentes funcionales.
  - Middleware (ES Repaso 2):
    - Pregunta: "¿Qué es un middleware en Express?"  
      Correcta: Una función que se ejecuta entre petición y respuesta  
      Explicación: Un middleware tiene acceso a req, res y next, y puede procesar la petición antes de enviar la respuesta.

---

### Cómo validar rápido

- **AWS Examen 1:** Navegar a MP02 y verificar el examen con sus 26 preguntas y la imagen del diagrama IAM.
- **CSS3 Simulacro 1:** Navegar a Diseño de Interfaces y verificar el simulacro con sus 30 preguntas.
- **Repasos EC y ES:** Navegar a ambas asignaturas y verificar que los 4 repasos aparecen con indicador de examen.
- **CI:** Debe pasar lint, tests y build.

---

### Notas

- No se han añadido nuevas dependencias externas.
- La estructura de archivos y convenciones se mantienen según el estándar del proyecto.
- La imagen del diagrama IAM se encuentra en `/public/images/examen1/pregunta26.png`.
- Todos los módulos de repaso ahora están marcados como `esExamen: true`.

---

### Enlaces útiles

- PRs destacados: [[#132](https://github.com/kubaliski/quiz_app/pull/132)](https://github.com/kubaliski/quiz_app/pull/132), [[#133](https://github.com/kubaliski/quiz_app/pull/133)](https://github.com/kubaliski/quiz_app/pull/133), [[#135](https://github.com/kubaliski/quiz_app/pull/135)](https://github.com/kubaliski/quiz_app/pull/135)