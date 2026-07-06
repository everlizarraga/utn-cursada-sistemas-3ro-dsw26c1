# 🐳 Docker y Despliegue — Parte 4a: Crear la VPS en Oracle Cloud

**Apunte maestro · Desarrollo de Software · UTN FRBA**

---

## 🧭 ¿Dónde estamos parados?

Se terminó la teoría. A partir de acá **ponés las manos**. Esta Parte 4 es un *playbook*: pasos concretos para ejecutar, en orden, hasta tener tu TP en internet.

Todo lo que vas a hacer acá cobra sentido gracias a lo que entendiste en la Parte 3. Si en algún paso no te acordás *por qué* estás haciendo algo, volvé a la parte conceptual correspondiente — pero no hace falta, porque te lo voy recordando en cada paso.

Esta 4a cubre la primera fase: **crear tu servidor en la nube (la VPS) y conectarte a él**. Al terminar vas a estar "adentro" de tu propia máquina Linux en internet, lista para instalarle cosas.

> **🗒️ Cómo leer este playbook.** Cada paso tiene el *qué hacer* y, cuando corresponde, un **✅ Deberías ver:** que te confirma que salió bien antes de avanzar. Las trampas van marcadas con ⚠️. No saltees pasos.

> **⚠️ Aviso general sobre las interfaces web.** Los paneles de Oracle y de los servicios que vamos a usar cambian su diseño cada tanto. Si un botón no está exactamente donde digo, buscá el que diga algo parecido — la lógica de los pasos no cambia aunque se muevan de lugar.

---

## 1. 🔴 Crear la cuenta en Oracle Cloud

1. Entrá a **https://signup.cloud.oracle.com** y registrate.
2. Vas a tener que dar un **email**, elegir un **país** y una **región de datos** (el datacenter donde vivirá tu VPS).

> **🔴 La región es PERMANENTE.** La "home region" que elegís al crear la cuenta **no se puede cambiar después**. Elegí una cercana a Argentina para menos latencia: **São Paulo (Brazil East)** o **Santiago (Chile)** son buenas opciones. Pensalo bien porque quedás casado con esa elección.

3. Te va a pedir una **tarjeta de crédito o débito** para verificar identidad.

> **⚠️ Sobre la tarjeta.** Es solo para verificar que sos una persona real; **los recursos gratuitos ("Always Free") no se cobran**. Ojo: Oracle no acepta tarjetas virtuales ni prepagas, solo crédito/débito reales. Puede que veas un cargo temporal de verificación de ~1 USD que se reintegra.

> **⚠️ La aprobación puede demorar o trabarse.** Oracle a veces marca cuentas nuevas para revisión, o las rechaza sin mucha explicación (es un problema conocido, no es culpa tuya). Si te pasa, probá con otra tarjeta, revisá que los datos coincidan exactamente con los de la tarjeta, o esperá y reintentá. Dejá margen de tiempo: **no arranques esto la noche antes de la entrega.**

**✅ Deberías ver:** al terminar, entrás al **panel de Oracle Cloud (OCI Console)**, una web con un buscador arriba y un menú "hamburguesa" (☰) a la izquierda.

---

## 2. 🔴 Crear la instancia (tu VPS)

Una "instancia" es tu máquina virtual. Vamos a crearla.

1. En el panel, abrí el menú ☰ (arriba a la izquierda) → **Compute** → **Instances**.
2. Clic en **Create instance**.
3. **Nombre:** ponele algo reconocible, por ejemplo `vps-tp-dsw`.

### 2.1 🔴 Elegir la imagen y la arquitectura (decisión importante)

Más abajo hay una sección **Image and shape**. Acá se define el sistema operativo y, sobre todo, la **arquitectura** de tu máquina. Prestá atención porque esto define un paso más adelante.

- **Image (sistema operativo):** clic en **Edit** → **Change image** → elegí **Canonical Ubuntu**, versión **24.04** (o 22.04 si 24 no aparece). Es la versión de Linux que vamos a usar.
- **Shape (el "molde" de hardware):** clic en **Change shape**. Acá elegís entre dos familias:

```
   OPCIÓN A (recomendada) ────────────    OPCIÓN B (alternativa) ────────────
   Ampere (ARM)                           AMD (x86)
   VM.Standard.A1.Flex                     VM.Standard.E2.1.Micro
   2 CPU / 12 GB RAM  (gratis)             1/8 CPU / 1 GB RAM  (gratis, x2)
   → Cómoda, estable, sobra RAM            → Poca RAM, puede ir justa
   → OJO: arquitectura ARM                 → Arquitectura x86 (igual que tu PC)
```

