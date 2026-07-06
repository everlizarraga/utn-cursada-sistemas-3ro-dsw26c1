# 🔌 Apunte Maestro — Semana 11 Práctica · Parte 1
## Clase Práctica 11: Integración Front + Back con Axios

> **De qué va esta parte:** todo lo que pasa *alrededor* de una sola llamada al backend. Cómo se hace, dónde se hace, qué la rodea (Axios, la variable de entorno, CORS, el caché) y qué forma tiene lo que vuelve. Cuando entiendas bien **una** llamada de punta a punta, las demás son la misma receta cambiando el verbo y la URL — eso es la Parte 2.

---

## 1. 🔴 Qué significa "integrar" front y back

Hasta ahora el front mostraba hoteles que salían de un archivo **mock**: una lista de objetos JavaScript hardcodeada adentro del propio front (`mockdata/Hoteles.js`). Servía para maquetar sin depender de nadie, pero esos datos eran de mentira y vivían solo en el navegador.

**Integrar es reemplazar esos mocks por datos reales que vienen del backend.** El front deja de inventar la lista y se la pide al servidor de Express, que a su vez la saca de MongoDB.

El sistema completo, de una punta a la otra:

```
┌─────────────────────┐         HTTP          ┌──────────────────────┐         ┌──────────┐
│   FRONT (React)     │   ── request ──>      │   BACK (Express)     │  ──>    │ MongoDB  │
│   localhost:3001    │                       │   localhost:3000     │         │          │
│                     │   <── response ──     │   controller→service │  <──    │          │
│  pide datos, los    │      (JSON)           │   →repository        │         │          │
│  pinta en pantalla  │                       │                      │         │          │
└─────────────────────┘                       └──────────────────────┘         └──────────┘
```

> **Recordá** (de las semanas de backend): esa cadena `controller → service → repository → Mongo` ya la tenés armada. La novedad de hoy es **quién la dispara**: ahora es el front, por HTTP, en vez de Postman.

🟢 **Dato de la demo:** la app de la clase es **CIrbnb** (un clon de Airbnb con hoteles, reservas y promociones). En tu TP el dominio es otro (turnos, médicos, pacientes), pero la mecánica de integración es idéntica — al final de cada sección te marco el puente.

---

## 2. 🟡 ¿Qué eventos disparan una llamada al backend?

Una llamada al back no se hace "porque sí", se hace cuando pasa algo. Los disparadores típicos:

- **Al cargar/montar una pantalla** — ej.: la home pide la lista de hoteles apenas aparece.
- **Al hacer click en un botón** — ej.: "Guardar" en el checkout dispara el POST de la reserva.
- **Al cambiar un estado de la UI** — ej.: tocar un checkbox o un select que filtra.
- **Por el paso del tiempo** — ej.: revisar cada X segundos si hay una promoción nueva (esto es el *polling* de la Parte 2).

Tenelo presente como mapa: cada funcionalidad que integramos hoy cae en alguno de estos cuatro casos.

---

## 3. 🔴 ¿Dónde viven las llamadas? La capa de "service / api"

Las llamadas HTTP **no se escriben sueltas dentro de los componentes**. Se concentran en archivos aparte, llamados por convención `service` o `api`. El componente no sabe *cómo* se piden los datos; solo llama a una función y recibe el resultado.

Es la misma idea de **separación de responsabilidades** que ya usás en el back (el controller no habla con Mongo, le pide al service):

- El **componente** se ocupa de la UI (qué se ve, estados, eventos).
- El **service/api** se ocupa de hablar con el backend (la URL, el verbo, los headers, el manejo del error de red).

> ⚠️ **Nota sobre el repo (importante para no perderte):** en el código hay **dos** archivos parecidos:
> - `src/api/api.js` → **el bueno**, el que se usa de verdad. Tiene paginación, promoción, todo.
> - `src/service/hotelsService.js` → una versión vieja que quedó dando vueltas, sin paginación ni promoción. **Nadie lo importa.**
>
> Los componentes (`Home`, `HotelDetailPage`, `Checkout`) importan siempre de `api/api.js`. Mirá ese. El otro ignoralo.

