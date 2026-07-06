# Manejo de Sesiones en React + Express

> **Materia:** Desarrollo de Software (DdS) — UTN
> **Clase:** 10 (introductoria al tema)
> **Origen:** transcripción fiel de los slides del profe (`_POC-SESIONES.pdf`, 12 slides).
> **Temas:** HTTP sin estado · JWT · localStorage · React Context · Rutas protegidas
>
> *Este archivo es una conversión 1:1 de los slides para transporte ligero. No agrega contenido ni reinterpreta: reproduce lo que dicen las diapositivas. El único ajuste es que el código, que la extracción del PDF rompía, se reconstruyó limpio e indentado preservando la lógica exacta. Los diagramas visuales se representan como tablas / listas conservando toda la información.*

---

## Agenda de hoy

| # | Tema | Bajada |
|---|---|---|
| 01 | El problema: HTTP sin estado | Por qué el servidor no recuerda quiénes somos |
| 02 | JWT + localStorage | El token, su payload y dónde guardarlo |
| 03 | Flujo completo | Login → Token → Request autenticado → Logout |
| 04 | Roles en Sweet Medical | Paciente vs Médico: cómo diferenciarlos |
| 05 | Código: React + Express | SessionContext, axios interceptor, middleware |
| 06 | Rutas protegidas con React Router | ProtectedRoute y cómo usarlo |

---

## 01 · El problema: HTTP es sin estado (stateless)

**Cada request HTTP es completamente independiente. El servidor no recuerda nada del request anterior.**

| Sin sesión | Con sesión |
|---|---|
| `Req 1: POST /login → OK, sos Ana` | `Req 1: POST /login → guarda token` |
| `Req 2: GET /mis-turnos` | `Req 2: GET /mis-turnos + token JWT` |
| Servidor: *"¿Quién sos? No tengo idea"* | *"Hola Ana! Tus turnos son..."* ✓ |

> *La sesión le da "memoria" al servidor entre requests. En React puro usamos JWT guardado en localStorage.*

---

## 02 · JWT + localStorage

**JWT (JSON Web Token): string firmado que el backend genera al hacer login.**

Anatomía del token (tres partes separadas por `.`):

```
eyJhbGciOiJIUzI1NiJ9 . {"id":"u1","rol":"paciente","nombre":"Ana"} . HMAC_SHA256(...firma...)
```

| Parte | Qué es |
|---|---|
| **Header** | El algoritmo |
| **Payload** | Los datos del usuario |
| **Firma** | La verificación |

### ¿Por qué localStorage en React puro?

| localStorage — *Recomendado para el TP* | Cookie httpOnly — *Más segura, más compleja* |
|---|---|
| El JS lo lee con `getItem('token')` | El browser la envía automáticamente |
| Persiste entre recargas de página | No accesible desde JS |
| Simple de implementar en React | Requiere config CORS en Express |

---

## 03 · Flujo completo: login → token → request → logout

**Login (primer request):**

| Paso | Actor | Acción |
|---|---|---|
| 1 | Usuario | Completa formulario |
| 2 | React | `POST /login` con `{ email, pwd }` |
| 3 | Express | Valida, genera JWT con rol |
| 4 | localStorage | `setItem("token", jwt)` |
| 5 | React Router | Redirige según rol del payload |

**Cada request autenticado posterior:**

```
axios.get() + interceptor agrega Authorization header
        → Express verifica JWT con jwt.verify()
                → 200 OK + datos de la API
                → ó si el token falla → 401
                        → interceptor axios redirige a /login
```

**Logout:**

`localStorage.removeItem('token')` + `setUser(null)` + `navigate('/login')` — solo del lado cliente, sin llamar al backend.

---

## 04 · Roles en Sweet Medical: Paciente vs Médico

**El JWT incluye `rol: "paciente" | "medico"` — eso define qué renderiza React.**

| | Paciente | Médico |
|---|---|---|
| **Ruta base** | `/pacientes/*` | `/medicos/*` |
| **Vistas** | Buscar turnos disponibles · Mis turnos / historial · Notificaciones | Agenda del día · Administrar disponibilidad · Cancelar / modificar turnos · Historial de paciente |
| **Puede** | Reservar, cancelar con 1h+ | Marcar turno como realizado |
| **NO puede** | Ver agenda del médico | Buscar turnos como paciente |

---

## 05 · Código — SessionContext.jsx (React)

*El Context guarda el usuario en estado global de React, leyendo el token de localStorage al iniciar.*

```jsx
import { createContext, useContext, useState } from 'react';
import { jwtDecode } from 'jwt-decode';

const SessionContext = createContext(null);

export function SessionProvider({ children }) {
  // Recupera sesión previa al recargar la página
  const [user, setUser] = useState(() => {
    const token = localStorage.getItem('token');
    if (!token) return null;
    try {
      const p = jwtDecode(token);
      return p.exp * 1000 < Date.now() ? null : p;
    } catch { return null; }
  });

  const login = (token) => {
    localStorage.setItem('token', token);
    setUser(jwtDecode(token));
  };

  const logout = () => {
    localStorage.removeItem('token');
    setUser(null);
  };

  return (
    <SessionContext.Provider value={{ user, login, logout }}>
      {children}
    </SessionContext.Provider>
  );
}

export const useSession = () => useContext(SessionContext);
```

**Notas del slide (callouts):**

