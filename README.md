# Mi Tienda React - TP Entrega Final

Esta entrega final se encuentra en un repositorio nuevo porque incorpora funcionalidades adicionales (autenticación, CRUD, carrito e integración con Mercado Pago), por lo que se presenta como un proyecto independiente de la primera entrega.


## Decisiones de Arquitectura y Separación de Responsabilidades

El proyecto implementa una arquitectura híbrida (**BaaS + Backend propio**) diseñada para delegar cada tarea al entorno más eficiente y seguro:

### 1. Responsabilidades del Frontend (React + Firebase BaaS)
* **Navegación y vistas (SPA):** El enrutamiento de la interfaz (`/`, `/carrito`, `/producto/:id`, `/chat`, `/pago-*`) se gestiona íntegramente en el cliente mediante `React Router DOM`, evitando recargas de página y manteniendo la experiencia fluida.
* **Autenticación y CRUD de datos:** Al utilizar **Firebase (Auth y Firestore)** como *Backend as a Service*, React se comunica directamente con la base de datos y el servicio de identidad. Esto aprovecha el SDK oficial de Firebase, el manejo nativo de sesiones y las reglas de seguridad de Firestore sin añadir una capa intermedia innecesaria para operaciones estándar de lectura/escritura.

### 2. Responsabilidades del Backend propio (`backEnd/` — Node.js + Express)
El servidor en Node/Express (estructurado en capas: `routes` → `controllers` → `services`) se reserva exclusivamente para las operaciones críticas que **no pueden ejecutarse en el navegador**:
* **Seguridad de credenciales:** Aloja y protege claves privadas que jamás deben exponerse en el código cliente (`MERCADOPAGO_ACCESS_TOKEN`, `GROQ_API_KEY`, `OPENROUTER_API_KEY`).
* **Procesamiento de pagos (`/pagos`):** Ejecuta el SDK oficial de Mercado Pago en el servidor para construir preferencias de pago seguras y retornar el `init_point` al frontend.
* **Orquestación de IA (`/chat`):** Centraliza las peticiones al asistente virtual, gestionando la lógica de comunicación con Groq y el cambio automático (*fallback*) hacia OpenRouter sin acoplar el frontend a proveedores externos.

---

> ## ⚠️ IMPORTANTE — Instrucciones para probar el pago
>
> El sistema de pagos usa **Mercado Pago en modo sandbox** (pruebas).
> Para probar el checkout es obligatorio usar **tarjetas de prueba** — no tarjetas reales.
>
> 📄 **Ver archivo: `INSTRUCCIONES_TARJETAS.txt`** en la raíz del proyecto.
> Contiene las tarjetas de prueba, los estados simulados por nombre de titular y el flujo completo de prueba paso a paso.

---

## Demo en vivo

| Recurso | URL |
|---|---|
| Repositorio | https://github.com/nestdanchia/mercadopago-carrito-backEnd |
| Frontend (Vercel) | https://mercadopago-carrito-back-end.vercel.app/ |
| Backend (Render) | https://mercadopago-carrito-backend.onrender.com |

**Credenciales de administrador:** fueron enviadas al docente.


## Valores de prueba requeridos por Mercado Pago

Importante: Las siguientes capturas muestran los valores de prueba proporcionados por Mercado Pago para el entorno Sandbox. Estos datos deben ingresarse exactamente como se indican. Si se utilizan valores distintos (por ejemplo, una tarjeta o un nombre de titular no válidos para pruebas), Mercado Pago puede mostrar una página de error (/fatal) y el flujo de pago no regresará a la aplicación.


<h3>1. Completar los datos de la tarjeta de prueba</h3>
<p align="center">
  <img src="./imagenes/Mercado1.png" width="800">
</p>

<h3>2. Confirmar el pago</h3>
<p align="center">
  <img src="./imagenes/Mercado2.png" width="800">
</p>

<h3>3. Resultado de la operación</h3>
<p align="center">
  <img src="./imagenes/Mercado3.png" width="800">
</p>


## Pruebas con Mercado Pago

Las instrucciones completas para realizar las pruebas del checkout se encuentran en:

📄 **[INSTRUCCIONES_TARJETAS.txt](./INSTRUCCIONES_TARJETAS.txt)**

