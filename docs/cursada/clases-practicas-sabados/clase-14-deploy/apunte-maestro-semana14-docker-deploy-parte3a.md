# 🐳 Docker y Despliegue — Parte 3a: El servidor y el nombre (VPS + DNS)

**Apunte maestro · Desarrollo de Software · UTN FRBA**

---

## 🧭 ¿Dónde estamos parados?

Tu app ya está **dockerizada**: tenés la imagen del backend y la del frontend, y entendés cómo se construyen (Partes 2a y 2b). Pero todo eso, hasta ahora, vive en **tu máquina**. Nadie más puede entrar.

En esta Parte 3 aprendemos la **infraestructura de internet** que hace falta para que tu app esté online. Es 100% conceptual: **no vamos a tipear ningún comando todavía**. La idea es que entiendas *qué* es cada pieza y *por qué* la necesitás, para que en la Parte 4 (el paso a paso real) sepas lo que estás haciendo en vez de copiar comandos a ciegas.

Esta Parte 3 se divide en dos archivos:
- **3a (este):** dónde va a vivir tu app (**la VPS**, el servidor) y cómo se la va a llamar (**el DNS**, el dominio).
- **3b (el siguiente):** cómo el tráfico de internet llega al contenedor correcto (**el reverse proxy**), más las herramientas de gestión.

**Al terminar 3a vas a poder:** explicar qué es una VPS y de dónde sale, entender cómo te conectás a ella, y explicar cómo un nombre de dominio se traduce a una dirección de internet.

---

## 1. 🔴 El panorama: qué hace falta para estar en internet

Antes de meternos en cada pieza, veamos el mapa completo. Para que una persona en cualquier parte del mundo pueda usar tu app, hacen falta, como mínimo, **dos cosas esenciales**:

```
   ┌──────────────────────────────┐        ┌──────────────────────────────┐
   │   1. UN HOST (una máquina)    │        │   2. UN DOMINIO (un nombre)   │
   │                               │        │                               │
   │   Una computadora prendida    │   +    │   Un nombre fácil de escribir │
   │   24/7, conectada a internet, │        │   que apunte a esa máquina    │
   │   donde corren tus contenedores│       │   (ej: mi-app.duckdns.org)    │
   │                               │        │                               │
   │   →  la VPS                   │        │   →  el DNS                   │
   └──────────────────────────────┘        └──────────────────────────────┘
```

- El **host** es *dónde* corre tu app.
- El **dominio** es *cómo la encuentra* la gente.

Además de esas dos, vamos a necesitar una tercera pieza que ordena y protege todo (el **reverse proxy**), pero esa la vemos en 3b. Por ahora, host y dominio. Arranquemos por el host.

---

## 2. 🔴 El host: qué es una VPS

### 2.1 El problema

Tu app necesita correr en una computadora que esté **siempre prendida y siempre conectada a internet**. Tu PC no sirve para esto: la apagás, se reinicia, su conexión a internet cambia de dirección seguido, y no está pensada para recibir visitas del mundo entero. Necesitás una máquina dedicada a eso.

A una computadora cuyo trabajo es **estar disponible para responderles a otras** se la llama **servidor** (*server*). No es una máquina mágica ni especial: es una computadora, pero dedicada a servir en vez de a que vos la uses con teclado y mouse.

### 2.2 ¿De dónde sale una VPS? (de lo grande a lo chico)

No vas a comprar un servidor físico. Vas a **alquilar** una porción de uno. Para entender qué alquilás, bajemos desde lo más grande:

```
   DATACENTER (un edificio lleno de computadoras)
   ┌───────────────────────────────────────────────────────────┐
   │                                                             │
   │   SERVIDOR FÍSICO (una máquina real, muy potente)           │
   │   ┌─────────────────────────────────────────────────────┐  │
   │   │              HYPERVISOR                              │  │
   │   │   (software que parte la máquina real en muchas      │  │
   │   │    máquinas virtuales, aisladas entre sí)            │  │
   │   │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  │  │
   │   │  │  VPS 1  │  │  VPS 2  │  │  VPS 3  │  │  VPS 4  │  │  │
   │   │  │ (otro   │  │ (otro   │  │ ◄─ LA   │  │ (otro   │  │  │
   │   │  │ cliente)│  │ cliente)│  │  TUYA   │  │ cliente)│  │  │
   │   │  └─────────┘  └─────────┘  └─────────┘  └─────────┘  │  │
   │   └─────────────────────────────────────────────────────┘  │
   └───────────────────────────────────────────────────────────┘
```

- Un **datacenter** es un edificio lleno de servidores físicos, con energía, refrigeración e internet de sobra.
- Cada **servidor físico** es una máquina real muy potente.
- Un **hypervisor** (¿te suena de la Parte 1?) parte esa máquina física en varias **máquinas virtuales** aisladas.
- Cada una de esas máquinas virtuales que se alquila es una **VPS**: *Virtual Private Server* (servidor privado virtual).

