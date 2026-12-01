---

description: "Lista de tareas de la feature 001: TaskVault — lista de tareas personal y privada"
---

# Tasks: TaskVault — lista de tareas personal y privada

**Input**: Documentos de diseño en `/specs/001-tareas-privadas/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: obligatorios por la constitución (I y III). Cada test va **antes** de la
implementación que lo hace pasar, debe verse **en rojo** primero y cita su `AC-x`/`FR-xxx` en el
nombre o la descripción.

**Organization**: por historias de la spec. Etiquetas: **[US1] = HU-1 Acceso**,
**[US2] = HU-2 Gestionar tareas**, **[US3] = HU-3 Privacidad**.

## Format: `[ID] [P?] [Story] Descripción`

- **[P]**: se puede hacer en paralelo (ficheros distintos, sin dependencias pendientes)
- **[Story]**: historia a la que pertenece (US1, US2, US3)
- Los campos con restricciones se citan como `data-model.md` → `Entidad.campo`; la definición canónica está allí

## Path Conventions

Proyecto único (plan.md → Project Structure): `src/`, `supabase/`, `tests/` en la raíz.

---

## Phase 1: Setup — base del proyecto y cabeceras de seguridad

**Purpose**: proyecto inicializado, entorno documentado y cabeceras de seguridad en todas las respuestas.

- [ ] T001 Inicializar Next.js (última estable, versión exacta fijada; research R1) con pnpm, App Router, `src/`, TypeScript `strict: true` y ESLint; eliminar el contenido de ejemplo; resultado en `package.json`, `tsconfig.json`, `eslint.config.mjs`
- [ ] T002 Añadir las dependencias de la tabla "Dependencias" de plan.md con versiones exactas y los scripts `typecheck`, `lint`, `test`, `test:e2e`, `test:db` en `package.json`
- [ ] T003 [P] Crear `.env.example` con `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` y `NEXT_PUBLIC_SITE_URL` vacíos (la clave publishable sin prefijo `NEXT_PUBLIC_`: el navegador nunca habla con Supabase) y comprobar que `.gitignore` excluye `.env*.local` y `supabase/.env`
- [ ] T004 [P] Ejecutar `supabase init` y configurar `supabase/config.toml`: `site_url = "http://localhost:3000"` y `additional_redirect_urls = ["http://localhost:3000/**"]`, confirmación de email obligatoria, contraseña mínima de 12, `otp_expiry = 3600`, `[auth.sessions]` con `inactivity_timeout = "168h"` y `timebox = "720h"` para que local y producción coincidan, rutas de plantillas y límites de Auth (research R6, R8, R10) — AC-1, FR-026, FR-030
- [ ] T005 [P] Crear las plantillas `supabase/templates/confirmation.html` y `supabase/templates/recovery.html` con enlace a `{{ .RedirectTo }}?token_hash={{ .TokenHash }}&type=email|recovery`, donde `RedirectTo` es `<url del sitio>/auth/confirm` (research R10: no se usa `{{ .SiteURL }}` porque en staging hay una URL por rama) — AC-1, FR-025
- [ ] T006 [P] Configurar `vitest.config.ts` (incluye `tests/unit` y `tests/integration`) y `playwright.config.ts` (proyectos móvil 320 px y escritorio; `webServer` con `pnpm build && pnpm start`; `globalSetup` que usará los helpers de T021)
- [ ] T007 [P] Crear `vercel.json` con `"regions": ["fra1"]` (research R16) — FR-024
- [ ] T008 Escribir el test E2E de cabeceras en `tests/e2e/headers.spec.ts`: CSP con nonce distinto por petición, `frame-ancestors 'none'`, `connect-src 'self'`, `frame-src https://challenges.cloudflare.com` como único origen externo, HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options`, `Referrer-Policy` y `Permissions-Policy` en `/login`, en una 404, en la redirección de `/auth/confirm` con parámetros inválidos y en la respuesta de una Server Action (contracts/ui-and-actions.md → Cabeceras) — FR-023, Constitución II. Debe fallar
- [ ] T009 [P] Añadir las cabeceras estáticas y `poweredByHeader: false` en `next.config.ts` (research R13) — FR-023
- [ ] T010 [P] Crear `src/proxy.ts` que genera el nonce y la `Content-Security-Policy` por petición, con `frame-src https://challenges.cloudflare.com` para Turnstile (research R13); T008 pasa a verde
- [ ] T011 [P] Crear `src/app/layout.tsx` (`lang="es"`, enlace "saltar al contenido", nonce aplicado) y `src/app/globals.css` (fuente del sistema, foco visible, contraste AA, sin scroll horizontal a 320 px) — FR-021, FR-022