**Este apunte contempla las dos rutas completas**, así que vas tranquilo con cualquiera de las dos. Elegí:

- **Opción A — Ampere ARM (recomendada):** `VM.Standard.A1.Flex`, con **2 OCPUs y 12 GB de RAM**. Es la que te recomiendo: con 12 GB corren holgados todos los contenedores (proxy, gestión, backend, frontend) y no te vas a quedar sin memoria. Asegurate de que diga **"Always Free eligible"**.
- **Opción B — AMD x86 (alternativa simple):** `VM.Standard.E2.1.Micro`. Su ventaja es que es la **misma arquitectura que tu PC**, así que en la 4c vas a poder construir las imágenes de la forma más simple. Su contra es que tiene solo **1 GB de RAM**, por lo que en la 4c hay un pasito extra (un archivo de *swap*) para darle aire.

> **🔴 Anotá qué elegiste — define un paso de la 4c.** La arquitectura de tu VPS depende de esta elección: **ARM** si fuiste por Ampere (Opción A), **x86** si fuiste por AMD (Opción B). En la 4c, cuando construyas las imágenes, vas a seguir la variante que corresponda (te lo marco con recuadros bien claros). Recordá el principio: una imagen se construye para la arquitectura donde va a correr; si no coinciden, no arranca. **Guardá qué opción elegiste.**

> **⚠️ Si te da "Out of capacity" con la ARM.** El error más frustrante de Oracle: a veces la instancia ARM gratuita no tiene cupo en tu región y tira *"Out of host capacity"*. No hiciste nada mal. Reintentá más tarde (a veces se libera cupo en horas), probá otro "Availability Domain" si tu región tiene varios, o **pasate a la Opción B (AMD) sin drama** — está totalmente contemplada en la 4c. Si podés, insistí un poco con la ARM por la RAM; pero si no aparece, la AMD te sirve igual.

### 2.2 🔴 Configurar la red

Un poco más abajo está la sección **Networking**. Dejá que Oracle cree una red nueva por vos (opción **Create new virtual cloud network**), pero fijate un detalle crítico:

> **🔴 Asegurate de asignar una IP pública.** Tiene que estar tildada la opción **"Assign a public IPv4 address"** (asignar dirección IPv4 pública). Sin IP pública, tu VPS no es accesible desde internet y todo lo demás no sirve. A veces esta opción falla o queda sin asignar — si más adelante ves que tu instancia no tiene IP pública, hay que asignarla a mano desde la config de red.

### 2.3 🔴 La clave SSH (¡no la pierdas!)

Antes de crear, Oracle te pide la clave SSH (¿te acordás del par de claves de la Parte 3a?). Lo más simple:

1. Elegí la opción **Generate a key pair for me** (que Oracle genere el par por vos).
2. Clic en **Save private key** (guardar clave privada) y **Save public key**. Guardá los dos archivos en una carpeta tuya que no vayas a borrar (por ejemplo `Documentos/vps-tp/`).

> **🔴 La clave privada es tu única llave.** Es el archivo que termina en `.key` (o `.pem`). **Si lo perdés, perdés el acceso a tu VPS para siempre** (habría que recrear todo). No lo compartas, no lo subas a GitHub. Guardalo como algo valioso.

3. Ahora sí, clic en **Create** al final. Oracle empieza a crear tu máquina.

**✅ Deberías ver:** la instancia pasa por un estado naranja (**Provisioning**) y en un rato queda en verde (**Running**). Cuando esté en verde, en la página de detalle vas a ver su **Public IP address** — un número como `140.238.1.2`. **Copiá esa IP**, la vas a usar en el próximo paso. Esa es la dirección de tu servidor en internet.

---

## 3. 🔴 Conectarte a la VPS por SSH

Tu VPS ya existe y tiene IP. Ahora entrás a ella desde tu PC con Windows.

En Windows 10 y 11 el comando `ssh` ya viene instalado, así que no necesitás nada extra. Abrí **PowerShell** (o la Terminal de Windows).

El comando tiene esta forma (recordá de la Parte 3a qué es cada parte):

```powershell
ssh -i "C:\ruta\a\tu\clave-privada.key" ubuntu@LA-IP-DE-TU-VPS
```

- `-i "...key"` → la ruta a tu **clave privada** (la que descargaste recién). Poné la ruta real entre comillas.
- `ubuntu` → el usuario por defecto de las VPS de Ubuntu en Oracle.
- `LA-IP-DE-TU-VPS` → la IP pública que copiaste (ej: `ubuntu@140.238.1.2`).

Ejemplo concreto:

```powershell
ssh -i "C:\Users\Ever\Documents\vps-tp\ssh-key-2026.key" ubuntu@140.238.1.2
```

