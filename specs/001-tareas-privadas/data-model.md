# Modelo de datos: TaskVault 001

## auth.users (gestionada por Supabase Auth)

No se modifica. Aporta `id`, `email` (único), `email_confirmed_at` y la contraseña cifrada.
El estado "pendiente de confirmación" (AC-1) es `email_confirmed_at is null`.
`auth.sessions` guarda una fila por sesión; la usa `private.session_is_active()` (research R5).

## public.tasks

| Columna | Tipo | Nulo | Defecto | Reglas |
|---------|------|------|---------|--------|
| `id` | `uuid` | no | `gen_random_uuid()` | PK |
| `user_id` | `uuid` | no | `auth.uid()` | FK `auth.users(id)` `on delete cascade`; el cliente no puede escribirla |
| `title` | `text` | no | — | CHECK `char_length(title) between 1 and 200`, sin espacio en blanco al principio ni al final (`!~ '^\s'`, `!~ '\s$'`) — AC-5 |
| `done` | `boolean` | no | `false` | AC-7 |
| `completed_at` | `timestamptz` | sí | `null` | CHECK `done = (completed_at is not null)`; la fija un trigger — FR-031 |
| `created_at` | `timestamptz` | no | `now()` | |
| `updated_at` | `timestamptz` | no | `now()` | la actualiza un trigger |

**Índices**: PK en `id`; `tasks_user_id_idx` en `(user_id)` (políticas RLS, FK, recuento del
límite). Con un máximo de 500 filas por usuario no se necesita índice de ordenación.

**Orden de lectura (AC-6)**: `order by done asc, completed_at desc nulls first, created_at desc`.

### Triggers (funciones con `search_path = ''`)

1. `tasks_enforce_limit` — `before insert`: toma `pg_advisory_xact_lock` sobre el `user_id`,
   cuenta las tareas del usuario y lanza un error con código propio si ya hay 500 (AC-11).
   El bloqueo serializa inserciones simultáneas del mismo usuario.
2. `tasks_set_timestamps` — `before update`: `updated_at = now()`; si `done` cambia a `true`,
   `completed_at = now()`; si cambia a `false`, `completed_at = null` (FR-031).

### Permisos y RLS (AC-9, AC-10)

- RLS `enable` + `force`.
- `revoke all on public.tasks from anon, authenticated, public`.
- `authenticated`: `select (id, title, done, completed_at, created_at)`, `insert (title)`,
  `update (done)`, `delete`. `anon`: nada.
- Políticas para `authenticated` (todas con `(select auth.uid()) = user_id and
  (select private.session_is_active())`): `select` (using), `insert` (with check), `update`
  (using + with check), `delete` (using).

## private.login_failures (FR-008)

| Columna | Tipo | Reglas |
|---------|------|--------|
| `email_hash` | `bytea` | SHA-256 de `lower(trim(email))`; nunca el email en claro |
| `failed_at` | `timestamptz` | defecto `now()` |

Índice en `(email_hash, failed_at)`. El esquema `private` no está expuesto por la Data API y no
tiene permisos para `anon`/`authenticated`; solo lo tocan las funciones `security definer`.
RLS `enable` + `force` sin políticas (denegar por defecto, Constitución II).
Las filas de más de 15 minutos se purgan al registrar cada fallo.

## Transiciones de estado

```text
Usuario:  (registro) → pendiente ──(enlace de confirmación)──► activo ──(borrar cuenta)──► eliminado
Tarea:    (crear) → pendiente ◄──(marcar / desmarcar)──► completada ──(borrar)──► eliminada
Sesión:   (login) → activa ──(cerrar sesión | 7 días inactiva | 30 días | recuperar contraseña | borrar cuenta)──► revocada
```

Una tarea eliminada no se puede recuperar (AC-8). Al eliminar un usuario se eliminan en cascada
sus tareas y sesiones (FR-029).
