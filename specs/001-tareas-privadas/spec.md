# Feature Specification: TaskVault — lista de tareas personal y privada

**Feature Branch**: `001-tareas-privadas`

**Created**: 2026-12-01

**Status**: Draft

**Input**: User description: "TaskVault: lista de tareas personal. Cada persona tiene la garantía de que nadie más puede ver ni tocar sus tareas. HU-1 Acceso (AC-1 a AC-4), HU-2 Gestionar tareas (AC-5 a AC-8), HU-3 Privacidad (AC-9 a AC-11), todas P1. Requisitos no funcionales: móvil y escritorio, WCAG 2.1 AA, HTTPS, datos en la UE. Fuera de alcance: compartir tareas, fechas límite, etiquetas, login con redes sociales, app nativa."

## Clarifications

### Session 2026-12-01

- Q: ¿Debe esta versión incluir la recuperación de contraseña («he olvidado mi contraseña») mediante un enlace enviado por email? → A: Sí: respuesta idéntica exista o no el email, enlace de un solo uso que caduca en 1 h, y al cambiar la contraseña se cierran todas las sesiones.
- Q: ¿Debe el usuario poder borrar su propia cuenta y todas sus tareas desde la aplicación? → A: Sí, desde la app, con confirmación y contraseña; borrado inmediato y definitivo de cuenta y tareas, cerrando todas las sesiones.
- Q: ¿Cuánto tiempo debe mantenerse abierta una sesión antes de pedir de nuevo la contraseña? → A: Caduca tras 7 días sin actividad y, como máximo, a los 30 días aunque haya actividad.
- Q: ¿Qué debe ocurrir cuando alguien falla el login muchas veces seguidas con el mismo email? → A: Tras 5 fallos en 15 min para un mismo email, se rechazan los intentos durante 15 min con un mensaje genérico de «demasiados intentos», exista o no el email. *(Sustituida por la respuesta sobre CAPTCHA de más abajo.)*
- Q: En el grupo de tareas completadas, ¿«las más recientes primero» se refiere a las creadas más recientemente o a las completadas más recientemente? → A: Pendientes por fecha de creación; completadas por fecha de completado, la más reciente primero.
- Q: ¿Se mantiene el límite de intentos de login por email (FR-008)? → A: No. Se sustituye por un CAPTCHA verificado por el proveedor de autenticación en registro e inicio de sesión. Motivo: un contador en la aplicación se puede saltar llamando directamente al endpoint de login del proveedor con la clave publishable, y el bloqueo por email permite a un tercero bloquear cuentas ajenas.

## User Scenarios & Testing *(mandatory)*

### HU-1 - Acceso (Priority: P1)

Como visitante quiero crear una cuenta e iniciar sesión para tener mis tareas guardadas de forma privada.

**Why this priority**: sin cuenta no hay forma de asociar tareas a una persona ni de garantizar su privacidad; es la puerta de entrada a todo lo demás.

**Independent Test**: se puede probar por sí sola registrando una cuenta, confirmando el email, iniciando y cerrando sesión, y comprobando que la página de tareas solo es accesible con sesión.

**Acceptance Scenarios**:

1. **AC-1** — **Given** un visitante en la página de registro, **When** se registra con un email válido y una contraseña de al menos 12 caracteres, **Then** se crea la cuenta en estado pendiente, se envía un email de confirmación y la cuenta no permite iniciar sesión hasta que se confirme el email.
   - **Given** un visitante en la página de registro, **When** introduce una contraseña de menos de 12 caracteres, **Then** el registro se rechaza indicando el requisito de longitud mínima.
2. **AC-2** — **Given** un visitante en la página de login, **When** introduce un email no registrado o una contraseña incorrecta, **Then** ve exactamente el mensaje "Email o contraseña incorrectos", idéntico en ambos casos.
   - **Given** un visitante en la página de registro, **When** se registra con un email que ya tiene cuenta, **Then** recibe la misma respuesta que si el email fuera nuevo, sin indicio de que ya existe.
3. **AC-3** — **Given** un visitante sin sesión, **When** accede directamente a la página de tareas, **Then** es redirigido al login sin ver ninguna tarea.
4. **AC-4** — **Given** un usuario con sesión iniciada, **When** cierra sesión, **Then** la sesión de ese dispositivo queda invalidada y, si intenta volver a la página de tareas (incluido con el botón "atrás"), es redirigido al login.

---

### HU-2 - Gestionar tareas (Priority: P1)

Como usuario quiero crear, completar y borrar mis tareas.

**Why this priority**: es el valor central del producto; sin gestión de tareas la cuenta no sirve para nada.

