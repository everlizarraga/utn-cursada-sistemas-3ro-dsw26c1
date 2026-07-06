# Apunte Resumen — Semana 10 Teoría

## Manejo de Sesiones (JWT) y CORS

> **Propósito:** repaso de repetición espaciada. Cubre **todos** los puntos del apunte maestro (partes 1, 2 y 3) en forma condensada. El código se mantiene completo y comentado; los bloques "Para el parcial" van tal cual. Marcas: 🔴🟡🟢 = importancia | 🎯 = esencial para aplicar (TP) | 📘 = contexto para parcial. Para usar el resumen como machete improvisado, leé solo los bloques 🎯.

---

## Info operativa 📘

- **Parcial:** Medrano · ~1h30 · **a desarrollar** (no respuestas cortas) · es una **extensión del TP** (justificar decisiones, no codear). Tiene 4 categorías: **UI/front · backend · persistencia · funcionalidad (criterio)**. Modelo del cuatri pasado lo pasa Bell; dudas por Discord.
- **De esta clase:** **CORS → puede entrar al parcial.** **Sesiones/login → NO se evalúa la implementación** (concepto nice-to-have; no obligatorio para la Entrega 3, sí para la 4).
- 🔴 **Tip de oro:** en todo **endpoint REST** del parcial, aclarar **cómo se autentica** al usuario (header `Authorization: Bearer <JWT>` o cookie). Se pide en finales y se olvida.
- Detalle completo de Entrega 3 y fechas → `bitacora-semana10-teoria.md`.

---

# PARTE 1 — Sesiones: el modelo mental

## 1. HTTP es *stateless* 🔴📘

Cada request HTTP es independiente: el servidor **no recuerda** nada entre uno y otro. Sin un mecanismo de sesión, tras un `POST /login` exitoso, el siguiente `GET /mis-turnos` llega como un desconocido. La solución: que **cada request lleve una credencial** (un token) que diga quién es. La sesión le da "memoria" al servidor — y como el server sigue siendo stateless, esa memoria **viaja con el cliente en cada request**, no vive en el server.

> **📘 Para el parcial, si te preguntan:**
> *¿Por qué HTTP necesita un mecanismo de sesiones?*
> Porque HTTP es **sin estado**: cada request es independiente y el servidor no recuerda nada de los requests anteriores. Para identificar al usuario entre distintos requests, se usa una credencial (un token) que el cliente envía en cada pedido. Así el servidor sabe quién está haciendo cada request sin tener que "acordarse".

## 2. JWT (JSON Web Token) 🔴📘

String **firmado** que el backend genera al hacer login. Tres partes separadas por puntos:

| Parte | Qué es | Contenido |
|---|---|---|
| **Header** | Algoritmo de firma | `HS256` (HMAC-SHA256) |
| **Payload** | Datos del usuario | `{ "id": "u1", "rol": "paciente", "nombre": "Ana" }` |
| **Firma** | Verificación de integridad | Hash con un secreto que solo conoce el backend |

El **payload lleva el `rol`** → con leer el token ya sabés si es paciente o médico, sin tocar la base.

**Firmado ≠ encriptado** 🟡: la firma garantiza **integridad/autenticidad** (si modifican el payload, la firma deja de coincidir y el back lo rechaza), pero el payload **se puede leer** (está en Base64, no cifrado). Consecuencia directa: **nunca pongas datos sensibles en el payload** — solo `id`, `rol`, `nombre`.

> ⚠️ **Clase vs. realidad:** en clase se habló de "encriptación"; en rigor HS256 es **firma/hash**, no cifrado. Para el examen alcanza con "está firmado y la firma lo protege de modificaciones".

> **📘 Para el parcial, si te preguntan:**
> *¿Qué es un JWT y qué información lleva?*
> Es un **JSON Web Token**: un string firmado que el backend genera al hacer login. Tiene tres partes: **header** (algoritmo de firma), **payload** (datos del usuario, típicamente `id`, `rol` y `nombre`) y **firma** (verifica que el token no fue alterado). El cliente lo envía en cada request para identificarse.

## 3. Dónde se guarda: localStorage vs. cookie 🟡📘

| | **localStorage** *(recomendado TP)* | **Cookie httpOnly** |
|---|---|---|
| Acceso | `localStorage.getItem('token')` desde JS | El browser la manda sola |
| Visible desde JS | Sí | No |
| Persistencia | Sí | Sí |
| Complejidad | Simple | Requiere config CORS |
| Seguridad | Más expuesta a XSS | Más segura |

