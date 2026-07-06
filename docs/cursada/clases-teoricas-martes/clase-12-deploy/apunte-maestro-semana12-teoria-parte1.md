# 🚀 Apunte Maestro — Semana 12 Teoría (Parte 1)
## La entrega del software: Release, CI/CD y estrategias de Deploy

> **Sobre este documento**
> Cubre la primera mitad de la última clase de teoría (Clase 12): cómo el software que ya está desarrollado y testeado llega finalmente a los usuarios. Release y versionado, CI/CD, el pipeline, qué es el deploy y las cuatro estrategias para desplegar sin romper todo.
> **Qué NO cubre acá:** la infraestructura (cloud, contenedores, Docker) va en la **Parte 2**. Y la práctica real de deploy + el Dockerfile escrito en código se ven **el sábado**, así que eso no lo tocamos todavía.
>
> **Marcas de importancia:** 🔴 central · 🟡 importante · 🟢 mencionado de pasada.
> **Marcas de uso:** 🎯 esencial para aplicar (TP) · 📘 contexto para el parcial/final.
>
> **Aviso clave para el final:** el profe dijo explícitamente que **todo este bloque entra al final** en formato verdadero/falso y comparaciones de alto nivel. No te van a pedir algo hiper específico, pero sí que sepas distinguir los conceptos. Los bloques "Para el final" marcan dónde es más probable la pregunta.

---

## 1. El mapa completo: dónde encaja todo esto 🔴

Antes de meternos en los detalles, ubiquémonos en el sistema completo, porque esto **cierra el ciclo** que venís viendo desde la primera clase.

El proceso de desarrollo de software que arrastramos todo el cuatrimestre es este:

```
Requerimiento → Diseño la solución → Desarrollo la solución → Testeo internamente
                                                                      │
        ┌─────────────────────────────────────────────────────────────┘
        ▼
Disponibilizo en beta/test/sandbox → Construyo una versión → Disponibilizo en PROD
```

Todo lo que viste hasta ahora te dejó parado en "Testeo internamente": tenés el back andando, el front andando, tests unitarios y de integración pasando. **Pero todo eso vive en tu `localhost:3001`.** No se lo podés mostrar a nadie que no esté sentado en tu computadora.

Esta clase es **la última parte de la lonja**: agarrar eso que funciona en tu máquina y **disponibilizarlo en algún lado afuera** para que lo use gente real. Ese es exactamente el pedazo que todavía te falta en el TP (por eso el TP4 es "integración dockerizada y deployada").

> **Analogía:** hasta ahora cocinaste un plato riquísimo en tu cocina. Esta clase es cómo lo sacás de tu cocina y lo ponés en la mesa del restaurante para que lo coman los clientes — sin que se enfríe, sin cerrar el restaurante, y pudiendo volver atrás si el plato salió mal.

Dos aclaraciones sobre roles, porque en el mundo real esto cambia según la empresa:

- En muchas empresas, vos como dev llegás **hasta test/sandbox** y de ahí en adelante lo toma un **DevOps** (rol que vas a ver más abajo) que lo disponibiliza en producción.
- En otras (ej: Despegar) tenés la suerte de llevar tu desarrollo **de punta a punta**, requerimiento → producción. Eso te da *ownership*: es tu feature, la ves andando en el sitio real. La contra: cuando se rompe en prod a las 3am, no llaman al DevOps, **te llaman a vos**.

---

## 2. Release y versionado semántico 🔴📘

### 2.1 ¿Qué es un Release?

Un **release** es el momento en que una versión del software **se pone a disposición de los usuarios finales**.

Puede ser:
- **Completo:** toda la aplicación, para todos.
- **Parcial:** solo en algunas instancias del servidor (esto va a tener sentido total cuando veas las estrategias de deploy en la sección 7).

> **Recordá que** ya tocamos el concepto de release en las primeras clases: es tu "paquetito" empaquetado y listo para disponibilizar. Acá lo formalizamos y le sumamos el versionado.

