# 📝 Apunte Resumen — Semana 12 Teoría
## CI/CD, Deploy, Infraestructura y Contenedores

> **Propósito:** repaso para repetición espaciada de cara al final. Es el apunte maestro condensado — mismo contenido y estructura, sin la prosa extensa ni el andamiaje pedagógico. Cubre todos los puntos de las Partes 1 y 2, con los bloques "Para el final, si te preguntan" preservados tal cual. Para refrescar, no para aprender de cero.
>
> **Marcas:** 🔴 central · 🟡 importante · 🟢 de pasada · 🎯 esencial para aplicar (TP) · 📘 contexto para el final.

---

# PARTE 1 — La entrega del software

## 1. El mapa completo 🔴

Esta clase cierra el proceso de desarrollo: `Requerimiento → Diseño → Desarrollo → Testeo interno → beta/test/sandbox → Construyo versión → PROD`. Todo lo hecho hasta ahora vive en tu `localhost`; el deploy es sacarlo afuera para usuarios reales — exactamente el pedazo que todavía falta en el TP.

Sobre roles: en muchas empresas el dev llega solo hasta test y un **DevOps** disponibiliza en prod; en otras se lleva de punta a punta (te da *ownership*, pero cuando rompe en prod te llaman a vos).

## 2. Release y versionado 🔴📘

Un **release** es el momento en que una versión se pone a disposición de los usuarios; puede ser **completo** (toda la app) o **parcial** (solo algunas instancias).

El **versionado semántico** es `MAJOR.MINOR.PATCH`. Se sube **MAJOR** ante cambios **incompatibles** que rompen compatibilidad (casi nunca), **MINOR** ante features nuevas **retrocompatibles**, y **PATCH** ante bugs, cambios menores o vulnerabilidades (el más frecuente). Cada release conviene acompañarlo de un **changelog / release notes** con qué cambió; GitHub lo autogenera desde un tag/draft release.

> **📘 Para el final, si te preguntan:**
> *¿Qué significa cada número en el versionado semántico X.Y.Z?*
> X = MAJOR (cambios incompatibles que rompen compatibilidad), Y = MINOR (nuevas funcionalidades retrocompatibles), Z = PATCH (corrección de bugs y cambios menores). Se sube el número correspondiente al tipo de cambio que se está liberando.

## 3. CI/CD 🔴📘

CI/CD son prácticas para **automatizar** integración, testing, entrega y deploy, con el fin de reducir errores, mejorar colaboración y acelerar la salida a producción.

**CI (Continuous Integration)** verifica que "no se rompa nada" cada vez que se integra código al repo compartido; se dispara con cada **commit** o **PR** y controla tests unitarios/integración, seguridad y convenciones de código (linter). **CD** automatiza el despliegue: **Delivery** lleva a un entorno de pruebas (beta/test/sandbox), **Deployment** directo a producción. En criollo: CI mira hacia adentro (que el código esté sano), CD lo empuja hacia afuera.

> **📘 Para el final, si te preguntan:**
> *¿Qué diferencia hay entre CI y CD?* CI (Continuous Integration) automatiza la verificación del código (tests, seguridad, convenciones) cada vez que se integra al repo compartido, con cada commit o PR. CD (Continuous Delivery/Deployment) automatiza el despliegue del código: Delivery lo lleva a un entorno de pruebas, Deployment directamente a producción.

## 4. El pipeline CI/CD 🔴📘

Un **pipeline** es una serie de pasos que se ejecutan en secuencia. Flujo típico de 7 pasos:

`1 Nueva rama → 2 Commit/Push (dispara CI) → 3 CI en verde → 4 PR (revisión) → 5 Merge → 6 Build artifact → 7 Deploy`

La **regla de oro** es el paso 5: nunca se mergea un PR que no pasó la CI en verde. Lo que cambia según la estrategia de ramas es a qué rama se mergea y qué dispara el deploy: **GitFlow** mergea a `develop` (test) y luego a `main` (prod) — dos escalones; **GitHub Flow** mergea directo a `main`, que dispara el deploy — un escalón. 🔴

