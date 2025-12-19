## Versión 2.0.5 — 19-12-2025

### Resumen

Esta versión añade **2 módulos de examen** con **56 preguntas** nuevas para las asignaturas MP02 - Fundamentos de AWS y Diseño de Interfaces Web. Ambos módulos están marcados como examen (`esExamen: true`) y están diseñados como material de práctica para evaluaciones.

---

### Cambios

#### Contenido educativo (PR #132, #133)

- **Módulos añadidos:** 2
  - **MP02 - Fundamentos de AWS:** Preguntas de Examen 1
  - **Diseño de Interfaces:** Simulacro 1 (CSS3)

- **Preguntas añadidas:** 56
  - AWS Examen 1: 26
  - DI Simulacro 1: 30

- **Recursos:** 1 imagen (diagrama IAM en AWS Examen 1)

- **Temas cubiertos:**
  - **AWS Examen 1:** Migración a la nube, modelos SaaS/PaaS/IaaS, regiones y AZs, servicios core (EC2, S3, VPC), IAM, modelo de responsabilidad compartida, fundamentos IPv4.
  - **CSS3 Simulacro 1:** Selectores, especificidad, cascada, pseudoclases, pseudoelementos, metodología BEM, herencia, variables CSS, unidades, box model.

- **Estructura:** Los módulos siguen la convención de carpetas y numeración de IDs del proyecto.

- **Ejemplos de contenido:**
  - Modelos de servicio cloud (AWS Examen 1):
    - Pregunta: "¿Cuál es la principal diferencia entre los modelos SaaS, PaaS e IaaS?"  
      Correcta: El nivel de control y gestión que tiene el usuario sobre la infraestructura y el software  
      Explicación: IaaS ofrece máximo control, PaaS nivel medio, y SaaS mínimo control.
  - Metodología BEM (CSS3 Simulacro 1):
    - Pregunta: "¿Qué símbolo identifica un modificador en BEM?"  
      Opciones: __, :, ++, --  
      Correcta: --  
      Explicación: En BEM, los modificadores se identifican con doble guión (--), por ejemplo: bloque--modificador.

---

### Cómo validar rápido

- **AWS Examen 1:** Navegar a MP02 y verificar el examen con sus 26 preguntas y la imagen del diagrama IAM.
- **CSS3 Simulacro 1:** Navegar a Diseño de Interfaces y verificar el simulacro con sus 30 preguntas.
- **Exámenes:** Confirmar que ambos módulos muestran el indicador de examen activo.
- **CI:** Debe pasar lint, tests y build.

---

### Notas

- No se han añadido nuevas dependencias externas.
- La estructura de archivos y convenciones se mantienen según el estándar del proyecto.
- La imagen del diagrama IAM se encuentra en `/public/images/examen1/pregunta26.png`.

---

### Enlaces útiles

- PRs destacados: [[#132](https://github.com/kubaliski/quiz_app/pull/132)](https://github.com/kubaliski/quiz_app/pull/132), [[#133](https://github.com/kubaliski/quiz_app/pull/133)](https://github.com/kubaliski/quiz_app/pull/133)