- **useState con lazy init** — La función dentro de `useState()` se ejecuta solo una vez al montar. Perfecta para leer localStorage.
- **Manejo de expiración** — Comparamos `exp * 1000` con `Date.now()` para detectar tokens vencidos antes de usarlos.
- **login() recibe el token** — La función `login()` solo necesita el token. El componente que llama a la API se lo pasa tras el `POST /login`.
- **useSession hook** — Cualquier componente puede llamar `useSession()` para acceder a `{ user, login, logout }`.

---

## 05 · Código — axios interceptor + middleware Express

*El interceptor agrega el token en cada request. El middleware de Express lo verifica en el backend.*

**Frontend — `utils/api.js` (axios interceptor):**

```js
// utils/api.js
const api = axios.create({ baseURL: 'http://localhost:3000/api' });

// Agrega el token en CADA request automáticamente
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

// Si el backend responde 401 → token expirado
api.interceptors.response.use(null, (error) => {
  if (error.response?.status === 401) {
    localStorage.removeItem('token');
    window.location.href = '/login';
  }
  return Promise.reject(error);
});

export default api;
```

**Backend — `middleware/auth.js` (Express):**

```js
// middleware/auth.js (Express)
const verificarToken = (req, res, next) => {
  const auth = req.headers.authorization;
  if (!auth?.startsWith('Bearer '))
    return res.status(401).json({ error: 'Token requerido' });
  try {
    const payload = jwt.verify(
      auth.split(' ')[1],
      process.env.JWT_SECRET
    );
    req.user = payload;
    next();
  } catch {
    res.status(401).json({ error: 'Token inválido' });
  }
};

// Uso en una ruta protegida:
router.get('/mis-turnos', verificarToken, async (req, res) => {
  const turnos = await TurnoService.findByPaciente(req.user.id);
  res.json(turnos);
});
```

---

## 06 · Rutas protegidas con React Router

*ProtectedRoute: un componente que verifica sesión y rol antes de renderizar la página.*

**`components/ProtectedRoute.jsx`:**

```jsx
// components/ProtectedRoute.jsx
import { Navigate } from 'react-router-dom';
import { useSession } from '../contexts/SessionContext';

export function ProtectedRoute({ children, rolRequerido }) {
  const { user } = useSession();

  if (!user)   // sin sesión
    return <Navigate to="/login" replace />;

  if (rolRequerido && user.rol !== rolRequerido)
    return <Navigate to="/unauthorized" replace />;

  return children; // OK, renderiza
}
```

**`App.jsx`:**

```jsx
// App.jsx
export default function App() {
  return (
    <SessionProvider>
      <BrowserRouter>
        <Routes>

          {/* Pública */}
          <Route path="/login" element={<LoginPage />} />

          {/* Solo pacientes */}
          <Route path="/paciente/*" element={
            <ProtectedRoute rolRequerido="paciente">
              <DashboardPaciente />
            </ProtectedRoute>
          } />

          {/* Solo médicos */}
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

> ⚠️ **ProtectedRoute protege la UI, pero el backend también debe verificar el JWT.** Si alguien borra el componente desde DevTools, igual no accede a los datos.

---

## Estructura recomendada + checklist

**Estructura de carpetas:**

```
src/
  contexts/
    SessionContext.jsx          ← proveedor global
  components/
    ProtectedRoute.jsx          ← guardián de rutas
  utils/
    api.js                      ← axios + interceptor
  pages/
    LoginPage.jsx               ← pública
    paciente/
      DashboardPaciente.jsx   BuscarTurnos.jsx
      Carrito.jsx               ← solo estado cliente
    medico/
      DashboardMedico.jsx     Agenda.jsx
  App.jsx                       ← Routes + SessionProvider
```

**Checklist mínimo:**

- ✅ `POST /login` retorna `{ token }` con rol en payload
- ✅ SessionContext lee y guarda token en localStorage
- ✅ Manejo de token expirado al inicializar
- ✅ axios con interceptor de request (Authorization header)
- ✅ axios con interceptor de respuesta (redirige en 401)
- ✅ ProtectedRoute verifica sesión y rol

> ⚠️ El backend también valida el JWT en cada endpoint.

---

## Errores comunes y cómo evitarlos

| 🔒 Seguridad | 📦 Datos en el Context |
|---|---|
| ✗ Solo ocultar botones en el frontend | ✗ Guardar datos sensibles en el Context |
| ✓ El backend también valida el rol | ✓ Solo guardar id, rol y nombre |
| *Alguien puede llamar directamente a la API. El frontend es UX, no seguridad.* | *El Context vive en el cliente. Nunca pongas el JWT completo o historial médico.* |

| 🔑 Secret | ⏰ Expiración |
|---|---|
| ✗ Commitear `JWT_SECRET` al repositorio | ✗ No manejar el token expirado |
| ✓ Usar `.env` y agregar `.env` al `.gitignore` | ✓ Verificar `exp` al iniciar y capturar 401 |
| *Si el secret se filtra, cualquiera puede forjar tokens válidos.* | *El JWT tiene `expiresIn`. Después de ese tiempo el backend lo rechaza con 401.* |

---

## Resumen

- HTTP es stateless → usamos JWT para darle memoria al servidor.
- JWT tiene `{ id, rol }` → lo guardamos en localStorage en React puro.
- SessionContext lee el token al iniciar y lo expone con `useSession()`.
- axios interceptor agrega el token en cada request automáticamente.
- ProtectedRoute verifica sesión y rol antes de renderizar la página.
- El carrito de Entrega 3 vive solo en estado React (sin backend).
- La seguridad real está en el backend, no en ocultar componentes.

---

**FIN — Transcripción fiel de los slides de la Clase 10 (Manejo de Sesiones en React + Express)**