### 2.2 Versionado semántico (SemVer)

Cada release está asociado a una **versión**, y la convención estándar es el **versionado semántico**, con tres números:

```
  MAJOR . MINOR . PATCH
    │       │       │
    │       │       └── Corrección de bugs y cambios menores (incluye vulnerabilidades)
    │       └────────── Nuevas funcionalidades (features), sin romper lo anterior
    └────────────────── Cambios INCOMPATIBLES (rompen compatibilidad con lo anterior)
```

Cuál número subís depende de **qué** estás subiendo:

- **PATCH** (ej: `1.4.2` → `1.4.3`): arreglaste un bug, tapaste una vulnerabilidad, hiciste un cambio chico. Es el más frecuente.
- **MINOR** (ej: `1.4.2` → `1.5.0`): agregaste una funcionalidad nueva, pero **retrocompatible** — el que usaba tu software antes lo sigue usando igual. Es el que más te va a interesar subir.
- **MAJOR** (ej: `1.4.2` → `2.0.0`): metiste un cambio **disruptivo** que rompe con lo anterior. Le rompiste la API a quien la consumía. **Casi nunca se sube** — cuando lo hacés, es porque cambió algo grande.

> 🟡 Detalle del mundo real: la MAJOR "casi nunca se sube" en la práctica. Vas a ver productos que llevan años en la misma major (ej: Spring anduvo mucho tiempo en la 3.x). Hay equipos que la suben por cualquier cosa y otros que la respetan estrictamente. Depende del producto y del equipo.

### 2.3 Changelog / Release Notes 🟡

Cada release conviene que venga acompañado de un **changelog** (o *release notes*): un texto que dice **qué cambió** en esa versión. Ejemplo: "de la 1.4.2 a la 1.5.0 → agregué la funcionalidad de reseñas, arreglé el bug del cálculo de cobertura".

¿Por qué molestarse? Porque más allá de que el código se autodocumenta y el Pull Request es documentación, el changelog te da **el valor agregado explícito** de esa versión: qué le estás dando de nuevo al usuario. Es un *nice to have*, pero suma.

> **Tip práctico:** en GitHub, cuando hacés un release (draft new release desde un tag), hay una opción que **te genera el changelog solo** — mira los cambios de la rama contra la anterior y arma el listado con los commits. También se lo podés pedir a la IA.

> **📘 Para el final, si te preguntan:**
> *¿Qué significa cada número en el versionado semántico X.Y.Z?*
> X = MAJOR (cambios incompatibles que rompen compatibilidad), Y = MINOR (nuevas funcionalidades retrocompatibles), Z = PATCH (corrección de bugs y cambios menores). Se sube el número correspondiente al tipo de cambio que se está liberando.

---

## 3. CI/CD: qué es y por qué existe 🔴📘

**CI/CD** son prácticas modernas que buscan **automatizar** la integración, el testing, la entrega y el despliegue del código. El objetivo de fondo es siempre el mismo: **reducir errores, mejorar la colaboración y acelerar la salida a producción.**

Son dos cosas distintas que se nombran juntas:

### 3.1 CI — Continuous Integration (Integración Continua)

Automatiza **pruebas cada vez que se integra código** al repositorio compartido. Su lema mental es *"verificar que no se rompa nada"* con cada cambio.

**Se dispara con cada:**
- `commit`
- `pull request`

**Controla (automáticamente):**
- Tests unitarios y de integración.
- Seguridad (chequeos de vulnerabilidades).
- Convenciones de código (el *linter*, que vemos abajo).

La gracia es que, al dispararse con cada commit, el desarrollador ve **el "minuto a minuto"** de cada cambio que introduce. Si algo rompe, se entera **ahí**, no tres días después.

### 3.2 CD — Continuous Delivery / Deployment

Automatiza el **despliegue** del código. Ojo que las siglas cubren dos cosas parecidas pero distintas:

