# 🐳 Docker y Despliegue — Parte 1: Qué es Docker y por qué existe

**Apunte maestro · Desarrollo de Software · UTN FRBA**

---

## 🧭 ¿Dónde estamos parados?

Esta es la primera de cuatro partes. El objetivo final de todo el bloque es **poner tu TP en internet**: que cualquier persona del mundo pueda entrar a una URL y usar tu aplicación. Eso es lo que se llama *desplegar* (o *deployar*, del inglés *deploy*).

Pero antes de mandar nada a internet, hay que entender la herramienta con la que vamos a empaquetar tu aplicación: **Docker**. Esta parte es 100% en tu propia computadora. No tocamos internet todavía, no gastamos plata, no configuramos nada remoto. Solo instalamos Docker en tu Windows y aprendemos qué es y cómo se usa, jugando con ejemplos que corren en tu máquina.

Si nunca en tu vida escuchaste hablar de esto, perfecto: está escrito para eso. Cada término se explica antes de usarse. No vas a quedar tirando adivinando qué significa una palabra.

**Al terminar esta parte vas a poder:** explicar qué problema resuelve Docker, tener Docker funcionando en tu PC, y levantar y apagar contenedores desde la terminal con confianza.

---

## 1. 🔴 El problema que Docker resuelve

Arranquemos por el "para qué", porque si no entendés el problema, la solución es humo.

Imaginá que terminaste tu aplicación. Funciona perfecto en tu computadora. La subís a GitHub, un compañero se la baja para probarla… y no arranca. Error tras error. Vos jurás que "en tu máquina anda". Y es verdad: anda en tu máquina.

¿Por qué pasa esto? Porque una aplicación no vive sola. Depende de un montón de cosas de su alrededor:

- La **versión del lenguaje** (vos tenés Node 20, tu compañero tiene Node 16).
- Las **dependencias** (vos hiciste `npm install`, tu compañero se olvidó, o le bajó versiones distintas).
- El **sistema operativo** (vos Windows, tu compañero Mac, el servidor de producción Linux — y cada uno maneja archivos, rutas y permisos distinto).
- **Variables de configuración** que en tu máquina existen y en la otra no.

Todo ese "alrededor" es el **entorno** (*environment*) de la aplicación. Y el problema es que el entorno de cada máquina es distinto. A eso se lo llama *"funciona en mi máquina"*, y es una de las frustraciones más viejas y clásicas del desarrollo de software.

> **🧠 Analogía.** Es como darle a alguien la receta de una torta que te salió genial, pero sin decirle que tu horno calienta 20 grados de más. La receta es la misma, pero el resultado es distinto porque el *entorno* (el horno) es distinto.

**Docker resuelve exactamente esto.** En vez de mandar solo tu código y cruzar los dedos para que la otra máquina tenga el entorno correcto, Docker te deja empaquetar tu código **junto con todo su entorno** en una sola cosa portable. Esa cosa corre igual en cualquier lado: en tu PC, en la de tu compañero, en el servidor de internet. Si corre en un lado, corre en todos.

La frase que resume la idea:

> ❌ Antes: *"funciona en mi máquina"*
> ✅ Con Docker: *"si el contenedor corre, corre en todos lados"*

---

## 2. 🔴 Qué es Docker, en una frase

**Docker es una herramienta que empaqueta tu aplicación junto con todo lo que necesita para funcionar, dentro de una caja aislada y portable llamada *contenedor*.**

La palabra "contenedor" no es casualidad. Viene de los **contenedores de barco**: esas cajas metálicas gigantes, todas del mismo tamaño estándar, que ves apiladas en los puertos.

> **🧠 Analogía (la que le da el nombre).** Antes de los contenedores de barco, cargar un barco era un caos: cada mercadería tenía su forma, su tamaño, su forma de estibarla. Cuando se estandarizó todo en cajas iguales, se volvió trivial: cualquier grúa levanta cualquier contenedor, cualquier camión lo lleva, cualquier barco lo apila. **No importa qué hay adentro** — la caja de afuera siempre se maneja igual.
>
> Docker hace lo mismo con software. Adentro del contenedor puede haber una app de Node, una de Python, una base de datos — no importa. Por fuera, todos los contenedores se levantan, se apagan y se mueven con los mismos comandos, y corren igual en cualquier máquina que tenga Docker.

