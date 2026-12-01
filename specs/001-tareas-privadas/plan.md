# Implementation Plan: TaskVault — lista de tareas personal y privada

**Branch**: `001-tareas-privadas` | **Date**: 2026-12-01 | **Spec**: [spec.md](./spec.md)

**Input**: Feature specification from `/specs/001-tareas-privadas/spec.md`

## Summary

Aplicación web de tareas personales donde la privacidad la garantiza la base de datos: Next.js
(App Router, Server Components y Server Actions) habla con Supabase **solo desde el servidor**,
con la clave publishable y la sesión del usuario en cookies httpOnly. Cada tarea pertenece a su
usuario por RLS forzado, permisos por columna y una comprobación de sesión viva; los límites
(título 1–200, 500 tareas, 5 intentos de login en 15 min) se aplican en la base de datos además
de en Zod. Todo se aloja en la UE (Supabase Frankfurt, Vercel `fra1`).

## Technical Context

**Language/Version**: TypeScript estricto (`strict: true`) sobre Node.js LTS; SQL (PostgreSQL 15+ de Supabase)

**Primary Dependencies**: Next.js (última estable, ≥ 16, versión exacta fijada), React, `@supabase/ssr`, `@supabase/supabase-js`, Zod — justificación en [Dependencias](#dependencias-constitución-iv)

**Storage**: Supabase Postgres (`eu-central-1`): `public.tasks`, `private.login_failures`; usuarios y sesiones en `auth.*` gestionados por Supabase Auth

**Testing**: pgTAP (`supabase test db`), Vitest, Playwright + `@axe-core/playwright`; cada test cita su `AC-x`

**Target Platform**: Navegadores modernos de móvil (≥ 320 px) y escritorio; despliegue en Vercel (`fra1`)

**Project Type**: Aplicación web (un solo proyecto Next.js + carpeta `supabase/`)

**Performance Goals**: lista de 500 tareas visible en < 2 s (SC-005); cambios reflejados en < 1 s (SC-004)

**Constraints**: sin API propia; el navegador no habla con Supabase; clave secret prohibida; datos almacenados en la UE; WCAG 2.1 AA; respuestas de auth con suelo de 1 s (FR-005)

**Scale/Scope**: ≤ 500 tareas por usuario; 6 páginas, 1 Route Handler, 9 Server Actions, 1 tabla de negocio

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principio | Comprobación | Antes | Después del diseño |
|-----------|--------------|-------|--------------------|
| I. La spec manda | Toda funcionalidad sale de un AC/FR de spec.md; cada AC tendrá un test que lo nombra (research R17). Los cambios de diseño que afectaban a la spec (puntos de código, caducidad de 1 h) se hicieron primero en spec.md | ✅ | ✅ |
| II. Seguridad por defecto | RLS `enable` + `force` en `public.tasks` y también en `private.login_failures` (sin políticas = denegar); clave secret no usada en ningún sitio; autorización en RLS; Zod en todas las Server Actions; solo `.env.example` versionado; CSP + HSTS + X-Frame-Options en todas las respuestas; mensajes genéricos (FR-003, FR-020); acciones de GitHub fijadas por SHA | ✅ | ✅ |
| III. Test primero | Orden de tareas: migraciones + pgTAP en rojo → verde, y solo entonces UI; tests de AC en rojo antes de implementar; CI bloquea el merge | ✅ | ✅ |
| IV. Simplicidad | Cada dependencia justificada abajo; sin Route Handlers salvo `/auth/confirm` (callback de auth, justificado en Complexity Tracking) | ✅ | ✅ |
| V. Trazabilidad | Commits con `T0xx` y `AC-x`; PR lista tareas y criterios (aplica en `/speckit-tasks` e implementación) | ✅ | ✅ |

Sin violaciones sin justificar.

## Modelo de amenazas (STRIDE)

Activos: tareas de cada usuario, credenciales y sesiones, y el dato de si un email tiene cuenta.
Límites de confianza: navegador ↔ Vercel (HTTPS), Vercel ↔ Supabase (HTTPS + JWT del usuario),
y cualquier cliente que obtenga la clave publishable ↔ Supabase (la barrera es RLS).

| ID | Categoría | Amenaza | Mitigación | AC / FR |
|----|-----------|---------|------------|---------|
| S1 | Suplantación | Fuerza bruta o credential stuffing contra una cuenta | Contraseña ≥ 12; 5 fallos / 15 min por email → espera de 15 min, igual exista o no (R7); límites por IP de Supabase (R8) | AC-1, AC-2, FR-008 |
| S2 | Suplantación | Robo y reutilización de la cookie de sesión | Cookies `httpOnly`, `Secure`, `SameSite=Lax`; HSTS; RLS exige sesión viva en `auth.sessions` (R5); caducidad 7 d inactividad / 30 d máx. (R6) | AC-4, FR-027, FR-030 |
| S3 | Suplantación | Registrarse con un email ajeno | La cuenta no se activa sin confirmar el email | AC-1 |
| S4 | Suplantación | Enlace de email manipulado o redirección abierta | Site URL fija `NEXT_PUBLIC_SITE_URL`, lista de redirecciones de Supabase, destinos fijos en `/auth/confirm`, token de un solo uso y 1 h (R10) | AC-1, FR-026 |
| T1 | Manipulación | Cambiar `id`/`user_id` en una petición para tocar tareas ajenas | RLS con `(select auth.uid()) = user_id`; `user_id` por defecto `auth.uid()` y sin grant de escritura; `update` solo de `done` | AC-9 |
| T2 | Manipulación | Títulos fuera de rango o con código (XSS persistente) | Zod + CHECK en Postgres (R4); React escapa el texto; CSP con nonce (R13) | AC-5, FR-014 |
| T3 | Manipulación | CSRF contra Server Actions | Next.js compara `Origin` con `Host` en Server Actions; cookies `SameSite=Lax`; `form-action 'self'` | AC-9, AC-10 |
| T4 | Manipulación | Código o migraciones maliciosas vía CI | Acciones por SHA, `pnpm install --frozen-lockfile`, migraciones a producción solo con aprobación manual (environment `production`) | Constitución II |
| R1 | Repudio | No poder reconstruir accesos o cambios de cuenta | Registro de auditoría de Supabase Auth (logins, registros, recuperación, borrado). Las tareas no se auditan: aceptado por ser datos personales sin valor probatorio | FR-008, FR-028 |
| I1 | Divulgación | Saber si un email tiene cuenta (login, registro, recuperación, límite de intentos) | Mensajes idénticos + suelo de 1 s (R9); el límite cuenta también emails inexistentes | AC-2, FR-005, FR-025 |
| I2 | Divulgación | Leer tareas ajenas o sin sesión | RLS forzado, `revoke` a `anon`, respuesta "Tarea no encontrada" igual para ajena e inexistente | AC-9, AC-10, FR-017 |
| I3 | Divulgación | Fuga de credenciales privilegiadas | Clave secret sin uso; publishable solo en servidor; secretos solo en Vercel/GitHub environments | AC-10 |
| I4 | Divulgación | Errores con trazas, SQL o nombres de tablas | Traducción de códigos de error a mensajes fijos (contracts/database.md) | FR-020 |
| I5 | Divulgación | Clickjacking o fuga por `Referer` | `frame-ancestors 'none'`, `X-Frame-Options: DENY`, `Referrer-Policy` | — |
| I6 | Divulgación | Datos interceptados o almacenados fuera de la UE | HTTPS + HSTS; Supabase `eu-central-1`, Vercel `fra1` (R16) | FR-023, FR-024 |
| D1 | Denegación | Llenar la base de datos de tareas | Límite de 500 con trigger y `pg_advisory_xact_lock` | AC-11 |
| D2 | Denegación | Bloquear a la víctima fallando su login | Bloqueo máximo de 15 min, nunca indefinido (riesgo residual aceptado en la clarificación 4) | FR-008 |
| D3 | Denegación | Bombardeo de emails (registro, recuperación) | Límites de envío de Supabase Auth; SMTP propio con cuota (R15) | AC-1, FR-025 |
| D4 | Denegación | Agotar los límites por IP de Supabase, compartidos por todos al llamar desde Vercel | Ajuste de límites (R8) y límite por email como barrera principal | FR-008 |
| E1 | Elevación | Abusar de funciones `security definer` | `search_path = ''`, `revoke execute from public`, grants mínimos; `delete_own_account` atada a `auth.uid()` y a `amr` password < 5 min (R11) | FR-028, AC-9 |
| E2 | Elevación | Usar la clave publishable para llamar directamente a la Data API o a Auth | RLS y grants protegen los datos igual (AC-10). **Residual**: saltarse el límite por email de la app llamando a Auth directamente; mitigado no exponiendo la clave al navegador (R7) | AC-10, FR-008 |

## Dependencias (Constitución IV)

| Paquete | Tipo | Por qué es necesario | Alternativa descartada |
|---------|------|----------------------|------------------------|
| `next`, `react`, `react-dom` | runtime | Stack fijado por la constitución | — |
| `@supabase/ssr` | runtime | Sesión de Supabase en cookies httpOnly en Server Components, Server Actions y proxy | Gestionar cookies y refresco de tokens a mano (más código y riesgo) |
| `@supabase/supabase-js` | runtime | Cliente de Auth y Data API; dependencia requerida por `@supabase/ssr` | `fetch` a mano contra la REST de Supabase |
| `zod` | runtime | Validación en servidor exigida por la constitución | — |
| `typescript`, `@types/node`, `@types/react`, `@types/react-dom` | dev | TypeScript estricto | — |
| `eslint`, `eslint-config-next` | dev | Puerta de lint en CI (reglas de Next.js y hooks de React) | Sin lint (se pierden errores de hooks y de seguridad básicos) |
| `vitest` | dev | Tests unitarios de esquemas Zod y utilidades (AC-5) | Ejecutor nativo de Node (sin soporte directo de TS/alias del proyecto) |
| `@playwright/test` | dev | E2E de los flujos de AC-1 a AC-11 en móvil y escritorio | — |
| `@axe-core/playwright` | dev | Comprobación automática de WCAG 2.1 AA (SC-006) | Solo revisión manual (no bloquea en CI) |
| `supabase` (CLI) | dev | Stack local, migraciones y `supabase test db` con versión fijada | Instalación global sin versión fijada |

No se añaden: librerías de UI o CSS (CSS Modules nativos), de fechas, de rate limiting ni de auth.

## Project Structure

### Documentation (this feature)

```text
specs/001-tareas-privadas/
├── plan.md              # Este fichero
├── research.md          # Fase 0: decisiones R1–R18
├── data-model.md        # Fase 1: tablas, triggers, permisos y estados
├── quickstart.md        # Fase 1: cómo validar de principio a fin
├── contracts/
│   ├── database.md      # Qué puede hacer cada rol en la base de datos
│   └── ui-and-actions.md # Rutas, Server Actions y callback de auth
└── tasks.md             # Fase 2 (/speckit-tasks)
```

### Source Code (repository root)

```text
src/
├── proxy.ts                     # refresco de sesión, redirecciones (AC-3) y CSP con nonce
├── app/
│   ├── layout.tsx
│   ├── page.tsx                 # redirige a /tareas o /login
│   ├── registro/ login/ recuperar/ restablecer/
│   │   └── page.tsx
│   ├── (auth)/actions.ts        # signUp, signIn, signOut, requestPasswordReset, resetPassword
│   ├── tareas/
│   │   ├── page.tsx
│   │   └── actions.ts           # createTask, toggleTask, deleteTask
│   ├── cuenta/
│   │   ├── page.tsx
│   │   └── actions.ts           # deleteAccount
│   └── auth/confirm/route.ts    # único Route Handler (callback de email)
└── lib/
    ├── supabase/server.ts       # createServerClient con cookies
    ├── validation.ts            # esquemas Zod
    ├── errors.ts                # códigos de BD → mensajes en español
    └── min-duration.ts          # suelo de 1 s para respuestas de auth

supabase/
├── config.toml                  # auth: OTP 3600 s, plantillas, URLs, límites
├── migrations/                  # tasks + RLS, login_failures, delete_own_account
└── tests/                       # pgTAP (*.test.sql), uno por bloque de contracts/database.md

tests/
├── unit/                        # Vitest
└── e2e/                         # Playwright + axe

.github/workflows/ci.yml, deploy-db.yml
next.config.ts                   # cabeceras de seguridad estáticas
vercel.json                      # regions: ["fra1"]
.env.example
```

**Structure Decision**: un único proyecto Next.js con la carpeta `supabase/` al lado, porque no hay
backend separado (Server Actions) y las migraciones y sus tests pgTAP deben versionarse con el código.

## Desviaciones respecto a la propuesta técnica

| Propuesta | Plan | Motivo |
|-----------|------|--------|
| `grant update (title, done)` | `grant update (done)` | Editar el título está fuera de alcance; mínimo privilegio (R3) |
| Columnas `done`, `created_at`, `updated_at` | Se añade `completed_at` | La clarificación 5 ordena las completadas por fecha de completado (R2) |
| CSP en `next.config` | CSP con nonce en `proxy.ts`; el resto de cabeceras en `next.config` | Una CSP estática rompe los scripts en línea de Next.js o exige `'unsafe-inline'` (R13) |
| Políticas `(select auth.uid()) = user_id` | Además `(select private.session_is_active())` | Que cerrar sesión invalide de verdad un token copiado (AC-4, R5) |

## Riesgos y verificaciones pendientes

- **Plan de Supabase**: la caducidad por inactividad y el time-box de sesión (FR-030) requieren el plan Pro.
- **Mensaje "Confirma tu email"**: se mostrará solo si se verifica que Supabase comprueba la contraseña antes de rechazar por email sin confirmar; si no, se usará el mensaje genérico de AC-2.
- **IP del cliente hacia Supabase Auth** (R8): comprobar si se puede reenviar; si no, ajustar límites.
- **Borrado en `auth.users` desde `security definer`** (R11): confirmarlo con pgTAP antes de construir `/cuenta`.
- **Vercel procesa tráfico fuera de la UE en tránsito** (R16): los datos se almacenan en la UE; queda cubierto por el DPA del proveedor.

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| Route Handler `app/auth/confirm/route.ts` | Los enlaces de confirmación y recuperación llegan como `GET` con `token_hash` y deben verificarse en servidor y fijar cookies antes de redirigir | Una página Server Component no puede fijar cookies; es el caso "callback de auth" que la Constitución IV permite |
