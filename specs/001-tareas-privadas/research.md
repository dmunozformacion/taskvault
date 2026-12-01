# Investigación (Fase 0): TaskVault 001

Cada entrada sigue el formato Decisión / Razón / Alternativas. Las decisiones del usuario se
dan por fijadas; aquí se documentan los huecos que dejaban frente a la spec y cómo se cierran.

## R1. Versión de Next.js y fichero de proxy

- **Decisión**: última versión estable de Next.js en el momento de T001 (16.x o superior), fijada
  con versión exacta en `package.json` y `pnpm-lock.yaml`. El interceptor de peticiones se
  llama `proxy.ts` (nombre desde Next.js 16; antes `middleware.ts`) y corre en runtime Node.
- **Razón**: la constitución exige App Router; fijar versión exacta evita cambios no revisados.
- **Alternativas**: rango `^` (rechazado: actualizaciones silenciosas).

## R2. Fecha de completado (FR-031, AC-6, AC-7)

- **Decisión**: añadir `completed_at timestamptz null` a `public.tasks`, mantenida por un
  trigger: se fija a `now()` cuando `done` pasa a `true` y a `null` cuando pasa a `false`.
  CHECK `done = (completed_at is not null)`. El cliente no tiene permiso sobre la columna.
- **Razón**: la clarificación 5 ordena las completadas por fecha de completado; `updated_at`
  no sirve porque cambiaría con cualquier otra modificación futura.
- **Alternativas**: sustituir `done` por `completed_at` (rechazado: el usuario pidió `done`);
  usar `updated_at` (rechazado: semántica distinta).

## R3. Permisos de UPDATE por columna

- **Decisión**: `grant update (done)` únicamente; **no** se concede `update (title)`.
- **Razón**: la spec deja fuera de alcance editar el título; mínimo privilegio. Se desvía de la
  propuesta original (`title` y `done`) y queda registrado en Complexity Tracking del plan.
- **Alternativas**: conceder `title` "por si acaso" (rechazado: superficie sin requisito).

## R4. Longitud y recorte del título (AC-5)

- **Decisión**: Zod `z.string().trim()` + refinamiento que cuenta puntos de código
  (`[...s].length` entre 1 y 200). En Postgres: `CHECK (char_length(title) between 1 and 200
  and title !~ '^\s' and title !~ '\s$')`.
- **Razón**: `String.length` en JS cuenta unidades UTF-16 (un emoji = 2) y `char_length` en
  Postgres cuenta puntos de código; ambas barreras deben medir lo mismo. `btrim()` solo recorta
  espacios, no tabuladores ni saltos de línea, por eso se usa regex `\s`. La spec se actualizó
  para decir "puntos de código".
- **Alternativas**: grafemas con `Intl.Segmenter` (rechazado: Postgres no puede replicarlo y
  las dos barreras divergirían).

## R5. Invalidación real de sesión (AC-4, FR-027, FR-029)

- **Decisión**: además de `signOut({ scope: 'local' })`, las políticas RLS exigen que la sesión
  del JWT siga viva: función `private.session_is_active()` (`security definer`,
  `search_path = ''`) que comprueba `auth.sessions.id = (auth.jwt() ->> 'session_id')::uuid`.
  Se usa como `(select private.session_is_active())` en cada política.
  En la app, las páginas `/tareas` y `/cuenta` y todas las Server Actions de tareas y cuenta
  llaman a `requireUser()`, que usa `supabase.auth.getUser()`: consulta al servidor de Auth, que
  rechaza un JWT cuya sesión ya no existe, y redirige a `/login`. El proxy sigue usando
  `getClaims()` solo para refrescar la sesión y hacer redirecciones rápidas. `signOut` sigue
  siendo `scope: 'local'`: solo se revoca la sesión de este dispositivo (AC-4).
- **Razón**: los JWT de Supabase son autocontenidos; tras cerrar sesión, un access token robado
  seguiría siendo válido hasta su expiración (1 h). Con la comprobación, cerrar sesión, recuperar
  contraseña o borrar la cuenta cortan el acceso a datos al instante.
- **Alternativas**: solo reducir la expiración del JWT (rechazado: deja una ventana); confiar en
  `signOut` (rechazado: no cumple AC-4 frente a un token copiado).

## R6. Caducidad de sesión (FR-030)

- **Decisión**: configuración de Supabase Auth: *Inactivity timeout* = 7 días y *Time-box user
  sessions* = 30 días; expiración del JWT 3600 s.