Ese "aislada" es la otra palabra clave. El contenedor no se mezcla con tu sistema. Tiene *su propio* mini-entorno adentro: sus propias dependencias, su propia configuración, su propio sistema de archivos. Lo que pasa adentro del contenedor no ensucia tu máquina, y lo que hay en tu máquina no interfiere con el contenedor.

---

## 3. 🔴 Contenedor vs Máquina Virtual

Acá hay un concepto que conviene entender bien porque es la pregunta clásica de examen y porque explica *por qué* Docker es tan liviano y rápido. Vamos de a poco.

### 3.1 Primero: ¿qué es una máquina virtual?

Una **máquina virtual** (o *VM*, de *Virtual Machine*) es una computadora **simulada por software** que corre dentro de tu computadora real. Es una compu entera de mentira: tiene su propio sistema operativo completo (Windows, Linux, lo que sea), y "cree" que está corriendo sobre hardware real, cuando en realidad está corriendo adentro de otra máquina.

Para entender por qué eso es *pesado*, necesito explicarte una palabra: **kernel**.

> **📖 ¿Qué es el kernel?** El kernel es el **núcleo** del sistema operativo: la parte más profunda, la que habla directamente con el hardware (el procesador, la memoria RAM, el disco). Cuando un programa quiere guardar un archivo o usar la CPU, en el fondo se lo está pidiendo al kernel. Cada sistema operativo tiene su propio kernel: Linux tiene el suyo, Windows el suyo.

Una máquina virtual **replica un sistema operativo completo, kernel incluido**. Eso significa que arriba de tu compu real hay una capa que traduce entre el kernel simulado y el kernel real. Es como tener dos computadoras completas apiladas. Resultado: las VMs son **pesadas** (ocupan gigabytes) y **lentas de arrancar** (pueden tardar minutos, a veces mucho más).

### 3.2 Ahora: ¿qué hace distinto un contenedor?

Un contenedor **no replica un sistema operativo completo. No trae su propio kernel.** En cambio, **comparte el kernel de la máquina que lo hospeda** (el *host*). Solo trae lo mínimo que la aplicación necesita por encima de eso.

> **🧠 Analogía.** Una **máquina virtual** es como construir una casa entera nueva al lado de la tuya: cimientos propios, cañerías propias, instalación eléctrica propia. Un **contenedor** es como alquilar una habitación amueblada dentro de un edificio que ya existe: la habitación es tuya y está separada de las demás, pero comparte los cimientos, la estructura y las cañerías del edificio (el kernel). Mucho más barato y rápido de "levantar".

Acá está la diferencia en un diagrama:

```
        MÁQUINA VIRTUAL                        CONTENEDOR (Docker)

  ┌──────────────────────────┐         ┌──────────────────────────┐
  │        Tu App            │         │        Tu App            │
  ├──────────────────────────┤         ├──────────────────────────┤
  │  Sistema Operativo       │         │  Solo dependencias       │
  │  COMPLETO (kernel propio)│         │  mínimas de la app       │
  ├──────────────────────────┤         ├──────────────────────────┤
  │      Hypervisor          │         │     Docker Engine        │
  ├──────────────────────────┤         ├──────────────────────────┤
  │   Sistema Operativo real │         │  Sistema Operativo real  │
  │      (tu máquina)        │         │  (kernel COMPARTIDO)     │
  └──────────────────────────┘         └──────────────────────────┘

     Pesada (gigabytes)                    Liviana (megabytes)
     Arranca lento (minutos)               Arranca casi instantáneo
     Un SO completo por VM                 Kernel compartido entre todos
```

(El *hypervisor* que aparece en la VM es el software que administra las máquinas virtuales; el *Docker Engine* es el equivalente para contenedores. No hace falta memorizar eso, es solo para que veas dónde encaja cada pieza.)

**La idea para llevarte:** ambas tecnologías te dan aislamiento (tu app corre en su propia burbuja). Pero la VM lo logra cargando un sistema operativo entero, y el contenedor lo logra compartiendo el kernel del host y trayendo solo lo indispensable. Por eso Docker es *muchísimo* más liviano y rápido.

