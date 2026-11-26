# Architecture and Features

Diseño técnico de las capacidades clave de `Orbit-Frontend`, decisiones de arquitectura y flujos de ejecución.

---

## 1. Autenticación y Gestión de Sesión

**Objetivo:** Permitir acceso por correo/contraseña (con verificación y recuperación) o Google Sign-In manteniendo sesiones aisladas por pestaña.

**Decisiones de diseño y trade-offs:**
- **`sessionStorage` en lugar de `localStorage`:** `TokenService` y `UserService` persisten `token` y `userStatus` en `sessionStorage`. Reduce el riesgo de persistencia indefinida del JWT, a cambio de requerir nuevo login al abrir otra pestaña.
- **Sin HTTP Interceptor global:** `app.config.ts` usa `provideHttpClient(withFetch())`. Cada servicio autenticado adjunta explícitamente `Authorization: Bearer <token>` en `HttpHeaders`.
- **Google OAuth en cliente:** `LoginComponent` y `RegisterComponent` escuchan `SocialAuthService.authState` y envían `{ idToken }` a `POST auth/google`.

---

## 2. Comunidades, Grupos, Amigos y Chat en Tiempo Real

**Objetivo:** Ofrecer navegación tipo Discord con barra de comunidades, lista de grupos/DMs, panel de amigos con presencia viva y chat con imágenes.

**Decisiones de diseño y trade-offs:**
- **Estado reactivo con `BehaviorSubject`:** Servicios como `UserService`, `CommunityService`, `GroupService` y `NotificationsService` exponen observables compartidos sin dependencias externas de store.
- **Carga de media directa con preview local:** `InputComponent` genera previsualización temporal con `URL.createObjectURL` y envía `FormData` a `POST messages/image`.
- **Calendario oculto en v1:** `CalendarModalComponent`, `CreateEventModalComponent` y `EventsService` (solo memoria local) existen en el repositorio, pero el botón del header fue ocultado en v1 hasta contar con persistencia en backend.

```mermaid
flowchart TD
    HOME["HomeComponent (/home)"]
    HOME --> HDR["Header (Notificaciones + Perfil)"]
    HOME --> CNAV["CommunitiesNav (Comunidades)"]
    HOME --> GNAV["GroupNav (Grupos / DMs)"]
    HOME --> OUTLET["RouterOutlet"]
    HOME --> FLOAT["Ventana Flotante VideoCall (Draggable + Resizable)"]

    OUTLET --> FRIENDS["FriendsPanel (/home/friends/*)"]
    OUTLET --> CHAT["ChatComponent (/home/:id | /home/community/:cid/group/:id)"]

    FRIENDS --> FLIST["FriendsList (Presencia en vivo)"]
    FRIENDS --> FADD["AddFriend (Búsqueda)"]
    FRIENDS --> FPEND["Pending (Solicitudes)"]

    CHAT --> CHDR["Chat Header (Topic, Imagen, Iniciar Llamada)"]
    CHAT --> CMSG["Messages (Historial REST + Socket message)"]
    CHAT --> CINP["Input (Texto, Imagen, Evento)"]
```

---

## 3. Gestión Segura de Sockets (Mitigación de Memory Leaks)

**Objetivo:** Garantizar que ningún listener de Socket.IO ni temporizador quede huérfano al navegar entre chats o cerrar sesión.

**Decisiones de diseño y trade-offs:**
- **`createSocketListener` con teardown explícito:** `SocketService` envuelve `socket.on(eventName, handler)` en un `Observable` que espera a `socketReady` mediante polling controlado y retorna una función de limpieza que ejecuta `clearTimeout(timeoutId)` y `socket.off(eventName, handler)`.
- **`OnDestroy` obligatorio en consumidores:** `HomeComponent`, `MessagesComponent`, `FriendsListComponent` y `VideoCallComponent` cancelan todas sus suscripciones al destruirse.

---

## 4. Videollamadas Flotantes con Mediasoup SFU

**Objetivo:** Permitir videollamadas multi-participante sin bloquear la navegación por el chat.

**Decisiones de diseño y trade-offs:**
- **Ventana flotante interactiva:** `HomeComponent` renderiza `VideoCallComponent` en un contenedor arrastrable y redimensionable en 8 direcciones (`min 320x240`).
- **Separación de transports:** `CallService` gestiona `sendTransport` y `recvTransport` independientes en `mediasoup-client`, con captura ideal `640x480 @ 24fps` y controles `toggleAudio()` / `toggleVideo()`.

```mermaid
sequenceDiagram
    participant UI as VideoCallComponent
    participant CS as CallService (mediasoup-client)
    participant SS as SocketService
    participant BE as Orbit-Backend

    UI->>SS: emit("joinCallRoom", { roomId, peerId, group })
    BE-->>UI: callRoomJoined { rtpCapabilities, peers }
    UI->>CS: initDevice(rtpCapabilities)
    UI->>CS: createSendTransport() & createRecvTransport()
    CS->>BE: createWebRtcTransport / connectTransport
    UI->>CS: getLocalStream() -> produce(audio & video)
    CS->>BE: produce -> broadcast newProducer
    BE-->>UI: newProducer { peerId, producerId, kind }
    UI->>CS: consume(producerId) -> resumeConsumer
    Note over UI,CS: OnDestroy -> leaveCall() -> cleanup() + socket.off()
```

---

## Archivos y Módulos Clave

| Archivo | Responsabilidad |
|---|---|
| `src/app/app.config.ts` | Providers globales: Router, `provideHttpClient(withFetch())`, `SOCIAL_AUTH_CONFIG` |
| `src/app/app.routes.ts` | Definición de rutas públicas y lazy-loaded protegidas por `authGuard` |
| `src/app/shared/services/socket.service.ts` | Conexión Socket.IO con JWT + `groupIds` y teardown `socket.off` / `clearTimeout` |
| `src/app/shared/services/call.service.ts` | `Device`, `sendTransport`, `recvTransport`, producers, consumers y `cleanup()` |
| `src/app/shared/services/modals.service.ts` | Control centralizado (`BehaviorSubject<boolean>`) de 7 modales |
| `src/app/home/home.component.ts` | Layout principal, suscripción global a llamadas/notificaciones y ventana flotante |
| `src/_colors.scss` | Paleta global importada con `@use` relativo desde los componentes |