**Checkpoint**: `pnpm build` funciona y T008 está en verde.

---

## Phase 2: Foundational — base de datos y RLS

**Purpose**: tabla de tareas blindada por la base de datos y utilidades comunes. Los tests pgTAP van antes de las migraciones (Constitución III).

**⚠️ CRITICAL**: ninguna historia empieza hasta cerrar esta fase.

- [ ] T012 [P] Test pgTAP del esquema en `supabase/tests/tasks_schema.test.sql`: columnas, defectos y CHECK de `data-model.md` → `tasks.title`, `tasks.done`, `tasks.completed_at`, `tasks.user_id`; trigger de `tasks.completed_at` y `tasks.updated_at`; RLS `enable` + `force`; grants por columna de contracts/database.md; el CHECK de `tasks.title` rechaza títulos que empiezan o terminan con U+0085 o U+00A0 — AC-5, AC-7, FR-031. Debe fallar
- [ ] T013 [P] Test pgTAP de RLS en `supabase/tests/tasks_rls.test.sql`: usuarios A y B con fila en `auth.sessions` y `request.jwt.claims` con `session_id`; `anon` sin acceso; A no lee, modifica ni borra tareas de B (0 filas); insert con `user_id = B` y update de `title`/`user_id`/`completed_at` rechazados; sesión revocada → 0 filas (filas de contracts/database.md) — AC-4, AC-9, AC-10. Debe fallar
- [ ] T014 [P] Test pgTAP del límite en `supabase/tests/tasks_limit.test.sql`: con 500 tareas el insert falla con `task_limit_reached`; tras borrar una, se puede crear otra; el trigger toma `pg_advisory_xact_lock` — AC-11. Debe fallar
- [ ] T015 Migración `supabase/migrations/<timestamp>_private_session.sql`: esquema `private` sin permisos para `anon`/`authenticated` y función `private.session_is_active()` `security definer`, `search_path = ''` (research R5) — AC-4
- [ ] T016 Migración `supabase/migrations/<timestamp>_tasks.sql`: tabla según `data-model.md` → `tasks.id`, `tasks.user_id`, `tasks.title`, `tasks.done`, `tasks.completed_at`, `tasks.created_at`, `tasks.updated_at`; índice `tasks_user_id_idx`; triggers `tasks_enforce_limit` y `tasks_set_timestamps` con `search_path = ''`; RLS `enable` + `force`; `revoke all`; grants por columna; cuatro políticas con `(select auth.uid()) = user_id and (select private.session_is_active())`. T012–T014 pasan a verde — AC-4, AC-5, AC-7, AC-9, AC-10, AC-11, FR-031
- [ ] T017 [P] Cliente de servidor en `src/lib/supabase/server.ts` con `@supabase/ssr` y cookies `httpOnly`, `Secure`, `SameSite=Lax`, usando solo `SUPABASE_URL` y `SUPABASE_PUBLISHABLE_KEY`; incluye `requireUser()`, que llama a `supabase.auth.getUser()` (lo valida el servidor de Auth, que rechaza sesiones revocadas o caducadas) y, si falla, redirige a `/login?motivo=sesion` (research R5; el proxy ya envía a `/login` sin aviso a quien no tiene cookie de sesión) — AC-4, AC-10
- [ ] T018 [P] Traductor de errores en `src/lib/errors.ts`: `task_limit_reached`, `reauth_required`, credenciales inválidas, email sin confirmar, CAPTCHA ausente o inválido, límite por IP (HTTP 429) y cualquier otro → mensajes fijos en español sin detalles internos (contracts/database.md → Errores de negocio; contracts/ui-and-actions.md; research R7) — FR-008, FR-020
- [ ] T019 [P] Test unitario en `tests/unit/min-duration.test.ts`: la respuesta nunca llega antes de 1 s, tanto si la operación acaba antes como si lanza error — FR-005. Debe fallar
- [ ] T020 Implementar el suelo de 1 s en `src/lib/min-duration.ts` (research R9); T019 pasa a verde — FR-005
- [ ] T021 [P] Helpers de prueba en `tests/support/fixtures.ts` (research R17): `createConfirmedUser(email, password)` (registro con la clave publishable y el token ficticio de Turnstile `XXXX.DUMMY.TOKEN.XXXX`, enlace de confirmación leído de la API de Mailpit y `verifyOtp`) y `seedTasks(session, n)` (un único `insert` de n filas con el JWT del usuario, sujeto a RLS y al límite de 500). Sin clave secret, sin `psql` y sin escribir en `auth.users` a mano. Depende de T016

**Checkpoint**: `supabase test db` en verde. Las historias pueden empezar.