- **Razón**: Supabase lo aplica en el servidor de Auth sin código propio.
- **Dependencia**: estas opciones requieren el plan **Pro** de Supabase.
- **Alternativas**: tabla propia de actividad (rechazado: duplica lo que da la plataforma).

## R7. CAPTCHA en registro, login y recuperación (FR-008)

- **Decisión**: CAPTCHA de Cloudflare Turnstile verificado por Supabase Auth (*Auth > Bot and
  Abuse Protection*; en local, `[auth.captcha]` de `supabase/config.toml` con
  `provider = "turnstile"`). El navegador muestra el widget, que deja el token en el campo oculto
  `cf-turnstile-response`; la Server Action lo valida con Zod (texto no vacío) y lo pasa como
  `options.captchaToken` a `signUp`, `signInWithPassword` y `resetPasswordForEmail`. Supabase
  verifica el token con la clave secreta de Turnstile, que solo vive en Supabase. La *site key*
  es pública por diseño y va en `NEXT_PUBLIC_TURNSTILE_SITE_KEY`. Cada token sirve una vez: el
  widget se reinicia tras cada envío.
- **Razón**: el contador por email en la app se podía saltar llamando directamente a
  `/auth/v1/token` con la clave publishable, y permitía bloquear cuentas ajenas. Con el CAPTCHA
  verificado en el proveedor, una llamada directa sin token válido también se rechaza. Supabase
  comprueba el CAPTCHA antes de buscar al usuario, así que la respuesta no depende de que el
  email exista (AC-2).
- **Mensajes**: CAPTCHA ausente o inválido → «No hemos podido verificar que eres una persona.
  Inténtalo de nuevo.»; límite por IP de Supabase (HTTP 429) → «Demasiados intentos. Inténtalo
  más tarde.». Ambos son idénticos exista o no el email.
- **Pruebas**: en local, CI y preview (staging) se usan las claves de prueba de Cloudflare (site key
  `1x00000000000000000000AA` y secreta `1x0000000000000000000000000000000AA`, que aceptan el
  token ficticio `XXXX.DUMMY.TOKEN.XXXX`). Así se prueba tanto el envío con token como el
  rechazo sin token.
- **Riesgos residuales**: (a) el CAPTCHA frena la automatización masiva, pero no impide un
  ataque lento de una persona o de un servicio que resuelva CAPTCHAs; quedan los límites por IP
  de Supabase (R8) y la contraseña mínima de 12 caracteres; (b) Cloudflare procesa la IP y
  señales del navegador del visitante (ver R16); (c) los formularios de acceso necesitan
  JavaScript.
- **Alternativas**: contador por email en tabla propia (rechazado por los motivos de arriba);
  Password Verification Hook (rechazado: delata los emails existentes y requiere plan Teams);
  hCaptcha (Supabase lo admite igual; se elige Turnstile porque no pide resolver retos visuales
  en la mayoría de los casos, lo que favorece la accesibilidad).

## R8. Límites por IP de Supabase Auth con llamadas desde servidor

- **Decisión**: como todas las llamadas a Auth salen de las funciones de Vercel, Supabase ve
  pocas IP. Se revisan y ajustan los límites de *Auth > Rate Limits* (inicio de sesión,
  registro, emails, verificación) para que no bloqueen a todos los usuarios a la vez; el CAPTCHA
  de R7 es la barrera principal contra la automatización.
- **Razón**: evitar que un pico legítimo o un atacante agoten el cupo compartido.
- **Pendiente de verificación en T033**: si Supabase admite reenviar la IP del cliente desde el
  servidor con la clave publishable; si lo admite, se usará.

## R9. No enumeración por tiempo de respuesta (FR-005)

- **Decisión**: las Server Actions de login, registro y recuperación responden tras un tiempo
  mínimo fijo (suelo de 1 s) y con el mismo mensaje en todos los casos.
- **Razón**: Supabase hace bcrypt solo si el usuario existe y envía email solo en registros
  nuevos; el suelo iguala esas diferencias.
- **Alternativas**: tiempos aleatorios (rechazado: se promedian con suficientes muestras).

## R10. Confirmación de email, recuperación, callback y entornos

- **Decisión**: plantillas de email con enlace a
  `{{ .RedirectTo }}?token_hash={{ .TokenHash }}&type=<email|recovery>`, donde `RedirectTo` es el
  `emailRedirectTo`/`redirectTo` que envía la app: `<url del sitio>/auth/confirm`. Se usa
  `{{ .RedirectTo }}` y no `{{ .SiteURL }}` porque en staging hay una URL por rama; Supabase
  solo acepta `RedirectTo` si está en su lista de redirecciones y, si no, usa la Site URL.
  Un único Route Handler `app/auth/confirm/route.ts` llama a `verifyOtp` y redirige a una ruta
  fija (`/tareas` o `/restablecer`), nunca a un parámetro de la URL.
