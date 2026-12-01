# Contrato: rutas, Server Actions y callback de auth

No hay API propia (Constitución IV). La interfaz pública son las páginas, las Server Actions que
invocan sus formularios y un único Route Handler para los enlaces de email.

## Rutas

| Ruta | Acceso | Contenido | AC/FR |
|------|--------|-----------|-------|
| `/` | todos | redirige a `/tareas` con sesión o a `/login` sin ella | — |
| `/registro` | sin sesión (con sesión → `/tareas`) | formulario email + contraseña | AC-1, AC-2 |
| `/login` | sin sesión (con sesión → `/tareas`) | formulario email + contraseña; enlace a `/recuperar` | AC-2, FR-008 |
| `/recuperar` | sin sesión | formulario email | FR-025 |
| `/restablecer` | solo con sesión de recuperación | formulario nueva contraseña | FR-026, FR-027 |
| `/tareas` | con sesión (sin ella → `/login`) | lista, crear, completar, borrar; cerrar sesión | AC-3 a AC-8, AC-11 |
| `/cuenta` | con sesión | borrar cuenta (contraseña + confirmación) | FR-028, FR-029 |
| `/auth/confirm` | Route Handler `GET` | `token_hash` + `type` (`email` \| `recovery`) → `verifyOtp` → redirección fija | AC-1, FR-026 |

`/auth/confirm` redirige solo a `/tareas` (`type=email`) o `/restablecer` (`type=recovery`);
con token inválido o caducado, a `/login?error=enlace` con el mensaje de la spec.

## Server Actions

Todas: validan la entrada con Zod en servidor, obtienen el usuario de la sesión (nunca de la
petición), devuelven `{ ok: true } | { ok: false, error: string }` con mensajes en español
sin detalles internos, y llaman a `revalidatePath` cuando cambian datos.

| Acción | Entrada | Respuestas posibles | AC/FR |
|--------|---------|---------------------|-------|
| `signUp` | `email`, `password` (≥ 12) | siempre: "Si el email es válido, recibirás un enlace para confirmar la cuenta." (suelo de 1 s); error de validación si la contraseña es corta | AC-1, AC-2, FR-005 |
| `signIn` | `email`, `password` | ok → `/tareas`; "Email o contraseña incorrectos"; "Demasiados intentos. Inténtalo más tarde"; "Confirma tu email antes de entrar" (solo con contraseña correcta) — suelo de 1 s | AC-1, AC-2, FR-005, FR-008 |
| `signOut` | — | cierra la sesión local, borra cookies → `/login` | AC-4 |
| `requestPasswordReset` | `email` | siempre: "Si existe una cuenta, recibirás un enlace." (suelo de 1 s) | FR-025 |
| `resetPassword` | `password` (≥ 12) | ok → cierra todas las sesiones → `/login` con aviso | FR-026, FR-027 |
| `createTask` | `title` | ok; "El título debe tener entre 1 y 200 caracteres"; "Has alcanzado el máximo de 500 tareas" | AC-5, AC-11 |
| `toggleTask` | `id` (uuid), `done` (boolean) | ok; "Tarea no encontrada" (también si es de otro usuario) | AC-7, AC-9 |
| `deleteTask` | `id` (uuid), confirmación explícita | ok; "Tarea no encontrada" (también si es de otro usuario) | AC-8, AC-9 |
| `deleteAccount` | `password`, confirmación explícita | ok → `/registro` con aviso; "Contraseña incorrecta" (cuenta como fallo de FR-008) | FR-028, FR-029 |

Sin sesión válida, toda acción de tareas o de cuenta devuelve redirección a `/login` sin tocar
datos (AC-10).

## Cabeceras en todas las respuestas

`Content-Security-Policy` (con nonce, ver research R13), `Strict-Transport-Security:
max-age=63072000; includeSubDomains; preload`, `X-Frame-Options: DENY`,
`X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`,
`Permissions-Policy: camera=(), microphone=(), geolocation=()`.
