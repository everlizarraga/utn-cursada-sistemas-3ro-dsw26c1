# Complemento — Semana 2 Teoría (Martes 07/04)

## Desarrollo de Software — UTN FRBA — 1C 2026

---

## Parte A: Aclaraciones Destiladas

### RESTful: qué significa y cuáles son las reglas

Una API es **RESTful** cuando cumple las reglas/convenciones que define REST. En la práctica casi ninguna API cumple el 100% al pie de la letra (los profes dieron el ejemplo de GitHub, que no es REST en todas sus rutas), pero el concepto formal es ese: si las cumple, es RESTful.

Las reglas que se vieron en clase y que la cátedra espera que se sepan son: recursos como sustantivos (no verbos en las URLs), recursos en plural por convención, verbos HTTP para las acciones (GET, POST, PUT, PATCH, DELETE), stateless (sin estado entre requests), comunicación vía HTTP, formato estándar de respuesta (JSON generalmente) y códigos de respuesta HTTP coherentes.

REST como estándar formal tiene otros principios (interfaz uniforme, sistema en capas, cacheabilidad) que el profe no cubrió. Para el parcial/final, responder con lo que se vio en clase.

> **Para el parcial, si te preguntan** qué significa RESTful: es una API que cumple las convenciones de REST — trabaja con recursos (sustantivos, no verbos) en las URLs, usa verbos HTTP para las acciones, recursos en plural, es stateless, y responde con códigos HTTP coherentes.

---

## Parte B: Respuestas del Checkpoint

---

**1. ¿Qué es la arquitectura de software y qué la define?**

Es una descripción de la solución completa de un sistema que comprende decisiones de tecnología, diseño, infraestructura e incluso hardware. Se define a partir de los requerimientos funcionales y no funcionales — no se elige "porque está de moda" sino en función del contexto: qué necesita el cliente, los recursos disponibles, el tamaño del equipo y hacia dónde va el proyecto.

---

**2. Explicá el modelo cliente-servidor con un ejemplo concreto.**

El cliente es quien envía peticiones (requests) y el servidor es quien las procesa y devuelve respuestas (responses). Generalmente el cliente es una aplicación frontend (web o mobile) y el servidor es un backend. Ejemplo: un usuario busca "remeras" en Mercado Libre. El navegador (cliente) envía un request al backend (servidor) pidiendo productos de tipo remera. El servidor consulta la base de datos, recolecta la información y le devuelve una respuesta al frontend con los datos para mostrar.

---

**3. ¿Qué diferencia hay entre un monolito y microservicios? ¿Cuándo conviene cada uno?**

En un monolito, toda la aplicación vive en un solo servidor con alto acoplamiento entre sus partes. En microservicios, se divide en múltiples servicios pequeños, cada uno con una responsabilidad acotada (alta cohesión) y mínima dependencia entre ellos (bajo acoplamiento). El monolito conviene para proyectos chicos, MVPs o equipos pequeños — es más simple de desarrollar, desplegar y mantener. Los microservicios convienen cuando el equipo y el proyecto crecen, pero implican mayor complejidad de mantenimiento, despliegue y comunicación entre servicios. La decisión siempre depende del contexto.

---

**4. ¿Qué es un BFF y qué problema resuelve?**

BFF (Backend-for-Frontend) es un servidor intermedio entre el frontend y los backends reales. Resuelve el problema de que el frontend tenga que conocer y comunicarse con múltiples backends distintos, procesando cada respuesta de forma diferente. El BFF centraliza esa complejidad: el front le pega a un solo lugar, y el BFF se encarga de distribuir las peticiones a los backends correspondientes y "masticar" la información para que el frontend la reciba lista para mostrar. Cada frontend tiene su propio BFF.

---

**5. ¿Qué es cohesión y acoplamiento? ¿Qué valores se buscan en microservicios?**

Cohesión mide qué tan relacionadas y enfocadas están las responsabilidades dentro de un componente/servicio. Acoplamiento mide el grado de dependencia entre diferentes componentes/servicios. En microservicios se busca **alta cohesión** (cada servicio tiene una responsabilidad clara y enfocada) y **bajo acoplamiento** (los servicios dependen lo menos posible entre sí, de modo que cambiar uno no rompa los demás).

---

**6. ¿Qué es una API? ¿En qué se parece a la interfaz de una clase en OOP?**

Una API (Application Programming Interface) es un contrato entre dos componentes que define cómo se comunican: qué se puede pedir, en qué formato, qué parámetros recibe y qué devuelve. Se parece a la interfaz de una clase en OOP porque así como los métodos públicos de una clase definen cómo interactuar con sus instancias (qué mensajes entiende, qué parámetros recibe, qué devuelve), una API HTTP define lo mismo pero entre servicios que se comunican por red.

---

**7. ¿Qué reglas define REST para las URLs? Dá un ejemplo de una URL RESTful y una que no lo sea.**

REST define que las URLs trabajen con recursos (sustantivos), no con acciones (verbos). Los recursos van en plural por convención. La jerarquía va de lo general a lo particular. Ejemplo RESTful: `GET /cursos/K3553/estudiantes` (recurso "estudiantes" dentro del curso K3553). Ejemplo no RESTful (sería RPC): `GET /obtenerEstudiantesDeCurso?curso=K3553` (tiene un verbo "obtener" en la URL).

---

**8. Para cada verbo HTTP (GET, POST, PUT, PATCH, DELETE), explicá qué hace y si lleva body.**

- **GET:** obtiene/lee recursos. No lleva body.
- **POST:** crea un recurso nuevo. Lleva body con los datos del recurso a crear.
- **PUT:** actualiza un recurso completo (pisa todo el objeto). Lleva body con el recurso entero.
- **PATCH:** actualiza parcialmente un recurso (solo los campos que se quieren modificar). Lleva body con los campos a modificar.
- **DELETE:** elimina un recurso. Puede o no llevar body (depende del diseño, pero es más común sin body).

---

**9. ¿Qué código de respuesta devolverías en cada caso?**

- Request exitoso que devuelve datos → **200 OK**
- Recurso creado exitosamente → **201 Created**
- Recurso no encontrado → **404 Not Found**
- Request con campo obligatorio faltante → **400 Bad Request**
- Error interno del servidor → **500 Internal Server Error**

---

**10. ¿Cuál es la diferencia entre un framework y una library?**

Una library (biblioteca) es una herramienta externa que se importa para un uso puntual — el desarrollador controla cuándo y cómo usarla, sin que defina la estructura del proyecto. Un framework define un marco de trabajo completo: impone reglas, estructura de archivos y convenciones a todo el proyecto. La diferencia clave es la inversión de control: con una library, vos la llamás; con un framework, el framework te llama a vos.

---

**FIN DEL COMPLEMENTO — SEMANA 2 TEORÍA**