**Independent Test**: con un usuario ya autenticado, se puede probar creando varias tareas, marcándolas y desmarcándolas, comprobando el orden de la lista y borrando alguna.

**Acceptance Scenarios**:

1. **AC-5** — **Given** un usuario con sesión, **When** crea una tarea con un título que, tras quitar los espacios de los extremos, tiene entre 1 y 200 caracteres, **Then** la tarea se guarda con el título recortado y aparece en la lista como pendiente.
   - **Given** un usuario con sesión, **When** intenta crear una tarea con un título vacío, solo de espacios o de más de 200 caracteres tras el recorte, **Then** la tarea no se crea y se muestra un mensaje claro que indica el motivo y el rango permitido.
2. **AC-6** — **Given** un usuario con tareas pendientes y completadas, **When** ve su lista, **Then** aparecen primero todas las pendientes, de la creada más recientemente a la más antigua, y después todas las completadas, de la completada más recientemente a la más antigua.
3. **AC-7** — **Given** una tarea pendiente, **When** el usuario la marca como completada, **Then** pasa al grupo de completadas; **and Given** una tarea completada, **When** la desmarca, **Then** vuelve al grupo de pendientes.
4. **AC-8** — **Given** una tarea existente, **When** el usuario pulsa borrar, **Then** se le pide confirmación; si confirma, la tarea se elimina de forma definitiva y no se puede recuperar; si cancela, la tarea permanece intacta.

---

### HU-3 - Privacidad (Priority: P1)

Como usuario quiero la certeza de que nadie más ve mis tareas.

**Why this priority**: es la promesa diferencial del producto; un fallo aquí invalida la propuesta de valor entera.

**Independent Test**: con dos cuentas (A y B) con tareas propias, se puede probar intentando desde B leer, modificar y borrar tareas de A (incluso alterando identificadores y peticiones), y sin sesión intentando leer o escribir cualquier tarea.

**Acceptance Scenarios**:

1. **AC-9** — **Given** dos usuarios A y B con tareas, **When** B intenta leer, modificar o borrar una tarea de A, incluso manipulando peticiones o identificadores, **Then** la operación no tiene ningún efecto y B no obtiene ningún dato de la tarea de A (ni siquiera la confirmación de que existe).
2. **AC-10** — **Given** un visitante sin sesión, **When** intenta leer, crear, modificar o borrar cualquier tarea por cualquier vía, **Then** la operación se rechaza y no se devuelve ningún dato.
3. **AC-11** — **Given** un usuario con 500 tareas, **When** intenta crear otra, **Then** la tarea no se crea y se le muestra un mensaje claro indicando que ha alcanzado el máximo de 500 tareas.

---

### Edge Cases

- Título con espacios solo en los extremos (p. ej. "  Comprar pan  "): se guarda "Comprar pan".
- Título de exactamente 200 caracteres tras el recorte: se acepta; de 201: se rechaza (AC-5).
- Título con caracteres multibyte (acentos, emojis): la longitud se cuenta en caracteres Unicode (puntos de código), no en bytes; un emoji compuesto (p. ej. una familia o una bandera) puede contar como varios caracteres.
- Título que contiene código o marcado (p. ej. `<script>`): se guarda y se muestra como texto literal, nunca se interpreta.
- Usuario con exactamente 499 tareas: puede crear una más; con 500 no (AC-11). Borrar una tarea libera hueco.
- Dos creaciones simultáneas con 499 tareas: solo una debe tener éxito; el límite nunca se supera.
- Intento de login con cuenta registrada pero no confirmada: no se permite el acceso (AC-1).
- Enlace de confirmación caducado o ya usado: se informa de que no es válido y se ofrece un formulario «Reenviar enlace» que responde con el mismo mensaje genérico exista o no la cuenta (mismo principio que AC-2).
- Borrado de cuenta con contraseña incorrecta: no se borra nada y se informa del error; tras el borrado, intentar iniciar sesión con esas credenciales da "Email o contraseña incorrectos".
- Enlace de recuperación de contraseña caducado (más de 1 h) o ya usado: se rechaza, se informa de que no es válido y se ofrece solicitar otro.
- Doble clic en "crear" o en "borrar": no se crean tareas duplicadas ni se produce un error visible.
- Sesión caducada o revocada mientras se usa la aplicación: la siguiente página o acción redirige al login con el aviso «Tu sesión ha caducado. Vuelve a iniciar sesión.»
- Usuario con sesión que visita login o registro: se le lleva a su lista de tareas.
- Lista vacía: se muestra un estado vacío que invita a crear la primera tarea.
- Registro, login o recuperación sin CAPTCHA válido, ya sea desde el formulario o llamando directamente al proveedor de autenticación: se rechaza, aunque las credenciales sean correctas, con el mismo mensaje exista o no el email (FR-008).
- Intentos repetidos de registro, login o recuperación: los intentos repetidos están limitados por el proveedor de autenticación y el CAPTCHA; los mensajes son idénticos exista o no el email.

