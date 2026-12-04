# Pedidos360 · Frontend

Tienda en línea de Pedidos360. SPA en **React + Vite** con login corporativo **Azure AD (MSAL, flujo Authorization Code + PKCE)** y login alternativo con **AWS Cognito (Hosted UI)**. Todo el tráfico hacia el backend pasa por el **AWS API Gateway** adjuntando el JWT.

## Funciones

| Módulo | Qué hace |
|---|---|
| Catálogo (`/`) | Lista pública de productos, sin necesidad de sesión. Registra la vista de cada producto. |
| Carrito (`/carrito`) | Agregar/quitar productos, ver total y pagar con Webpay. |
| Resultado de pago (`/pago/resultado`) | Muestra si el pago fue aprobado o rechazado y vacía el carrito si fue aprobado. |
| Mis pedidos (`/pedidos`) | Historial de pedidos del usuario autenticado. |
| Panel Admin (`/admin`) | CRUD de productos y listado de todos los pedidos. Solo rol **Admin**. |
| Dashboard (`/dashboard`) | Métricas en tiempo real vía WebSocket (vistas, agregados, compras, conversión, top 5). Solo rol **Admin**. |
| Recomendaciones | Productos sugeridos según el comportamiento de los usuarios (analytics-ms). |

## Stack

React 18 · Vite · React Router · `@azure/msal-browser` + `@azure/msal-react` · Nginx (contenedor) · Docker.

## Estructura

```
src/
├── api/            apiClient.js, productosApi.js, carritoApi.js, pedidosApi.js, pagosApi.js
├── components/     Navbar.jsx, ProductCard.jsx, LoginModal.jsx
├── context/        AuthContext.jsx, CartContext.jsx, ToastContext.jsx
├── hooks/          useAccessToken.js, useIsAdmin.js
├── pages/          Catalog, Cart, PagoResultado, Orders, Admin, Dashboard
├── utils/          jwt.js
└── authConfig.js   configuración MSAL
```

## Guía de uso

### 1. Navegar el catálogo (sin iniciar sesión)
Al abrir la tienda se ve el catálogo con nombre, descripción, precio y stock disponible.

![Catálogo](docs/img/01-catalogo.png)

### 2. Iniciar sesión
Pulsa **Iniciar sesión** y elige el proveedor:
- **Microsoft (Azure AD)**: abre el login de Microsoft y vuelve a la tienda con tu sesión.
- **Cognito**: abre el Hosted UI; puedes crear cuenta con tu correo o entrar con una existente.

![Selector de login](docs/img/02-login-modal.png)


Una vez dentro, el menú muestra tu nombre y la opción de cerrar sesión.

![Sesión iniciada](docs/img/03-sesion-iniciada.png)

### 3. Agregar productos al carrito
Con la sesión activa, usa **Agregar al carrito** en cada tarjeta. Aparece una notificación y el contador del carrito se actualiza.

![Agregar al carrito](docs/img/04-agregar-carrito.png)

### 4. Revisar el carrito
En `/carrito` puedes ver los ítems, quitar productos y ver el total.

![Carrito](docs/img/05-carrito.png)

### 5. Pagar con Webpay
Pulsa **Pagar**. Te redirige a Webpay (ambiente de integración de Transbank). Datos de prueba:

| Dato | Valor |
|---|---|
| Tarjeta VISA (aprobada) | `4051 8856 0044 6623` |
| CVV | `123` |
| Fecha | cualquiera futura |
| Tarjeta MASTERCARD (rechazada) | `5186 0595 5959 0568` |
| Autenticación bancaria | RUT `11.111.111-1` · clave `123` |

![Webpay](docs/img/06-webpay.png)

### 6. Resultado del pago
Al volver, `/pago/resultado` indica **aprobado** o **rechazado**. Si fue aprobado, el pedido se crea automáticamente y el carrito queda vacío.

![Pago aprobado](docs/img/07-pago-aprobado.png)

### 7. Mis pedidos
En **Mis pedidos** aparece el pedido recién creado con su detalle y total.

![Mis pedidos](docs/img/08-mis-pedidos.png)

### 8. Antifraude
Si se realizan más de 3 intentos de pago en 10 segundos, el cliente se bloquea 30 minutos y la tienda muestra el mensaje *"Demasiados intentos de pago detectados…"* (HTTP 429).

![Bloqueo antifraude](docs/img/09-antifraude.png)

### 9. Panel Admin (solo rol Admin)
En `/admin`: crear, editar y eliminar productos, y ver todos los pedidos de todos los usuarios.

![Panel admin](docs/img/10-admin.png)

### 10. Dashboard en tiempo real (solo rol Admin)
En `/dashboard` se ven KPIs (vistas, agregados, compras, conversión), top 5 de productos y un feed de eventos que se actualizan solos mediante WebSocket, sin recargar.

![Dashboard](docs/img/11-dashboard.png)

> El rol Admin viene de Azure (App Role `Admin`) o de Cognito (grupo `Admin`). La visibilidad en la UI es solo cosmética; la seguridad real la aplican el API Gateway y los microservicios.

## Variables de build (Vite)

Se pasan como `--build-arg` al construir la imagen (se incrustan en el bundle, no son secretos).

| Variable | Descripción |
|---|---|
| `VITE_AZURE_FRONTEND_CLIENT_ID` | Client ID de la app SPA en Azure |
| `VITE_AZURE_API_CLIENT_ID` | Client ID de la app API (para el scope) |
| `VITE_API_BASE_URL` | URL del API Gateway con stage, p. ej. `https://<api-id>.execute-api.us-east-1.amazonaws.com/desarrollo` |
| `VITE_REDIRECT_URI` | URL de retorno del login (termina en `/`) |
| `VITE_BASE_PATH` | Path base (`/desarrollo`) |
| `VITE_COGNITO_DOMAIN` | Dominio del Hosted UI de Cognito |
| `VITE_COGNITO_CLIENT_ID` | App Client de Cognito |
| `VITE_WS_URL` | (opcional) URL del WebSocket del dashboard |

## Ejecución local

```bash
npm install
cp .env.example .env     # completar variables
npm run dev
```

## Docker (producción)

```bash
GW=https://<api-id>.execute-api.us-east-1.amazonaws.com

docker build -t pedidos360-frontend \
  --build-arg VITE_AZURE_FRONTEND_CLIENT_ID=<client-id-frontend> \
  --build-arg VITE_AZURE_API_CLIENT_ID=<client-id-api> \
  --build-arg VITE_API_BASE_URL=$GW/desarrollo \
  --build-arg VITE_REDIRECT_URI=$GW/desarrollo/ \
  --build-arg VITE_BASE_PATH=/desarrollo \
  --build-arg VITE_COGNITO_DOMAIN=<dominio-cognito> \
  --build-arg VITE_COGNITO_CLIENT_ID=<client-id-cognito> .

docker rm -f frontend
docker run -d --name frontend --restart unless-stopped -p 80:80 pedidos360-frontend
```

El contenedor sirve el build con Nginx en el puerto 80. El API Gateway publica el frontend en `/desarrollo/`.

## Requisitos en Azure / Cognito

- Azure: redirect URI tipo **SPA** igual a `VITE_REDIRECT_URI`; scope `Carrito.ReadWrite` y rol `Admin` en la app API.
- Cognito: callback y logout URL igual a `VITE_REDIRECT_URI`; grupo `Admin` para administradores.

## Documentación relacionada
Repositorios del sistema: productos-ms, carrito-ms, pedidos-ms, pago-ms, analytics-ms, facturacion-ms, notifications-ms, db-ms y lambda-authorizer.