En un proyecto grande conviene partir el `api.js` por dominio (`alojamientosApi.js`, `reservasApi.js`, `notificacionesApi.js`). En la demo está todo junto en un archivo por simplicidad, y se aclara que estaría mejor separado.

---

## 4. 🟡 UX: el usuario tiene que saber qué está pasando

Una llamada al back **tarda** (viaja por la red, la base responde). Durante esa espera, si la pantalla queda congelada sin avisar nada, el usuario piensa que se colgó y empieza a apretar botones — y ahí aparecen los problemas: reservas duplicadas, registros guardados "por la mitad", etc.

La regla de oro de UX en integración:

> **Siempre mostrale al usuario el estado del sistema.** Mientras carga → un *spinner* (loader) o un *skeleton*. Si algo falla → un mensaje de error. Nunca lo dejes a ciegas.

La forma canónica en React es un renderizado condicional contra un estado de carga:

```jsx
{loading ? <Spinner /> : <ListaDeHoteles />}
// si loading es true muestro el spinner; si no, muestro la lista
```

> ⚠️ **Cuidado con el ejemplo de los slides.** En la diapositiva, el `finally` del componente hacía `setHoteles(false)` cuando debería ser `setCargando(false)`. Tal como estaba, pisaba la lista con `false` y nunca apagaba el loader → "Cargando..." para siempre. **El repo lo resuelve más simple**, sin un flag `cargando` aparte: muestra el spinner mientras la lista esté vacía (lo vas a ver en la Parte 2):
>
> ```jsx
> {!hoteles.length ? <Spinner/> : <Contenido/>}
> // si el array está vacío (length 0 → falsy), spinner; apenas llegan datos, contenido
> ```

---

## 5. 🔴 Axios: el cliente HTTP

**Axios es un cliente HTTP basado en promesas.** Es la herramienta que usamos en el front para hacer los pedidos al back, en vez de `fetch` nativo.

Características que importan:

- **Basado en promesas** → se usa con `async/await`, igual que cualquier cosa asíncrona que ya conocés.
- **Isomórfico** → el *mismo* código corre en el navegador y en Node.js. (En el navegador usa `XMLHttpRequest` por debajo; en Node, el módulo HTTP). Nosotros lo usamos en el navegador, pero el código sería idéntico del lado del server.
- **Transforma JSON automáticamente** → no hay que hacer `JSON.parse` a mano. La respuesta ya viene parseada como objeto JS.
- **Intercepta requests y responses** → permite "engancharse" antes de mandar o después de recibir (no lo usamos hoy, pero existe).
- **Protege contra XSRF** (cross-site request forgery) de fábrica.

Se instala con `npm install axios` y se importa donde haga falta:

```js
import axios from 'axios';
```

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué es Axios y qué ventaja tiene?*
> Es un cliente HTTP basado en promesas, isomórfico (corre igual en navegador y Node). Frente a `fetch`, transforma JSON automáticamente (no requiere `.json()` ni `JSON.parse`), tiene interceptores de request/response, y maneja errores HTTP de forma más directa.

---

## 6. 🔴 La primera llamada real: traer los hoteles + la variable de entorno

Esta es la función del `api.js` que reemplaza al mock. La leemos entera y después la desarmamos:

```js
import axios from 'axios';

// La URL base del backend NO se hardcodea: se lee de una variable de entorno.
const API_BASE_URL = process.env.REACT_APP_API_URL

export const getHotels = async (page) => {
  try {
    // GET a http://localhost:3000/alojamiento?page=...
    const response = await axios.get(`${API_BASE_URL}/alojamiento?page=${page}`, {
      headers: {
        'Cache-Control': 'no-cache'   // (lo explicamos en la sección 8)
      }
    });
    return response.data;   // los datos están en .data, NO en response directo (sección 9)
  } catch (error) {
    console.error("Error obteniendo los hoteles", error);
    throw error;            // re-lanzo: que el componente decida qué mostrar
  }
}
```

### 6.1 ¿Por qué la URL va en una variable de entorno?

Porque la dirección del backend **cambia según el ambiente**: en tu compu es `http://localhost:3000`, pero en producción va a ser otra cosa (`https://api.miapp.com`). Si la hardcodeás en cada llamada, el día que despliegues tenés que salir a cambiar la URL en veinte lugares.

