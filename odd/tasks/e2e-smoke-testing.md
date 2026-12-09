# Testing E2E / smoke por entrega

Trabajo diferido — priorizado como URGENTE dentro de lo diferido. Objetivo: garantizar el funcionamiento en cada entrega y en cada flujo de implementación con una suite smoke reproducible, no con corridas manuales ad-hoc.

## Specs
- S1: "todo esto de test e2e smoke, etc, para garantizar el funcionamniento en cada entrega y por flujos de implemntacion, creo que es lo mas urgente"

## Tasks
- T1 (S1, design): elegir runner durable — Playwright Test (`playwright.config` + specs versionadas) como base, reutilizando lo aprendido con Playwright MCP; definir qué corre local vs. CI.
- T2 (S1, fixtures): estrategia de datos de prueba — usuario dev dedicado con organización EXCLUSIVA de pruebas dentro de la misma base (aislamiento por RLS `current_org()`), membresía + claim `app_metadata.org_id` (requisito RLS descubierto en el E2E del cierre), equipos/partido TEST semillados por SQL o API, limpieza posterior. Instancia Supabase separada para staging: diferir hasta que existan previews/entornos que la justifiquen (costo operativo de doble migración/env > costo de licencia).
- T3 (S1, implement): suite smoke mínima — login, crear/iniciar partido, cerrar set y finalizar partido (camino feliz), rama de error vs. not-found genuino, y fault-injection del reset del latch (aborto de PATCH + reintento automático).
- T4 (S1, implement): integración al flujo de entrega — script `pnpm test:e2e` y/o hook pre-push/CI, con reporte de fallos (screenshot/trace) legible.
- T5 (S1, verify): corrida completa desde cero (PC limpia: `pnpm install`, env desde `env.example`, fixtures) en verde, y corrida en rojo inducido detectada como fallo.

## Log
- L1: "dos cosas, hay que hacer commit para la solucion del problema y dos, hay que colocar en deferred work, todo esto de test e2e smoke, etc, para garantizar el funcionamniento en cada entrega y por flujos de implemntacion, creo que es lo mas urgente"
- L2: Origen — el fix del cierre de partido se verificó con E2E manual vía Playwright MCP (camino feliz + fault injection) y dos verificaciones independientes, pero no queda suite permanente: cada entrega futura repetiría el esfuerzo a mano. El repo hoy no tiene ningún test automatizado.
- L3: Requisitos ya descubiertos que la suite debe encapsular: (a) el usuario de prueba necesita fila en `organization_members` **y** claim `app_metadata.org_id` en el JWT (RLS `current_org()`), si no la app no devuelve equipos ni partidos; (b) el alta de equipos/partidos no tiene UI completa, hoy se siembra por SQL; (c) el reset del latch ante error debe probarse con aborto de red, no solo con el camino feliz.
- L4: Decisión de aislamiento (misma base, org TEST) — el usuario dueño opera producción con su organización existente (Olympic); el usuario de prueba queda solo en la org TEST, sin membresía en producción: doble aislamiento (no ve prod, y no puede mutar prod por accidente). La org TEST se crea por SQL y el claim `app_metadata.org_id` apunta a ella.
- L5: Política establecida en `docs/lineamientos-cambios-logica-negocio.md` (+ sección obligatoria en `AGENTS.md`): todo cambio de lógica de negocio exige commit legible (qué/por qué/verificación), puertas verdes antes del push y cero éxito falso. Esta suite E2E es la automatización de la puerta de smoke de esa política; hasta que exista, rige la corrida E2E documentada en el mensaje del commit.