Las herramientas 🟡📘 evolucionaron de **Jenkins** (jobs/scripts por trigger, vieja) y **Travis**, a **GitHub Actions** (la más usada hoy: workflow declarado en un archivo **YAML** dentro de `.github/`, disparado por evento). En la CI se automatiza típicamente el **linter** 🟡 (set de reglas de estilo — espacios, tabs, `;`, indentación; en Java el equivalente es **SonarQube**, que revisa hasta complejidad algorítmica), que puede estar como **pre-commit hook** que no te deja comitear hasta arreglar. Se puede **bypassear** con `--no-verify`, pero solo en urgencias y con super permisos (igual el action del repo lo corre al subir). 🟢

En las corpo, estos workflows los administra **Infra/DevOps**: el repo viene con un **template**, vos no editás `.github/` (te rebota el commit), solo **decorás** encima, y si necesitás algo levantás un ticket. El motivo de fondo es la **estandarización**. Los tiempos apuntan a **minutos** (CI de un PR ~2 min, pipeline completo ≤20 min): el norte es feedback rápido. 🟡

Ventajas: menor riesgo, feedback rápido, mayor velocidad, calidad constante y rollback rápido y atómico. El objetivo global es que lleguen menos errores a producción.

> **📘 Para el final, si te preguntan:**
> *¿Qué ventajas aporta CI/CD?* → Menor riesgo (cambios pequeños y probados), feedback rápido (errores detectados a tiempo), mayor velocidad de salida a producción, calidad constante (tests en cada cambio) y rollback más rápido y atómico. El objetivo global es reducir errores que llegan a producción.

## 5. ¿Qué es el Deploy? 🔴

El despliegue es trasladar el código desarrollado a un entorno (productivo o de pruebas) para su ejecución; puede implicar compilar, configurar, testear y empaquetar, y ser completo o parcial.

El **artefacto/paquete** incluye código, configuración y pruebas. Aplicado al TP 🎯: es **1 repo con 2 paquetes** (front y back), cada uno empaquetado con su `npm run build` y disponibilizado por separado. Una **instancia** 🔴 es una computadora donde corre tu paquete (pensala como una VM); tu TP tendrá como mínimo una del front y una del back.

## 6. Load balancer y health check 🔴

El **load balancer (LB)** reparte el tráfico entre las instancias usando un algoritmo (típico: **Round Robin**; también FIFO/LIFO). Además mide la salud de las instancias con un endpoint **`/health-check`**: si responde **200**, la instancia está sana y sigue recibiendo tráfico; si no, el sistema la mata y crea otra. ⚠️ Si el health check está mal hecho, se puede entrar en un loop de matar y recrear instancias.

## 7. Las 4 estrategias de Deploy 🔴🎯📘

Todas responden a lo mismo: subir una versión nueva sin dejar a los usuarios sin servicio y pudiendo volver atrás.

**Canary** 🐦: la V2 va en una instancia **nueva** y recibe un **% chico** de tráfico (ej: 10%); si no hay errores, escala progresivamente hasta el 100%. Sin downtime, rollback fácil (redirigir tráfico), ideal para servicios críticos con alto tráfico. Cierra pasando a un Blue-Green. (Nombre = el canario de la minería que detectaba gas.)

**Blue-Green** 🔵🟢: dos entornos idénticos, **Blue** (V1 activo) y **Green** (V2 ya deployada y testeada); cuando Green está lista, el LB **switchea** el tráfico. Cero downtime, rollback inmediato y trivial (se vuelve a Blue, que queda de backup). Contra: **duplica la infraestructura** (doble costo temporal).

**Rolling**: actualiza las instancias **existentes**, de a una o por lotes. Downtime **mínimo** (queda una instancia menos, el resto sobrecargado), costo bajo (no duplica infra), rollback en reversa. Riesgo: si las nuevas quedan truncas, hay efecto cascada (war room). Se usa menos hoy.

**Recreate**: baja **toda** la versión vieja y después levanta la nueva → **downtime garantizado** ("sitio en mantenimiento"). Rollback difícil. Solo para dev/testing o baja criticidad.

> ⚠️ **No confundir Rolling con Canary:** Canary y Blue-Green crean instancias **nuevas**; Rolling y Recreate tocan las **existentes**. Además, el pasaje de tráfico nunca es 0→100 de golpe: se hace en *steps* de %.