Trade-off de **seguridad** (XSS / man-in-the-middle). La cookie es más segura porque el JS no la lee, pero para el TP **localStorage** alcanza y es más simple.

## 4. Flujo completo: login → token → request → logout 🔴📘

**Login (una vez):** usuario completa form → `POST /login {email, pwd}` → Express valida y **genera el JWT con el `rol`** → `localStorage.setItem('token', jwt)` → React Router redirige según rol (`/paciente/...` o `/medico/...`).

**Cada request autenticado:** Axios + interceptor agrega `Authorization: Bearer <token>` → Express verifica la firma → `200 OK` + datos. Si el token falla/vence → **`401`** → el front redirige al login. Los tokens tienen **expiración** (tiempo de vida) para no quedar válidos para siempre.

**Logout:** `removeItem('token')` + `setUser(null)` + `navigate('/login')`. **Solo del lado cliente** — el server es stateless, no hay sesión que cerrar; la sesión *es* el token y vive en el navegador.

## 5. Roles en el TP: Paciente vs. Médico 🔴📘

El campo **`rol`** del payload (`"paciente"` | `"medico"`) define qué renderiza React y a qué accede cada uno.

| | **Paciente** (`/paciente/*`) | **Médico** (`/medico/*`) |
|---|---|---|
| **Vistas** | Buscar turnos · Mis turnos/historial · Notificaciones | Agenda del día · Disponibilidad · Cancelar/modificar · Historial paciente |
| **Puede** | Reservar · Cancelar (hasta 1h antes) | Marcar turno realizado · Cancelar/modificar |
| **NO puede** | Ver agenda del médico | Buscar turnos como paciente |

Al entrar a una ruta se compara **el rol que pide la ruta** con **el rol del token**. No coincide → no entra.

> ⚠️ **Clave:** proteger rutas en el front es **UX, no seguridad**. La seguridad real la pone el **backend** validando el JWT en cada endpoint. Si borran el componente desde DevTools o pegan directo a la API, solo el back los frena. **Doble validación siempre.**

> 🟢 **Nomenclatura:** la PPT usa plural (`/pacientes`), el código singular (`/paciente`). Acá uso **singular** (matchea el código). Elegí una forma y sé consistente.

---

# PARTE 2 — Sesiones: la implementación

**Dependencias:** front → `npm install axios jwt-decode` · back → `npm install jsonwebtoken`.

## 1. `SessionContext.jsx` — estado global de la sesión 🔴🎯

```jsx
// src/contexts/SessionContext.jsx
import { createContext, useContext, useState } from 'react';
import { jwtDecode } from 'jwt-decode';

const SessionContext = createContext(null);

export function SessionProvider({ children }) {

  // useState con "lazy init": la función corre UNA vez al montar.
  // Perfecta para recuperar la sesión leyendo localStorage al arrancar.
  const [user, setUser] = useState(() => {
    const token = localStorage.getItem('token');
    if (!token) return null;                 // no había sesión
    try {
      const payload = jwtDecode(token);      // { id, rol, nombre, exp }
      return payload.exp * 1000 < Date.now() ? null : payload;  // ¿vencido? → null
    } catch {
      return null;                           // token corrupto → sin sesión
    }
  });

  const login = (token) => {
    localStorage.setItem('token', token);    // persiste
    setUser(jwtDecode(token));               // y al estado
  };

  const logout = () => {                      // solo cliente
    localStorage.removeItem('token');
    setUser(null);
  };

  return (
    <SessionContext.Provider value={{ user, login, logout }}>
      {children}
    </SessionContext.Provider>
  );
}

// Hook custom: cualquier componente accede a { user, login, logout }.
export const useSession = () => useContext(SessionContext);
```

Claves: **lazy init** (función dentro de `useState`, corre una vez) · **expiración** (`exp * 1000 < Date.now()`) · `login()` recibe **solo el token** (lo decodifica adentro) · `useSession` evita repetir `useContext`. Mismo patrón que el Context del contador, aplicado a la sesión.

## 2. `utils/api.js` — interceptor de Axios 🔴🎯

```js
// src/utils/api.js
import axios from 'axios';

const api = axios.create({ baseURL: 'http://localhost:3000/api' });

// REQUEST: agrega el token en CADA pedido.
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) config.headers.Authorization = `Bearer ${token}`;  // patrón "Bearer <token>"
  return config;                                                 // devolver config sí o sí
});

// RESPONSE: si el back contesta 401, cierra sesión y al login.
api.interceptors.response.use(null, (error) => {
  if (error.response?.status === 401) {
    localStorage.removeItem('token');
    window.location.href = '/login';
  }
  return Promise.reject(error);   // re-propaga el error
});

export default api;
```

