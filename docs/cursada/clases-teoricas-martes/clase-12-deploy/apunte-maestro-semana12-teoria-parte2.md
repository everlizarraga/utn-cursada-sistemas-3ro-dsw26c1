# 🐳 Apunte Maestro — Semana 12 Teoría (Parte 2)
## La infraestructura: Cloud, Contenedores y Docker

> **Sobre este documento**
> Cubre la segunda mitad de la Clase 12: **dónde** corre el software que deployaste. Qué es la infraestructura, la comparación on-premise vs cloud, cómo se escala, y todo el mundo de contenedores y Docker.
> **De dónde venís:** en la **Parte 1** vimos cómo el software llega a producción (release, CI/CD, deploy y estrategias). Acá vemos sobre qué "fierros" corre una vez que llegó.
> **Qué NO cubre acá:** el **Dockerfile escrito en código** con todos los detalles y la **práctica real de deployar el TP** se ven **el sábado**. Acá vas con la teoría y el panorama; el código fino queda para la práctica.
>
> **Marcas de importancia:** 🔴 central · 🟡 importante · 🟢 mencionado de pasada.
> **Marcas de uso:** 🎯 esencial para aplicar (TP) · 📘 contexto para el parcial/final.
>
> **Aviso para el final:** al igual que la Parte 1, todo este bloque entra al final como verdadero/falso y comparaciones de alto nivel. Las dos tablas comparativas (cloud vs on-prem, y contenedor vs VM) son material candidato directo.

---

## 1. ¿Qué es la infraestructura? 🔴

La **infraestructura** es el **conjunto de recursos físicos y virtuales que permiten ejecutar, alojar, escalar y mantener** una aplicación. Incluye servidores, redes, almacenamiento y otros servicios como balanceo de carga, bases de datos y monitoreo.

Dicho simple: son **las computadoras (y todo lo que las rodea) donde vive tu app**. La pregunta que responde esta sección es "¿dónde pongo mis instancias?".

Y esas compus están **físicamente en algún lado del mundo**. Cuando alguien dice "está en la nube", no es magia: es un galpón gigante refrigerado en algún lado de Estados Unidos, o en San Pablo, o donde sea. La nube es la computadora de otro.

Hay, a grandes rasgos, dos formas de tener esa infraestructura: **on-premise** (tuya) o **cloud** (alquilada). Vamos a compararlas.

---

## 2. On-Premise vs Cloud 🔴📘

### 2.1 On-Premise (tradicional)

Tenés **tu propio data center**: esos cuartos gigantes, refrigerados, llenos de racks, donde hace un frío bárbaro y no se puede entrar con celular. Vos comprás y mantenés los fierros (o contratás a alguien para que los tenga).

### 2.2 Cloud (nube)

Le **alquilás** la infraestructura a un proveedor. Vos le pedís recursos, te los da al instante, y después te llega la factura. Los tres grandes proveedores:

- **AWS** (Amazon)
- **Azure** (Microsoft)
- **GCP** (Google Cloud Platform)

### 2.3 La comparación 🔴

| Característica | On-Premise | Cloud ☁️ |
|---|---|---|
| **Costos iniciales** | Altos — compra/alquiler de hardware | Bajos — pago por uso |
| **Escalabilidad** | Limitada, lenta | Rápida, elástica |
| **Mantenimiento** | Manual, en sitio | Automatizado |
| **Tiempo de provisión** | Días o semanas | Minutos |
| **Ejemplos** | Data centers propios | AWS, Azure, GCP |

Cómo leer cada fila:

- **Costos iniciales:** on-prem arrancás desembolsando fuerte (comprás los racks) y después pagás mantenimiento. Cloud arrancás con poco (pago por uso).
- **Escalabilidad:** on-prem estás limitado a los fierros que compraste (fui, compré tres racks, ahí me quedé). Cloud es **elástico**: le pedís más y te da más ("caramelo free"). ⚠️ **El peligro del cloud:** justamente por lo fácil que es pedir, la factura **escala sin que te des cuenta**. Contratás algo por $50 y al mes siguiente te llega una cifra que te hace preguntarte qué hiciste con tu vida. (El profe lo vivió en su proyecto final.)
- **Mantenimiento:** on-prem es manual (le instalás el SO a cada máquina, la configurás a mano). Cloud está automatizado, delegás mucho.
- **Tiempo de provisión:** cuánto tardás en **tener** el recurso. On-prem: días o semanas (comprar, instalar). Cloud: minutos.