## Requirements *(mandatory)*

### Functional Requirements

**Acceso (HU-1)**

- **FR-001** (AC-1): El sistema DEBE permitir registrarse con email y contraseña de al menos 12 caracteres.
- **FR-002** (AC-1): El sistema DEBE enviar un email de confirmación y NO DEBE permitir iniciar sesión hasta que la cuenta esté confirmada.
- **FR-003** (AC-2): Ante credenciales incorrectas, el sistema DEBE mostrar exactamente "Email o contraseña incorrectos", sin distinguir entre email inexistente y contraseña errónea.
- **FR-004** (AC-2): El registro DEBE producir la misma respuesta visible exista o no el email.
- **FR-005** (AC-2): Las respuestas de login y registro NO DEBEN permitir deducir si un email existe por diferencias de contenido ni de tiempo de respuesta apreciables.
- **FR-006** (AC-3): El sistema DEBE redirigir al login a cualquier visitante sin sesión que acceda a la página de tareas.
- **FR-007** (AC-4): El sistema DEBE permitir cerrar sesión, invalidando la sesión del dispositivo actual de modo que no pueda reutilizarse.
- **FR-008**: El registro y el inicio de sesión DEBEN exigir un CAPTCHA verificado por el proveedor de autenticación; comportamiento y mensajes idénticos exista o no el email.
- **FR-025**: El sistema DEBE permitir solicitar la recuperación de contraseña indicando un email; la respuesta visible DEBE ser idéntica exista o no el email (mismo principio que AC-2). La solicitud también exige el CAPTCHA de FR-008, porque el proveedor lo aplica a la recuperación.
- **FR-026**: El enlace de recuperación DEBE ser de un solo uso y caducar 1 hora después de enviarse; la nueva contraseña DEBE cumplir el mínimo de 12 caracteres.
- **FR-027**: Al cambiar la contraseña mediante recuperación, el sistema DEBE invalidar todas las sesiones abiertas del usuario en cualquier dispositivo.
- **FR-028**: El usuario DEBE poder borrar su cuenta desde la aplicación tras confirmar la acción e introducir su contraseña actual.
- **FR-029**: El borrado de cuenta DEBE ser inmediato y definitivo: elimina la cuenta y todas sus tareas, invalida todas sus sesiones y, tras él, el email queda libre para un registro nuevo.
- **FR-030**: Una sesión DEBE caducar tras 7 días sin actividad y, en cualquier caso, 30 días después de iniciarse; tras caducar, el usuario debe volver a iniciar sesión.

**Gestión de tareas (HU-2)**

- **FR-009** (AC-5): El sistema DEBE permitir crear tareas con un título que, tras eliminar los espacios de los extremos, tenga entre 1 y 200 caracteres.
- **FR-010** (AC-5): El sistema DEBE rechazar títulos fuera de rango con un mensaje claro que indique el motivo y el rango válido, y DEBE aplicar esta validación en servidor aunque la interfaz también la haga.
- **FR-011** (AC-6): La lista DEBE mostrar primero las tareas pendientes y después las completadas. Las pendientes se ordenan por fecha de creación y las completadas por fecha de completado, en ambos casos de la más reciente a la más antigua.
- **FR-031** (AC-7): Al marcar una tarea como completada, el sistema DEBE registrar la fecha de completado; al desmarcarla, esa fecha DEBE eliminarse y la tarea vuelve a su posición entre las pendientes según su fecha de creación.
- **FR-012** (AC-7): El sistema DEBE permitir marcar una tarea como completada y desmarcarla para volver a pendiente.
- **FR-013** (AC-8): El sistema DEBE pedir confirmación antes de borrar una tarea y, si se confirma, eliminarla de forma definitiva y no recuperable.
- **FR-014**: Los títulos DEBEN mostrarse siempre como texto literal, sin interpretar ningún marcado o código que contengan.

**Privacidad (HU-3)**

- **FR-015** (AC-9): Cada tarea DEBE pertenecer a un único usuario, y solo ese usuario puede leerla, modificarla o borrarla.
- **FR-016** (AC-9): La autorización DEBE comprobarse en el servidor en cada operación, con independencia de lo que envíe el cliente; el propietario de una tarea nueva DEBE ser siempre el usuario de la sesión, nunca un valor proporcionado en la petición.
- **FR-017** (AC-9): Un intento de acceso a una tarea ajena DEBE responderse igual que si la tarea no existiera.
- **FR-018** (AC-10): Sin sesión válida, el sistema DEBE rechazar toda lectura o escritura de tareas.
- **FR-019** (AC-11): El sistema DEBE impedir que un usuario tenga más de 500 tareas, también ante peticiones simultáneas, mostrando un mensaje claro al alcanzar el límite.
- **FR-020**: Los mensajes de error NO DEBEN revelar detalles internos del sistema.