Usás `api.get(...)` en vez de `axios.get(...)` y el token se engancha solo. Request interceptor = mete el token de salida; response interceptor = red de seguridad ante el 401.

## 3. `middleware/auth.js` — verificar el token (Express) 🔴🎯

```js
// middleware/auth.js
const jwt = require('jsonwebtoken');

const verificarToken = (req, res, next) => {
  const auth = req.headers.authorization;        // "Bearer eyJhb..."

  if (!auth?.startsWith('Bearer ')) {            // ¿vino y arranca con Bearer?
    return res.status(401).json({ error: 'Token requerido' });
  }
  try {
    const payload = jwt.verify(
      auth.split(' ')[1],                        // el token, sin "Bearer "
      process.env.JWT_SECRET                     // secreto desde .env
    );
    req.user = payload;                          // usuario disponible para el handler
    next();                                      // OK, seguí
  } catch {
    res.status(401).json({ error: 'Token inválido' });  // firma inválida o vencido
  }
};

// Uso en ruta protegida (el middleware corre ANTES del handler):
router.get('/mis-turnos', verificarToken, async (req, res) => {
  const turnos = await TurnoService.findByPaciente(req.user.id);
  res.json(turnos);
});
```

Mismo patrón `(req, res, next)` que tu error handler / middleware de validaciones. Lee `Authorization`, valida con `jwt.verify`, deja el usuario en `req.user`, y corta con `401` si algo falla.

## 4. `ProtectedRoute.jsx` — proteger rutas (React) 🔴🎯

```jsx
// src/components/ProtectedRoute.jsx
import { Navigate } from 'react-router-dom';
import { useSession } from '../contexts/SessionContext';

export function ProtectedRoute({ children, rolRequerido }) {
  const { user } = useSession();
  if (!user)                                       // sin sesión
    return <Navigate to="/login" replace />;
  if (rolRequerido && user.rol !== rolRequerido)   // rol incorrecto
    return <Navigate to="/unauthorized" replace />;
  return children;                                 // OK, renderiza
}
```

```jsx
// src/App.jsx
export default function App() {
  return (
    <SessionProvider>                              {/* sesión global */}
      <BrowserRouter>
        <Routes>
          <Route path="/login" element={<LoginPage />} />   {/* pública */}

          <Route path="/paciente/*" element={
            <ProtectedRoute rolRequerido="paciente">
              <DashboardPaciente />
            </ProtectedRoute>
          } />

          <Route path="/medico/*" element={
            <ProtectedRoute rolRequerido="medico">
              <DashboardMedico />
            </ProtectedRoute>
          } />
        </Routes>
      </BrowserRouter>
    </SessionProvider>
  );
}
```

> ⚠️ `ProtectedRoute` protege la **UI**, no los **datos**. El que protege los datos es el `verificarToken` del **backend**. Front = UX; seguridad = back.

## 5. Estructura + checklist mínimo 🔴🎯

```
src/
├── contexts/SessionContext.jsx   ← proveedor global
├── components/ProtectedRoute.jsx ← guardián de rutas
├── utils/api.js                  ← axios + interceptor
├── pages/
│   ├── LoginPage.jsx             ← pública
│   ├── paciente/  (Dashboard, BuscarTurnos, Carrito ← solo estado React)
│   └── medico/    (Dashboard, Agenda)
└── App.jsx                       ← Routes + SessionProvider
```

- [ ] `POST /login` devuelve `{ token }` con `rol` en el payload
- [ ] `SessionContext` lee/guarda token en localStorage
- [ ] Maneja token expirado al inicializar (chequeo de `exp`)
- [ ] Axios: interceptor de **request** (Authorization) y de **response** (redirige en 401)
- [ ] `ProtectedRoute` verifica sesión y rol
- [ ] **El backend también valida el JWT en cada endpoint** ← el que más se olvida

💡 Para probar expiración: poné un TTL corto (ej. 30s) y verificá que vencido te mande al login.

## 6. Errores comunes 🔴📘

| ✗ Error | ✓ Correcto | Por qué |
|---|---|---|
| Solo ocultar botones en el front | El back **también** valida el rol | Cualquiera llama a la API directo |
| Datos sensibles en el Context | Solo `id`, `rol`, `nombre` | El Context vive en el cliente |
| Commitear `JWT_SECRET` | `.env` + `.env` en `.gitignore` | Si se filtra, forjan tokens válidos |
| No manejar token expirado | Verificar `exp` + capturar `401` | El JWT tiene `expiresIn` → 401 al vencer |