---

## Phase 3: User Story 1 — HU-1 Acceso (Priority: P1) 🎯 MVP

**Goal**: registro con confirmación por email, login sin enumeración y protegido por CAPTCHA, cierre de sesión real, recuperación de contraseña y borrado de cuenta.

**Independent Test**: registrar una cuenta, confirmar el email desde Mailpit, iniciar y cerrar sesión, recuperar la contraseña y borrar la cuenta; `/tareas` solo es accesible con sesión; sin CAPTCHA no se puede entrar ni por la app ni llamando directamente a Supabase.

### Tests for User Story 1 ⚠️ (escribir primero y verlos fallar)

- [ ] T022 [P] [US1] Test Zod en `tests/unit/validation.auth.test.ts`: email válido, contraseña de 11 caracteres rechazada y de 12 aceptada en registro y en restablecer; `captchaToken` vacío o ausente rechazado en registro, login, recuperación, reenvío del enlace y borrado de cuenta. Test de `siteUrl()` en `tests/unit/site-url.test.ts`: producción devuelve `NEXT_PUBLIC_SITE_URL`, preview devuelve `https://` + `VERCEL_BRANCH_URL`, falla si falta la variable que corresponde y nunca lee cabeceras (research R10) — AC-1, FR-008, FR-026
- [ ] T023 [P] [US1] Test pgTAP en `supabase/tests/delete_account.test.sql`: con `amr` password de menos de 5 min borra el usuario, sus tareas (cascada de `data-model.md` → `tasks.user_id`) y sus sesiones; sin `amr` reciente falla con `reauth_required`; `anon` sin permiso. Confirma también que la función puede borrar en `auth.users` (riesgo del plan) — FR-028, FR-029
- [ ] T024 [P] [US1] Test E2E en `tests/e2e/auth.spec.ts`: contraseña corta rechazada; registro con mensaje genérico; login antes de confirmar bloqueado; confirmación desde el enlace de Mailpit (AC-1); mensaje "Email o contraseña incorrectos" idéntico para email inexistente y contraseña errónea, y registro idéntico con email existente, con diferencia de tiempo < 300 ms; el umbral queda documentado en el test (con el suelo de 1 s, una diferencia mayor indicaría una fuga) (AC-2, FR-005); `/tareas` sin sesión → `/login` (AC-3); tras cerrar sesión, reutilizar la cookie copiada → `/login`, y otra sesión del mismo usuario en otro navegador sigue activa (AC-4); `/auth/confirm` con `type` desconocido o sin `token_hash` → `/login?error=enlace` (AC-1, Constitución II); en `/login?error=enlace`, el formulario «Reenviar enlace» responde con el mismo mensaje genérico para una cuenta pendiente, una ya confirmada y un email inexistente, y la cuenta pendiente recibe un enlace nuevo en Mailpit (AC-1, AC-2); con una sesión revocada en el servidor, abrir `/tareas` → `/login?motivo=sesion` con «Tu sesión ha caducado. Vuelve a iniciar sesión.»
- [ ] T025 [P] [US1] Test E2E en `tests/e2e/captcha.spec.ts`: (a) enviar el formulario de login sin `cf-turnstile-response` → mensaje de CAPTCHA, idéntico con email existente e inexistente; (b) `POST /auth/v1/token?grant_type=password` directo con la clave publishable y credenciales **correctas** sin `captcha_token` → rechazado, y con un email inexistente → misma respuesta; (c) lo mismo para `POST /auth/v1/signup` y `POST /auth/v1/recover` (contracts/database.md → Supabase Auth) — FR-008, AC-2, FR-025. Debe fallar hasta T028
- [ ] T026 [P] [US1] Test E2E en `tests/e2e/recovery.spec.ts`: respuesta idéntica con email existente e inexistente; enlace de Mailpit lleva a `/restablecer`; tras cambiar la contraseña, otra sesión abierta pierde el acceso; reutilizar el enlace falla; el enlace con `type` cambiado de `recovery` a otro valor → `/login?error=enlace` — FR-025, FR-026, FR-027
- [ ] T027 [P] [US1] Test E2E en `tests/e2e/account.spec.ts`: borrar con contraseña errónea no borra nada; con la correcta se borran la cuenta y sus tareas y el login posterior da "Email o contraseña incorrectos" — FR-028, FR-029

### Implementation for User Story 1

