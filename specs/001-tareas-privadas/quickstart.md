# Quickstart: validar TaskVault 001

## Requisitos

- Node.js LTS, pnpm, Docker (para el stack local de Supabase) y Supabase CLI.
- Copiar `.env.example` a `.env.local` y rellenar con los valores que imprime `supabase start`:
  `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` (sin prefijo `NEXT_PUBLIC_`: solo servidor),
  `NEXT_PUBLIC_SITE_URL=http://localhost:3000` y `NEXT_PUBLIC_TURNSTILE_SITE_KEY` con la site key
  de prueba de Cloudflare. La clave secreta de prueba de Turnstile la lee `supabase/config.toml`
  de la variable `SUPABASE_AUTH_CAPTCHA_SECRET` (research R7).

## Puesta en marcha

```bash
pnpm install
supabase start          # Postgres, Auth y Mailpit (http://localhost:54324)
supabase db reset       # aplica las migraciones de supabase/migrations
pnpm build && pnpm start
```

## Pruebas automáticas

```bash
supabase test db        # pgTAP: contrato de contracts/database.md (AC-4, AC-5, AC-9, AC-10, AC-11, FR-028)
pnpm test               # Vitest: esquemas Zod (AC-5, contraseña ≥ 12)
pnpm test:e2e           # Playwright + axe: flujos AC-1 a AC-11 y WCAG (SC-006)
```

Resultado esperado: todo en verde; cada test muestra su `AC-x` en el nombre. Las mediciones de
tiempo (SC-004, SC-005) solo aparecen como avisos en el informe de Playwright.

## Validación manual (por criterio)

| # | Pasos | Resultado esperado |
|---|-------|--------------------|
| AC-1 | Registrarse con contraseña de 11 caracteres; después con 12 | Rechazo por longitud; luego mensaje genérico y email en Mailpit. Login antes de confirmar falla; tras abrir el enlace, entra |
| AC-1 / AC-2 | Abrir un enlace de confirmación ya usado y pedir «Reenviar enlace» con un email pendiente, uno confirmado y uno inexistente | Mismo mensaje en los tres casos; solo el pendiente recibe un enlace nuevo |
| AC-4 | Revocar la sesión en el servidor y abrir `/tareas` | Redirige a `/login` con «Tu sesión ha caducado. Vuelve a iniciar sesión.» |
| AC-2 | Login con email inexistente y con contraseña errónea; registrarse dos veces con el mismo email | Mismo mensaje y tiempo de respuesta similar (~1 s) en cada pareja |
| FR-008 | Llamar a `POST /auth/v1/token?grant_type=password` con la clave publishable y credenciales correctas, sin `captcha_token`; repetir con un email inexistente | Rechazada en ambos casos con la misma respuesta |
| SC-004 / SC-005 | **En el preview** (conectado a `taskvault-staging`): abrir la lista con 500 tareas; crear una tarea | Lista completa en < 2 s; la tarea nueva aparece en < 1 s. Esta es la verificación que cuenta |
| AC-3 | Sin sesión, abrir `/tareas` | Redirige a `/login` |
| AC-4 | Copiar la cookie de sesión, cerrar sesión y reutilizar la cookie | `/tareas` redirige a `/login`; ningún dato |
| AC-5 | Crear "  Comprar pan  ", "", "   " y 201 caracteres | Se guarda "Comprar pan"; las otras se rechazan con mensaje claro |
| AC-6 / AC-7 | Crear A, B, C; completar A y luego C; desmarcar A | Orden: B, A (pendientes por creación) y C (completada) |
| AC-8 | Borrar una tarea y cancelar; borrar y confirmar | Cancelar no cambia nada; confirmar la elimina para siempre |
| AC-9 | Con dos cuentas, enviar desde B la acción `toggleTask`/`deleteTask` con el `id` de una tarea de A | "Tarea no encontrada"; la tarea de A no cambia |
| AC-10 | Con la clave publishable y sin sesión, consultar `tasks` directamente contra Supabase | Error de permisos, sin datos |
| AC-11 | Sembrar 500 tareas e intentar crear otra | Mensaje de límite; siguen siendo 500 |
| FR-025–027 | Pedir recuperación (email existente e inexistente), usar el enlace, cambiar contraseña; reutilizar el enlace | Respuesta idéntica; la otra sesión abierta pierde el acceso; el enlace reutilizado se rechaza |
| FR-028/029 | En `/cuenta`, borrar con contraseña errónea y luego con la correcta | Primero error y nada borrado; después la cuenta y sus tareas desaparecen y el login falla |
| Cabeceras | `curl -sI http://localhost:3000/login` | CSP con nonce, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy |
| FR-021/022 | Recorrer los flujos a 320 px y solo con teclado | Sin scroll horizontal; foco visible; errores leídos por el lector de pantalla |
