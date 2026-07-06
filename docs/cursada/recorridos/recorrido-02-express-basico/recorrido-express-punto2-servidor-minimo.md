# Recorrido Express — Punto 2

## El servidor más mínimo posible

> **Sobre este documento:** Segundo paso del recorrido. En el punto 1 vimos *qué es* Express y *por qué* existe. Ahora vamos a ver **cómo prender un servidor Express** en su forma más mínima. Sin rutas, sin lógica, sin validaciones. Solo el esqueleto pelado para que veas la forma antes de llenarlo.

---

## 1. La idea

Antes de escribir una sola ruta, necesitás entender qué significa **"levantar un servidor"**. Porque cuando hacés `npm run dev` y ves `El servidor inicializó correctamente en el puerto 3000`, está pasando algo muy concreto: tu programa quedó **escuchando** en un puerto de tu computadora, esperando que alguien le mande una petición HTTP.

Esas son dos palabras importantes: **escuchando** y **puerto**. Vamos con ambas.

---

## 2. ¿Qué es un puerto?

Pensá tu computadora como un edificio de oficinas. La dirección IP es la dirección del edificio (`127.0.0.1` si es tu propia máquina, también llamada `localhost`). Pero el edificio tiene muchas oficinas adentro, cada una con su número. Esas oficinas son los **puertos**.

Cuando un programa "escucha en el puerto 3000", es como si abriera la oficina 3000 y dijera "acepto visitas acá". Si alguien toca la puerta 3000, el programa responde. Si toca la 3001, ese programa no se entera — esa puerta está cerrada o la tiene otro programa.

Algunos puertos tienen convenciones:
- **80** → HTTP por defecto (por eso cuando escribís `http://google.com` sin número, el navegador asume 80).
- **443** → HTTPS por defecto.
- **3000, 5000, 8080** → convenciones informales para desarrollo local.

En desarrollo usamos 3000 (u otro arbitrario) porque el 80 suele requerir permisos de administrador y es complicado en una máquina de desarrollo.

---

## 3. El servidor más mínimo en Express

Este es el código más corto que existe para tener un servidor Express vivo:

```js
// 1) Importo Express desde el paquete que instalamos con npm install express
import express from 'express';

// 2) Creo la "aplicación" Express. Esto es el objeto central
//    que voy a usar para definir rutas, middlewares, configuración, etc.
const app = express();

// 3) Le digo a la aplicación que se ponga a escuchar en el puerto 3000.
//    El segundo argumento es un callback: una función que Express ejecuta
//    UNA SOLA VEZ, cuando el servidor terminó de arrancar exitosamente.
app.listen(3000, () => {
  console.log('Servidor corriendo en puerto 3000');
});
```

Cuatro líneas ejecutables. Con eso ya tenés un servidor que está vivo en el puerto 3000. Si lo corrés con `node index.js`, vas a ver el mensaje en consola y el proceso va a quedar corriendo indefinidamente hasta que lo mates con `Ctrl+C`.

---

## 4. Analicemos línea por línea

### `import express from 'express'`

Esto lee el paquete `express` que está en tu carpeta `node_modules/` (se puso ahí cuando hiciste `npm install express`) y te da la **función principal** del framework, a la que le pusimos el nombre `express`. Por convención se llama así, pero podrías ponerle `xyz` y funcionaría igual.

### `const app = express()`

Acá llamás a esa función `express` (con los paréntesis `()`) y te devuelve un **objeto aplicación**, al que por convención se le dice `app`. Este objeto es tu servidor en memoria: todas las rutas, middlewares y configuraciones que le agregues, se agregan a `app`.

Ahora, ojo: en este punto, `app` **todavía no está corriendo**. Es como haber armado un motor sin arrancarlo. Existe, tiene forma, pero no está escuchando nada.

### `app.listen(3000, callback)`

Acá es donde el motor arranca. `listen` es el método que toma toda la configuración que tiene `app` y la pone a escuchar en un puerto concreto.

- El **primer argumento** es el puerto (3000).
- El **segundo argumento** es un **callback**: una función que Express ejecuta *una vez*, cuando termina de arrancar el servidor. Sirve para loguear "ya arrancó" o para hacer cualquier inicialización que dependa de que el servidor esté vivo.