- [ ] T028 [US1] Configurar Turnstile en Supabase Auth (research R7): en `supabase/config.toml`, `[auth.captcha]` con `enabled = true`, `provider = "turnstile"` y `secret = "env(SUPABASE_AUTH_CAPTCHA_SECRET)"`; añadir `NEXT_PUBLIC_TURNSTILE_SITE_KEY` y `SUPABASE_AUTH_CAPTCHA_SECRET` vacíos a `.env.example` y documentar ahí las claves de prueba de Cloudflare para local y CI; crear en Cloudflare el widget de producción solo con el dominio de producción (su clave secreta se carga en T056 y su site key en T057); preview y staging usan las claves de prueba (research R10). T025 (b) y (c) pasan a verde — FR-008
- [ ] T029 [US1] Migración `supabase/migrations/<timestamp>_delete_own_account.sql`: `public.delete_own_account()` `security definer`, `search_path = ''`, solo `authenticated`, que exige `amr` password < 5 min (research R11). T023 pasa a verde — FR-028, FR-029
- [ ] T030 [US1] Esquemas Zod de auth en `src/lib/validation.ts` (email; contraseña ≥ 12; `captchaToken` texto no vacío); T022 pasa a verde — AC-1, FR-008, FR-026
- [ ] T031 [P] [US1] Widget de CAPTCHA en `src/app/(auth)/turnstile.tsx` (componente cliente): carga `https://challenges.cloudflare.com/turnstile/v0/api.js` con el nonce de la CSP, renderiza el widget con `NEXT_PUBLIC_TURNSTILE_SITE_KEY` e idioma español, deja el token en el campo `cf-turnstile-response`, se reinicia tras cada envío (tokens de un solo uso) y muestra un aviso accesible si el script no carga o JavaScript está desactivado (research R7, R14) — FR-008, FR-022
- [ ] T032 [US1] Ampliar `src/proxy.ts` con el refresco de sesión de `@supabase/ssr` (`getClaims()`) y las redirecciones de contracts/ui-and-actions.md → Rutas (sin sesión a `/login`; con sesión, de `/login` y `/registro` a `/tareas`). La comprobación definitiva de la sesión la hace `requireUser()` en páginas y acciones (research R5) — AC-3
- [ ] T033 [US1] Server Actions `signUp`, `signIn` y `signOut` en `src/app/(auth)/actions.ts` con Zod (incluido `captchaToken`), `options.captchaToken` en las llamadas a Supabase, suelo de 1 s y mensajes exactos de contracts/ui-and-actions.md traducidos con `src/lib/errors.ts`; implementar `siteUrl()` en `src/lib/site-url.ts` según research R10 (T022 pasa a verde) y construir `emailRedirectTo` como `siteUrl()` + `/auth/confirm`; Server Action `resendConfirmation` con `auth.resend({ type: 'signup' })`, `captchaToken`, suelo de 1 s y un único mensaje genérico exista o no la cuenta; `signOut({ scope: 'local' })`, que cierra solo la sesión de este dispositivo. Comprobar en el stack local si Supabase valida la contraseña antes de responder "email sin confirmar"; si no, usar el mensaje genérico (riesgo del plan). Comprobar también si Supabase admite que el servidor le reenvíe la IP del cliente con la clave publishable y, si es así, hacerlo (research R8); T024 y T025 (a) pasan a verde — AC-1, AC-2, AC-4, FR-005, FR-008
- [ ] T034 [US1] Server Actions `requestPasswordReset` (con `captchaToken`) y `resetPassword` en `src/app/(auth)/actions.ts`: `redirectTo` = `siteUrl()` + `/auth/confirm`; respuesta idéntica con suelo de 1 s; tras `updateUser`, `signOut({ scope: 'global' })` y redirección a `/login` (research R12) — FR-008, FR-025, FR-026, FR-027
- [ ] T035 [P] [US1] Route Handler `src/app/auth/confirm/route.ts`: validar los parámetros de la URL con Zod antes de usarlos (`token_hash` texto no vacío; `type` solo `email` o `recovery`; Constitución II); si no son válidos, redirigir a `/login?error=enlace` sin llamar a Supabase. Con parámetros válidos, `verifyOtp` y redirección solo a `/tareas` o `/restablecer`; si el token no es válido, a `/login?error=enlace` (research R10) — AC-1, FR-026
- [ ] T036 [P] [US1] Páginas `src/app/registro/page.tsx` y `src/app/login/page.tsx` con el widget de T031 y formularios accesibles (etiquetas, `aria-describedby`, `role="alert"`, `autocomplete`); enlace a `/recuperar`. En `/login`, con `?error=enlace` se muestra el aviso de enlace no válido y el formulario «Reenviar enlace» (email + widget, acción `resendConfirmation`), y con `?motivo=sesion` el aviso «Tu sesión ha caducado. Vuelve a iniciar sesión.»; ambos en `role="alert"` — AC-1, AC-2, AC-4, FR-008, FR-022
- [ ] T037 [P] [US1] Páginas `src/app/recuperar/page.tsx` (con el widget de T031) y `src/app/restablecer/page.tsx` (esta última solo con sesión de recuperación) — FR-008, FR-025, FR-026
- [ ] T038 [P] [US1] Página `src/app/page.tsx` que redirige a `/tareas` o `/login`, y esqueleto de `src/app/tareas/page.tsx` protegido con `requireUser()`, con el botón "Cerrar sesión" y un enlace a `/cuenta` (la lista llega en US2) — AC-3, AC-4
- [ ] T039 [US1] Página `src/app/cuenta/page.tsx` protegida con `requireUser()` y Server Action `deleteAccount` en `src/app/cuenta/actions.ts`: confirmación explícita + widget de T031; contraseña verificada con `signInWithPassword` (con `captchaToken`) en un cliente sin cookies; llamada a `delete_own_account` con esa sesión; borrar cookies y redirigir a `/registro` (research R11) — FR-028, FR-029

