# Troubleshooting and Runbook

Diagnóstico rápido en formato **Síntoma → Causa → Solución** para problemas frecuentes en `Orbit-Frontend`.

---

## Pruebas y Compilación Local

### Karma falla en macOS buscando Google Chrome
- **Síntoma:** `npm run test:unit` falla con `Cannot start ChromeHeadless` o binario no encontrado.
- **Causa:** `karma.conf.js` usa `ChromeHeadless` y busca Google Chrome en su ruta por defecto.
- **Solución:** Exporta `CHROME_BIN` apuntando a Brave (u otro Chromium instalado):
  ```bash
  CHROME_BIN="/Applications/Brave Browser.app/Contents/MacOS/Brave Browser" npm run test:unit
  ```

### Error SCSS al compilar o correr Karma (`Can't find stylesheet to import`)
- **Síntoma:** `ng build` o `ng test` falla al resolver `colors` en un componente `.scss`.
- **Causa:** La profundidad de `@use ".../colors" as *;` no coincide con la ubicación del archivo respecto a `src/_colors.scss`.
- **Solución:** Ajusta los `../` según el nivel del componente (ej. `../../colors` en `src/app/home/`, `../../../../../colors` dentro de `src/app/shared/components/modals/*/`).

### `npm run lint:security` falla en un componente nuevo
- **Síntoma:** Error de ESLint en `innerHTML`, `bypassSecurityTrustHtml`, `eval` o similares.
- **Causa:** `eslint.config.mjs` prohíbe propiedades y APIs propensas a XSS.
- **Solución:** Usa data binding estándar de Angular (`{{ }}` o `[textContent]`) en lugar de manipulación HTML insegura.

---

## Autenticación, Sesión y Red

### La sesión se pierde al abrir una pestaña nueva
- **Síntoma:** Al abrir `/home` en otra pestaña, `authGuard` redirige inmediatamente a `/login`.
- **Causa:** Por diseño de seguridad, `TokenService` guarda el JWT en `sessionStorage` (aislado por pestaña), no en `localStorage`.
- **Solución:** Comportamiento esperado; inicia sesión en la nueva pestaña o navega dentro de la misma pestaña activa.

### Error en Google Sign-In o CORS contra el backend
- **Síntoma:** El botón de Google falla o `POST auth/google` devuelve `401` / error CORS.
- **Causa:** `environment.googleClientId` no coincide con `GOOGLE_CLIENT_ID` del backend, o `http://localhost:4200` / el dominio CloudFront no está autorizado en Google Console o `ALLOWED_ORIGINS`.
- **Solución:** Verifica que `googleClientId` coincida en ambos repos y que el origen esté registrado en Google Cloud Console y en `Orbit-Backend`.

### Eventos duplicados en chat o fugas de memoria al cambiar de grupo
- **Síntoma:** Un mensaje entrante se renderiza varias veces tras navegar entre chats.
- **Causa:** Una suscripción a `SocketService` no fue cancelada en `ngOnDestroy`.
- **Solución:** Implementa `OnDestroy` en el componente consumidor y llama `subscription.unsubscribe()` para disparar el teardown `socket.off` + `clearTimeout` de `SocketService`.