**No funcionales**

- **FR-021**: La aplicación DEBE ser usable en móvil (desde 320 px de ancho) y en escritorio sin desplazamiento horizontal.
- **FR-022**: La aplicación DEBE cumplir WCAG 2.1 nivel AA (incluido uso completo con teclado, lector de pantalla, contraste suficiente y mensajes de error asociados a su campo).
- **FR-023**: Toda la comunicación DEBE realizarse por HTTPS; las peticiones por HTTP DEBEN redirigirse a HTTPS.
- **FR-024**: Los datos de usuarios y tareas DEBEN almacenarse en la Unión Europea.

### Key Entities

- **Usuario**: persona con cuenta. Atributos: email (único), contraseña (nunca almacenada en claro), estado de confirmación del email, fecha de alta.
- **Tarea**: elemento de la lista de un usuario. Atributos: título (1–200 caracteres), estado (pendiente/completada), fecha de creación, fecha de completado (solo si está completada). Pertenece a exactamente un Usuario; un Usuario tiene entre 0 y 500 Tareas.
- **Sesión**: acceso autenticado de un Usuario desde un dispositivo; se invalida al cerrar sesión, al caducar, al recuperar la contraseña o al borrar la cuenta.
- Al borrar un Usuario se borran con él todas sus Tareas y Sesiones.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: El 100 % de los intentos de un usuario de leer, modificar o borrar tareas de otro, y de cualquier visitante sin sesión de leer o escribir tareas, fracasan en las pruebas de privacidad (AC-9, AC-10).
- **SC-002**: Las respuestas de login fallido, de registro y de solicitud de recuperación de contraseña son indistinguibles para un email existente y uno inexistente en el 100 % de los casos probados (AC-2).
- **SC-003**: Un visitante nuevo completa registro, confirmación e inicio de sesión en menos de 3 minutos (sin contar la espera del email).
- **SC-004**: Un usuario crea una tarea en menos de 10 segundos desde que abre su lista, y el cambio se refleja en pantalla en menos de 1 segundo en condiciones normales de red.
- **SC-005**: La lista de un usuario con 500 tareas se muestra completa en menos de 2 segundos.
- **SC-006**: Una auditoría de accesibilidad no encuentra ninguna incidencia de nivel A o AA de WCAG 2.1 en las páginas de registro, login y tareas.
- **SC-007**: Todas las funciones de HU-1, HU-2 y HU-3 se pueden completar en un móvil de 320 px de ancho y en escritorio.
- **SC-008**: Cada criterio AC-1 a AC-11 tiene al menos una prueba automática que lo verifica y pasa.

## Assumptions

- **Exportación de datos**: fuera de alcance en esta versión.
- **CAPTCHA**: los formularios de registro, login, recuperación, reenvío del enlace de confirmación y borrado de cuenta requieren JavaScript para el CAPTCHA. El proveedor del CAPTCHA procesa señales del navegador y la IP del visitante para verificarlo; los datos de usuarios y tareas siguen almacenados en la UE (FR-024).
- **Edición del título** de una tarea existente: fuera de alcance (no lo piden las historias).
- **Contraseña**: solo se exige la longitud mínima de 12 caracteres; no hay reglas de composición (mayúsculas, símbolos), en línea con las recomendaciones actuales.
- **Cuenta no confirmada**: si alguien vuelve a registrarse con un email aún no confirmado, se reenvía el email de confirmación con la misma respuesta genérica. El enlace de confirmación es de un solo uso y caduca en 1 hora, igual que el de recuperación de contraseña.
- **Login con cuenta no confirmada y contraseña correcta**: se puede indicar que falta confirmar el email, porque solo lo ve quien ya conoce la contraseña; con contraseña incorrecta se aplica AC-2.
- **Cerrar sesión (AC-4)**: afecta solo al dispositivo actual; las sesiones en otros dispositivos siguen activas.
- **Usuarios**: una sola clase de usuario; no hay roles de administrador en la aplicación.
- **Idioma**: la interfaz está en español.
- **Dependencias**: se requiere un servicio de envío de email para la confirmación de cuentas y un proveedor de alojamiento con datos en la UE.
- **Fuera de alcance**: compartir tareas, fechas límite, etiquetas, login con redes sociales, app nativa.