Hilo conductor: **la seguridad real está en el backend.**

> **📘 Para el parcial, si te preguntan:**
> Cuando te pidan diseñar un **endpoint REST**, no alcanza con la URL y el verbo. **Siempre aclará cómo se autentica al usuario.** Ej. para "una ruta para acceder a mis reservas":
> ```
> GET /usuarios/{userId}/reservas
> Autenticación: header Authorization: Bearer <JWT>
>   (el backend verifica el token y que el userId coincida con el del payload)
> ```
> El corrector busca que respondas: *¿cómo sabe el servidor que ese usuario accede a lo suyo y no a lo de otro?*

---

# PARTE 3 — CORS

## 1. Qué es 🔴📘

**CORS = Cross-Origin Resource Sharing.** En la práctica, **un error**. Es una **política de seguridad del navegador**: cuando tu página pide un recurso a un **origen distinto**, el browser bloquea la respuesta si no trae los permisos. Clave: **no es problema del server** — el server recibe y responde; es el **browser** el que bloquea que esa respuesta llegue a tu JS.

> ⚠️ **Clase vs. PPT:** en clase se dijo "el request no se hizo"; la PPT precisa "el server responde, el browser bloquea". Para el parcial: **CORS = política del navegador que bloquea respuestas entre orígenes distintos cuando faltan permisos.**

## 2. Por qué ocurre — la idea de "origen" 🔴📘

**Origen = protocolo + dominio + puerto.** Si difiere cualquiera de los tres, son orígenes distintos. El caso del TP:

```
Front:  http://localhost:5173   (Vite/React)
Back:   http://localhost:3000   (Express)
```

Mismo host y protocolo, **puerto distinto** → orígenes distintos → salta CORS cuando el front le pega al back.

## 3. Cómo se ve el error 🟡📘

- **Network:** request fallado, **sin response HTTP** (ni 200, ni 404, ni 500) → `net::ERR_FAILED`. No es error del server: el browser cortó la entrega.
- **Consola:** *"blocked by CORS policy: No 'Access-Control-Allow-Origin' header..."* + el origen (`from origin http://localhost:5173`).

La pista de que es CORS: habla de *"CORS policy"* y del header `Access-Control-Allow-Origin` faltante. 💡 Axios a veces lo maneja, a veces no — si se frena al buscar turnos, sospechá de CORS.

## 4. Cómo se resuelve — las tres formas 🔴🎯

Siempre **en el backend** (`server.js`), porque el server debe mandar el header de permiso.

```js
// A) Middleware manual con append
app.use((req, res, next) => {
  res.append('Access-Control-Allow-Origin', ['*']);
  res.append('Access-Control-Allow-Methods', ['GET']);
  next();
});

// B) Middleware manual con setHeader
app.use((req, res, next) => {
  res.setHeader('Access-Control-Allow-Origin', '*');
  next();
});

// C) Paquete cors (RECOMENDADA)
const cors = require('cors');
app.use(cors());

// C afinada: permitir solo tu front
app.use(cors({ origin: 'http://localhost:5173' }));
```

`'*'` = permito cualquier origen (alcanza para el TP). 🛠️ Si `npm install` falla con `cors@2.8.6`, usá `^2.8.5`.

## 5. Preflight 🟡📘

Para requests "no simples" (ciertos métodos/headers), el browser manda primero un `OPTIONS` (**preflight**) preguntando si la operación está permitida; solo si el server dice que sí, manda el request real. **El paquete `cors` lo maneja solo.**

## 6. Repo de ejemplo 📘

`ejemplo-cors`: **backend** Express `:3000` con `GET /api/profes` (devuelve nombres), **viene sin el fix** para que veas el error. **Frontend** Vite/React con un botón que hace `fetch` al back → dispara CORS. `solucion-a-error-cors.txt` trae las 3 soluciones. Detalles: el demo usa `fetch` (en el TP vas con **Axios**); y el `listen` está antes de las rutas (la forma canónica es al revés).

> **📘 Para el parcial, si te preguntan:**
> *¿Qué es CORS y cómo se soluciona?*
> Es una **política de seguridad del navegador** que bloquea las respuestas de requests hechos a un **origen distinto** (protocolo + dominio + puerto) al de la página. No es un error del servidor: el server responde, pero el browser bloquea la respuesta si no encuentra el header `Access-Control-Allow-Origin`. Se resuelve **en el backend**, haciendo que el server envíe ese header — en Express, lo más simple es el paquete `cors` con `app.use(cors())`.

---

**FIN DEL APUNTE RESUMEN — SEMANA 10 TEORÍA**