> **📝 Para el parcial, si te preguntan: "¿Cuál es la diferencia entre un contenedor y una máquina virtual?"**
> Una máquina virtual virtualiza el hardware y corre un sistema operativo completo con su propio kernel, lo que la hace pesada y lenta de arrancar. Un contenedor comparte el kernel del sistema operativo anfitrión y solo empaqueta la aplicación con sus dependencias, lo que lo hace liviano y de arranque casi instantáneo. Ambos aíslan la aplicación, pero el contenedor lo hace con mucho menos overhead.

---

## 4. 🔴 Instalar Docker en Windows

Llegó el momento de instalarlo. Hay un detalle importante que además te va a cerrar justo con lo que acabamos de ver del kernel.

**El motor de Docker es nativo de Linux.** Docker fue creado para correr sobre un kernel de Linux. Pero vos tenés Windows, que no tiene kernel de Linux. Entonces, ¿cómo hace Docker para funcionar en tu máquina?

La respuesta es una pieza de Microsoft llamada **WSL 2** (*Windows Subsystem for Linux 2*). WSL 2 es, ni más ni menos, **un Linux liviano de verdad corriendo dentro de Windows**. Cuando instalás Docker en Windows, tus contenedores en realidad corren sobre el kernel de Linux que provee WSL 2. Fijate cómo se conecta con lo de recién: Docker necesita un kernel de Linux, y en Windows lo consigue a través de WSL 2.

El programa que vamos a instalar se llama **Docker Desktop**: es una aplicación de escritorio que instala el motor de Docker, se encarga de configurar WSL 2 por vos, y te da una interfaz gráfica para ver tus contenedores. Es **gratis** para uso personal, educativo y para empresas chicas, así que para vos no tiene costo.

### 4.1 Paso 0 — Verificar que la virtualización esté activada

Docker (a través de WSL 2) necesita una función del procesador llamada **virtualización**. Casi siempre viene activada, pero conviene chequear primero para no chocar contra un error después.

1. Abrí el **Administrador de tareas** (`Ctrl + Shift + Esc`).
2. Andá a la pestaña **Rendimiento** → **CPU**.
3. Buscá abajo a la derecha la línea **Virtualización**. Debería decir **Habilitada**.

Si dice **Deshabilitada**, hay que activarla en la BIOS de tu máquina (la configuración de bajo nivel a la que se entra apretando una tecla como `F2`, `Del` o `F1` justo al encender la compu — varía según la marca). Adentro buscás una opción llamada **Intel Virtualization Technology** (procesadores Intel) o **SVM Mode** (procesadores AMD), la activás, guardás y reiniciás. Si ya decía "Habilitada", saltá este paso.

### 4.2 Paso 1 — Instalar WSL 2

1. Abrí **PowerShell como administrador**: apretá la tecla de Windows, escribí `powershell`, y en vez de Enter apretá `Ctrl + Shift + Enter` (eso lo abre con permisos de administrador). Si te pregunta si permitís cambios, decí que sí.
2. Escribí este comando y dale Enter:

```powershell
wsl --install
```

Esto descarga e instala WSL 2, activa las funciones de Windows que necesita, e instala una distribución de Linux (Ubuntu) por defecto. Puede tardar unos minutos.

3. Cuando termine, **reiniciá la computadora**. Este reinicio es obligatorio para que se terminen de activar las funciones.

> **⚠️ Nota al margen.** Después del reinicio, WSL puede abrir una ventana pidiéndote crear un usuario y contraseña para el Ubuntu que instaló. Ponelos y guardalos, pero no te preocupes por esto ahora: para usar Docker no vas a necesitar entrar a ese Ubuntu a mano. Docker lo usa por debajo, de forma transparente.

### 4.3 Paso 2 — Instalar Docker Desktop

1. Entrá a la página oficial: **https://www.docker.com/products/docker-desktop/** y descargá el instalador para Windows. Si tu máquina es Intel o AMD (lo más común), es la versión **x86_64 / AMD64**. Es un archivo grande (~500 MB), así que puede tardar.
2. Ejecutá el instalador (`Docker Desktop Installer.exe`).
3. En la pantalla de configuración, **dejá tildada la opción "Use WSL 2 instead of Hyper-V"** (usar WSL 2 en lugar de Hyper-V). Es la opción recomendada y la que conecta con lo que instalamos recién.
4. Terminá la instalación y **reiniciá** si te lo pide.

### 4.4 Paso 3 — Abrir y verificar

