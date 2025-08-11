# 🚘 UrbanRide API — Diseño de endpoints (v1)

> **Fecha:** 11 de agosto de 2025
> **Autor:** Isaac Medina
> **Aplicación:** *UrbanRide* — Plataforma de transporte tipo Uber

---

## 1) Portada

- **Nombre de la app:** UrbanRide
- **Autores:** Isaac Medina
- **Descripción breve:** API REST versionada que conecta pasajeros y conductores, gestiona viajes en tiempo real, pagos, calificaciones y administración.

---

## 2) Preguntas guía 

1. **¿Qué es un “endpoint”?**\
   Es una **URL + método HTTP** que representa la operación sobre un **recurso** (p. ej., `POST /v1/rides` crea un viaje).

2. **Diferencia entre endpoint público y privado:**\
   Un endpoint público no requiere autenticación (ej. estimar tarifa). Un endpoint privado **exige token** (JWT/OAuth2) y, a veces, **rol** (pasajero, conductor, admin).

3. **¿Qué información de un usuario consideras confidencial y no debería exponerse?**\
   **Información Personal Identificable(PII)** (correo, teléfono, documento), **métodos de pago**, **historial de viajes**, **ubicaciones precisas** y **tokens**.

4. **¿Por qué es importante definir bien los métodos HTTP (GET, POST, PUT/PATCH, DELETE) en cada endpoint?**\
   Es importante porque garantiza claridad, seguridad, compatibilidad y mantenibilidad: cada método HTTP tiene un propósito específico (`GET` = leer, `POST` = crear, `PUT/PATCH` = actualizar, `DELETE` = eliminar) y usarlo correctamente evita confusiones y errores.

5. **¿Qué tipo de información requiere autenticación en este sistema?**\
   Todo lo **personal** (perfiles, métodos de pago), **viajes activos**, **ubicaciones** y **operaciones de cobro**.

6. **¿Cómo manejarías la seguridad de la ubicación de conductores y pasajeros?**\
   **Tokens efímeros** para canal de ubicación, **precisión limitada** hasta asignación del viaje, cifrado en tránsito, **retención mínima**.
   (Los tokens efímeros son credenciales de acceso que solo funcionan por un tiempo muy corto (segundos o minutos) y luego se invalidan automáticamente.)

7. **¿Qué pasaría si un viaje es solicitado y no hay conductores disponibles? ¿Cómo debería responder la API?**\
   Responder con **202 Accepted** y estado `searching` mientras se busca un conductor.
   Si el tiempo máximo expira sin éxito, devolver estado **no_driver_found** junto con `opciones` sugeridas: reintentar, ampliar el radio de búsqueda o ajustar el precio del viaje.

8. **¿Cómo identificarías los recursos principales de esta aplicación?**\
   `users`, `drivers`, `vehicles`, `rides`, `payments`, `wallets`, `receipts`, `ratings`, `admin`.

9. **¿Qué ventajas tendría versionar la API (por ejemplo, /v1/...) desde el inicio?**\
   Permite **evolucionar** la API sin romper la compatibilidad con clientes existentes, gestionar cambios importantes de forma ordenada y aplicar deprecaciones controladas, manteniendo versiones antiguas activas mientras los clientes migran.
10. **¿Por qué es importante documentar las respuestas de error y no solo las exitosas?**\
    Facilita la **integración y depuración**, reduce la necesidad de soporte y estandariza el manejo de errores, permitiendo que los clientes reaccionen de forma consistente y anticipada ante **fallos**.

---

## 3) Roles y permisos

- **Pasajero:** registrarse, gestionar perfil y pagos, solicitar y cancelar viaje, ver historial, calificar conductor, propinas, descargar recibos, ver perfil del conductor y su respectivo historial de servicios.
- **Conductor:** completar onboarding y verificación, estar **online/offline**, aceptar/declinar viajes, actualizar ubicación/estado del viaje, ver balance/ingresos, calificar pasajero, ver historial de solicitudes del pasajero y ver las calificaciones de otros conductores al mismo.
- **Administrador:** aprobar/rechazar conductores, aprobar/rechazar Pasajeros, ver métricas, gestionar zonas de tarifa dinámica, revisar/ajustar transacciones y sanciones.

---

## 4) Recursos principales de la API

- **Autenticación:** `auth` (registro, login, refresh, logout, recuperación de contraseña, logIn).
- **Usuarios:** `users` (perfiles, notificaciones, métodos de pago).
- **Conductores y vehículos:** `drivers`, `vehicles`.
- **Viajes y despacho:** `rides` (solicitud, aceptación, estado, eventos), **quotes** (estimaciones de pago).
- **Pagos y billetera:** `payments`, `wallets`, **propinas** y **recibos**.
- **Calificaciones:** `ratings`.
- **Administración:** `admin` (aprobaciones, métricas, zonas).