| Estrategia | Downtime | Rollback | Complejidad | Costo Infra | Ideal para |
|---|---|---|---|---|---|
| **Canary** | No | Fácil | Alta | Medio | Servicios críticos, pruebas graduales |
| **Blue-Green** | No | Muy fácil | Media | Alto | Alta disponibilidad, releases frecuentes |
| **Rolling** | Mínimo | Medio | Media | Bajo | Microservicios en producción |
| **Recreate** | Sí | Difícil | Baja | Bajo | Entornos de prueba / baja criticidad |

Conceptos transversales 🔴📘: **rollback** es volver al último estado exitoso (como un `git checkout` al último commit bueno, a escala de infra); **downtime** es la app caída (no facturás + SLA); **SLA** es el contrato de tiempo de respuesta y % de uptime, cuyo incumplimiento genera penalidades (= plata).

> **📘 Para el final, si te preguntan:**
> *Compará Canary vs Blue-Green* → Ambas evitan downtime y crean instancias nuevas. Canary manda un % chico de tráfico a la versión nueva y lo va escalando gradualmente (ideal para validar en servicios críticos). Blue-Green mantiene dos entornos completos idénticos y switchea todo el tráfico de golpe cuando el nuevo está listo (rollback trivial volviendo al viejo, pero duplica infraestructura).
> *¿Qué estrategia garantiza downtime?* → Recreate.
> *¿Cuál toca instancias existentes en vez de crear nuevas?* → Rolling (y Recreate). Canary y Blue-Green crean nuevas.

## 8. Timing y freeze 🟡

Se suele deployar de madrugada (menos tráfico) y evitar los viernes. En fechas críticas (ej: Black Friday) hay **deploy freeze**: se prohíbe deployar ~2 semanas antes, lo que genera un backlog que explota al reabrir. La regla que atraviesa todo el tema: **depende del negocio**.

---

# PARTE 2 — La infraestructura

## 1. ¿Qué es la infraestructura? 🔴

Es el conjunto de recursos físicos y virtuales para ejecutar, alojar, escalar y mantener una app: servidores, redes, almacenamiento, balanceo, bases de datos, monitoreo. Son las computadoras donde vive tu app, físicamente en algún lado del mundo ("la nube es la compu de otro"). La pregunta que responde: ¿dónde pongo mis instancias?

## 2. On-Premise vs Cloud 🔴📘

**On-premise** es tener tu propio data center (racks refrigerados): comprás y mantenés los fierros. **Cloud** es alquilar la infraestructura a un proveedor (**AWS, Azure, GCP**): pedís y te dan al instante, después llega la factura. ⚠️ El peligro del cloud es que la factura escala sin que te des cuenta.

| Característica | On-Premise | Cloud ☁️ |
|---|---|---|
| Costos iniciales | Altos — hardware propio | Bajos — pago por uso |
| Escalabilidad | Limitada, lenta | Rápida, elástica |
| Mantenimiento | Manual, en sitio | Automatizado |
| Tiempo de provisión | Días o semanas | Minutos |
| Ejemplos | Data centers propios | AWS, Azure, GCP |

> **📘 Para el final, si te preguntan:**
> *Compará on-premise vs cloud* → On-premise tiene costos iniciales altos (hardware propio), escalabilidad limitada y lenta, mantenimiento manual y provisión de días/semanas (ej: data centers propios). Cloud tiene costos iniciales bajos (pago por uso), escalabilidad rápida y elástica, mantenimiento automatizado y provisión en minutos (ej: AWS, Azure, GCP).

## 3. Escalamiento horizontal vs vertical 🔴📘

El escalamiento **horizontal** es sumar **más instancias/computadoras** (replicás la misma copia) — más compus en fila. El **vertical** es sumar **más recursos** (CPU, RAM) a las instancias que ya tenés — más poder apilado en la misma compu. El on-premise escala limitado; el cloud es donde el escalamiento elástico brilla.

> **📘 Para el final, si te preguntan:**
> *¿Qué diferencia hay entre escalamiento horizontal y vertical?* → Horizontal: sumar más instancias/computadoras (misma copia replicada). Vertical: sumar más recursos (CPU, RAM) a las instancias existentes.