**Checkpoint**: T022–T027 en verde. HU-1 es demostrable por sí sola.

---

## Phase 4: User Story 2 — HU-2 Gestionar tareas (Priority: P1)

**Goal**: crear, completar, descompletar y borrar tareas con el orden correcto.

**Independent Test**: con un usuario autenticado, crear varias tareas, marcarlas y desmarcarlas, comprobar el orden y borrar una con confirmación.

### Tests for User Story 2 ⚠️ (escribir primero y verlos fallar)

- [ ] T040 [P] [US2] Test Zod en `tests/unit/validation.task.test.ts` para `data-model.md` → `tasks.title` y `tasks.id`: recorte de espacios, tabuladores y saltos de línea; 0 y 201 rechazados, 1 y 200 aceptados contando puntos de código (un emoji = 1); solo espacios rechazado; U+00A0 en los extremos se recorta y U+0085 en los extremos se rechaza con el mismo mensaje que el CHECK de la base de datos; `id` que no es uuid rechazado (research R4) — AC-5
- [ ] T041 [P] [US2] Test E2E en `tests/e2e/tasks.spec.ts` usando los helpers de T021:
  - "  Comprar pan  " se guarda recortado y vacío/201 se rechazan con mensaje claro (AC-5); orden pendientes por creación y completadas por fecha de completado (AC-6); marcar y desmarcar (AC-7); borrar pide confirmación, cancelar no borra y confirmar es definitivo, también sin JavaScript (AC-8); `<script>` se muestra literal (FR-014); estado vacío; doble clic en crear no duplica; `/tareas?confirmar=` con el `id` de una tarea ajena, inexistente o que no es uuid no muestra ningún diálogo (AC-9)
  - Con 500 tareas sembradas, intentar crear otra → "Has alcanzado el máximo de 500 tareas" asociado al campo y siguen siendo 500 (AC-11)
  - Aislamiento en Server Actions (debe fallar antes de T043): B envía `toggleTask`/`deleteTask` con el `id` de una tarea de A manipulando el formulario → "Tarea no encontrada" y la tarea de A sigue igual (AC-9); sin sesión, invocar esas acciones redirige a `/login` sin tocar datos (AC-10)
  - Tiempos, **solo como aviso** (anotación en el informe de Playwright, nunca hacen fallar el test): con 500 tareas, lista completa visible en < 2 s (SC-005); tras pulsar "Crear", la tarea aparece en < 1 s (SC-004). La verificación que cuenta es T058

### Implementation for User Story 2

- [ ] T042 [US2] Esquemas Zod de tareas en `src/lib/validation.ts` para `data-model.md` → `tasks.title` (con el recorte de Zod, la cuenta en puntos de código de research R4 y el rechazo de cualquier carácter que el CHECK de Postgres trate como espacio en un extremo, de modo que nunca llegue a la base de datos un título que esta rechace) y `tasks.id`; T040 pasa a verde — AC-5