---

## 5) Tabla de endpoints

| Método     | Ruta                                | Descripción                                           | Parámetros                                                                        | Autenticación             |
| ---------- | ----------------------------------- | ----------------------------------------------------- | --------------------------------------------------------------------------------- | ------------------------- |
| **POST**   | `/auth/register-passenger`          | Registra pasajero                                     | **body:** `{ name, email, phone, password }`                                      | Público                   |
| **POST**   | `/auth/register-driver`             | Inicia onboarding de conductor (pendiente aprobación) | **body:** `{ name, email, phone, password }`                                      | Público                   |
| **POST**   | `/auth/login`                       | Inicia sesión y emite tokens                          | **body:** `{ email, password }`                                                   | Público                   |
| **POST**   | `/auth/refresh`                     | Renueva access token                                  | **body:** `{ refreshToken }`                                                      | Público                   |
| **POST**   | `/auth/logout`                      | Invalida tokens activos                               | **header:** `Authorization`                                                       | Token (cualquiera)        |
| **POST**   | `/auth/forgot-password`             | Envía email de recuperación                           | **body:** `{ email }`                                                             | Público                   |
| **POST**   | `/auth/reset-password`              | Cambia contraseña con token                           | **body:** `{ token, newPassword }`                                                | Público                   |
| **GET**    | `/users/me`                         | Obtiene perfil autenticado                            | —                                                                                 | Token (usuario/conductor) |
| **PATCH**  | `/users/me`                         | Actualiza perfil                                      | **body:** campos editables (p. ej. `name`, `photoUrl`)                            | Token                     |
| **POST**   | `/users/me/payment-methods`         | Agrega método de pago                                 | **body:** token de pasarela (PCI)                                                 | Token (usuario)           |
| **GET**    | `/users/me/payment-methods`         | Lista métodos de pago                                 | —                                                                                 | Token (usuario)           |
| **DELETE** | `/users/me/payment-methods/{pmId}`  | Elimina método de pago                                | **path:** `pmId`                                                                  | Token (usuario)           |
| **GET**    | `/users/me/notifications`           | Lista notificaciones                                  | **query:** `status=unread|all`                                                    | Token                     |
| **PATCH**  | `/users/me/notifications/{id}`      | Marca como leída                                      | **path:** `id`                                                                    | Token                     |
| **POST**   | `/drivers/me/status`                | Cambia estado online/offline                          | **body:** `{ status: "online"|"offline" }`                                        | Token (conductor)         |
| **POST**   | `/drivers/me/location`              | Actualiza ubicación actual                            | **body:** `{ lat, lng, accuracy }`                                                | Token (conductor)         |
| **GET**    | `/drivers/me/vehicle`               | Obtiene vehículo del conductor                        | —                                                                                 | Token (conductor)         |
| **POST**   | `/drivers/me/vehicle`               | Registra vehículo                                     | **body:** `{ make, model, plate, color, year }`                                   | Token (conductor)         |
| **PATCH**  | `/drivers/me/vehicle`               | Actualiza vehículo                                    | **body:** campos editables                                                        | Token (conductor)         |
| **GET**    | `/rides/quotes`                     | Estima precio/ETA                                     | **query:** `pickupLat, pickupLng, dropLat, dropLng, product=standard|xl`          | Público/Token             |
| **POST**   | `/rides`                            | Crea solicitud de viaje                               | **body:** `{ pickup, dropoff, product, paymentMethodId, notes?, accessibility? }` | Token (usuario)           |
| **GET**    | `/rides`                            | Lista viajes del usuario                              | **query:** `role=passenger|driver&status?=...`                                    | Token                     |
| **GET**    | `/rides/{rideId}`                   | Detalle del viaje                                     | **path:** `rideId`                                                                | Token (relacionado)       |
| **POST**   | `/rides/{rideId}/cancel`            | Cancela viaje (según reglas)                          | **body:** `{ reasonCode }`                                                        | Token (usuario/conductor) |
| **POST**   | `/rides/{rideId}/accept`            | Acepta viaje                                          | **body:** `{ etaToPickup }`                                                       | Token (conductor)         |
| **POST**   | `/rides/{rideId}/arrive`            | Marca “llegué al punto”                               | —                                                                                 | Token (conductor)         |
| **POST**   | `/rides/{rideId}/start`             | Inicia viaje                                          | —                                                                                 | Token (conductor)         |
| **POST**   | `/rides/{rideId}/complete`          | Completa viaje y calcula total                        | **body:** `{ distanceKm, durationMin }`                                           | Token (conductor)         |