La solución: ponerla **una sola vez** en un archivo `.env` en la raíz del front, y leerla desde el código.

**Archivo `.env` (en la carpeta `client`):**
```
REACT_APP_API_URL=http://localhost:3000
```

**Cómo se lee en el código:**
```js
const API_BASE_URL = process.env.REACT_APP_API_URL
```

> 🔴 **Dos reglas de Create React App (CRA) que SÍ o SÍ tenés que respetar:**
> 1. **El nombre tiene que empezar con `REACT_APP_`.** CRA solo expone al navegador las variables con ese prefijo. Si la llamás `API_URL` a secas, `process.env.API_URL` te va a dar `undefined`.
> 2. **Si tocás el `.env`, reiniciá el `npm start`.** Las variables de entorno se leen cuando arranca la app; un cambio en caliente no se toma. (En la clase perdieron un rato justo por esto.)

> ⚠️ **Atención al nombre exacto:** en la clase la nombraron de palabra como "`REACT_APP_API_BASE_URL`", pero **en el repo real es `REACT_APP_API_URL`** (sin el `BASE`). Lo que vale es lo que está en el `.env`. Si te da `undefined`, lo primero a chequear es que el nombre en el `.env` y en `process.env.XXX` sean idénticos, carácter por carácter.

> 🧩 **Puente a tu TP (Next.js):** tu TP **no usa CRA, usa Next.js**, y ahí la regla cambia: las variables que querés exponer al navegador tienen que empezar con **`NEXT_PUBLIC_`** (ej.: `NEXT_PUBLIC_API_URL`), no con `REACT_APP_`. El concepto es el mismo (URL base en variable de entorno); lo que cambia es el prefijo. Si copiás `REACT_APP_` a tu TP, te va a quedar `undefined`.

---

## 7. 🔴 CORS: por qué el navegador bloquea tu primera llamada

Apenas tenés la llamada lista y recargás, el navegador te tira un error **aunque el back esté andando perfecto**. No es un bug tuyo: es **CORS** haciendo su trabajo.

### 7.1 Qué es CORS

**CORS** (Cross-Origin Resource Sharing — Intercambio de Recursos de Origen Cruzado) es un **mecanismo de seguridad basado en cabeceras HTTP** que controla desde qué **origen** un navegador tiene permitido pedirle recursos a un servidor.

Un **origen** es la combinación de **esquema + dominio + puerto**. Ojo: `http://localhost:3001` y `http://localhost:3000` son **orígenes distintos** porque cambia el puerto. Tu front (3001) le está pegando a tu back (3000): para el navegador, eso es una petición **de origen cruzado**, y por defecto la bloquea.

### 7.2 El preflight

Antes de la petición "real", para ciertos pedidos el navegador manda una **petición previa de chequeo** (la *preflight*): un `OPTIONS` que pregunta al servidor *"¿aceptás pedidos desde este origen, con este método?"*. En la consola la vas a ver como una request a `alojamiento` con estado **204** y tipo **preflight**.

Si el servidor responde que sí, contesta con cabeceras como:

```
Access-Control-Allow-Origin:  http://localhost:3001     ← desde acá te dejo entrar
Access-Control-Allow-Methods: GET, POST, PUT, DELETE    ← estos verbos te permito
```

Recién después de ese OK, el navegador deja pasar la petición real con los datos.

### 7.3 Cómo se habilita: en el BACKEND

Acá está el punto clave que confunde a mucha gente: **CORS se resuelve en el servidor, no en el front.** Es el back el que declara quién puede entrar. En Express se hace con el paquete `cors`, en la configuración del server:

```js
import cors from "cors";

// ... dentro del armado de la app de Express:
this.#app.use(cors({
  origin: 'http://localhost:3001',            // SOLO el front de React puede pegarle
  methods: ['GET', 'POST', 'PUT', 'DELETE'],  // verbos que el server acepta
  credentials: true                            // permite mandar cookies/credenciales
}));
```

Con eso, el back responde el preflight con el OK y el navegador deja pasar las llamadas.

> 🔴 **CORS es seguridad, NO un error que haya que "apagar".** Que te tire error es el sistema funcionando bien. Imaginá que un atacante levanta un clon de tu app en otro dominio para mandar requests maliciosas a tu backend: CORS hace que esas requests **no funcionen**, porque ese origen no está en la lista permitida. Por eso **nunca** lo desactives a lo bestia (`origin: '*'`) en producción.