1. Abrí **Docker Desktop** (ícono de la ballenita 🐳). La primera vez tarda un ratito en arrancar el motor. Quizás te pida crear una cuenta o aceptar los términos — podés crear la cuenta gratis, o saltearlo según lo que ofrezca.
2. Cuando Docker Desktop diga que está corriendo (el ícono de la ballena queda estable), abrí una terminal normal (PowerShell o CMD, esta vez **no** hace falta que sea administrador) y escribí:

```powershell
docker --version
```

Si te devuelve algo como `Docker version 27.x.x`, ¡Docker está instalado! 🎉

3. Ahora la prueba de fuego. Escribí:

```powershell
docker run hello-world
```

Docker va a descargar una imagen de prueba y correr un contenedor que imprime un mensaje de bienvenida (*"Hello from Docker!"*). Si ves ese mensaje, todo funciona de punta a punta.

> **⚠️ Si algo falla.** El error más común de primerizos es *"Hardware assisted virtualization must be enabled"* o *"WSL 2 installation is incomplete"*. Casi siempre se resuelve con una de dos cosas: activar la virtualización en la BIOS (Paso 0) o correr `wsl --update` en PowerShell y reiniciar. No es señal de que hiciste algo mal — le pasa a todo el mundo la primera vez.

**A partir de acá, todo lo que sigue en esta parte lo vas a poder ejecutar vos mismo en tu terminal.** Docker Desktop tiene que estar abierto y corriendo para que los comandos `docker` funcionen.

---

## 5. 🔴 El vocabulario de Docker

Ya lo tenés instalado. Ahora construyamos el vocabulario, de a un término a la vez. Cada uno se apoya en el anterior, así que leelos en orden.

### 5.1 Imagen

Una **imagen** es una **plantilla inmutable** que contiene todo lo necesario para correr una aplicación: el código, las dependencias, la configuración, y hasta un mini sistema de archivos. "Inmutable" quiere decir que una vez creada, no cambia: es siempre igual.

Pensala como el **molde**. Es la definición congelada de tu app.

### 5.2 Contenedor

Un **contenedor** es una **instancia viva de una imagen**: una imagen que se está ejecutando de verdad. De un mismo molde (imagen) podés sacar muchas copias corriendo (contenedores).

> **🧠 Analogía (esta te va a cerrar de una porque venís de programación orientada a objetos).**
> La **imagen es como una clase**, y el **contenedor es como un objeto** (una instancia de esa clase). La clase define cómo son las cosas; el objeto es una instancia concreta y viva. De una clase podés crear muchos objetos; de una imagen podés levantar muchos contenedores, todos idénticos.

Un detalle importante: los contenedores son **efímeros** por defecto. Efímero significa que cuando los eliminás, se llevan consigo todo lo que pasó adentro. Esto suena raro ahora, pero es una característica, no un bug. Lo vamos a ver funcionando más abajo, y en la sección de **volúmenes** vemos cómo guardar datos que sí queremos conservar.

### 5.3 Registry y Docker Hub

Un **registry** (registro) es un lugar en internet donde se guardan y comparten imágenes de Docker. El más popular y usado por defecto se llama **Docker Hub**.

> **🧠 Analogía.** Docker Hub es "el GitHub de las imágenes". Así como en GitHub subís (`push`) y bajás (`pull`) repositorios de código, en Docker Hub subís y bajás imágenes de Docker.

Cuando corriste `docker run hello-world`, Docker no tenía esa imagen en tu máquina, así que la **descargó (pull) automáticamente desde Docker Hub**. Lo mismo va a pasar con nginx, con postgres, con cualquier imagen que uses por primera vez.

### 5.4 Puerto y port mapping

Para entender esto primero necesitás saber qué es un **puerto**.

> **📖 ¿Qué es un puerto?** Una computadora tiene una sola dirección (su IP), pero puede correr muchos servicios al mismo tiempo (un servidor web, una base de datos, etc.). Los **puertos** son "canales" numerados (del 0 al 65535) que permiten que todos esos servicios convivan en la misma máquina sin pisarse. Cada servicio escucha en un puerto distinto.
>
> **🧠 Analogía.** La IP es la dirección de la calle de un edificio (una sola). Los puertos son los números de departamento. Una carta que dice "Av. Corrientes 1234, depto 80" llega al departamento correcto. Dos servicios no pueden usar el mismo puerto en la misma máquina, igual que no puede haber dos deptos 80 en el mismo edificio.