Ver archivo: `INSTRUCCIONES_TARJETAS.txt` en la raíz del proyecto.

>**Importante:** Mercado Pago a veces tarda en responder luego de clickear "Finalizar compra". Por favor, esperar unos segundos antes de considerar que el pago no funcionó.

> El backend está en Render con plan gratuito. Si no recibe peticiones por 15 minutos se duerme. La primera solicitud al chat IA o al pago puede tardar hasta 60 segundos mientras se reactiva.

---

## Funcionalidades

- Catálogo de productos — listado con imágenes, precios y stock
- Ver detalle — página individual de cada producto
- Carrito de compras — agregar productos, ver resumen, aplicar bono de descuento
- Bono de descuento del 30% — se activa automáticamente cuando el total supera $1.000.000
- Validación de stock al finalizar la compra — evita overselling
- Autenticación — registro, login y logout con Firebase Authentication
- Recupero de contraseña — por email vía Firebase
- CRUD de productos — alta, edición y eliminación (solo administradores)
- Panel de administración — gestión de productos, visualización y eliminación de órdenes
- Promover usuarios a administrador — desde el área privada
- Chat con IA — asistente integrado para consultas sobre laptops
- Integración con Mercado Pago — sandbox con preferencias, back_urls y páginas de resultado
- Órdenes en Firestore — se crean como `"pendiente"` y se actualizan según el resultado del pago

---

## Tecnologías utilizadas

**Frontend:**
- React 19
- Vite
- React Router DOM v7
- React Icons
- Context API (carrito y autenticación)

**Backend:**
- Node.js
- Express v5
- SDK oficial de Mercado Pago v3
- dotenv / cors

**Base de datos y autenticación:**
- Firebase Authentication
- Firebase Firestore

**IA:**
- Groq API (proveedor principal — modelo llama-3.1-8b-instant)
- OpenRouter API (fallback — modelo meta-llama/llama-3.1-8b-instruct)

**Pagos:**
- Mercado Pago Checkout Pro (SDK Node.js)

**Despliegue:**
- Vercel (frontend React)
- Render (backend Node + Express)

---

## Servicios externos

| Servicio | Función |
|---|---|
| Firebase Auth | Autenticación de usuarios |
| Firestore | Base de datos de productos, órdenes y usuarios |
| Mercado Pago | Procesamiento de pagos |
| Groq | IA principal del chat |
| OpenRouter | IA fallback del chat |
| Render | Hosting del backend |
| Vercel | Hosting del frontend |

---

## Estructura del proyecto

```
mercadopago-carrito-backEnd/
│
├── backEnd/                         ← Backend separado (antes era server.js monolítico)
│   ├── src/
│   │   ├── app.js                   ← Entry point: Express + middleware + rutas
│   │   ├── config/
│   │   │   └── environment.js       ← Variables de entorno, tokens y keys
│   │   ├── controllers/
│   │   │   ├── chat.js              ← Manejo de req/res del endpoint /chat
│   │   │   └── pagos.js             ← Manejo de req/res del endpoint /pagos
│   │   ├── routes/
│   │   │   ├── chat.js              ← Definición de la ruta /chat
│   │   │   └── pagos.js             ← Definición de la ruta /pagos
│   │   └── services/
│   │       ├── ia.service.js        ← Lógica de IA (Groq + fallback OpenRouter)
│   │       └── mercadopago.service.js ← Lógica de creación de preferencias MP
│   ├── .env                         ← Variables de entorno del backend (no se sube a Git)
│   └── package.json
│
├── public/
│   ├── data/
│   │   └── productos.json          ← fallback local si Firestore falla
│   └── *.jpeg / *.png              ← imágenes de productos
│
├── src/
│   ├── components/
│   │   ├── Administrar/            ← CRUD productos, tabla órdenes, promover admin
│   │   ├── Auth/                   ← Login y Registro
│   │   ├── Carrito/                ← Carrito y CarritoItem
│   │   ├── CatalogoProductos/      ← Grilla de productos
│   │   ├── ChatIA/                 ← Asistente IA
│   │   ├── Item/                   ← Tarjeta individual de producto
│   │   ├── Layout/                 ← Header, Navbar, Footer
│   │   ├── Pago/                   ← PagoExitoso, PagoFallido, PagoPendiente
│   │   └── ProductoDetalle/        ← Vista detalle de producto
│   │
│   ├── context/
│   │   ├── auth/                   ← AuthProvider, AuthContext
│   │   └── cart/                   ← CartProvider, CartContext
│   │
│   ├── firebase/
│   │   └── config.js               ← Configuración Firebase
│   │
│   ├── services/
│   │   ├── cargaProductos.jsx      ← CRUD Firestore + fallback JSON
│   │   ├── ordenesService.js       ← Crear, validar stock y actualizar órdenes
│   │   ├── migrarDatosIniciales.js ← Seed inicial (comentado, histórico)
│   │   └── pruebaLectura.js        ← Diagnóstico de conexión al arrancar
│   │
│   ├── comentarios.txt             ← Documentación técnica del proyecto
│   ├── App.jsx
│   └── main.jsx
│
├── vercel.json                     ← Configuración de rutas para Vercel (SPA)
├── package.json                    ← Dependencias del frontend
├── .env                            ← Variables de entorno del frontend (no se sube a Git)
├── INSTRUCCIONES_TARJETAS.txt      ← Guía para probar el pago con MP
└── README.md
```