> **📘 Para el final, si te preguntan:**
> *Compará on-premise vs cloud* → On-premise tiene costos iniciales altos (hardware propio), escalabilidad limitada y lenta, mantenimiento manual y provisión de días/semanas (ej: data centers propios). Cloud tiene costos iniciales bajos (pago por uso), escalabilidad rápida y elástica, mantenimiento automatizado y provisión en minutos (ej: AWS, Azure, GCP).

---

## 3. Escalamiento: horizontal vs vertical 🔴📘

Cuando tu app necesita aguantar más carga, la **escalás**. Hay dos formas, y es un clásico de examen:

- **Escalamiento HORIZONTAL** → agregás **más instancias** (más computadoras). Tomás tu copia (ej: 2 CPU, 32 GB RAM) y la replicás 20 veces. Sumás **máquinas**.
- **Escalamiento VERTICAL** → agregás **más recursos a las instancias que ya tenés**. En vez de 2 cores, les ponés 3; más RAM, más CPU. Sumás **poder a lo que ya existe**.

> **Regla mental para no confundirte** (el profe se trabó un segundo con esto en clase, así que fijate bien):
> - **Horizontal = más compus** en fila (imaginá computadoras alineadas horizontalmente).
> - **Vertical = más recursos** apilados en la misma compu (RAM/CPU apiladas hacia arriba).

El on-premise tiene escalamiento **limitado** (comprаste X racks y listo). El cloud es donde el escalamiento **elástico** brilla: pedís y te dan.

> **📘 Para el final, si te preguntan:**
> *¿Qué diferencia hay entre escalamiento horizontal y vertical?* → Horizontal: sumar más instancias/computadoras (misma copia replicada). Vertical: sumar más recursos (CPU, RAM) a las instancias existentes.

---

## 4. Contenedores: qué son y qué problema resuelven 🔴📘

Acá arranca la parte más importante (y la que el profe reconoció que es la más difícil de explicar "en el aire", sin código — eso lo ves el sábado).

### 4.1 El problema que resuelven

*"En mi máquina funciona."* Esa frase es el problema. Tu app corre perfecto en tu Windows con tu versión de Node y tus dependencias instaladas... y en la máquina de tu compañero, o en producción, **explota** porque el sistema operativo es otro, o la versión de algo es distinta.

### 4.2 Qué es un contenedor

Un **contenedor** es una **unidad estándar de software que empaqueta el código y TODAS sus dependencias** para que la app se ejecute de forma rápida y confiable en **cualquier entorno**. Pensalo como una **"cápsula" liviana** que contiene tu app y todo lo que necesita para correr.

Lo que va adentro de la cápsula:

```
┌─────────────────────────────────────┐
│  📦 CONTENEDOR                        │
│  ┌───────────────────────────────┐   │
│  │ App (tu código)               │   │
│  ├───────────────────────────────┤   │
│  │ Dependencias / Librerías      │   │
│  ├───────────────────────────────┤   │
│  │ Config / Variables de entorno │   │
│  └───────────────────────────────┘   │
├─────────────────────────────────────┤
│  SO del host (kernel COMPARTIDO)     │  ← clave: NO trae su propio SO completo
├─────────────────────────────────────┤
│  Hardware                            │
└─────────────────────────────────────┘
```

**Las claves:**
- **No incluye un sistema operativo completo** → por eso es mucho más liviano que una máquina virtual.
- **Usa el kernel del host** (el SO de la compu donde corre).
- **Aísla procesos** — los cambios en un contenedor no afectan al sistema ni a otros contenedores.

