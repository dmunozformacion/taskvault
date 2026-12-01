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

## R7. Límite de intentos de login por email (FR-008)

- **Decisión**: tabla `private.login_failures (email_hash bytea, failed_at timestamptz)` con
  SHA-256 del email normalizado (`lower(trim())`). Dos funciones `security definer` en `public`
  con `search_path = ''`, ejecutables por `anon` y `authenticated`:
  `login_is_throttled(p_email text) → boolean` (≥ 5 fallos en los últimos 15 min) y
  `login_register_failure(p_email text)` (inserta y purga filas de más de 15 min).
  La Server Action de login consulta primero, y registra el fallo solo cuando Supabase responde
  "credenciales inválidas".
- **Razón**: Supabase Auth limita por IP, no por email; y su *Password Verification Hook* solo
  se dispara para emails existentes (revelaría su existencia) y requiere plan Teams. La tabla
  guarda hash, no el email, y se vacía sola.
- **Riesgos residuales**: (a) llamar a `login_register_failure` directamente permite bloquear un
  email 15 min, lo mismo que fallar 5 veces en el formulario (aceptado en la clarificación 4);
  (b) quien obtenga la clave publishable puede llamar a Supabase Auth sin pasar por la app y
  saltarse este límite, quedando solo los límites por IP de Supabase. Se mitiga no exponiendo
  la clave al navegador (variables sin prefijo `NEXT_PUBLIC_`).
- **Alternativas**: Upstash/Redis (rechazado: dependencia y datos fuera de la base);
  Password Verification Hook (rechazado: enumeración y plan Teams).

## R8. Límites por IP de Supabase Auth con llamadas desde servidor

- **Decisión**: como todas las llamadas a Auth salen de las funciones de Vercel, Supabase ve
  pocas IP. Se revisan y ajustan los límites de *Auth > Rate Limits* (inicio de sesión,
  registro, emails, verificación) para que no bloqueen a todos los usuarios a la vez; el límite
  por email de R7 es la barrera principal.
- **Razón**: evitar que un pico legítimo o un atacante agoten el cupo compartido.
- **Pendiente de verificación en T0xx**: si Supabase admite reenviar la IP del cliente desde el
  servidor con la clave publishable; si lo admite, se usará.

## R9. No enumeración por tiempo de respuesta (FR-005)

- **Decisión**: las Server Actions de login, registro y recuperación responden tras un tiempo
  mínimo fijo (suelo de 1 s) y con el mismo mensaje en todos los casos.
- **Razón**: Supabase hace bcrypt solo si el usuario existe y envía email solo en registros
  nuevos; el suelo iguala esas diferencias.
- **Alternativas**: tiempos aleatorios (rechazado: se promedian con suficientes muestras).

## R10. Confirmación de email y recuperación: callback

- **Decisión**: plantillas de email con enlace a
  `{{ .SiteURL }}/auth/confirm?token_hash={{ .TokenHash }}&type=<email|recovery>`. Un único
  Route Handler `app/auth/confirm/route.ts` llama a `verifyOtp` y redirige a una ruta fija
  (`/tareas` o `/restablecer`), nunca a un parámetro de la URL. Site URL y lista de redirecciones
  de Supabase = `NEXT_PUBLIC_SITE_URL`; `emailRedirectTo` se construye desde esa variable.
- **Caducidad**: *Email OTP expiration* = 3600 s. Es un ajuste global, por eso la confirmación
  también caduca en 1 h (spec actualizada). Los tokens son de un solo uso por diseño de Supabase.
- **Razón**: es el callback de auth que la Constitución IV permite justificando; el flujo
  `token_hash` funciona aunque el enlace se abra en otro navegador.
- **Alternativas**: flujo PKCE con `code` (rechazado: falla si se abre en otro dispositivo).

## R11. Borrado de cuenta (FR-028, FR-029)

