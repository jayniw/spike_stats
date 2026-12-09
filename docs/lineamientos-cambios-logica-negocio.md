# Lineamientos para cambios de lógica de negocio

Política del repo para que cualquier persona —o cualquier máquina— pueda leer
un cambio después y saber **qué se hizo, por qué, y que todo quedó verde**.
Aplica a commits, tareas y al pipeline de entrega (push a `develop` → Vercel).

## Alcance

- **Lógica de negocio**: reglas de dominio y flujos core — marcador y sets,
  estados del partido, estadísticas, permisos/RLS, autenticación, y toda
  ruta de usuario que muta datos.
- Cambios de solo documentación/configuración cumplen las secciones 1 y 5
  (commit legible y verificación declarada), sin suite E2E obligatoria.

## 1. Commit legible (humano y máquina)

- Formato Conventional Commits: `tipo(scope): resumen imperativo` (≤72
  caracteres en el asunto). Tipos: `fix`, `feat`, `refactor`, `test`,
  `docs`, `chore`, `ci`.
- El **cuerpo es obligatorio** y responde, en este orden:
  - **Qué** cambió (piezas concretas, archivos o símbolos si aplica).
  - **Por qué** (el problema, la causa raíz, la decisión tomada).
  - **Verificación** (sección 3).
- Un commit = una unidad revisable y revertible. Si el cambio supera
  ~400 líneas netas, se parte en commits por unidad de comportamiento.
- Prohibido: secretos en mensajes o diffs, mensajes del tipo "fix stuff",
  y mezclar refactor con cambio de comportamiento sin declararlo.

## 2. Puertas verdes antes del push

Ningún cambio de lógica de negocio se pushea con alguna puerta en rojo:

1. `pnpm exec tsc --noEmit` → exit 0.
2. Lint del proyecto sin errores nuevos en lo tocado.
3. Tests existentes en verde; tests nuevos junto al comportamiento que
   agregan, no en un commit separado posterior.
4. Smoke del flujo afectado: hasta que exista la suite E2E permanente
   (ver `odd/tasks/e2e-smoke-testing.md`), corrida manual documentada con
   Playwright contra el flujo tocado (camino feliz **y** camino de error
   cuando el cambio toca fallos/reintentos).
5. Sin regresiones detectadas en comportamientos vecinos que compartan
   el código modificado (hooks, parsers, helpers compartidos).

## 3. Evidencia declarada en el mensaje del commit

La sección **Verificación** del cuerpo registra comandos exactos y
resultados observados (exit codes, conteos, textos clave). Reglas:

- Lo no verificado se declara tal cual: `NOT VERIFIED: <qué> (<motivo>)`.
  **Prohibido dar por verde lo que no se probó.**
- "Funciona" sin evidencia no cuenta: vale corrida de tests, salida de
  typecheck, evidencia E2E (texto/conteos de red) o revisión independiente
  identificada como tal.
- Si el cambio lleva `Risk: item N` (1 datos · 2 seguridad · 3 contratos ·
  4 concurrencia · 5 entrega/entorno · 6 sin test que detecte regresión),
  un ítem de riesgo alto exige verificación independiente además de la del
  autor. Sin riesgo: `Risk: none`.

## 4. Sin éxito falso (lección del bug de cierre de partido)

- Un error de query/red **nunca** se disfraza de "no encontrado", lista
  vacía o estado exitoso. Error ≠ vacío ≠ ausencia: cada uno tiene su rama
  visible (mensaje + reintentar para errores).
- Los fallos parciales (sync, complete, permisos) dejan el sistema en un
  estado recuperable y visible; nada de bloqueos silenciosos.
- Toda query nueva o modificada declara en el commit cómo se comporta ante
  0 filas, error de red y error de permisos.

## 5. Trazabilidad

- Trabajo grande, multi-sesión o diferido: ficha en
  `odd/tasks/<feature>.md` (Specs `S#` con el pedido textual, Tasks `T#`,
  Log `L#`). Al cerrar cada tarea, el hash del commit que la cubre se
  anota en la ficha.
- El push a `develop` requiere OK explícito del dueño (dispara el deploy
  en Vercel). Ninguna puerta verde automática reemplaza esa decisión.

## 6. Mejora del CI/CD asociada

Estos lineamientos son la mitad "manual" de la confiabilidad; la otra
mitad es automatizarlos: la suite E2E/smoke del diferido urgente
(`odd/tasks/e2e-smoke-testing.md`, T1–T5) convierte la puerta 4 en un
chequeo ejecutable por entrega. Hasta que exista, rige la corrida
documentada de la sección 2.