Ahora bien: acordate de que el contenedor está **aislado**, como una computadora aparte. Tiene sus propios puertos, separados de los de tu máquina. Entonces, si adentro del contenedor hay un servidor web escuchando en el puerto 80, desde tu navegador **no lo podés alcanzar directamente**, porque ese 80 es "de adentro" del contenedor.

El **port mapping** (mapeo de puertos) es el puente que conecta un puerto de *tu máquina* con un puerto de *adentro del contenedor*. Se escribe así:

```
   puerto_de_tu_máquina : puerto_del_contenedor
              8080       :        80
```

Esto significa: *"todo lo que llegue al puerto 8080 de mi máquina, mandalo al puerto 80 del contenedor"*. Así, abriendo `localhost:8080` en tu navegador, terminás hablando con el servidor que está adentro del contenedor. Lo vas a ver en acción en un ratito.

### 5.5 Volumen

Un **volumen** es un espacio de disco, manejado por Docker, que **sobrevive aunque el contenedor se elimine**. Es la solución al problema de que los contenedores son efímeros.

> **🧠 Analogía.** El contenedor es una computadora descartable. El volumen es un disco externo que enchufás: aunque tires la computadora a la basura, el disco externo (con tus datos) queda intacto y lo podés enchufar a otra.

Lo vemos con detalle en la sección 8.

### 5.6 Dockerfile

Un **Dockerfile** es un archivo de texto con las **instrucciones para construir una imagen**, paso a paso. Es "la receta" que le dice a Docker cómo armar tu imagen: de qué base partir, qué copiar, qué instalar, cómo arrancar.

Por ahora solo necesitás saber que existe y para qué es. En la **Parte 2** lo abrimos línea por línea con los Dockerfiles reales de tu TP.

### 5.7 docker-compose

**docker-compose** es una herramienta para levantar **varios contenedores a la vez**, coordinados, con un solo archivo de configuración (un archivo `.yml`). En lugar de levantar tu backend, tu frontend y tu base de datos a mano uno por uno, los describís todos en un archivo y los levantás juntos con un comando.

También lo vemos en profundidad más adelante (Partes 3 y 4). Por ahora, mismo que el Dockerfile: sabé que existe y para qué es.

### 5.8 Resumen del vocabulario

| Concepto | Qué es | Analogía |
|---|---|---|
| **Imagen** | Plantilla inmutable con tu app y su entorno | El molde / la clase |
| **Contenedor** | Instancia viva de una imagen, corriendo | El objeto / instancia de la clase |
| **Registry / Docker Hub** | Lugar donde se guardan y comparten imágenes | El "GitHub de imágenes" |
| **Puerto** | Canal numerado para un servicio en una máquina | El número de departamento |
| **Port mapping** | Puente entre un puerto tuyo y uno del contenedor | Redirigir el correo al depto correcto |
| **Volumen** | Disco persistente que sobrevive al contenedor | El disco externo que enchufás |
| **Dockerfile** | Instrucciones para construir una imagen | La receta |
| **docker-compose** | Levanta varios contenedores coordinados | El director de orquesta |

### 5.9 🔴 El mapa completo: cómo se conecta todo

Ahora que tenés los términos por separado, este es el diagrama que los une a todos. Es "el mapa del taller de Docker": el flujo desde que escribís las instrucciones hasta que tenés algo corriendo, con Docker Hub compartiendo imágenes al costado. Si te quedás con una sola imagen mental de toda la Parte 1, que sea esta:

```
                        DOCKER HUB (registry en internet)
                     ┌──────────────────────────────────────┐
                     │   imágenes públicas listas para usar  │
                     │   (nginx, postgres, node, ...)        │
                     └──────────────────────────────────────┘
                          ▲                        │
                          │ push                   │ pull
                          │ (subir tu imagen)      │ (bajar una imagen)
                          │                        ▼
   ┌───────────────┐   build    ┌───────────────┐   run    ┌───────────────┐
   │  DOCKERFILE   │ ─────────► │    IMAGEN     │ ───────► │  CONTENEDOR   │
   │  (la receta)  │            │  (el molde)   │          │  (corriendo)  │
   │               │            │  inmutable    │          │  efímero      │
   └───────────────┘            └───────────────┘          └───────────────┘
    escribís las                 se construye una           una imagen puede
    instrucciones                vez, no cambia             generar muchos
                                                            contenedores
                                                                  │
                                                                  │ -v (volumen)
                                                                  ▼
                                                          ┌───────────────┐
                                                          │   VOLUMEN     │
                                                          │  persistente  │
                                                          │ (sobrevive al │
                                                          │  contenedor)  │
                                                          └───────────────┘
```