- **Continuous *Delivery*** → despliegue automatizado hasta un **entorno de pruebas** (Beta / Test / Sandbox).
- **Continuous *Deployment*** → despliegue automatizado **directo a producción**.

En sustancia, para lo que necesitás entender ahora, ambas apuntan a lo mismo: automatizar el llevar el código a un ambiente sin hacerlo a mano.

> **En criollo:** CI se ocupa de que el código que entra **esté sano** (tests, seguridad, estilo). CD se ocupa de **llevarlo a algún ambiente** de forma automática. CI mira hacia adentro del código; CD lo empuja hacia afuera.

> **📘 Para el final, si te preguntan:**
> *¿Qué diferencia hay entre CI y CD?*
> CI (Continuous Integration) automatiza la verificación del código (tests, seguridad, convenciones) cada vez que se integra al repo compartido, con cada commit o PR. CD (Continuous Delivery/Deployment) automatiza el despliegue del código: Delivery lo lleva a un entorno de pruebas, Deployment directamente a producción.

---

## 4. El pipeline CI/CD, paso a paso 🔴📘

Un **pipeline** es literalmente una *tubería*: una **serie de pasos que se ejecutan en secuencia**, uno atrás del otro, como cajitas encadenadas. Si un paso falla, el pipeline te avisa y frena.

### 4.1 El flujo típico (los 7 pasos)

```
1. Nueva rama         →  saco una rama desde la principal (main) para mi cambio
2. Commit / Push      →  al pushear se DISPARA la CI automáticamente
3. CI en verde        →  corren tests ✓ seguridad ✓ convenciones ✓
4. Pull Request       →  otra persona del equipo revisa el cambio
5. Merge              →  SOLO si la CI pasó "en verde" (regla de oro)
6. Build Artifact     →  se empaqueta la versión (el artefacto deployable)
7. Deploy             →  a entorno de pruebas o a producción
```

La **regla de oro** del paso 5: *nunca se mergea un PR que no haya pasado la CI en verde.* Si la CI está roja, se arregla primero.

### 4.2 GitFlow vs GitHub Flow 🔴

El paso del Merge **siempre existe**, pero **a qué rama se mergea y qué dispara el deploy** cambia según la estrategia de ramas que use tu equipo. Las dos que mencionó el profe (y que ya viste en la práctica):

- **GitFlow:** tenés `main` (producción) y `develop` (integración). El flujo es: PR y merge a `develop` (que despliega a un ambiente de **test**), y recién después merge de `develop` a `main` (que despliega a **prod**). Más pasos, más control.
- **GitHub Flow:** más directo. Merge directo a `main`, y ese merge **dispara el deploy**. Menos ceremonia.

> **Regla mental:** GitFlow = dos escalones (develop→test, main→prod). GitHub Flow = un escalón (main→deploy directo).

### 4.3 Con qué herramientas se hace esto 🟡📘

La CI/CD no la programás de cero: usás herramientas que corren scripts a partir de eventos en tu repo.

- **Jenkins** — la veterana. Corría *jobs* (scripts) que se disparaban con un trigger (ej: un push o un PR). Hoy casi nadie la usa para proyectos nuevos.
- **Travis** — otra de la vieja escuela.
- **GitHub Actions** — 🔴 **la más usada hoy.** Declarás un archivo **YAML** (*Yet Another Markup Language* — una extensión de archivo donde declarás reglas) en una carpeta específica de Git (`.github/`). Ahí definís el *job* o *workflow* que querés correr y **cuándo** (a partir de qué acción: un commit, la apertura de un PR, etc.).

> **Recordá:** cada *step* de un workflow de Actions es un paso del pipeline. Le das "corré esta acción" y hace sus pasos en orden, como un tubo: paso 1, paso 2, paso 3, estandarizado.

**Cosas que se automatizan típicamente en la CI:**