La primera vez te va a preguntar algo como *"Are you sure you want to continue connecting?"* (¿confiás en este servidor?). Escribí **`yes`** y Enter. Es normal, pasa solo la primera vez.

**✅ Deberías ver:** el prompt de la terminal cambia a algo como `ubuntu@vps-tp-dsw:~$`. ¡Eso significa que estás **adentro de tu VPS**! Ya no estás en tu Windows: estás tipeando en tu servidor Linux en la nube. 🎉

### 3.1 ⚠️ Si te tira error de permisos (muy común en Windows)

Windows es especial con los permisos de archivos, y es habitual que la conexión falle con un mensaje tipo:

```
Permissions for 'clave-privada.key' are too open.
This private key will be ignored.
```

Traducido: *"tu clave privada tiene permisos demasiado abiertos, cualquiera podría leerla, así que la ignoro por seguridad."* SSH exige que solo vos puedas leer ese archivo. Para arreglarlo:

1. Clic derecho en el archivo `.key` → **Propiedades** → pestaña **Seguridad** → **Opciones avanzadas**.
2. Clic en **Deshabilitar herencia** → elegí *"Convertir los permisos heredados..."* o *"Quitar todos los permisos heredados"*.
3. Quitá a todos los usuarios de la lista **excepto a vos** (tu usuario de Windows).
4. Aplicá y aceptá. Volvé a intentar el `ssh`.

> **🧠 Por qué pasa.** Recordá que la clave privada es tu llave secreta. SSH se niega a usar una llave que "está tirada donde cualquiera la agarra". Al restringir los permisos a solo vos, SSH se queda tranquilo y te deja entrar.

---

## 4. Mini-recorrido: ¿qué es esto en lo que estoy?

Antes de cerrar, ubiquémonos. Ahora tenés dos terminales conceptuales:

```
   ┌─────────────────────────┐          ┌─────────────────────────┐
   │   TU PC (Windows)       │  ──SSH──► │   TU VPS (Ubuntu/Linux) │
   │   acá tenés Docker,     │  (túnel   │   acá NO hay nada aún:  │
   │   tu código, tu clave   │  seguro)  │   la vamos a preparar   │
   │                         │           │   en la Parte 4b        │
   │   prompt: PS C:\>       │           │   prompt: ubuntu@...:~$  │
   └─────────────────────────┘          └─────────────────────────┘
```

Cuando el prompt dice `ubuntu@...:~$`, **todo lo que tipeás corre en la VPS**, no en tu PC. Es la máquina remota, vacía y esperando. En la Parte 4b la vamos a equipar: actualizarla, instalarle Docker, configurarle el firewall y las herramientas de gestión.

Para **salir** de la VPS y volver a tu PowerShell normal, en cualquier momento escribís:

```bash
exit
```

Y para **volver a entrar**, repetís el comando `ssh -i ...` de arriba. Podés entrar y salir todas las veces que quieras.

> **✅ Antes de seguir a la 4b, verificá que podés:** (1) conectarte por SSH y ver el prompt `ubuntu@...`, (2) salir con `exit`, y (3) volver a entrar. Si eso funciona, tenés la base lista.

---

## ✅ Checkpoint (crear la VPS)

1. ¿Por qué la elección de la región en Oracle es una decisión importante e irreversible?
2. ¿Qué arquitectura tiene la VPS que creamos (ARM o x86) y por qué eso te importa para más adelante?
3. ¿Qué significa que la instancia deba tener una "IP pública asignada"? ¿Qué pasa si no la tiene?
4. ¿Cuál es el rol de la clave privada y qué pasa si la perdés?
5. Escribí, de memoria, la forma general del comando para conectarte por SSH y explicá cada parte.
6. Si al conectarte te dice "Permissions are too open", ¿qué significa y cómo se soluciona?
7. ¿Cómo sabés, mirando el prompt de la terminal, si estás tipeando en tu PC o en la VPS?

---

## 🗺️ Lo que viene

Tenés tu servidor creado y sabés entrar y salir. Pero por dentro está **pelado**: es un Ubuntu limpio, sin Docker ni nada.

En la **Parte 4b** lo equipamos: actualizamos el sistema, instalamos Docker y Docker Compose, configuramos el firewall (para abrir solo los puertos justos), y levantamos las herramientas de gestión (**Portainer** y **Nginx Proxy Manager**), además de apuntar tu dominio con **DuckDNS**. Es la fase de "armar la infraestructura" sobre la que después va a correr tu TP.

---

**FIN — Parte 4a: Crear la VPS en Oracle Cloud**