Cómo leerlo, siguiendo las flechas:
- **`docker build`** toma un **Dockerfile** y produce una **imagen** (esto lo hacés en la Parte 2 con tu app).
- **`docker run`** toma una **imagen** y arranca un **contenedor** vivo.
- Con **`push`/`pull`** subís y bajás imágenes desde **Docker Hub** (cuando corriste `docker run nginx`, hubo un `pull` automático).
- El **volumen** se le "enchufa" al contenedor con `-v` para que los datos no se evaporen cuando el contenedor se elimina.

---

## 6. 🔴 Manos a la obra: tu primer contenedor de verdad

Suficiente teoría. Vamos a levantar un servidor web real en tu máquina, sin instalar nada más que Docker. Abrí tu terminal (con Docker Desktop corriendo) y seguime.

Vamos a usar **nginx** (se pronuncia "engine-x"), que es un servidor web muy popular. Por ahora te alcanza con saber que es un programa que sirve páginas web. Hay una imagen oficial de nginx en Docker Hub, así que no tenemos que instalar nada: Docker la baja sola.

### 6.1 Levantar el contenedor

Escribí este comando:

```bash
docker run -d -p 8080:80 --name mi-nginx nginx
```

Vamos a desarmarlo pieza por pieza, porque cada parte importa:

```bash
docker run          # "creá y arrancá un contenedor"
   -d               # detach: corré el contenedor en segundo plano
                    #   (te devuelve la terminal libre en lugar de
                    #    quedarse "colgado" mostrando el proceso)
   -p 8080:80       # port mapping: puerto 8080 de TU máquina  →  puerto 80 del contenedor
   --name mi-nginx  # ponele un nombre humano al contenedor
                    #   (si no, Docker le pone un nombre random horrible)
   nginx            # la imagen a usar (se baja de Docker Hub si no la tenés)
```

La primera vez, Docker va a descargar la imagen de nginx (verás varias líneas de descarga) y después arrancar el contenedor. Al final te imprime un código largo raro: ese es el **ID del contenedor**. No hace falta que lo copies, para eso le pusimos el nombre `mi-nginx`.

### 6.2 Verlo funcionando

Abrí tu navegador y entrá a:

```
http://localhost:8080
```

Deberías ver la página de bienvenida de nginx (*"Welcome to nginx!"*). 🎉

Frená un segundo a pensar lo que acaba de pasar: con **una sola línea de comando** levantaste un servidor web completo y funcionando, sin instalar nginx, sin configurarlo, sin nada. Eso es el poder de Docker. Y lo que ves en el navegador está saliendo de *adentro* del contenedor, viajando por el puente `8080:80` que armaste.

### 6.3 Ver qué contenedores tenés corriendo

```bash
docker ps
```

`ps` es de *process status*. Te muestra los contenedores **que están corriendo ahora**. Vas a ver tu `mi-nginx`, con su imagen, su mapeo de puertos (`8080->80`) y su nombre.

Si querés ver **todos** los contenedores, incluso los apagados, se agrega el flag `-a` (de *all*):

```bash
docker ps -a
```

### 6.4 Ver los logs (lo que el contenedor "dice")

Un contenedor es como una compu: va dejando mensajes de lo que hace. Esos mensajes son los **logs**. Para verlos:

```bash
docker logs mi-nginx
```

Si actualizás la página del navegador y volvés a mirar los logs, vas a ver registrada tu visita. Los logs son tu mejor amigo cuando algo no funciona: casi siempre el error está ahí.

### 6.5 Entrar adentro del contenedor

Como el contenedor es una computadora aparte, podés "meterte adentro" y usar su terminal:

```bash
docker exec -it mi-nginx sh
```

Desglose:

```bash
docker exec       # ejecutá un comando dentro de un contenedor que ya corre
   -it            # combinación de dos flags: -i (interactivo) + -t (terminal)
                  #   juntos te dan una terminal viva adentro del contenedor
   mi-nginx       # en qué contenedor entrar
   sh             # qué ejecutar: "sh" es una terminal (shell) básica
```