- **Linter** 🟡: es una **herramienta que aplica un set de reglas de estilo** a tu código. Que el `if` tenga un espacio, que no haya tabs donde no van, que uses `;` al final o no, indentación, etc. Corre solo sobre todo el código y te marca lo que no cumple. En el mundo Java el equivalente conocido es **SonarQube** (Sonar), que además revisa cosas como **complejidad algorítmica** (si tenés 50 `if` encadenados, te avisa). La idea es automatizar la revisión aburrida que ningún humano va a hacer a mano en cada PR.
- **Pre-commit hooks:** hay equipos (ej: Despegar) donde el linter está enganchado al commit y **no te deja comitear hasta que arregles**. Algunas cosas chicas te las corrige solo ("te faltaban tres espacios, te los puse"); las gordas te las marca y tenés que arreglarlas vos.
- **Notificaciones:** al abrir un PR puede mandar mails o avisar por **Slack**.

### 4.4 Bypass y por qué es peligroso 🟢

Se puede **saltear** (bypassear) la CI con algo como `--no-verify` al comitear. Básicamente es decirle "no me interesa, dejame pasar". Solo lo hace alguien con **super permisos** y **solo en urgencias reales** (se cayó la app, hay que meter un fix ya). Igual, si bypaseás el hook local, el *action* del repo lo va a correr igual cuando subas y te va a putear — vas a tener que deshacer el commit y hacerlo bien.

### 4.5 El rol de Infraestructura y los templates 🟡

Punto importante del mundo real: en general **vos NO configurás estas herramientas**. Las administra el equipo de **Infra / DevOps**. Cómo funciona en las corpo:

- Cuando creás un repo, ya viene con un **template** (ej: template de microservicio Express) que trae la carpeta `.github/` con workflows base ya armados.
- Vos **no podés editar esa carpeta**: si tocás un archivo prohibido, el sistema te rebota el commit ("estás tocando algo que no se puede tocar").
- Lo que sí podés es **decorar** el workflow base: agregarle pasos propios de tu proyecto encima de lo que da Infra (ej: agregar un linter extra, o un paso que se conecte a unos *snapshots* en un bucket S3 de Amazon que solo tu app necesita).
- Si necesitás algo que el template no soporta, **levantás un ticket** a Infra: "che, necesito exponer otro puerto / desactivame esta regla para este caso".

> **Por qué las corpo hacen esto:** buscan **estandarización**. Quieren que todos los proyectos se comporten igual, con los mismos pasos y las mismas reglas. Como dijo el profe: "somos animales de costumbre" — si sé que el paso 1 es esto, el paso 2 es esto, siempre hago lo mismo y tengo puntos de falla controlados y predecibles antes de llegar a prod.

### 4.6 Los tiempos importan 🟡

La idea de un pipeline **no es que dure un día** — es que dure **minutos**, para que te enteres del error lo más rápido posible y lo arregles ya. Como referencia real: la CI de un PR puede durar ~2 minutos; el pipeline completo de CI+CD, como mucho 20 minutos. Depende de cuántos tests unitarios tengas y cómo esté armado, pero el norte es *feedback rápido*.

### 4.7 Ventajas del CI/CD (resumen) 🔴📘

- **Menor riesgo:** cambios chicos y continuos, probados constantemente.
- **Feedback rápido:** los errores se detectan a tiempo.
- **Mayor velocidad:** menos tiempo entre desarrollo y producción.
- **Calidad constante:** los tests corren en cada cambio.
- **Rollback más rápido y atómico:** como cada cambio es chico y controlado, volver atrás es fácil.

> **La razón de fondo de TODO esto** (por si te lo preguntan): reducir al mínimo la cantidad de errores que llegan a producción. Nunca vas a llegar con cero bugs — algo siempre se pasa. Pero el CI/CD te asegura llegar con **la menor cantidad posible** y de forma **ordenada**. Imaginate lo contrario: comiteás directo a `main` y eso se despliega solo. ¿Quién subió alguna vez un commit roto? Todos. Ahora imaginate ese commit roto yéndose directo a prod.