- **Decisión**: función `public.delete_own_account()` (`security definer`, `search_path = ''`,
  solo `authenticated`) que borra `auth.users where id = auth.uid()`; la FK con `on delete
  cascade` borra las tareas y Supabase borra sesiones e identidades. La función exige que el
  JWT contenga en `amr` un método `password` con `timestamp` de hace menos de 5 minutos.
  La Server Action verifica la contraseña con `signInWithPassword` en un cliente sin cookies,
  llama a la función con esa sesión recién creada y después borra las cookies.
- **Razón**: sin clave secret no se puede usar la API admin; la comprobación de `amr` hace que
  la base de datos, no solo la app, exija contraseña reciente (Constitución II).
- **A verificar con pgTAP**: que el rol propietario puede borrar en `auth.users` y que la
  cascada elimina tareas.
- **Alternativas**: API admin con clave secret (prohibido por la constitución); reautenticación
  por código enviado por email (rechazado: la clarificación 2 pide contraseña).

## R12. Recuperación de contraseña (FR-025 a FR-027)

- **Decisión**: `resetPasswordForEmail` (respuesta idéntica + suelo de tiempo de R9). Tras el
  enlace, `/restablecer` pide la nueva contraseña (Zod: mínimo 12), llama a `updateUser` y luego
  a `signOut({ scope: 'global' })`; redirige al login.
- **Razón**: `scope: 'global'` revoca todas las sesiones, y R5 corta su acceso a datos al momento.

## R13. Content-Security-Policy

- **Decisión**: la CSP se genera en `proxy.ts` con un *nonce* por petición
  (`script-src 'self' 'nonce-…' 'strict-dynamic'`, `connect-src 'self'`, `frame-ancestors
  'none'`, `form-action 'self'`, `base-uri 'none'`, `object-src 'none'`). HSTS,
  `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` y `X-Frame-Options: DENY`
  se fijan en `next.config.ts`.
- **Razón**: Next.js inyecta scripts en línea; una CSP estática sin `'unsafe-inline'` en
  `next.config` rompería la hidratación, y con `'unsafe-inline'` no protege de XSS. Todas las
  páginas ya son dinámicas (dependen de la sesión), así que el nonce no cuesta rendimiento.
  `X-Frame-Options` lo exige la constitución aunque `frame-ancestors` lo cubra.
- **Alternativas**: CSP estática en `next.config` (rechazada por lo anterior).

## R14. Estilos y accesibilidad

- **Decisión**: CSS Modules nativos de Next.js y fuente del sistema; formularios HTML con
  Server Actions que funcionan sin JavaScript; errores asociados con `aria-describedby` y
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
- **Riesgo residual**: Vercel (empresa de EE. UU.) procesa en tránsito peticiones y registros;
  los datos se *almacenan* en la UE, como pide la spec, pero el proveedor queda cubierto por su
  DPA y cláusulas contractuales tipo. Se documenta en el registro de tratamientos.

## R17. Pruebas

- **Decisión**: pgTAP con `supabase test db`, simulando usuarios con `set local role
  authenticated` y `set local request.jwt.claims` (incluido `session_id` existente en
  `auth.sessions`); sin librerías auxiliares. Vitest para esquemas Zod y utilidades. Playwright
  contra `supabase start` + `next build && next start`, leyendo los emails en Mailpit.
  `@axe-core/playwright` para SC-006. Cada `describe`/`it`/test pgTAP incluye su `AC-x`.
- **Razón**: Constitución I y III.

## R18. CI/CD

- **Decisión**: GitHub Actions con acciones fijadas por SHA completo. `ci.yml` en cada PR:
  tipos + lint, Vitest, `supabase start` + `supabase test db`, Playwright. `deploy-db.yml`:
  `supabase db push` con el environment `production` (revisores obligatorios); el token de
  acceso y la contraseña de la base viven solo en ese environment. Vercel despliega la app por
  su integración de Git.
- **Razón**: Constitución II y III; las credenciales de despliegue nunca llegan al runtime.
