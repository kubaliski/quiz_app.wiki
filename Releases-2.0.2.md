# Versión 2.0.2 — 01-11-2025

## Resumen
Alinea la app con el formato de examen (30 preguntas), introduce CI básica en GitHub Actions, reorganiza documentación y scripts, corrige post-build de Netlify y aplica varios ajustes de UI/UX.

## Cambios

### Producto (PRs: #115, #121, #123)
- Examen y “Todos los módulos”: 30 preguntas por defecto.
- Favoritos: límite actualizado a 30 para tests aleatorios con tus favoritos.
- Nueva puntuación dinámica sobre 10:
  - Correcta = `10/T`, Incorrecta = `−(10/T)/3`.
  - Para `T=30`: Nota = `(A − F/3)/3`; se limita a mínimo 0; `notaSobre10` redondeada al entero más cercano; `puntosTotales` con decimales.
  - Se muestra correctamente en la página de resultados.
- Textos/botones actualizados y tests ajustados.

### Contenido educativo (PR #122)
- 8 módulos nuevos en 8 asignaturas de 2º año (95 preguntas en total):
  - Digitalización (U5): El valor del dato – Gestión, análisis y ciberseguridad.
  - Diseño de Interfaces (U4): Diseño visual y prototipado con Figma.
  - Entorno Servidor (U4): POO, JSON y Bases de Datos.
  - Entorno Cliente (U4): DOM avanzado y programación intermedia.
  - Módulo Profesional Optativo II (U4): Redes en la nube.
  - Despliegue de Aplicaciones Web (U4): Servicios de Red para el Despliegue.
  - Itinerario Para la Empleabilidad II (U5): Construcción de proyectos emprendedores innovadores.
  - Sostenibilidad (U5): Equidad y bienestar social.

### Infra/CI (PR #116)
- Workflow `pr.ci.yml` sin secretos: lint, tests, build y verificación de `version.json`.
- En push a `main`: verificación de `https://kubaquizapp.netlify.app/version.json` con `scripts/verify-version.js` y creación de git tag con la versión de `package.json` (debe coincidir con la de la rama).
- Node 20, caché npm y concurrency por ref.
- Puerto de desarrollo por defecto actualizado a `5174` para evitar colisiones en `localStorage`.
- Guía de ramas en CONTRIBUTING: PRs normales → `release/x.y.z`; hotfix → `main`.

### Limpieza del repo (PR #119)
- Documentación bajo `docs/` (p. ej., TESTING.md, adding-content.md).
- Scripts bajo `scripts/` (generate-version.js, verify-version.js, netlify-postbuild.js).
- Actualización de referencias en `package.json` y workflows; ajustes menores en README.md, CONTRIBUTING.md, .gitignore, eslint.config.js.

### Configuración Netlify (PR #120)
- Arreglo en `netlify.toml` apuntando a la nueva ubicación del script de post-build.

### UI/UX (PR #124)
- Arreglo de color al hacer hover en modo claro del contenedor de "Primer/Segundo" año.

## Cómo validar rápido
- CI: pasa lint, tests y build y genera `version.json`.
- UI:
  - Examen/Todos los módulos: se cargan 30 preguntas y la UI lo indica.
  - Favoritos: se cargan 30 y la UI lo indica.
- Puntuación (T=30): ejemplo `A=15`, `F=6` → Nota ≈ 4.33; porcentaje ≈ 43%; nunca < 0.

## Notas
- Sin nuevas dependencias ni cambios estructurales.
- Revisar posibles expectativas externas de “40 por defecto” fuera de Favoritos.
- Enlaces internos actualizados a `docs/`; ajustar referencias externas si apuntaban a rutas antiguas.

## Enlaces útiles
- PRs destacados: #115, #116, #119, #120, #121, #122, #123, #124