> **📘 Para el final, si te preguntan:**
> *¿Qué ventajas aporta CI/CD?* → Menor riesgo (cambios pequeños y probados), feedback rápido (errores detectados a tiempo), mayor velocidad de salida a producción, calidad constante (tests en cada cambio) y rollback más rápido y atómico. El objetivo global es reducir errores que llegan a producción.

---

## 5. ¿Qué es el Deploy / Despliegue? 🔴

El **despliegue (deployment)** es el proceso mediante el cual el **código desarrollado se traslada a un entorno productivo o de pruebas para su ejecución**. En criollo: agarrar tu "paquetito" y **disponibilizarlo en algún ambiente por fuera de tu computadora**.

**Qué puede implicar** (según el proyecto): compilación, configuración, pruebas, empaquetado, entre otras tareas.

```
Código fuente  →  [ Proceso de Deploy: compilar · configurar · testear · empaquetar ]  →  Producción
                                                                                          (o Pruebas)
```

Puede ser **completo** (toda la app) o **parcial** (solo algunas instancias del servidor).

### 5.1 El "paquetito": artefacto y los dos paquetes del TP 🎯

El paquete (o **artefacto**) incluye **todo** lo necesario para correr: tu código fuente, la configuración, las pruebas, etc.

Ojo con esto, que aplica directo a tu TP: **tu TP tiene UN repo pero DOS paquetes** — uno del **back** y uno del **front**. No es una relación 1 a 1 entre repo y paquete. Cuando hacés `npm run build` en cada uno, se genera el empaquetado correspondiente, y **cada uno hay que disponibilizarlo por separado** para que convivan en algún lado.

### 5.2 ¿Qué es una "instancia"? 🔴

Una **instancia** es, para que te quede simple, **una computadora donde está corriendo tu paquete**. Pensala como una VM (máquina virtual, esas que usaste en Sistemas Operativos): una compu, pero en otro lado, no la tuya.

Cuando deployes tu TP vas a tener, como mínimo, **una instancia del front y una instancia del back**. Las empresas grandes tienen cientos o miles de instancias de una misma app (por eso el load balancer de la próxima sección).

---

## 6. Load balancer y health check 🔴

Estos dos conceptos aparecen en **todas** las estrategias de deploy, así que los sacamos antes.

### 6.1 Load balancer (balanceador de carga)

Cuando tenés muchas instancias de tu app corriendo, ¿quién decide a cuál va cada usuario? El **load balancer (LB)**.

Todos los usuarios entran por la misma puerta (ej: `mercadolibre.com.ar`). El LB es el que está detrás de esa puerta y **reparte el tráfico** entre las instancias disponibles. Vos caés en la instancia 1, tu amigo en la 3, otro en la 7.

¿Cómo decide a cuál mandarte? Con un **algoritmo**. El más común es **Round Robin** (va rotando: 1, 2, 3, 1, 2, 3...). También existen FIFO, LIFO, y otros — los mismos algoritmos de orden que viste en Sistemas Operativos, extrapolados.

### 6.2 Health check (chequeo de salud)

El LB tiene otra función clave: **medir la salud de las instancias** a través de un endpoint `/health-check`.

Funciona así: una herramienta automática le pega a ese endpoint que vos definiste. Si la instancia responde **200 (OK)**, está sana y sigue recibiendo tráfico. Si no responde bien, el sistema asume que la instancia nació mal, **la mata y crea una nueva**.

> ⚠️ **Cuidado (dato fino):** si el health check está **mal hecho** o rompe, podés entrar en un loop infernal: la orquestación cree que la instancia está mal, la mata, crea una nueva, esa también "responde mal" por el health check roto, la mata de nuevo... y te da vuelta todo el deploy para atrás. El health check es chico pero crítico.