> 🟡 **Para producción:** el `origin: 'http://localhost:3001'` está hardcodeado. En el deploy real, el front no corre en localhost, así que ese origen tendría que salir de una **variable de entorno** del back (igual idea que la URL del front).

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué es CORS y por qué da error al integrar?*
> Es un mecanismo de seguridad del navegador basado en cabeceras HTTP que restringe qué orígenes (esquema + dominio + puerto) pueden pedirle recursos a un servidor. Da error cuando el front (un origen, ej. localhost:3001) le pega a un back en otro origen (ej. localhost:3000) y el servidor no declaró ese origen como permitido. Se resuelve **en el backend**, habilitando el origen, los métodos y, si hace falta, las credenciales. No es un error a "desactivar": es protección contra requests de orígenes no autorizados.

---

## 8. 🟡 El 304 y el `Cache-Control: no-cache`

Resuelto el CORS, puede pasar otra cosa rara: la llamada se hace pero **no llegan datos nuevos**. En la consola ves un estado **304 (Not Modified)**.

**Qué significa:** el navegador (o un proxy) cacheó la respuesta anterior, y como el servidor le dice "no cambió nada desde la última vez", devuelve un 304 sin volver a mandar el body. Para datos estáticos está bárbaro; para datos que querés siempre frescos, te juega en contra.

**La solución usada en la demo** es pedir explícitamente que no se use caché, agregando un header a la llamada de Axios:

```js
const response = await axios.get(`${API_BASE_URL}/alojamiento?page=${page}`, {
  headers: {
    'Cache-Control': 'no-cache'   // forzá traer la respuesta fresca, no la cacheada
  }
});
```

Es un parche pragmático para la clase. Notá que **no todas** las llamadas lo necesitan; en el repo lo tienen `getHotels` y `getPromocion` (las que querés siempre actualizadas).

---

## 9. 🔴 La forma de la respuesta de Axios: `response.data`

El error más común al estrenar Axios. La respuesta de `axios.get(...)` **no es** directamente tus datos: es un **objeto de respuesta** con un montón de metadata (status, headers, config...). **Tus datos están adentro, en `.data`.**

```js
const response = await axios.get(`${API_BASE_URL}/alojamiento`);

// response       → objeto Axios completo { data, status, headers, config, ... }
// response.data  → ESTO es lo que te interesa (lo que devolvió tu API)

return response.data;   // ✓ correcto
// return response;     // ✗ te devuelve el sobre, no la carta
```

Si te olvidás del `.data`, el componente recibe el objeto entero de Axios y, cuando intenta hacer `.map()` sobre "la lista", explota o no muestra nada — porque la lista no está en la raíz, está en `.data`. En la clase fue exactamente el síntoma de "no me muestra los hoteles".

Como Axios **ya parsea el JSON**, en `response.data` tenés el objeto JS listo para usar — no hace falta `JSON.parse`.

> **🎯 Para el parcial, si te preguntan:**
> *Hacés `axios.get` y al recorrer la respuesta con `.map()` falla. ¿Por qué?*
> Porque `axios.get` resuelve a un objeto de respuesta (con `status`, `headers`, etc.), no a los datos directamente. Los datos de la API están en `response.data`. Hay que devolver/usar `response.data`, no `response`.

---

## Cierre de la Parte 1

Con esto ya tenés **una llamada andando de punta a punta**: el front le pide al back vía Axios, leyendo la URL de una variable de entorno, con CORS habilitado del lado del server, sin que el caché te devuelva un 304, y sabiendo que los datos vienen en `response.data`.

Todo lo que sigue es **aplicar esta misma receta** a cada funcionalidad concreta, cambiando el verbo (`GET`/`POST`) y la URL:

- Paginación (que el back no te mande *todos* los hoteles de una)
- Detalle de un hotel por su ID
- Crear una reserva (POST)
- El popup de promoción que aparece solo (polling con `setInterval`)

Eso es la **Parte 2**.

---

**FIN — APUNTE MAESTRO SEMANA 11 PRÁCTICA · PARTE 1**