- [ ] T043 [US2] Server Actions `createTask`, `toggleTask` y `deleteTask` en `src/app/tareas/actions.ts`: `requireUser()` (sin sesión → `/login`), Zod, nunca enviar `user_id`; "Tarea no encontrada" si no hay fila afectada; límite traducido con `src/lib/errors.ts`; `revalidatePath('/tareas')` — AC-5, AC-7, AC-8, AC-9, AC-10, AC-11
- [ ] T044 [US2] Lista en `src/app/tareas/page.tsx` ordenada según data-model.md → "Orden de lectura", con estado vacío y región `aria-live` para los avisos — AC-6
- [ ] T045 [P] [US2] Formulario `src/app/tareas/new-task-form.tsx` con `useActionState`, error asociado al campo y botón deshabilitado mientras se envía — AC-5, AC-11
- [ ] T046 [P] [US2] Elemento `src/app/tareas/task-item.tsx`: casilla para completar/descompletar y borrado con `<dialog>` nativo y paso de confirmación en servidor (`?confirmar=<id>`) sin JavaScript; si el `id` no es uuid o no está en la lista del usuario, se ignora sin mostrar diálogo (research R14) — AC-7, AC-8, AC-9
- [ ] T047 [P] [US2] Estilos `src/app/tareas/tareas.module.css` adaptados a 320 px y escritorio, con objetivos táctiles de al menos 44 px — FR-021, FR-022

**Checkpoint**: T040 y T041 en verde (salvo los avisos de tiempo, que no bloquean). HU-1 y HU-2 funcionan juntas.

---

## Phase 5: User Story 3 — HU-3 Privacidad: E2E de aislamiento (Priority: P1)

**Goal**: demostrar de extremo a extremo que nadie ve ni toca tareas ajenas. La protección y sus tests previos ya existen (T013, T041); esta fase la prueba desde fuera de la app.

**Independent Test**: con dos cuentas y sin sesión, intentar leer y escribir tareas ajenas directamente contra Supabase y con dos navegadores a la vez.

- [ ] T048 [P] [US3] Test E2E en `tests/e2e/isolation.spec.ts`, como verificación de extremo a extremo (el aislamiento en Server Actions ya se probó primero en T041): con solo la clave publishable y sin sesión, `select`/`insert` directos sobre `tasks` en la Data API → denegados y sin datos (AC-10); con el JWT de B, `select`/`update`/`delete` directos en la Data API sobre el `id` de una tarea de A → 0 filas (AC-9); recorrido completo con dos navegadores (A y B) sin que ninguno vea tareas del otro (AC-9)
- [ ] T049 [P] [US3] Test de integración en `tests/integration/limit-concurrency.test.ts` con `@supabase/supabase-js` y los helpers de T021 contra el stack local: con 499 tareas, dos inserciones simultáneas → exactamente 500 filas y una falla con el mensaje de límite — AC-11
- [ ] T050 [US3] Corregir cualquier fallo que revelen T048–T049 en su origen (migración o Server Action), añadiendo antes un test pgTAP que lo reproduzca en `supabase/tests/` — AC-9, AC-10, AC-11

**Checkpoint**: las tres historias en verde.

---

## Phase 6: Accesibilidad, CI, CodeQL y despliegue

**Purpose**: puertas automáticas que bloquean el merge y despliegue en la UE.

- [ ] T051 [P] Test E2E de accesibilidad en `tests/e2e/a11y.spec.ts`: `@axe-core/playwright` con reglas WCAG 2.1 A/AA en `/registro`, `/login`, `/recuperar`, `/restablecer`, `/tareas` y `/cuenta` a 320 px y en escritorio, con el widget de Turnstile presente; más el recorrido de crear, completar y borrar solo con teclado y el envío de los formularios de acceso con teclado — FR-021, FR-022, SC-006, SC-007
- [ ] T052 [P] Workflow `.github/workflows/ci.yml` con todas las acciones fijadas por SHA completo y `permissions: contents: read`: `pnpm install --frozen-lockfile`, `typecheck`, `lint`, `test`, `supabase start` + `supabase db reset` + `supabase test db`, `build` y `test:e2e`, con las claves de prueba públicas de Turnstile como variables de entorno; las anotaciones de tiempo de T041 se publican como avisos sin hacer fallar el job; además, un paso que falla si algún identificador de AC-1 a AC-11 no aparece en `tests/` o `supabase/tests/` — SC-008, Constitución I y III
- [ ] T053 [P] Workflow `.github/workflows/codeql.yml` (`javascript-typescript`, en PR a `main` y semanal) con acciones fijadas por SHA — Constitución II
- [ ] T054 [P] Workflow `.github/workflows/deploy-db.yml`: `supabase link` + `supabase db push` en dos jobs: `staging` (environment `staging`, proyecto `taskvault-staging`, sin revisores, en push a `main` y por `workflow_dispatch` desde cualquier rama para preparar un preview) y `production` (environment `production` con revisores obligatorios); `SUPABASE_ACCESS_TOKEN`, `SUPABASE_DB_PASSWORD` y el id del proyecto solo como secretos de cada environment; acciones fijadas por SHA (research R18)
- [ ] T055 [P] Configurar `.github/dependabot.yml` para `github-actions` y `npm`, de modo que los SHA fijados y el lockfile reciban actualizaciones revisables
- [ ] T056 Crear y configurar los dos proyectos de Supabase en `eu-central-1` (research R6, R7, R8, R10 y R15) y dejar constancia en `specs/001-tareas-privadas/checklists/seguridad-produccion.md` — FR-008, FR-024, FR-030:
  - **Producción** (plan Pro): inactividad 7 días, time-box 30 días, OTP 3600 s, contraseña ≥ 12, confirmación obligatoria, Site URL = dominio de producción, Redirect URLs **solo** con el dominio de producción exacto, plantillas de T005, límites por IP ajustados, SMTP con proveedor en la UE y CAPTCHA de Turnstile con la clave secreta del widget de producción de T028
  - **`taskvault-staging`** (plan gratuito, sin Branching, sin datos reales): misma configuración de Auth salvo que Site URL = URL de la rama `main` en preview (solo de respaldo), Redirect URLs = `https://taskvault-*-dmunozformacion.vercel.app/**`, CAPTCHA de Turnstile con la clave secreta de prueba de Cloudflare y SMTP en la UE con credenciales propias. La caducidad de sesión no está disponible en el plan gratuito (FR-030 solo se verifica en producción)
  - Migraciones aplicadas a ambos con `deploy-db.yml` (T054)