> **Nota:** localmente el health check no te sirve para nada (sabés que tu app anda porque la tenés adelante). Cobra sentido justamente cuando la app corre lejos, automatizada, y algo tiene que verificar por vos que esa instancia está viva.

---

## 7. Las 4 estrategias de Deploy 🔴🎯📘

Este es el corazón de la clase para el final. La pregunta que resuelven todas: **¿cómo subo una versión nueva a producción sin dejar a los usuarios sin servicio y pudiendo volver atrás si algo sale mal?**

Vamos a usar el ejemplo de MercadoLibre subiendo una versión nueva a un millón de instancias.

### 7.1 Canary (canario) 🔴

**Idea:** desplegás la versión nueva (V2) en una instancia **nueva** y le pasás **solo una fracción chica del tráfico real** (ej: 10%). Mirás cómo se comporta con métricas, logs y dashboards. Si todo va bien, vas **expandiendo progresivamente** hasta el 100%.

```
                    [ Load Balancer ]
                   /       |        \
                45%       45%       10%
                 │         │         │
               [ V1 ]    [ V1 ]    [ V2 🐦 ]  ← instancia nueva, tráfico chico
```

- **De dónde viene el nombre:** de la minería. Bajaban a los ductos con un canario en una jaula; si había gases tóxicos, el pajarito se moría (dejaba de cantar) **antes** que los mineros, y era la señal de peligro. Acá el canary es tu "pajarito": si la V2 se muere con el 10%, te enterás antes de romperle la experiencia a todos.
- **Downtime:** no hay.
- **Rollback:** instantáneo y fácil — solo redirigís el tráfico de vuelta a V1.
- **Si algo falla:** solo impacta al % chico de usuarios del canary, no a todos.
- **Ideal para:** servicios críticos con alto tráfico, donde querés validar comportamiento real antes de escalar.
- **Cómo termina:** el canary **no perdura en el tiempo** — una vez que validaste, la funcionalidad la querés para todos. Se cierra pasando al 100%, típicamente con un **Blue-Green** (siguiente estrategia).

### 7.2 Blue-Green (azul-verde) 🔴

**Idea:** mantenés **dos entornos idénticos**:
- **Blue** = la versión activa en producción hoy (V1).
- **Green** = la versión nueva (V2), ya deployada y testeada, esperando.

Cuando Green está lista, el load balancer **se apunta al nuevo entorno**. El switch del tráfico se hace en segundos.

```
   [ Load Balancer ]  ──switch──►
        │                          ╲
   ┌────┴─────┐              ┌──────┴────┐
   │ Env BLUE │              │ Env GREEN │
   │ V1 V1 V1 │              │ V2 V2 V2  │
   │  ACTIVO  │              │   LISTO   │
   └──────────┘              └───────────┘
```

- **Downtime:** cero — el switch es instantáneo.
- **Rollback:** inmediato y trivial — si Green se comporta mal, le sacás el tráfico y volvés a Blue. Blue queda como **backup automático**.
- **La contra 🟡:** **duplicás la infraestructura**. Si tenías 3 instancias, en el momento del deploy tenés 6 (doble costo, temporal). Para MercadoLibre no es problema; para una empresa chica, sí puede pesar.

> **Detalle importante (aplica a Canary y Blue-Green):** el pasaje de tráfico **nunca es de 0 a 100 de golpe.** Ninguna app productiva hace eso. Se hace en *steps*: paso 20%, espero 15 segundos, veo que está sano, paso otro 20%, y así hasta el 100%. El % es customizable.

### 7.3 Rolling (rodante) 🔴

**Idea:** actualizás las instancias **existentes**, una por una (o de a lotes), de forma **secuencial**. Mientras algunas máquinas ya corren V2, otras todavía sirven V1.

```
   [ Load Balancer ]
     │      │      │
   [ V2 ] [ ... ] [ V1 ]   ← se va reemplazando de a una: V1 → V2
```