Es importante notar que `app.listen()` **no bloquea el programa en el sentido tradicional**. Técnicamente, el programa sigue vivo porque Node mantiene abierto el *event loop* mientras haya cosas escuchando (como el servidor). Pero no "congela" la ejecución — simplemente queda atento a eventos de red.

---

## 5. ¿Y ahora qué?

Si corrés ese código y abrís el navegador en `http://localhost:3000`, vas a ver un mensaje tipo **"Cannot GET /"**.

Eso **no es un error**. Es Express diciéndote educadamente: *"Llegó una petición GET a la raíz `/`, pero vos no definiste ninguna ruta que la atienda. Acá tenés un 404 de regalo."*

O sea: el servidor funciona. Lo que falta es darle **rutas** para que tenga qué responder. Eso viene en el punto 3 del recorrido.

---

## 6. Variante: el puerto como variable

Un pequeño toque que vas a ver mucho (y que Juani hizo en clase):

```js
import express from 'express';

const app = express();

const puerto = 3000;

app.listen(puerto, () => {
  console.log('Servidor inicializó correctamente en el puerto ' + puerto);
});
```

Lo único que cambia es que el puerto está guardado en una variable. ¿Por qué? Dos razones:

1. **Evitás repetirlo** si lo necesitás en más de un lugar (por ejemplo, en el mensaje del `console.log`).
2. **Facilita el cambio** si más adelante querés cambiar de puerto, o si el puerto viene de una variable de entorno (cosa que se ve en materias posteriores).

Ambas versiones son equivalentes. La segunda es un poco más prolija.

---

## 7. Cómo probarlo

Si tu `package.json` tiene el script `dev` así:

```json
"scripts": {
  "start": "node index.js",
  "dev": "node --watch index.js"
}
```

Podés correr el servidor con:

```bash
npm run dev
```

El `--watch` es una flag de Node que **reinicia automáticamente el servidor cada vez que cambiás un archivo**. Sin eso, tendrías que matar el proceso con `Ctrl+C` y volverlo a arrancar a mano cada vez. Con `--watch`, es todo automático.

Para corroborar que el servidor está vivo:

1. Abrís el navegador en `http://localhost:3000` → vas a ver `Cannot GET /`.
2. O abrís Postman, hacés una petición `GET` a `http://localhost:3000/lo-que-sea` → respuesta 404.

Cualquiera de las dos opciones te confirma que el servidor está escuchando.

---

## 8. La forma mental que te conviene tener

> **Express no "hace" nada por sí solo.** Express es una estructura que vos llenás. El servidor arranca vacío y va a responder `404 Not Found` a todo, hasta que vos empieces a agregarle rutas y middlewares.

Mantené esa imagen: un **recipiente vacío** que vos llenás poco a poco. Las rutas que se agreguen, los middlewares que pongas, las validaciones que definas — todo se *registra* en el objeto `app` **antes** de que llames a `app.listen()`.

Después de `app.listen()`, el servidor está vivo y escuchando, y usa todo lo que registraste para decidir qué hacer con cada petición que llegue.

---

## Checkpoint rápido

Antes de avanzar al punto 3, respondete:

1. ¿Qué es un puerto? Si tuvieras que explicárselo a alguien sin usar la palabra "puerto", ¿qué analogía usarías?
2. `const app = express()` — ¿qué hace exactamente esa línea? ¿El servidor ya está corriendo ahí?
3. ¿Cuál es la diferencia entre crear la app (`express()`) y levantarla (`app.listen()`)?
4. Si arrancás el servidor sin definir ninguna ruta y entrás al navegador, ¿qué ves? ¿Por qué no es un error de Express?
5. ¿Qué hace la flag `--watch` en el script `dev`?

---

## Qué viene después

**Punto 3 del recorrido: "La primera ruta: `app.get`, `req` y `res`"** — vamos a agregar la primera ruta al servidor vacío que acabamos de ver. Ahí aparecen los dos objetos más importantes de Express: `req` (lo que te pidió el cliente) y `res` (cómo le respondés).

---

**FIN DEL PUNTO 2**