- **URL del sitio**: la calcula en servidor `siteUrl()` (`src/lib/site-url.ts`), nunca a partir
  de cabeceras (`Origin`, `Host`, `X-Forwarded-Host`):
  - producción (`VERCEL_ENV=production`): `NEXT_PUBLIC_SITE_URL`, el dominio exacto;
  - preview (`VERCEL_ENV=preview`): `https://` + `VERCEL_BRANCH_URL`, variable de sistema de Vercel;
  - local y CI: `NEXT_PUBLIC_SITE_URL=http://localhost:3000`;
  - si falta la variable que corresponde, la función lanza un error en lugar de inventar una URL.
- **Entornos de Supabase**:

  | Entorno | Proyecto | Site URL | Redirect URLs | CAPTCHA |
  |---------|----------|----------|---------------|---------|
  | Local y CI | `supabase start` | `http://localhost:3000` | `http://localhost:3000/**` | claves de prueba de Cloudflare |
  | Preview | `taskvault-staging`, `eu-central-1`, plan gratuito, sin Branching | URL de la rama `main` en preview (solo de respaldo) | `https://taskvault-*-dmunozformacion.vercel.app/**` | claves de prueba de Cloudflare |
  | Producción | proyecto de producción, `eu-central-1`, plan Pro | dominio de producción | solo el dominio de producción exacto | widget real de Turnstile |

  Staging no contiene datos reales. Por estar en el plan gratuito no admite la caducidad por
  inactividad ni el time-box de sesión (R6), así que FR-030 solo se verifica en producción;
  además, Supabase pausa los proyectos gratuitos tras una semana sin actividad.
- **Caducidad**: *Email OTP expiration* = 3600 s. Es un ajuste global, por eso la confirmación
  también caduca en 1 h (spec actualizada). Los tokens son de un solo uso por diseño de Supabase.
- **Reenvío del enlace de confirmación**: `supabase.auth.resend({ type: 'signup', email,
  options: { emailRedirectTo, captchaToken } })` desde la Server Action `resendConfirmation`,
  con suelo de 1 s y un único mensaje genérico exista o no la cuenta (AC-2).
- **Razón**: es el callback de auth que la Constitución IV permite justificando; el flujo
  `token_hash` funciona aunque el enlace se abra en otro navegador. Separar staging evita que
  la validación del preview toque datos o enlaces de producción.
- **Alternativas**: flujo PKCE con `code` (rechazado: falla si se abre en otro dispositivo);
  Supabase Branching (rechazado: requiere plan de pago en staging); usar producción para el
  preview (rechazado: datos reales y enlaces al dominio de producción).

## R11. Borrado de cuenta (FR-028, FR-029)

- **Decisión**: función `public.delete_own_account()` (`security definer`, `search_path = ''`,
  solo `authenticated`) que borra `auth.users where id = auth.uid()`; la FK con `on delete
  cascade` borra las tareas y Supabase borra sesiones e identidades. La función exige que el
  JWT contenga en `amr` un método `password` con `timestamp` de hace menos de 5 minutos.
  La Server Action verifica la contraseña con `signInWithPassword` en un cliente sin cookies
  (con el `captchaToken` del widget de Turnstile del formulario, porque Supabase lo exige en
  todo inicio de sesión), llama a la función con esa sesión recién creada y después borra las
  cookies.
- **Razón**: sin clave secret no se puede usar la API admin; la comprobación de `amr` hace que
  la base de datos, no solo la app, exija contraseña reciente (Constitución II).
- **A verificar con pgTAP**: que el rol propietario puede borrar en `auth.users` y que la
  cascada elimina tareas.
- **Alternativas**: API admin con clave secret (prohibido por la constitución); reautenticación
  por código enviado por email (rechazado: la clarificación 2 pide contraseña).

## R12. Recuperación de contraseña (FR-025 a FR-027)

- **Decisión**: `resetPasswordForEmail` con `captchaToken` (R7), respuesta idéntica y suelo de
  tiempo de R9. Tras el
  enlace, `/restablecer` pide la nueva contraseña (Zod: mínimo 12), llama a `updateUser` y luego
  a `signOut({ scope: 'global' })`; redirige al login.
- **Razón**: `scope: 'global'` revoca todas las sesiones, y R5 corta su acceso a datos al momento.

## R13. Content-Security-Policy