- **Downtime:** mínimo, pero **existe una especie de downtime parcial** — durante la transición tenés **una instancia menos** dando servicio (mientras se deploya la que está en proceso), y las demás quedan sobrecargadas por esa porción de tiempo.
- **Costo de infra:** bajo — **no duplicás nada**, tocás las mismas instancias.
- **Rollback:** medio — hay que hacer el proceso **en reversa**, instancia por instancia.
- **El riesgo grande 🟡:** si las instancias nuevas **fallan al deployar y quedan truncas**, el rolling sigue con las siguientes igual. En 200 instancias, podés terminar con 10 muertas + 10 más deployándose (que quizás también mueran), o sea 180 sobrecargadas al palo. Ahí es cuando aparece la *war room*: 100 personas en un meet gritando "no puede escalar más". Por eso hoy se usa menos.

> ⚠️ **No confundas Rolling con Canary** (el profe casi los mezcla en clase, y el resumen escrito dice "similar a Canary", pero son distintos):
> - **Canary** mete tráfico a una instancia **NUEVA** (agrega infra temporal), para *probar* con poco tráfico.
> - **Rolling** reemplaza las instancias que **YA EXISTEN**, de a una, para *actualizar* sin duplicar infra.
> Canary y Blue-Green crean instancias nuevas; Rolling y Recreate tocan las existentes.

### 7.4 Recreate (recrear) 🔴

**Idea:** la más simple y la más bruta. **Bajás toda la versión vieja** y **después levantás la nueva**.

```
   Fase 1 — V1 se apaga:   [V1↓] [V1↓] [V1↓]
                                   │
                          ⚠️ DOWNTIME ⚠️   ← el sistema NO responde
                                   │
   Fase 2 — V2 se levanta: [V2✓] [V2✓] [V2✓]
```

- **Downtime:** **garantizado.** Entre la Fase 1 y la Fase 2 el sistema no responde. Es el clásico "sitio en mantenimiento".
- **Rollback:** difícil — hay que volver a deployar V1 desde cero.
- **Cuándo usarlo:** entornos de desarrollo o testing, apps de baja criticidad o poca concurrencia, o cuando no hay presupuesto para nada mejor.

> **Cuándo el downtime es "el mal menor":** a veces conviene apagar todo. Si tenés un sistema enorme de máquinas interconectadas y un enjambre de requests está tirando abajo eslabón por eslabón (se cae uno, el enjambre pasa al siguiente y se cae, y así, y no se levanta nunca), la decisión del CTO puede ser: "corten la puerta, esperemos que toda la máquina se levante tranquila, y reabrimos". Trabajar sobre algo ya roto a veces lleva **más** tiempo que cortar y arreglar en 5 minutos. (Sí, a veces le pasa hasta a los bancos.)

### 7.5 Tabla comparativa — la que va al final 🎯📘

Esta es **la joya para estudiar**. El profe dijo que puede caer una comparación o un verdadero/falso sobre esto.

| Estrategia | Downtime | Rollback | Complejidad | Costo Infra | Ideal para |
|---|---|---|---|---|---|
| **Canary** | No | Fácil | Alta | Medio | Servicios críticos, pruebas graduales |
| **Blue-Green** | No | Muy fácil | Media | Alto | Alta disponibilidad, releases frecuentes |
| **Rolling** | Mínimo | Medio | Media | Bajo | Microservicios en producción |
| **Recreate** | Sí | Difícil | Baja | Bajo | Entornos de prueba o baja criticidad |

### 7.6 Tres conceptos transversales a todas las estrategias 🔴📘

- **Rollback:** volver al **último estado exitoso conocido** cuando algo sale mal. Es como cuando en Git hacés un commit que rompe todo y hacés `checkout` al último commit que andaba — pero a escala de infraestructura.
- **Downtime:** el tiempo que tu app está caída. Importa por dos razones: (1) mientras estás caído **no facturás**, y (2) el **SLA**.
- **SLA (Service Level Agreement):** son **contratos** con proveedores o clientes donde especificás cuánto tardás en responder y qué **porcentaje de disponibilidad** garantizás. Ejemplo: "respondo en máximo 10 ms y garantizo 99.9% de uptime". Si tenés downtime y lo incumplís, **por contrato te pueden cobrar penalidades**. Traducción: todo esto, en el fondo, es plata.

