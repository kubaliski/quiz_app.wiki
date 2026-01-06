## Versión 2.1.1 — 06-01-2026

### Resumen
Hotfix que unifica el botón de favoritos y evita el fallo de contexto (`useQuizContext`) en la revisión de resultados. Se elimina el duplicado de `FavoriteButton`, se mantiene el estilo compacto y se sincroniza el estado tanto dentro como fuera de `QuizProvider`. Sin nuevas dependencias.

---

### Cambios
- Unificación de `FavoriteButton`: ahora es único, seguro sin `QuizProvider` y reacciona a `favoritesToggled`.
- Eliminado el botón duplicado en `quiz/favorites`; se reexporta el botón compartido desde `components/quiz`.
- `QuestionCard` y `QuestionReview` apuntan al botón compartido; ajustes lint (`shrink-0`).
- Se conserva el estilo previo (círculo compacto, icono 85%, hover/active, compatibilidad iOS).

---

### Cómo validar rápido
- En Resultados: abrir revisión y pulsar el botón de favorito; no debe aparecer el error de contexto y el estado debe reflejarse.
- En un quiz normal: alternar favorito (atajo `0` o clic) y verificar que el icono reacciona y persiste.
- Lint/build rápido: `npm run lint`, `npm run build` (o `npm run test` si aplica).

---

### Notas
- Sin nuevas dependencias.
- Cambios centrados en favoritos; resto del flujo de quiz no tocado.