> **🧠 Conexión con la Parte 1.** Una VPS es, literalmente, una **máquina virtual** de las que vimos al principio — pero viviendo en un datacenter y alquilada por vos. "Virtual" porque es una VM, "Private" porque es tuya (aislada de las de otros clientes), "Server" porque su trabajo es servir. Es tu propia computadora Linux en la nube, prendida 24/7.

### 2.3 Oracle Cloud (gratis)

Para el TP vamos a usar **Oracle Cloud**, que ofrece una VPS en su plan **"Always Free"** (gratis para siempre). Alcanza y sobra para desplegar tu app.

> **⚠️ Al margen.** Para crear la cuenta te van a pedir una tarjeta de crédito (es solo para verificar que sos una persona real). Los recursos del plan gratuito **no se cobran**. Los pasos exactos de creación van en la Parte 4.

### 2.4 ¿Cómo controlás una máquina que está lejos? SSH

Acá aparece una pregunta lógica: si la VPS está en un datacenter en la otra punta del mundo, sin teclado ni pantalla para vos, **¿cómo la manejás?**

La respuesta es **SSH** (*Secure Shell*). Es un protocolo que te deja **controlar la terminal de una computadora remota** de forma segura (encriptada) a través de internet. Cuando te conectás por SSH, es como si estuvieras sentado frente a esa máquina, tipeando comandos en su terminal — pero desde tu casa.

**¿Cómo se asegura que sos vos y no cualquiera?** Con un **par de claves** (*key pair*): dos archivos que van juntos.

```
   ┌─────────────────────────┐              ┌─────────────────────────┐
   │      TU MÁQUINA         │              │        LA VPS           │
   │                         │              │                         │
   │   🔑 CLAVE PRIVADA      │  ──SSH──►    │   🔓 CLAVE PÚBLICA      │
   │   (secreta, no la       │   conexión   │   (queda guardada       │
   │    compartís JAMÁS)     │   encriptada │    en el servidor)      │
   └─────────────────────────┘              └─────────────────────────┘
        Solo quien tiene la clave privada que "encaja" con la
        pública del servidor puede entrar. Es como una cerradura
        (pública, en la puerta del server) y su única llave (privada, tuya).
```

- La **clave pública** se guarda en la VPS (es como la cerradura puesta en la puerta).
- La **clave privada** te la quedás vos, en secreto (es la única llave que abre esa cerradura).

> **🔴 Regla de oro de seguridad.** La clave privada **nunca** se comparte ni se sube a ningún lado. Si la perdés, perdés el acceso a tu VPS. Si alguien te la roba, entra a tu servidor. Guardala como algo muy valioso.

El comando para conectarte (lo vas a usar en la Parte 4) se ve así:

```bash
ssh -i tu-clave-privada  ubuntu@140.238.1.2
#      ▲                  ▲       ▲
#      │                  │       └─ la IP de tu VPS (su dirección en internet)
#      │                  └─ el usuario con el que entrás
#      └─ el archivo de tu clave privada
```

(En Windows 10/11 el comando `ssh` ya viene incluido en la terminal, así que no hace falta instalar nada extra para esto.)

Fijate que ahí aparece un número raro: `140.238.1.2`. Eso es una **dirección IP**, y es el puente perfecto hacia el próximo tema. Guardá esa palabra.

> **📝 Para el parcial, si te preguntan: "¿Qué es una VPS?"**
> Es un servidor privado virtual: una máquina virtual, alojada en el datacenter de un proveedor y alquilada al usuario, que funciona como una computadora dedicada (normalmente Linux) prendida las 24 horas y conectada a internet. Se administra de forma remota, típicamente por SSH, y sirve para alojar aplicaciones que deben estar siempre disponibles.

---

## 3. 🔴 El nombre: dominio y DNS

Ya tenés dónde vive tu app (la VPS). Ahora, cómo la encuentra la gente.

### 3.1 IP: la dirección real de una máquina en internet

Toda computadora conectada a internet tiene una **dirección IP**: un número que la identifica de forma única, como `140.238.1.2`. Es la "dirección postal" de la máquina en internet. Tu VPS tiene una IP pública, y **cualquiera que conozca esa IP puede llegar a ella**.

El problema es obvio: **nadie se acuerda de números** como `140.238.1.2`. Imaginate decirle a un amigo "entrá a mi tienda, es 140.238.1.2". Un desastre.

### 3.2 Dominio: el nombre fácil de recordar

Por eso existen los **nombres de dominio**: nombres legibles para humanos, como `google.com` o `mi-tienda.duckdns.org`. Vos escribís el nombre, no el número.

Pero internet, por debajo, sigue funcionando con IPs. Entonces tiene que haber algo que **traduzca** el nombre lindo a la IP real. Ese "algo" es el DNS.

