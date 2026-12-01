# Contrato: rutas, Server Actions y callback de auth

No hay API propia (Constitución IV). La interfaz pública son las páginas, las Server Actions que
invocan sus formularios y un único Route Handler para los enlaces de email.

## Rutas

| Ruta | Acceso | Contenido | AC/FR |
|------|--------|-----------|-------|
| `/` | todos | redirige a `/tareas` con sesión o a `/login` sin ella | — |
| `/registro` | sin sesión (con sesión → `/tareas`) | formulario email + contraseña + CAPTCHA | AC-1, AC-2, FR-008 |
| `/login` | sin sesión (con sesión → `/tareas`) | formulario email + contraseña + CAPTCHA; enlace a `/recuperar`; con `?error=enlace`, aviso y formulario «Reenviar enlace»; con `?motivo=sesion`, aviso «Tu sesión ha caducado. Vuelve a iniciar sesión.» | AC-1, AC-2, AC-4, FR-008 |
| `/recuperar` | sin sesión | formulario email + CAPTCHA | FR-008, FR-025 |
| `/restablecer` | solo con sesión de recuperación | formulario nueva contraseña | FR-026, FR-027 |
| `/tareas` | con sesión (sin ella → `/login`) | lista, crear, completar, borrar; cerrar sesión | AC-3 a AC-8, AC-11 |
| `/cuenta` | con sesión | borrar cuenta (contraseña + CAPTCHA + confirmación) | FR-028, FR-029 |
| `/auth/confirm` | Route Handler `GET` | `token_hash` + `type` (`email` \| `recovery`) → `verifyOtp` → redirección fija | AC-1, FR-026 |

`/auth/confirm` redirige solo a `/tareas` (`type=email`) o `/restablecer` (`type=recovery`);
con token inválido o caducado, a `/login?error=enlace` con el mensaje de la spec.

## Server Actions

Todas validan la entrada con Zod en servidor. Las de tareas y cuenta obtienen el usuario con
`requireUser()` (nunca de la petición; research R5). Todas devuelven `{ ok: true } | { ok: false, error: string }` con mensajes en español
sin detalles internos, y llaman a `revalidatePath` cuando cambian datos.

| Acción | Entrada | Respuestas posibles | AC/FR |
|--------|---------|---------------------|-------|
| `signUp` | `email`, `password` (≥ 12), `captchaToken` | siempre: "Si el email es válido, recibirás un enlace para confirmar la cuenta." (suelo de 1 s); error de validación si la contraseña es corta; mensaje de CAPTCHA | AC-1, AC-2, FR-005, FR-008 |
| `signIn` | `email`, `password`, `captchaToken` | ok → `/tareas`; "Email o contraseña incorrectos"; "No hemos podido verificar que eres una persona. Inténtalo de nuevo."; "Demasiados intentos. Inténtalo más tarde." (límite por IP de Supabase); "Confirma tu email antes de entrar" (solo con contraseña correcta) — suelo de 1 s | AC-1, AC-2, FR-005, FR-008 |
| `resendConfirmation` | `email`, `captchaToken` | siempre: "Si hay una cuenta pendiente de confirmar, recibirás un nuevo enlace." (suelo de 1 s), exista o no la cuenta y esté o no confirmada; mensaje de CAPTCHA | AC-1, AC-2, FR-008 |
| `signOut` | — | cierra solo la sesión de este dispositivo (`scope: 'local'`), borra cookies → `/login` | AC-4 |
| `requestPasswordReset` | `email`, `captchaToken` | siempre: "Si existe una cuenta, recibirás un enlace." (suelo de 1 s); mensaje de CAPTCHA | FR-025, FR-008 |
| `resetPassword` | `password` (≥ 12) | ok → cierra todas las sesiones → `/login` con aviso | FR-026, FR-027 |
| `createTask` | `title` | ok; "El título debe tener entre 1 y 200 caracteres"; "Has alcanzado el máximo de 500 tareas" | AC-5, AC-11 |
| `toggleTask` | `id` (uuid), `done` (boolean) | ok; "Tarea no encontrada" (también si es de otro usuario) | AC-7, AC-9 |
| `deleteTask` | `id` (uuid), confirmación explícita | ok; "Tarea no encontrada" (también si es de otro usuario) | AC-8, AC-9 |
| `deleteAccount` | `password`, `captchaToken`, confirmación explícita | ok → `/registro` con aviso; "Contraseña incorrecta"; mensaje de CAPTCHA | FR-028, FR-029 |

`captchaToken` es el campo oculto `cf-turnstile-response` que rellena el widget de Turnstile; Zod
exige que sea un texto no vacío y Supabase Auth lo verifica (research R7).

Sin cookie de sesión, el proxy redirige a `/login`. Con una sesión revocada o caducada, `requireUser()`
redirige a `/login?motivo=sesion` sin tocar datos (AC-4, AC-10).

Los enlaces de email (`emailRedirectTo`, `redirectTo`) se construyen con `siteUrl()` + `/auth/confirm`;
`siteUrl()` nunca lee cabeceras de la petición (research R10).

## Cabeceras en todas las respuestas

`Content-Security-Policy` (con nonce y `frame-src https://challenges.cloudflare.com`, ver research R13), `Strict-Transport-Security:
max-age=63072000; includeSubDomains; preload`, `X-Frame-Options: DENY`,
`X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`,
`Permissions-Policy: camera=(), microphone=(), geolocation=()`.