- [ ] T057 Configurar el proyecto Vercel con región `fra1`, dominio de producción con HTTPS y protección de `main` exigiendo CI y CodeQL en verde — FR-008, FR-023, FR-024. Variables por entorno:
  - **Production**: `SUPABASE_URL` y `SUPABASE_PUBLISHABLE_KEY` del proyecto de producción, `NEXT_PUBLIC_SITE_URL` = dominio de producción y `NEXT_PUBLIC_TURNSTILE_SITE_KEY` del widget real
  - **Preview**: `SUPABASE_URL` y `SUPABASE_PUBLISHABLE_KEY` de `taskvault-staging` y `NEXT_PUBLIC_TURNSTILE_SITE_KEY` = clave de prueba de Cloudflare. **Sin** `NEXT_PUBLIC_SITE_URL`: `siteUrl()` la deriva de `VERCEL_BRANCH_URL`, nunca de cabeceras (research R10)
- [ ] T058 Ejecutar la validación manual completa de `specs/001-tareas-privadas/quickstart.md` contra el despliegue de preview de la rama, conectado a `taskvault-staging` (migraciones aplicadas antes con `workflow_dispatch` de T054): los enlaces de email deben llevar a la URL de la rama y no al dominio de producción. Incluye la medición de SC-004 (tarea visible en < 1 s) y SC-005 (500 tareas en < 2 s), que es la que cuenta para esos criterios. FR-030 queda fuera porque staging no la admite y se verifica en T059. Anotar resultados y tiempos en el PR — SC-004, SC-005
- [ ] T059 Checklist de seguridad antes de producción en `specs/001-tareas-privadas/checklists/seguridad-produccion.md`, revisado y firmado en el PR de salida a producción:
  - RLS `enable` + `force` en todas las tablas de `public` (consulta a `pg_class`) y `get_advisors` de Supabase sin avisos de seguridad, en producción y en staging
  - Solo hay dos variables `NEXT_PUBLIC_`: `NEXT_PUBLIC_SITE_URL` (solo en producción) y `NEXT_PUBLIC_TURNSTILE_SITE_KEY`. La clave `sb_secret_` y las claves secretas de Turnstile no aparecen en el repositorio, en Vercel ni en el bundle (`grep` sobre `.next/`)
  - Funciones `security definer` con `search_path = ''` y sin `execute` para `public`
  - Cabeceras verificadas con `curl -sI` en el dominio de producción (CSP con `frame-src` limitado a Cloudflare), HTTP redirige a HTTPS y el dominio está en la lista de precarga de HSTS si se decide
  - Producción: Site URL y Redirect URLs solo con el dominio exacto, sin comodines; plantillas de email con `{{ .RedirectTo }}` y `token_hash`
  - Separación de entornos: el preview usa `taskvault-staging` y las claves de prueba de Turnstile; producción usa su propio proyecto y el widget real; ninguna variable de producción está definida en Preview; staging no contiene datos reales
  - `siteUrl()` en producción devuelve el dominio exacto y no depende de `VERCEL_BRANCH_URL` ni de cabeceras
  - CAPTCHA activo en producción: `POST /auth/v1/token` directo sin `captcha_token` rechazado con una cuenta de prueba; caducidad de sesión (FR-030) y SMTP en la UE probados con esa cuenta, que luego se borra
  - Todas las acciones de GitHub fijadas por SHA, environment `production` con revisores, protección de `main` activa, CodeQL sin alertas abiertas
  - Región `eu-central-1` en ambos proyectos de Supabase y `fra1` en Vercel; DPA de Supabase, Vercel, Cloudflare y del proveedor SMTP anotados (research R16)
  - Riesgos residuales del plan (S1, I6, D3, D4) revisados y aceptados