**Lo que te da:**
- **Portabilidad** 🔴: "funciona en mi máquina" deja de ser un problema. Le pasás el contenedor a un amigo, hace dos comandos, y le corre igual sin instalar nada. Corre en cualquier sistema que tenga Docker. Ojo, ojo: la portabilidad es la ventaja que **todos** nombran, pero el profe remarcó que para él la más importante es la que sigue ↓
- **Optimización de recursos** 🔴: como comparte el kernel del host, **no particiona tus recursos**. Podés tener 5 contenedores corriendo en tu compu de 32 GB de RAM sin repartir esa RAM entre 5 sistemas operativos completos (que es lo que pasaría con 5 VMs).
- **Agnóstico del entorno:** al empaquetar hasta la capa del sistema operativo base, te asegurás de que tu app corra **igual** sin importar dónde la tires. Si desarrollaste sobre Ubuntu y en prod hay Debian, sin contenedor tu app podría "hacerse pelota" porque hay un componente por abajo que se comporta distinto. Con contenedor, te llevás esa capa base con vos.
- **Velocidad:** arranque casi instantáneo (milisegundos).

---

## 5. Contenedores vs Máquinas Virtuales 🔴📘

Este es el uno-a-uno clásico. Los contenedores están pensados como el reemplazo de las VMs para muchos casos.

**La diferencia clave, visual:**

```
   MÁQUINAS VIRTUALES                 CONTENEDORES
 ┌──────┐ ┌──────┐ ┌──────┐        ┌────┐┌────┐┌────┐┌────┐
 │ App  │ │ App  │ │ App  │        │App ││App ││App ││App │
 ├──────┤ ├──────┤ ├──────┤        ├────┤├────┤├────┤├────┤
 │Bins/ │ │Bins/ │ │Bins/ │        │Bins││Bins││Bins││Bins│
 │Libs  │ │Libs  │ │Libs  │        │Libs││Libs││Libs││Libs│
 ├──────┤ ├──────┤ ├──────┤        └────┴┴────┴┴────┴┴────┘
 │ SO   │ │ SO   │ │ SO   │  ◄── cada  ┌──────────────────┐
 │Invit.│ │Invit.│ │Invit.│    VM su   │ Container Engine │
 └──────┘ └──────┘ └──────┘    propio  │    (Docker)      │
 ┌──────────────────────────┐   SO     ├──────────────────┤
 │       Hypervisor         │  completo│  SO del Host     │  ◄── UN solo SO
 ├──────────────────────────┤          │  (compartido)    │      compartido
 │  Hardware / Infra         │         ├──────────────────┤
 └──────────────────────────┘          │ Hardware / Infra │
                                        └──────────────────┘
```

**La diferencia de fondo:** cada VM carga **su propio sistema operativo completo** (por eso pesa y arranca lento). Los contenedores **comparten un único SO del host** — por eso son más livianos y rápidos.

### 5.1 La tabla comparativa 🔴🎯📘

| Característica | 🐳 Contenedores | 💻 Máquinas Virtuales |
|---|---|---|
| **Aislamiento** | A nivel de proceso / SO | A nivel de hardware completo |
| **Tamaño** | Liviano (MB) | Pesado (GB) |
| **Velocidad de inicio** | Milisegundos | Segundos a minutos |
| **SO incluido** | No — usa el del host | Sí — requiere un SO por VM |
| **Recursos** | Comparte el kernel del host | Kernel independiente |
| **Eficiencia** | Alta | Menor que los contenedores |
| **Casos de uso** | Microservicios, CI/CD, DevOps | Apps legadas, aislamiento total |

> **Dato de color del profe:** en Sistemas Operativos muchos sufrieron la VM — te tomaba recursos del sistema principal, tenías que meterte a la BIOS a habilitar la virtualización y asignarle memoria a mano. Ese dolor es exactamente lo que el contenedor te ahorra: no le dedicás una porción fija de tu hardware.