### 3.3 DNS: la guía telefónica de internet

**DNS** (*Domain Name System*, sistema de nombres de dominio) es el sistema que **traduce nombres de dominio a direcciones IP**.

> **🧠 Analogía.** El DNS es la **guía telefónica de internet**. Vos sabés el *nombre* de una persona (el dominio) y la guía te da su *número* (la IP). Vos nunca marcás recordando el número: buscás el nombre, y la guía hace la traducción.

Así funciona cuando alguien entra a tu app:

```
   1. El usuario escribe        2. El navegador le pregunta      3. El DNS responde
      tu-app.duckdns.org           al DNS: "¿qué IP es esto?"       con la IP real
        en el navegador                    │                            │
              │                            ▼                            ▼
        ┌───────────┐   "¿IP de        ┌─────────┐   "es          ┌───────────┐
        │ NAVEGADOR │ ── tu-app...?" ──►│   DNS   │── 140.238.1.2"─►│ NAVEGADOR │
        └───────────┘                  └─────────┘                 └───────────┘
                                                                         │
                                          4. Ahora sí, el navegador se    │
                                             conecta directo a esa IP     ▼
                                                                  ┌───────────────┐
                                                                  │  TU VPS       │
                                                                  │  140.238.1.2  │
                                                                  └───────────────┘
```

El usuario nunca ve la IP: escribe el nombre, el DNS lo traduce por detrás, y el navegador termina hablando con tu VPS. Todo en milisegundos.

### 3.4 Tipos de registro DNS (nos interesa el "A")

En el DNS, la traducción se guarda en **registros** (*records*). Hay varios tipos, según qué querés traducir:

| Tipo | Traduce… | Ejemplo de uso |
|---|---|---|
| **A** ⭐ | un nombre → una **IP** (IPv4) | `mi-app.duckdns.org` → `140.238.1.2` |
| **CNAME** | un nombre → **otro nombre** | `www.mi-app.com` → `mi-app.com` |
| **MX** | dominio → servidor de **correo** | para recibir emails `@mi-dominio` |

El que vas a usar es el **registro A**: el que apunta tu nombre a la IP de tu VPS. Es la traducción más básica y directa (nombre → número), y es todo lo que necesitás para el TP.

### 3.5 DuckDNS (dominios gratis)

Comprar un dominio "de verdad" (como `.com`) cuesta plata. Para el TP vamos a usar **DuckDNS**, un servicio **gratuito** que te da un subdominio bajo `duckdns.org` (por ejemplo `mi-tp.duckdns.org`) y te deja apuntarlo a la IP que vos quieras — o sea, a la de tu VPS. Es exactamente un registro A gratis y fácil de configurar. Los pasos van en la Parte 4.

> **📝 Para el parcial, si te preguntan: "¿Qué es el DNS?"**
> Es el sistema que traduce nombres de dominio legibles (como `mi-app.com`) a las direcciones IP numéricas que las máquinas usan para comunicarse. Funciona como una guía telefónica de internet: el usuario recuerda el nombre, y el DNS lo resuelve a la IP correspondiente. El registro más básico es el de tipo A, que asocia un nombre a una dirección IPv4.

---

## ✅ Checkpoint (VPS + DNS)

1. ¿Cuáles son las dos cosas esenciales que hacen falta para que tu app esté en internet, y qué rol cumple cada una?
2. ¿Por qué tu propia PC no sirve como host para tu app?
3. Explicá de dónde "sale" una VPS, yendo del datacenter hasta la máquina virtual. ¿Qué papel juega el hypervisor?
4. ¿Qué relación tiene una VPS con el concepto de máquina virtual de la Parte 1?
5. ¿Qué es SSH y para qué se usa? ¿Qué son la clave pública y la privada, y cuál nunca se comparte?
6. ¿Qué es una dirección IP y por qué no alcanza con ella para que la gente use tu app?
7. Explicá con la analogía de la guía telefónica qué hace el DNS.
8. ¿Qué es un registro de tipo A y cuál vas a usar para tu TP?

---

## 🗺️ Lo que viene

Ya tenés el *dónde* (la VPS) y el *cómo se llama* (el dominio vía DNS). Pero falta la pieza más interesante: cuando un pedido llega a tu VPS, **¿cómo sabe a cuál de tus contenedores tiene que ir?** (Acordate: tenés el frontend, el backend, y herramientas de gestión, todos adentro de la misma máquina.)

Esa es la estrella de la **Parte 3b**: el **reverse proxy**, la pieza que recibe todo el tráfico y lo reparte al contenedor correcto — y de paso le pone el candado de seguridad (HTTPS). También vemos **Portainer** (para administrar todo desde el navegador) y cómo los contenedores se encuentran entre sí por nombre. Cerramos con el diagrama completo de toda la arquitectura.

---

**FIN — Parte 3a: El servidor y el nombre (VPS + DNS)**
