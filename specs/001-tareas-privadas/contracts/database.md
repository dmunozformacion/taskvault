# Contrato: base de datos (lo que puede hacer un cliente con la clave publishable)

Este es el contrato que defiende la privacidad: cualquier cliente con la URL y la clave
publishable de Supabase (no solo la app) se topa con estas reglas. Los tests pgTAP verifican
cada fila de esta tabla.

| Rol | Objeto | Operación | Resultado esperado | AC |
|-----|--------|-----------|--------------------|----|
| `anon` | `public.tasks` | select / insert / update / delete | error de permisos, 0 filas | AC-10 |
| `authenticated` (A) | tareas de A | select | solo filas con `user_id = A` | AC-9 |
| `authenticated` (A) | tareas de B | select / update / delete | 0 filas afectadas, sin error distinguible de "no existe" | AC-9 |
| `authenticated` (A) | `insert` con `user_id = B` | insert | error de permisos (columna sin grant) | AC-9 |
| `authenticated` (A) | `update` de `title`, `user_id`, `completed_at`, `created_at` | update | error de permisos (columna sin grant) | AC-9 |
| `authenticated` (A) con sesión revocada | `public.tasks` | cualquiera | 0 filas | AC-4 |
| `authenticated` (A) | insert con título vacío, solo espacios, con espacio en un extremo o de 201 caracteres | insert | violación de CHECK | AC-5 |
| `authenticated` (A) con 500 tareas | insert (también 2 a la vez con 499) | insert | error de límite; nunca más de 500 filas | AC-11 |
| `authenticated` (A) con `amr` password < 5 min | `public.delete_own_account()` | execute | borra A, sus tareas y sesiones | FR-028, FR-029 |
| `authenticated` (A) sin `amr` reciente | `public.delete_own_account()` | execute | error, no borra nada | FR-028 |
| `anon` | `public.delete_own_account()` | execute | error de permisos | AC-10 |
| `anon`, `authenticated` | esquema `private` | cualquiera | inaccesible | — |

## Errores de negocio

- Límite de tareas: `raise exception using errcode = 'P0001', message = 'task_limit_reached'`.
- Contraseña no reciente al borrar cuenta: `errcode = '42501'`, `message = 'reauth_required'`.

La app traduce estos códigos a mensajes en español y nunca muestra el texto original (FR-020).

## Supabase Auth con la clave publishable (FR-008)

| Llamada directa | Sin `captcha_token` válido | AC / FR |
|-----------------|----------------------------|---------|
| `POST /auth/v1/token?grant_type=password` | rechazada aunque las credenciales sean correctas; misma respuesta exista o no el email | FR-008, AC-2 |
| `POST /auth/v1/signup` | rechazada; misma respuesta exista o no el email | FR-008, AC-2 |
| `POST /auth/v1/recover` | rechazada; misma respuesta exista o no el email | FR-008, FR-025 |