> **📘 Para el final, si te preguntan:**
> *Compará contenedores vs máquinas virtuales* → Los contenedores aíslan a nivel de proceso/SO, son livianos (MB), arrancan en milisegundos, no incluyen SO (usan el del host, compartiendo kernel) y son ideales para microservicios y CI/CD. Las VMs aíslan a nivel de hardware, son pesadas (GB), arrancan en segundos/minutos, cada una lleva su propio SO completo con kernel independiente, y sirven para aplicaciones legadas o aislamiento total.

---

## 6. Docker 🔴📘

**Docker** es la **plataforma** para desarrollar, enviar y ejecutar aplicaciones dentro de contenedores. Es **la herramienta** que te permite tener contenedores; el contenedor es el concepto, Docker es con lo que lo hacés.

> 🟢 No es la única: existe **Podman** (de Red Hat), entre otras. Pero Docker es la más conocida y el estándar de facto.

Docker te da: un formato estándar para empaquetar software, herramientas para construir/distribuir/ejecutar contenedores, e integración con orquestadores como Docker Swarm y Kubernetes (más sobre Kubernetes en la sección 7).

### 6.1 Los 4 componentes y cómo se conectan 🔴

Este es el flujo mental que tenés que tener clarísimo:

```
  Dockerfile  ──build──►  Imagen  ──run──►  Contenedor  ──push──►  Docker Hub
```

- **Dockerfile** 🎯: el **archivo de configuración** con las instrucciones para construir una imagen. Acá vos declarás las "capitas" (layers) que querés para tu proyecto. (El detalle de cómo se escribe → sábado.)
- **Imagen** 🔴: la **plantilla inmutable** a partir de la cual se crean los contenedores. Pensala como una **"foto"** o **artefacto** congelado de tu app. Una imagen se corresponde casi 1 a 1 con una **versión** de tu proceso (¿te suena? es el semver de la Parte 1).
- **Contenedor** 🔴: la **instancia en ejecución** de una imagen. De una misma imagen podés levantar **muchos** contenedores corriendo.
- **Docker Hub** 🟡: un **registro público** donde hay miles de imágenes ya publicadas, listas para descargar y usar como base.

### 6.2 Los comandos básicos 🎯

Solo dos comandos fundamentales (el resto lo profundizás si querés):

```bash
docker build   # toma el Dockerfile de donde estás parado y GENERA la imagen
               # (corre todos los pasos que declaraste)
docker run     # toma la imagen y la CORRE → te crea un contenedor con tu proceso adentro
```

Un par más, útiles para inspeccionar:

```bash
docker ps      # lista los contenedores/procesos corriendo (igual que 'ps' en el SO)
docker exec ...  bash   # entrás al contenedor con bash para ver sus carpetas, config, etc.
```

### 6.3 Layers y caching: por qué el orden del Dockerfile importa 🟡

Esto es lo más "sistémico" de Docker y vale la pena entenderlo bien:

**Cada línea que escribís en el Dockerfile es una layer (capa).** Docker construye una capa sobre la otra, en orden.

La magia está en el **caching**: si cambiás algo en la capa 10, Docker **NO reconstruye** las capas 1 a 9 — ya las tiene guardadas y las reutiliza. Solo reconstruye de la capa que tocaste para abajo. El primer build siempre tarda (crea todas las capas de cero); los siguientes son mucho más rápidos si no tocaste las capas de abajo.

> Cuando corras un `docker build` vas a ver la consola tirando líneas, y cuando una capa no cambió va a decir algo tipo *"skip"* (la cacheó) hasta que llega a lo que sí cambió y ahí empieza a laburar.

**La consecuencia estratégica** (esto sí te sirve para el sábado): conviene poner **tu código lo más al final posible** del Dockerfile, porque es lo que **más cambia**. Si ponés tu código en la primera línea, cada vez que lo tocás invalidás el cache de **todo** lo que viene después y Docker reconstruye todo. Poniéndolo último, aprovechás el cache de las capas base que casi nunca cambian.

Por eso el orden típico de un Dockerfile va **de lo que menos cambia a lo que más cambia**:

```
1. Imagen base oficial (ej: Node, o JVM)      ← casi nunca cambia
2. Instalar dependencias (npm install, Maven) ← cambia poco
3. Configuración                              ← cambia a veces
4. Copiar tu código + cómo correr el proceso  ← cambia todo el tiempo → va último
```

