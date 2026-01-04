## Versión 2.1.0 — 04-01-2026

### Resumen
Mejoras de accesibilidad con atajos de teclado, reorganización del repositorio y nuevo módulo de preguntas para MPO2 (Examen 2). Sin nuevas dependencias.

---

### Cambios

#### Atajos de teclado (PR #136)
- Teclas `1`–`9` para seleccionar respuesta; `0` para alternar favorito con toast.
- Nuevo hook `useAnswerShortcuts.js`; notificación de favoritos por contexto (sin event-bus DOM).
- Nueva acción `FAVORITE_TOGGLED`; icono de favorito reactivo.

#### Organización y lint (PR #137)
- Políticas movidas a .github; configs a config (eslint, vitest, jest).
- Scripts actualizados a las nuevas rutas.
- Ajustes ESLint: `varsIgnorePattern`, dependencias de efectos, limpieza de imports.

#### Nuevo módulo MPO2 (PR #139)
- Módulo “Preguntas de Examen 2” (id 1006) con 15 preguntas (IDs 10087–10101).
- Temas: VPC, redes, AZ/HA, IAM/responsabilidad compartida, servicios gestionados.
- Archivo: preguntasExamen2.js.

---

### Cómo validar rápido
- Atajos: en un quiz, `1`–`n` seleccionan opción, `0` alterna favorito con toast; no interfiere con inputs; probar numpad.
- Lint/tests: `npm run lint`, `npm run test`; `npm run dev` arranca sin fallos.
- Módulo nuevo: importar en el índice MPO2, verificar listado y render de las 15 preguntas con explicación.

---

### Notas
- Sin nuevas dependencias.
- netlify.toml, tailwind.config.js, vite.config.js siguen en raíz por compatibilidad.
- Atajos enfocados en desktop; contexto sustituye al patrón event-bus previo.