> **📘 Para el final, si te preguntan:**
> *Compará Canary vs Blue-Green* → Ambas evitan downtime y crean instancias nuevas. Canary manda un % chico de tráfico a la versión nueva y lo va escalando gradualmente (ideal para validar en servicios críticos). Blue-Green mantiene dos entornos completos idénticos y switchea todo el tráfico de golpe cuando el nuevo está listo (rollback trivial volviendo al viejo, pero duplica infraestructura).
> *¿Qué estrategia garantiza downtime?* → Recreate.
> *¿Cuál toca instancias existentes en vez de crear nuevas?* → Rolling (y Recreate). Canary y Blue-Green crean nuevas.

---

## 8. Cuándo se deploya en el mundo real (timing y freeze) 🟡

Esto no es central para el final, pero es el tipo de contexto que a vos te ayuda a que los conceptos "aterricen". Rápido:

- **Horario de deploy:** muchos equipos deployan de madrugada (2–5am) porque hay menos tráfico y menos riesgo. Dato contraintuitivo: para e-commerce, **el mayor tráfico suele ser de noche** (9–10pm, la gente llega a casa y compra); para un banco, es en horario bancario. El horario "seguro" depende del negocio.
- **No deployar los viernes:** regla no escrita clásica. Si rompés algo el viernes a la tarde, arruinás el fin de semana de todo el equipo.
- **Deploy Freeze:** en fechas críticas (ej: **Black Friday**), la empresa **prohíbe deployar** durante ~2 semanas antes, para no arriesgar la fecha de mayor facturación. La contra: se acumula un *backlog* enorme, y el primer día hábil después del freeze **todos deployan a la vez** y de repente hay 50 aplicaciones explotándose entre sí.

> **La regla que une todo esto:** *depende del negocio.* El profe lo repitió toda la clase. No hay una respuesta única; hay trade-offs que dependen del contexto, la criticidad y las reglas de negocio de cada empresa.

---

## Checkpoint — Parte 1

Respondé sin mirar. Si dudás en alguna, esa es la que tenés que repasar.

1. ¿Qué es un release y en qué se diferencia un release completo de uno parcial?
2. En versionado semántico, ¿qué número subís si agregás una feature nueva sin romper compatibilidad? ¿Y si rompés la API?
3. ¿Qué diferencia hay entre CI y CD? ¿Y entre Continuous Delivery y Continuous Deployment?
4. Enumerá los 7 pasos del pipeline CI/CD típico. ¿Cuál es la regla de oro del merge?
5. ¿Qué diferencia hay entre GitFlow y GitHub Flow respecto de a qué rama se mergea?
6. ¿Qué es un linter y qué tipo de cosas controla? Nombrá la herramienta equivalente en el mundo Java.
7. ¿Qué es una instancia? ¿Cuántas vas a tener como mínimo al deployar tu TP y por qué?
8. ¿Qué hace un load balancer y con qué algoritmo típico reparte el tráfico?
9. ¿Para qué sirve el `/health-check` y qué pasa si está mal configurado?
10. Explicá con tus palabras las 4 estrategias de deploy. ¿Cuáles crean instancias nuevas y cuáles tocan las existentes?
11. ¿Cuál es la única estrategia que garantiza downtime? ¿Cuál duplica la infraestructura?
12. ¿Qué es un SLA y qué tiene que ver con el downtime?

---

**FIN DEL APUNTE MAESTRO — SEMANA 12 TEORÍA, PARTE 1**

> Continúa en la **Parte 2**: infraestructura (on-premise vs cloud), escalamiento, contenedores vs máquinas virtuales y Docker.