- **Decisión**: la CSP se genera en `proxy.ts` con un *nonce* por petición
  (`script-src 'self' 'nonce-…' 'strict-dynamic'`, `frame-src https://challenges.cloudflare.com`,
  `connect-src 'self'`, `frame-ancestors 'none'`, `form-action 'self'`, `base-uri 'none'`,
  `object-src 'none'`). El script de Turnstile se carga con el nonce y, por `'strict-dynamic'`,
  puede cargar lo que necesita; su iframe es el único origen externo permitido. HSTS,
  `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` y `X-Frame-Options: DENY`
  se fijan en `next.config.ts`.
- **Razón**: Next.js inyecta scripts en línea; una CSP estática sin `'unsafe-inline'` en
  `next.config` rompería la hidratación, y con `'unsafe-inline'` no protege de XSS. Todas las
  páginas ya son dinámicas (dependen de la sesión), así que el nonce no cuesta rendimiento.
  `X-Frame-Options` lo exige la constitución aunque `frame-ancestors` lo cubra.
- **Alternativas**: CSP estática en `next.config` (rechazada por lo anterior).

## R14. Estilos y accesibilidad

- **Decisión**: CSS Modules nativos de Next.js y fuente del sistema; formularios HTML con
  Server Actions que funcionan sin JavaScript, salvo los de registro, login, recuperación y
  borrado de cuenta, que necesitan JavaScript para el CAPTCHA (R7); errores asociados con `aria-describedby` y
  anunciados con `role="alert"`. Confirmación de borrado (AC-8) con un `<dialog>` nativo y, sin
  JavaScript, un segundo paso servidor (`?confirmar=<id>`).
- **Razón**: cero dependencias de UI; HTML nativo da la mejor base para WCAG 2.1 AA.
- **Alternativas**: Tailwind o librerías de componentes (rechazado: Constitución IV, no aportan
  a ningún AC).

## R15. Email transaccional

- **Decisión**: SMTP propio configurado en Supabase con un proveedor que procese los datos en
  la UE (se elige en la tarea de despliegue; requisito: servidores en la UE y DPA RGPD).
- **Razón**: el SMTP por defecto de Supabase solo envía unos pocos emails por hora y a miembros
  del equipo; no sirve en producción. En local y CI se usa el Mailpit de `supabase start`.

## R16. Regiones y residencia de datos (FR-024)

- **Decisión**: proyecto Supabase en `eu-central-1` (Frankfurt); `vercel.json` con
  `"regions": ["fra1"]`.
- **Riesgo residual**: Vercel y Cloudflare (Turnstile), empresas de EE. UU., procesan en
  tránsito peticiones, registros y señales del navegador;
  los datos se *almacenan* en la UE, como pide la spec, pero el proveedor queda cubierto por su
  DPA y cláusulas contractuales tipo. Se documenta en el registro de tratamientos.

## R17. Pruebas

- **Decisión**: pgTAP con `supabase test db`, simulando usuarios con `set local role
  authenticated` y `set local request.jwt.claims` (incluido `session_id` existente en
  `auth.sessions`); sin librerías auxiliares. Vitest para esquemas Zod y utilidades. Playwright
  contra `supabase start` + `next build && next start`, leyendo los emails en Mailpit.
  `@axe-core/playwright` para SC-006. Cada `describe`/`it`/test pgTAP incluye su `AC-x`.
  Los usuarios confirmados y las tareas de prueba se crean con helpers en
  `tests/support/fixtures.ts`: registro con la clave publishable y el token ficticio de
  Turnstile, confirmación con el enlace leído de la API de Mailpit, y tareas insertadas con el
  JWT del usuario (sujetas a RLS y al límite de 500). No se usa la clave secret ni se escribe a
  mano en `auth.users`.
  Las mediciones de tiempo (SC-004, SC-005) en local y CI solo generan avisos en el informe de
  Playwright; la verificación que cuenta es la de T058 contra el despliegue de preview.
- **Razón**: Constitución I y III.

## R18. CI/CD

- **Decisión**: GitHub Actions con acciones fijadas por SHA completo. `ci.yml` en cada PR:
  tipos + lint, Vitest, `supabase start` + `supabase test db`, Playwright. `deploy-db.yml`:
  `supabase db push` en dos environments: `staging` (proyecto `taskvault-staging`, sin
  revisores, en push a `main` y por `workflow_dispatch` desde cualquier rama, para preparar un
  preview) y `production` (revisores obligatorios); el token de acceso y la contraseña de cada
  base viven solo en su environment. Vercel despliega la app por
  su integración de Git.
- **Razón**: Constitución II y III; las credenciales de despliegue nunca llegan al runtime.
