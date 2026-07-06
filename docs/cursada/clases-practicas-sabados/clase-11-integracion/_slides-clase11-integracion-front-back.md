# Integración Frontend - Backend (con Axios)

> **Materia:** Desarrollo de Software (DdS) — UTN.BA · Cátedra Desarrollo de Software
> **Clase:** 11 (práctica) — Integración Front y Backend
> **Origen:** transcripción fiel de los slides del profe (`Clase Práctica 11 - Integración Front y Backend.pdf`, 14 slides).
> **Temas:** eventos que disparan llamadas al back · dónde ubicar las llamadas · UX (spinner/skeleton) · Axios · renderizado con datos del back · CORS/preflight
>
> *Conversión 1:1 de los slides para transporte ligero. Reproduce lo que dicen las diapositivas sin reinterpretar. El código roto por la extracción del PDF se reconstruyó limpio e indentado, preservando la lógica exacta. **Excepción marcada:** el código del componente (slide 9) tiene un bug en el propio slide del profe; se reproduce tal cual y se señala en una `Nota de transcripción` claramente separada — el bug NO se corrige en el código, solo se flaguea.*

---

## Slide 1 · Portada

*Desarrollo de Software — UTN.BA · Cátedra Desarrollo de Software.* (Slide de portada, sin contenido.)

---

## Slide 2 · Agenda

- Integración Front-Back con Axios
- CORS
- Preguntas
- Práctica

---

## Slide 3 · Integración Front - Back

*(Slide divisor de sección.)*

---

## Slide 4 · Integración Frontend - Backend

**¿Cuáles son los eventos que pueden disparar una llamada al backend?**

Algunos eventos disparadores:

- Al cargar la página (ej: obtener usuario actual, datos iniciales)
- Al hacer click en un botón (ej: enviar formulario, abrir un modal)
- Al cambiar el estado de algo (ej: checkboxes, selects)
- El paso del tiempo (ej: notificaciones)

---

## Slide 5 · Integración Frontend - Backend

**¿Dónde realizamos las llamadas?**

- Las llamadas las podríamos implementar en archivos "services" o "api".
- Dentro de cada archivo service/api, podemos diseñar nuestra solución.

---

## Slide 6 · Integración Frontend - Backend — Cuestiones de UX

- El usuario necesita saber qué está pasando en todo momento, sino pensará que el Sistema "se colgó" o que pudo haber fallado y él no haberse enterado.
- Si no le avisamos lo que estamos haciendo, el usuario intentará por todos los medios realizar alguna acción hasta ver algún mensaje de éxito o error.
- Lo anterior puede generar inconsistencias en nuestro Sistema (registros duplicados, registros guardados "por la mitad", etc.)
- ***Lo ideal es siempre mostrar un spinner (loader) o un skeleton para que el usuario "se calme".***

```jsx
{loading ? <Spinner /> : <UserList />}
```

---

## Slide 7 · Axios

- Es un Cliente HTTP basado en Promises para node.js y el navegador.
- Es isomórfico (es decir, puede ejecutarse en el navegador y nodejs con el mismo código base).

**Características:**

- Hace XMLHttpRequests desde el navegador
- Hace peticiones HTTP desde node.js
- Soporta la API de Promise
- Intercepta requests y responses
- Transforma requests y datos de respuesta
- Transforma automáticamente datos JSON
- Provee soporte para proteger al cliente contra XSRF

---

## Slide 8 · Integración Frontend - Backend — Renderizado

Suponiendo que en nuestro Service tenemos:

```js
// hotelesService.js
export async function obtenerHoteles() {
  try {
    const response = await axios.get('https://api.midominio.com/hoteles');
    return response.data; // Axios ya hace el JSON.parse automáticamente
  } catch (error) {
    throw new Error('Error al obtener hoteles');
  }
}
```

---

## Slide 9 · Componente que consume el Service

```jsx
// Hoteles.jsx
import React, { useEffect, useState } from 'react';
import { obtenerHoteles } from './hotelesService';

export default function Productos() {
  const [hoteles, setHoteles] = useState([]);
  const [cargando, setCargando] = useState(true);

  useEffect(() => {
    async function cargar() {
      try {
        const data = await obtenerHoteles();
        setHoteles(data);
      } catch (e) {
        console.error(e);
      } finally {
        setHoteles(false);
      }
    }
    cargar();
  }, []);

  if (cargando) return <p>Cargando hoteles...</p>;

  return (
    <ul>
      {hoteles.map((hotel) => (
        <li key={hotel.id}>{hotel.nombre}</li>
      ))}
    </ul>
  );
}
```

> **⚠️ Nota de transcripción (no es contenido del slide — el código de arriba se reproduce tal cual, con sus errores).** El slide tiene dos deslices:
> 1. **Bug en el `finally`:** dice `setHoteles(false)`, pero debería ser `setCargando(false)`. Tal como está, `cargando` nunca pasa a `false`, así que el componente queda colgado para siempre en *"Cargando hoteles..."* y la lista no se renderiza nunca; además, pisa `hoteles` (un array) con `false`.
> 2. **Nombre del componente:** se llama `export default function Productos()` en un archivo `Hoteles.jsx` que renderiza hoteles — copy-paste de un ejemplo de "Productos" que quedó sin renombrar. No afecta el funcionamiento.

---

## Slide 10 · Intercambio de Recursos de Origen Cruzado — CORS

- Mecanismo basado en cabeceras HTTP que permite a un servidor indicar cualquier dominio, esquema, o puerto con un origen distinto del suyo desde el que un navegador debería permitir la carga de recurso.
- El navegador realiza una verificación previa al servidor para ver si este aceptaría la solicitud real.

**Ejemplo del slide (pestaña Network — el preflight):**

| Request | Status | Tipo |
|---|---|---|
| `alojamiento` | `204` | `preflight` (Preflight) |

Headers de la respuesta al preflight:

```
Access-Control-Allow-Methods:  GET,POST,PUT,DELETE
Access-Control-Allow-Origin:   http://localhost:3001
```

---

## Slide 11 · Links útiles

- https://axios-http.com/es/docs/intro
- https://developer.mozilla.org/es/docs/Web/HTTP/Guides/CORS/Errors

---

## Slide 12 · ¿Preguntas?

*(Slide de cierre, sin contenido.)*

---

## Slide 13 · ¡Gracias!

*(Slide de cierre, sin contenido.)*

---

## Slide 14 · Hands-on!

*(Slide de práctica, sin contenido — arranca la parte práctica de la clase.)*

---

**FIN — Transcripción fiel de los slides de la Clase Práctica 11 (Integración Front y Backend).**