Vas a ver que el símbolo de la terminal cambia (aparece un `#`): ahora estás **adentro** del contenedor. Podés tirar comandos de Linux ahí adentro. Para salir, escribí:

```bash
exit
```

y volvés a tu terminal normal de Windows.

### 6.6 Apagar y eliminar el contenedor

Para **detener** el contenedor (apagarlo, pero sin borrarlo):

```bash
docker stop mi-nginx
```

Si ahora recargás `localhost:8080`, no carga más: el servidor está apagado. Con `docker ps -a` vas a ver que sigue existiendo, pero en estado *Exited* (detenido).

Para **eliminarlo** por completo:

```bash
docker rm mi-nginx
```

Ahora `docker ps -a` no lo muestra más: **desapareció, no queda rastro**. En tu máquina no quedó nada instalado ni ninguna carpeta de configuración dando vueltas. Esa es la naturaleza efímera del contenedor: lo usás y lo tirás, sin ensuciar tu sistema.

> **🧠 Otra forma de verlo.** Levantar y tirar un contenedor es tan barato que se vuelve descartable. ¿Necesitás probar algo? Levantás un contenedor, probás, lo tirás. Tu máquina queda impecable, como si nunca hubiera pasado.

### 6.7 🟡 Bonus: una base de datos en una línea

Para que veas que esto no es solo para servidores web, así se levanta una base de datos PostgreSQL completa:

```bash
docker run -d -e POSTGRES_PASSWORD=clave123 -e POSTGRES_DB=demo --name mi-db postgres:16-alpine
```

El flag nuevo acá es **`-e`**, que sirve para pasarle **variables de entorno** al contenedor (configuración que la imagen sabe leer). En este caso le decimos la contraseña y el nombre de la base a crear. `postgres:16-alpine` es la imagen: `postgres` es el nombre y `16-alpine` es la **versión** (los dos puntos separan nombre de versión; "alpine" es una variante super liviana).

Y para entrar a usar esa base:

```bash
docker exec -it mi-db psql -U postgres -d demo
```

Instalar y configurar PostgreSQL a mano en Windows es un dolor de cabeza de varios pasos. Con Docker es una línea, y cuando terminás lo borrás y no queda nada. (Cuando termines de jugar: `docker stop mi-db` y `docker rm mi-db`.)

---

## 7. Un detalle que ya usaste sin darte cuenta

Fijate que en ningún momento instalaste nginx ni PostgreSQL. Solo escribiste `docker run` y Docker se encargó de bajar la imagen desde Docker Hub y levantarla. Ese es el flujo normal: la mayoría de las imágenes que vas a usar (bases de datos, servidores web, runtimes) ya existen hechas y publicadas en Docker Hub, listas para usar. Vos solo las combinás con tu app.

En la **Parte 2** vamos a hacer el paso siguiente: en vez de usar imágenes hechas por otros, vamos a **construir la imagen de tu propia aplicación** con un Dockerfile.

---

## 8. 🟡 Volúmenes: que los datos no se evaporen

Ya viste que cuando eliminás un contenedor, se lleva todo lo de adentro. Para un servidor web que solo muestra páginas, perfecto. Pero pensá en la base de datos de recién: si guardo productos ahí y después elimino el contenedor… **se pierden todos los datos.**

La solución es el **volumen** que mencionamos en el vocabulario: un espacio de disco separado, manejado por Docker, que **no se borra cuando el contenedor se elimina**.

Se crea así:

```bash
docker volume create datos-db
```

Y se le "enchufa" a un contenedor con el flag `-v`, indicando qué carpeta de adentro del contenedor querés guardar en ese volumen:

```bash
docker run -d \
  -e POSTGRES_PASSWORD=clave123 \
  -v datos-db:/var/lib/postgresql/data \
  --name mi-db \
  postgres:16-alpine
```

El flag clave es:

```bash
-v datos-db:/var/lib/postgresql/data
#   ▲          ▲
#   │          └─ carpeta DENTRO del contenedor donde postgres guarda los datos
#   └─ el volumen (en tu máquina, manejado por Docker) donde se persiste
```

(Esa ruta `/var/lib/postgresql/data` es donde la imagen oficial de postgres guarda sus datos — cada imagen tiene la suya.)

Ahora sí: podés apagar el contenedor, borrarlo, apagar la PC, irte a dormir. Cuando volvés a levantar un contenedor postgres enchufado a ese mismo volumen `datos-db`, **tus datos siguen ahí**. El volumen los conservó.