---

## Flujo de compra

1. El usuario navega el catálogo y agrega productos al carrito
2. Si el total supera $1.000.000 se genera un código de bono del 30%
3. Al finalizar la compra, si no está logueado se lo redirige al login
4. Se valida el stock disponible en Firestore antes de crear la orden
5. Se crea la orden en Firestore con estado `"pendiente"`
6. El backend genera una preferencia en Mercado Pago y devuelve el `init_point`
7. El usuario paga en el checkout de Mercado Pago con tarjetas de prueba
8. Al volver, `/pago-exitoso`, `/pago-fallido` o `/pago-pendiente` actualiza el estado de la orden

---

## Sistema de fallback de productos

Si Firestore no responde, la aplicación carga automáticamente `public/data/productos.json` sin mostrar ningún error al usuario. En ningún caso la app queda sin productos.

---

## Chat con IA

El asistente está disponible en `/chat`. Responde consultas sobre laptops. El backend intenta primero con Groq y si falla usa OpenRouter como respaldo automático.

---

## Correr el proyecto localmente

El profesor no necesita hacer esto. La app ya está desplegada y funciona desde el navegador.

El proyecto se divide en dos partes independientes: **backend** (carpeta `backEnd/`) y **frontend** (raíz del proyecto). Cada una tiene su propio `package.json` y su propio `.env`.

### 1. Instalar dependencias (una sola vez)

```bash
# Backend
cd backEnd
npm install

# Frontend (desde la raíz del proyecto)
npm install
```

### 2. Levantar el backend (puerto 3001)

Terminal 1:

```bash
cd backEnd
npm start
```

### 3. Levantar el frontend (puerto 5173)

Terminal 2 (desde la raíz del proyecto):

```bash
npm run dev
```

Primero se levanta el backend (puerto 3001) y después el frontend (puerto 5173). Ese orden es el correcto porque el frontend le pega al backend a través de `VITE_API_URL`.

### Archivos `.env`

**`backEnd/.env`** (variables del backend):

```
GROQ_API_KEY=...
OPENROUTER_API_KEY=...
CLIENT_URL=http://localhost:5173
MERCADOPAGO_ACCESS_TOKEN=...
```

**`.env`** (raíz del proyecto — variables del frontend):

```
VITE_API_URL=http://localhost:3001
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
```

---

## Integración con Mercado Pago

El token de acceso vive únicamente en el servidor (`.env`), nunca en el frontend.
Se usa el SDK oficial de Mercado Pago para Node.js (`mercadopago` v3).
El checkout está en modo sandbox con cuentas de prueba.
En producción se deben actualizar las `back_urls` con las URLs de Vercel y activar `auto_return: "approved"` en `backEnd/src/services/mercadopago.service.js`.

---

## Aclaración sobre el repositorio

Esta es la entrega final del TP. La primera entrega está en un repositorio separado. Este proyecto la extiende con autenticación, roles, CRUD completo, validación de stock, órdenes y pago con Mercado Pago.