## 4. Contenedores 🔴📘

Resuelven el clásico *"en mi máquina funciona"*. Un **contenedor** es una unidad estándar que empaqueta código + dependencias + config para que la app corra igual en cualquier entorno; usa el **kernel del host** (no trae un SO completo), aísla procesos y es liviano (MB).

Sus ventajas: **portabilidad** (corre en cualquier sistema con Docker), **optimización de recursos** (comparte el kernel, no particiona tu RAM: podés tener 5 contenedores sin repartir tus 32 GB — para el profe esta es la ventaja más importante, más que la portabilidad), **agnóstico del entorno** (te llevás la capa de SO base, así no se rompe al pasar de Ubuntu a Debian) y **velocidad** (arranque en milisegundos).

## 5. Contenedores vs Máquinas Virtuales 🔴📘

La diferencia de fondo: cada VM carga **su propio SO completo** (pesa y arranca lento), mientras que los contenedores **comparten el SO del host** (livianos y rápidos).

| Característica | 🐳 Contenedores | 💻 Máquinas Virtuales |
|---|---|---|
| Aislamiento | A nivel de proceso / SO | A nivel de hardware completo |
| Tamaño | Liviano (MB) | Pesado (GB) |
| Velocidad de inicio | Milisegundos | Segundos a minutos |
| SO incluido | No — usa el del host | Sí — uno por VM |
| Recursos | Comparte el kernel del host | Kernel independiente |
| Eficiencia | Alta | Menor que los contenedores |
| Casos de uso | Microservicios, CI/CD, DevOps | Apps legadas, aislamiento total |

> **📘 Para el final, si te preguntan:**
> *Compará contenedores vs máquinas virtuales* → Los contenedores aíslan a nivel de proceso/SO, son livianos (MB), arrancan en milisegundos, no incluyen SO (usan el del host, compartiendo kernel) y son ideales para microservicios y CI/CD. Las VMs aíslan a nivel de hardware, son pesadas (GB), arrancan en segundos/minutos, cada una lleva su propio SO completo con kernel independiente, y sirven para aplicaciones legadas o aislamiento total.

## 6. Docker 🔴📘

**Docker** es la plataforma para desarrollar, enviar y ejecutar apps en contenedores (Docker = la herramienta; contenedor = el concepto). Una alternativa es **Podman** (Red Hat). La cadena de trabajo:

`Dockerfile ──build──► Imagen ──run──► Contenedor ──push──► Docker Hub`

El **Dockerfile** 🎯 es el archivo de configuración con las instrucciones para construir la imagen (declarás las capas). La **imagen** 🔴 es la plantilla inmutable ("foto"/artefacto), que se corresponde casi 1 a 1 con una versión. El **contenedor** 🔴 es la instancia en ejecución de una imagen (puede haber muchos). El **Docker Hub** 🟡 es el registro público de imágenes base ya testeadas.

Comandos base 🎯: `docker build` (crea la imagen), `docker run` (crea el contenedor), `docker ps` (lista contenedores), `docker exec ... bash` (entrar a inspeccionar). Sobre **layers y caching** 🟡: cada línea del Dockerfile es una capa; si cambiás la capa N, Docker no reconstruye las de arriba (las cachea). Por eso conviene poner **tu código lo más al final posible** (es lo que más cambia), para aprovechar el cache de las capas base. Orden típico: imagen base oficial (Node/Alpine/JVM) → dependencias → configuración → código + cómo correr el proceso. *(El Dockerfile escrito en código se ve el sábado.)*

## 7. Kubernetes 🟢

Es un **orquestador** que administra el ciclo de vida de los contenedores en distintos ambientes (los crea, escala, reemplaza, distribuye). Estándar de industria junto con Docker. Alcanza con saber que existe.

## 8. Para tu TP 🎯

No uses **Netlify** (pide repos públicos y los del TP son privados). Usá **Render** (un servicio para el back y otro para el front) o **Railway** (gratis); AWS también sirve. La práctica de deploy y el Dockerfile en código se ven el sábado.

---

**FIN DEL APUNTE RESUMEN — SEMANA 12 TEORÍA**