---

## Dependencies & Execution Order

### Phase Dependencies

- **Fase 1 (Setup)**: sin dependencias.
- **Fase 2 (BD y RLS)**: depende de T002 y T004. Bloquea todas las historias. T021 depende de T016.
- **Fase 3 (HU-1)**: depende de la fase 2.
- **Fase 4 (HU-2)**: depende de la fase 2 y de HU-1 (T032, T033, T038): sus tests E2E necesitan iniciar sesión y el esqueleto de `/tareas`.
- **Fase 5 (HU-3)**: depende de HU-1 y HU-2.
- **Fase 6**: T051–T055 pueden empezar en cuanto exista la UI; T056–T059 requieren todas las fases anteriores. T058 requiere T054, T056 y T057.

### Dentro de cada fase

- Tests antes de implementación, y en rojo (Constitución III).
- Migraciones antes de Server Actions; Server Actions antes de páginas.
- Estos ficheros se modifican en tareas secuenciales, nunca en paralelo:
  - `src/lib/validation.ts`: T030 y T042.
  - `src/app/(auth)/actions.ts`: T033 y T034.
  - `src/proxy.ts`: T010 y T032.
  - `supabase/config.toml`: T004 y T028.
  - `.env.example`: T003 y T028.
- Commits con `T0xx` y `AC-x` (Constitución V).

### Parallel Opportunities

- Fase 1: T003–T007 juntas tras T002; T009–T011 juntas tras T008.
- Fase 2: T012–T014 juntas; T017–T019 juntas; T021 en paralelo con T017–T020 una vez hecha T016.
- Fase 3: T022–T027 juntas; T031 en paralelo con T029–T030; T035–T038 juntas tras T033–T034.
- Fase 4: T040–T041 juntas; T045–T047 juntas tras T043.
- Fase 5: T048 y T049 juntas.
- Fase 6: T051–T055 juntas.

---

## Parallel Example: User Story 1

```bash
# Todos los tests de HU-1 a la vez (deben fallar):
Task: "T022 Test Zod de auth en tests/unit/validation.auth.test.ts"
Task: "T023 Test pgTAP en supabase/tests/delete_account.test.sql"
Task: "T024 Test E2E en tests/e2e/auth.spec.ts"
Task: "T025 Test E2E de CAPTCHA en tests/e2e/captcha.spec.ts"
Task: "T026 Test E2E en tests/e2e/recovery.spec.ts"
Task: "T027 Test E2E en tests/e2e/account.spec.ts"

# Páginas de HU-1 tras las Server Actions:
Task: "T035 Route Handler en src/app/auth/confirm/route.ts"
Task: "T036 Páginas de registro y login"
Task: "T037 Páginas de recuperar y restablecer"
Task: "T038 Redirección raíz y esqueleto de /tareas"
```

## Parallel Example: User Story 2

```bash
Task: "T040 Test Zod de tareas en tests/unit/validation.task.test.ts"
Task: "T041 Test E2E en tests/e2e/tasks.spec.ts"
# tras T043:
Task: "T045 Formulario en src/app/tareas/new-task-form.tsx"
Task: "T046 Elemento en src/app/tareas/task-item.tsx"
Task: "T047 Estilos en src/app/tareas/tareas.module.css"
```

---

## Implementation Strategy

### MVP

Las tres historias son P1 y el producto no tiene sentido sin ninguna de ellas, así que el MVP
es **fases 1 a 5 completas**. HU-1 se puede demostrar sola al cerrar la fase 3, pero no se
despliega a producción hasta que pase el checklist T059.

### Entrega incremental

1. Fases 1 y 2 → `supabase test db` en verde: la privacidad ya está garantizada por la base de datos.
2. Fase 3 → acceso completo con CAPTCHA, demostrable en preview.
3. Fase 4 → gestión de tareas.
4. Fase 5 → aislamiento probado de extremo a extremo.
5. Fase 6 → CI, CodeQL, despliegue en la UE, verificación de tiempos en preview y checklist de seguridad.

---

## Notes

- Cubre AC-1 a AC-11 y FR-001 a FR-031; la comprobación automática de SC-008 está en T052.
- Cada PR lista las tareas `T0xx` y los `AC-x` que cubre (Constitución V).
- Un test que no se haya visto fallar no cuenta como test primero.
