# Admin asigna organización a usuario nuevo

Feature diferida (deferred work). No implementada todavía; registrar y diseñar antes de escribir código.

## Specs
- S1: "un usuario admin deberia poder asignar una organizacion a un usuario nuevo"

## Tasks
- T1 (S1, explore): mapear flujos actuales de organización/membresías — `hooks/useOrganization.ts`, `app/actions/organization.ts`, página `/no-organization`, roles `owner`/`admin`/`coach`, policies RLS de `organization_members`.
- T2 (S1, design): definir flujo de asignación — búsqueda del usuario por email (server action con service_role vía Auth Admin API vs. tabla puente), permiso requerido (owner/admin), asignación directa vs. invitación, UI (sección Miembros).
- T3 (S1, implement): implementar server action + UI + verificación de permisos/RLS, con tests del camino feliz y del rechazo a no-admin.
- T4 (S1, verify): E2E — admin crea/agrega un usuario nuevo y este entra directo a la app sin pasar por SQL manual ni por `/no-organization`.

## Log
- L1: "aqui ya tenemos un deferred work, un usuario admin deberia poder asignar una organizacion a un usuairo nuevo"
- L2: Contexto de origen — un usuario de prueba recién creado en Supabase Auth quedó trabado en `/no-organization` por no tener fila en `organization_members`; hubo que recurrir a SQL manual en el dashboard. Esa fricción es exactamente lo que esta feature elimina.
- L3: Requisito descubierto en el E2E del cierre de partido — asignar la fila en `organization_members` NO basta: las policies RLS usan `current_org()` = claim `app_metadata.org_id` del JWT (migración `20260913000003_fix_current_org_function.sql`). La asignación completa debe además setear `raw_app_meta_data.org_id` del usuario (o un mecanismo equivalente en el login), porque sin el claim RLS no devuelve equipos ni partidos aunque la membresía exista.
