# Constitución de TaskVault

## Principios fundamentales

### I. La especificación manda (NO NEGOCIABLE)

- NO DEBE escribirse código sin una historia de usuario y al menos un criterio de aceptación
  identificado (`AC-x`) en `specs/`.
- Todo cambio de comportamiento DEBE empezar modificando la spec correspondiente; el código
  se ajusta después.
- Cada `AC-x` DEBE tener al menos un test que lo cite por su identificador (en el nombre o
  descripción del test).

**Razón**: la spec es la única fuente de verdad; un AC sin test no es verificable y un código
sin AC no está justificado.

### II. Seguridad por defecto (NO NEGOCIABLE)

- RLS DEBE estar activado en todas las tablas del esquema `public`, con política de denegar
  por defecto: sin política explícita, no hay acceso.
- La clave secret de Supabase (`sb_secret_`) NUNCA DEBE llegar al navegador ni a variables
  `NEXT_PUBLIC_`. Esta aplicación NO DEBE usarla en runtime.
- La autorización se decide en la base de datos (RLS), no en el frontend. Las comprobaciones
  en la interfaz son solo de usabilidad.
- Toda entrada DEBE validarse en servidor con Zod antes de usarse.
- NO DEBE haber secretos en el repositorio; solo se versiona `.env.example` con valores vacíos
  o ficticios.
- Todas las respuestas DEBEN incluir cabeceras de seguridad: `Content-Security-Policy`,
  `Strict-Transport-Security` y `X-Frame-Options`.
- Los mensajes de error NO DEBEN revelar si un email existe ni detalles internos (trazas,
  SQL, nombres de tablas).
- Las acciones de GitHub DEBEN fijarse por SHA completo de commit, no por etiqueta ni rama.

**Razón**: una app de datos personales en un BaaS público solo es segura si el control vive
en la base de datos y ninguna credencial privilegiada sale del servidor.

### III. Test primero (NO NEGOCIABLE)

- Las políticas RLS DEBEN probarse con pgTAP antes de construir la interfaz que las usa.
- Los tests de cada AC DEBEN escribirse y fallar antes de implementar.
- Un CI en rojo bloquea el merge; NO DEBE saltarse ni desactivarse un check para fusionar.

**Razón**: probar primero la capa que decide la autorización evita que la UI enmascare
agujeros de seguridad.

### IV. Simplicidad

- NO DEBE añadirse ninguna dependencia nueva sin justificarla en el `plan.md` de la feature.
- Se DEBEN usar Server Components y Server Actions. NO DEBE crearse una API propia (Route
  Handlers) salvo necesidad justificada en `plan.md` (p. ej., webhooks o callbacks de auth).

**Razón**: cada dependencia y cada endpoint es superficie de ataque y mantenimiento.

### V. Trazabilidad

- Cada commit DEBE referenciar la tarea (`T0xx`) y, si aplica, el criterio (`AC-x`).
- Cada PR DEBE listar las tareas y criterios que cubre.

**Razón**: permite recorrer el camino spec → tarea → commit → test en ambos sentidos.

## Stack y restricciones técnicas

- Frontend y servidor: Next.js (App Router) desplegado en Vercel.
- Datos y autenticación: Supabase (Postgres con RLS). En runtime solo se usa la clave
  publicable junto con la sesión del usuario.
- Validación: Zod en el servidor.
- Tests de base de datos: pgTAP.
- Variables de entorno: definidas en Vercel y en `.env.local` (ignorado por git); documentadas
  en `.env.example`.

## Flujo de desarrollo y puertas de calidad

1. Spec (`/speckit-specify`) con historias y `AC-x` → plan (`plan.md`) → tareas (`T0xx`).
2. Tests pgTAP de RLS y tests de AC en rojo → implementación → tests en verde.
3. PR contra `main` con referencias `T0xx`/`AC-x`; el merge exige CI en verde.
4. La revisión del PR DEBE verificar el cumplimiento de esta constitución; cualquier
   excepción se documenta en `plan.md` con su justificación.

## Gobernanza

- Esta constitución prevalece sobre cualquier otra práctica o guía del proyecto.
- Cualquier cambio a la constitución DEBE hacerse en un PR propio, sin mezclar con código
  de features, e incluir el motivo del cambio.
- Versionado semántico:
  - MAJOR: eliminar o redefinir de forma incompatible un principio o regla de gobernanza.
  - MINOR: añadir un principio o sección, o ampliar materialmente una guía.
  - PATCH: aclaraciones, redacción o erratas sin cambio semántico.
- Cada enmienda DEBE actualizar la versión y la fecha de última enmienda.

**Versión**: 1.0.0 | **Ratificada**: 2026-12-01 | **Última enmienda**: 2026-12-01