> **Sobre las imágenes base:** cuando escribas tu Dockerfile **no vas a instalar Node/npm a mano.** Vas a partir de una **imagen base oficial** (ej: una imagen con Node ya listo, o Alpine que es un Linux súper pelado y liviano) que ya está testeada por la gente de Docker/Node, sin problemas de seguridad. Esas imágenes salen del Docker Hub.

> **Consejo del propio profe:** cuando armes tu Dockerfile, pedile a la IA que te explique **qué hace cada comando** ("¿qué hace este `COPY .`? ¿por qué mapea este puerto?"). Es una herramienta hipercustomizable y está buenísimo entenderla, aunque hoy la veamos por arriba.

---

## 7. Kubernetes (mención) 🟢

**Kubernetes** es una capa **macro** por encima de los contenedores: un **orquestador** que administra el **ciclo de vida de los contenedores** en distintos ambientes (los crea, los escala, los reemplaza cuando mueren, los distribuye). Es el **estándar de la industria** hoy junto con Docker.

No entra en detalle en esta materia — te alcanza con saber que **existe** y que es "el que administra un montón de contenedores a gran escala". Todas las empresas grandes hoy tienen contenedores + Kubernetes + una o más nubes.

---

## 8. Para tu TP: herramientas de deploy 🎯

Cierre práctico, porque esto lo vas a necesitar sí o sí para el TP4 (integración dockerizada y deployada):

- ❌ **No uses Netlify** (aunque el enunciado del TP lo mencione). Netlify pide que el repo sea **público**, y los repos del TP son **privados** (GitHub Classroom). No te va a dejar.
- ✅ **Usá Render** (creás un servicio para el back y otro para el front) **o Railway**. Las dos son gratis y te dejan disponibilizar sin problema.
- ✅ **Amazon (AWS)** u otras opciones también sirven — cualquier cosa que te deje disponibilizar gratis.

> **La práctica real de deployar** (cómo preparar el proyecto, conectar la herramienta, el Dockerfile funcionando) **se ve el sábado.** Ahí te van a mostrar paso a paso con qué herramienta disponibilizar y cómo dejarlo listo. Va a ser una práctica y, según el profe, "es fácil".

---

## Checkpoint — Parte 2

Respondé sin mirar:

1. ¿Qué es la infraestructura en desarrollo de software? Nombrá al menos tres cosas que incluye.
2. Compará on-premise vs cloud en las 4 dimensiones de la tabla (costos, escalabilidad, mantenimiento, provisión). Nombrá los tres grandes proveedores cloud.
3. ¿Cuál es el peligro económico típico del cloud?
4. ¿Qué diferencia hay entre escalamiento horizontal y vertical? Dá un ejemplo de cada uno.
5. ¿Qué problema concreto resuelve un contenedor? (la frase famosa)
6. ¿Por qué un contenedor es más liviano que una máquina virtual? ¿Qué NO incluye que la VM sí?
7. Completá la tabla contenedor vs VM de memoria en las filas: aislamiento, tamaño, velocidad de inicio, SO incluido.
8. ¿Qué es Docker y cómo se relaciona con "contenedor"? Nombrá una alternativa a Docker.
9. Explicá la cadena Dockerfile → Imagen → Contenedor → Docker Hub, y con qué comando pasás de uno a otro (build / run / push).
10. ¿Qué es una layer en Docker y por qué conviene poner tu código al final del Dockerfile?
11. ¿Qué es Kubernetes en una frase?
12. Para tu TP: ¿por qué no podés usar Netlify y qué usás en su lugar?

---

**FIN DEL APUNTE MAESTRO — SEMANA 12 TEORÍA, PARTE 2**

> Con esto cierra el contenido nuevo de la última clase de teoría. Cuando quieras, te puedo generar el **resumen** (para repaso espaciado de cara al final) o el **machete** (pistas mínimas). Los dos cubren todo lo de la Parte 1 y la Parte 2.