---

## 6) Flujos de uso (mínimo 3)
### Flujo A: Solicitud → Aceptación → Finalización de un viaje

1. **Pasajero** consulta estimación: `GET /v1/rides/quotes?pickup...&drop...` → recibe `priceRange`, `eta`.
2. **Pasajero** crea solicitud: `POST /v1/rides` → estado inicial `searching` (202 aceptado internamente por el despachador).
3. **Conductor online** recibe oferta (canal en tiempo real) y **acepta**: `POST /v1/rides/{id}/accept` → asigna conductor, estado `driver_assigned`.
4. **Conductor** marca llegada: `POST /v1/rides/{id}/arrive` → estado `arrived`.
5. **Conductor** inicia: `POST /v1/rides/{id}/start` → estado `in_progress`.
6. **Conductor** completa: `POST /v1/rides/{id}/complete` con métricas. Backend genera total, **cobro** vía `payments/intent` y **recibo**.
7. **Pasajero** agrega **propina** opcional: `POST /v1/rides/{id}/tip`. Ambos pueden ver `GET /v1/rides/{id}/receipt`.

### Flujo B: Cancelación y devolución parcial

1. **Pasajero** cancela antes de `arrived`: `POST /v1/rides/{id}/cancel` con `reasonCode`.
2. Backend aplica política: si conductor ya **en ruta**, puede existir **fee**. Se crea ajuste en **payments** y evento en `/rides/{id}/events`.
3. **Pasajero** ve reembolso/ajuste en `GET /v1/payments?rideId=...` y movimiento en `wallets/me/transactions`.

### Flujo C: Calificación mutua

1. Tras completar, **pasajero** envía: `POST /v1/ratings` (`toUserId=driver`).
2. **Conductor** hace lo propio (`toUserId=passenger`).
3. Agregados consultables en `GET /v1/ratings/users/{userId}` y visibles en perfiles.

---

## 7) Decisiones de diseño y justificación
1. **Versionado desde el inicio (/v1)** para permitir cambios compatibles hacia adelante y planes de deprecación.

2. **Recursos y acciones:** estados del viaje como subrecursos de acción (/accept, /start, /complete) para mantener semántica clara y evitar PUT con campos opacos.

3. **Seguridad:** JWT con scopes por rol; idempotency-key en POST de pagos/solicitudes para tolerancia a reintentos; rate limiting y auditoría (correlationId) en errores.

4. **Ubicación:** canal de ubicación de conductor autenticado y efímero; exposición de ubicación coarse al pasajero hasta asignación; retención mínima y cifrado.

5. **Privacidad:** ocultar datos sensibles (teléfono, correo) entre partes; usar proxys (p. ej., mask de teléfono) y tokenización de pagos (PCI).

6. **Errores consistentes:** formato único para facilitar manejo en apps cliente.

7. **Compatibilidad y evolución**: al versionar rutas, se puede introducir **nuevos campos** como opcionales sin romper clientes; los cambios incompatibles se planifican en `/v2` con periodos de deprecación.
---

## 8) Manejo de errores
- `AUTH_INVALID_CREDENTIALS` → **401:** Email/contraseña inválidos en /auth/login.

- `AUTH_TOKEN_EXPIRED` → **401:** Token vencido; usar /auth/refresh.

- `FORBIDDEN` → **403:** Intento de acceso a recurso sin rol (ej. pasajero accediendo a /admin/...).

- `RIDE_NOT_FOUND` → **404:** rideId inexistente o no asociado al usuario.

- `VALIDATION_ERROR` → **422:** Campos inválidos.

- `RIDE_STATE_CONFLICT` → **409:** Acción no válida para el estado actual (ej. cancelar después de complete).

- `PAYMENT_REQUIRED / PAYMENT_FAILED` → **402/409:** Rechazo de tarjeta, fondos insuficientes o error de pasarela.

- `NO_DRIVER_AVAILABLE` → **409 (o 200 con estado no_driver_found):** No se asignó conductor en el tiempo límite.

---

## 9) Propuestas de mejora (futuro)
1. **Viajes programados (reservas con ventana):** endpoint POST /v1/scheduled-rides y job de cumplimiento.

2. **Carpooling/compartido:** emparejar múltiples pasajeros en ruta similar.

3. **Chat seguro in-app entre pasajero y conductor** (proxy de contacto, mensajes auditables).

4. **Driver destination mode** (conductores eligen zonas de destino) para mejorar asignaciones.

5. **Tarifa dinámica avanzada** con aprendizaje automático y fairness (límites por zona y horario).

---