> **🧠 Idea para llevarte.** El contenedor es descartable; el volumen es lo que persiste. Separar esas dos cosas es una práctica central de Docker: la aplicación va en el contenedor (efímero, reemplazable), los datos van en el volumen (persistente). Esta separación te va a aparecer de nuevo en la Parte 4, cuando desplieguemos en internet.

---

## 9. Comandos esenciales — tabla de referencia

Guardá esta tabla, es tu chuleta para el resto del bloque:

| Comando | Qué hace |
|---|---|
| `docker run -d -p 8080:80 --name X imagen` | Crea y arranca un contenedor en segundo plano |
| `docker ps` | Lista los contenedores **corriendo** |
| `docker ps -a` | Lista **todos** los contenedores (incluso apagados) |
| `docker logs X` | Muestra los logs (mensajes) del contenedor X |
| `docker logs -f X` | Igual, pero "en vivo" (se queda mostrando lo nuevo) |
| `docker exec -it X sh` | Entra a una terminal dentro del contenedor X |
| `docker stop X` | Detiene (apaga) el contenedor X |
| `docker rm X` | Elimina el contenedor X |
| `docker images` | Lista las imágenes que tenés descargadas |
| `docker volume create X` | Crea un volumen persistente |
| `docker run ... -v vol:/ruta ...` | Enchufa un volumen a un contenedor |
| `docker build -t nombre .` | Construye una imagen desde un Dockerfile (Parte 2) |

---

## 10. Errores comunes y cómo salir

Para que si algo se rompe, no te quedes trabado:

- **⚠️ `port is already allocated` / "puerto en uso".** Intentaste levantar algo en un puerto (ej: 8080) que ya está ocupado por otro contenedor o programa. Solución: usá otro puerto en el mapeo (ej: `-p 8081:80`) o pará lo que lo está usando.
- **⚠️ El contenedor aparece como `Exited` apenas lo levantás.** Arrancó y se murió solo, casi siempre por un error interno. Solución: mirá los logs con `docker logs X` — el error va a estar ahí.
- **⚠️ `Cannot connect to the Docker daemon` / los comandos `docker` no responden.** Docker Desktop no está corriendo. Solución: abrí Docker Desktop y esperá a que el ícono de la ballena quede estable.
- **⚠️ "name is already in use".** Ya existe un contenedor con ese `--name` (aunque esté apagado). Solución: eliminalo con `docker rm X` o usá otro nombre.

---

## ✅ Checkpoint

Respondé estas preguntas sin mirar el apunte. Si alguna te traba, volvé a la sección correspondiente. Las respuestas modelo van en el complemento de esta clase.

1. Explicá con tus palabras el problema del *"funciona en mi máquina"* y cómo lo resuelve Docker.
2. ¿Cuál es la diferencia fundamental entre un contenedor y una máquina virtual? ¿Por qué el contenedor es más liviano?
3. ¿Qué es el *kernel* y qué tiene que ver con que los contenedores sean livianos?
4. En Windows, ¿por qué se necesita WSL 2 para correr Docker?
5. Explicá la relación entre **imagen** y **contenedor** usando la analogía de programación orientada a objetos.
6. En el comando `docker run -d -p 8080:80 --name mi-nginx nginx`, ¿qué hace cada parte (`-d`, `-p 8080:80`, `--name`, `nginx`)?
7. ¿Qué es un puerto y por qué necesitamos el *port mapping* para acceder a un servicio dentro de un contenedor?
8. ¿Qué significa que un contenedor sea *efímero*? ¿Qué problema trae y cómo se resuelve?
9. ¿Qué es un volumen y en qué se diferencia de un contenedor en cuanto a persistencia de datos?
10. ¿Qué es Docker Hub y qué pasó "por debajo" la primera vez que corriste `docker run hello-world`?

---

## 🗺️ Lo que viene

En la **Parte 2** dejamos de usar imágenes hechas por otros y aprendemos a **construir la imagen de tu propia aplicación** (el TP MegaSuper): vamos a escribir y entender el **Dockerfile** del backend y el del frontend, línea por línea, y a ver el mecanismo que hace que el frontend sepa dónde está el backend en producción.

---

**FIN — Parte 1: Qué es Docker y por qué existe**
