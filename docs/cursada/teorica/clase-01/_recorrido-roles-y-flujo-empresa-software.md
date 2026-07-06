# Recorrido — Roles y Flujo en una Empresa de Desarrollo de Software

## Aclaración de duda surgida en Semana 1 Teoría (Martes 31/03)

---

## 📌 Sobre este documento

**Qué cubre:** Una recorrida completa por los roles que existen en una empresa que desarrolla software profesionalmente, y cómo se conectan entre sí desde que el cliente pide algo hasta que el código llega al usuario final.

**Qué NO cubre:** Detalles profundos de Scrum (eso lo van a profundizar más adelante), detalles técnicos de cada rol (cómo programan, qué herramientas usan), ni metodologías alternativas más allá de las nombradas.

**De dónde viene:** En la clase 1 del martes el profe nombró "PO o PM" como si fueran lo mismo, mencionó al "Analista Funcional" de pasada, y dejó varios términos del ecosistema profesional sin desarrollar. Este archivo desambigua todo eso.

**Cómo leerlo:** Está pensado para leerse de corrido. Cada parte se apoya en la anterior. No saltees secciones — el orden importa.

---

## Parte 1 — Producto vs Proyecto: Dos palabras que NO son lo mismo 🔴

Esta es la base. Si esto queda claro, todo lo demás se ordena solo.

### Producto

Un **producto** es **la cosa que existe y vive en el tiempo**. Tiene usuarios, evoluciona, se mantiene, recibe mejoras. Mientras siga teniendo gente que lo use, sigue existiendo.

Ejemplos de productos:
- Mercado Libre (la plataforma).
- Spotify (la app).
- Una app de turnos médicos para una clínica.
- El sistema de facturación interno de una empresa.

Un producto tiene **vida**: nace, crece, madura, eventualmente se discontinúa. No tiene una "fecha de fin" planeada — sigue mientras tenga sentido.

### Proyecto

Un **proyecto** es **un esfuerzo acotado con inicio y fin** para lograr un objetivo concreto. Tiene fecha de comienzo, fecha estimada de entrega, presupuesto definido y alcance específico.

Ejemplos de proyectos:
- "Desarrollar el sistema de turnos médicos desde cero." → Cuando el sistema arranca, el proyecto termina. El producto recién empieza.
- "Agregar el módulo de pagos a Mercado Libre." → Cuando el módulo está listo, el proyecto termina. El producto sigue.
- "Migrar la base de datos de MySQL a PostgreSQL." → Cuando termina la migración, fin del proyecto.

### La relación entre ambos

Un mismo producto puede tener **muchos proyectos** a lo largo de su vida:

```
PRODUCTO: "App de turnos médicos"
│
├── Proyecto 1: "Desarrollar la versión inicial"           [inicio - 6 meses]
├── Proyecto 2: "Agregar módulo de pagos"                  [+3 meses]
├── Proyecto 3: "Migrar a una base de datos nueva"         [+2 meses]
├── Proyecto 4: "Rediseñar el frontend"                    [+4 meses]
└── ...el producto sigue vivo, aparecen más proyectos.
```

> **Para retenerlo:**
> - **Producto** = la cosa viva (sustantivo permanente).
> - **Proyecto** = el esfuerzo acotado (verbo con fecha de fin).

Esta diferencia es CLAVE porque **los roles que vamos a ver se dividen exactamente por esta línea**: hay roles que cuidan el producto (largo plazo) y roles que cuidan los proyectos (corto plazo).

---

## Parte 2 — ¿Qué es Scrum? (versión introductoria) 🔴

Antes de seguir necesitás esto, porque varios roles que vienen son específicos de Scrum.

### El problema que resuelve

Hace décadas, el software se desarrollaba con la metodología **Cascada**: planificar todo al principio, definir TODOS los requerimientos en un documento gigante, y después programar durante meses sin hablar con el cliente. Cuando finalmente le mostrabas el resultado, descubrías que el cliente quería otra cosa, o que el mercado había cambiado, o que algo no funcionaba como esperaban. Tirabas meses de trabajo a la basura.

Para resolver esto, en los 2000 surgieron las **metodologías ágiles**: en lugar de planificar todo y entregar al final, se trabaja en **ciclos cortos** entregando algo funcional cada pocas semanas, mostrándoselo al cliente y ajustando.

**Scrum es la metodología ágil más usada del mundo.** Hay otras (Kanban, XP, etc.), pero Scrum es la que más probablemente te toque.

### Qué es Scrum, en una frase

Un **framework** (marco de trabajo) que organiza al equipo de desarrollo en ciclos cortos llamados **sprints** (típicamente de 2 semanas), donde al final de cada sprint se entrega algo funcional al cliente.

### El esquema básico

```
        ┌─────────────────────────────────────────┐
        │              UN SPRINT                  │
        │            (2 semanas típico)           │
        ├─────────────────────────────────────────┤
        │                                         │
        │  Día 1: Planning (qué hacemos)          │
        │  ↓                                      │
        │  Día 2-13: Trabajo + Daily (15 min/día) │
        │  ↓                                      │
        │  Día 14: Review (mostramos al cliente)  │
        │  ↓                                      │
        │  Día 14: Retro (qué mejoramos)          │
        │                                         │
        └─────────────────────────────────────────┘
                         │
                         ▼
                Empieza el sprint siguiente
                         │
                         ▼
                ...y así indefinidamente
```

> **Glosario rápido (sin profundizar — eso viene después):**
> - **Planning:** reunión al inicio del sprint donde se decide qué tareas se van a hacer.
> - **Daily:** reunión diaria de 15 minutos donde cada uno cuenta qué hizo ayer, qué hará hoy, y si tiene algún bloqueo.
> - **Review:** al final del sprint, se le muestra al cliente lo construido.
> - **Retro (Retrospectiva):** al final del sprint, el equipo conversa qué funcionó bien y qué hay que mejorar para el próximo sprint.
> - **Framework:** un conjunto de reglas + roles + ceremonias que guían cómo trabajar. No es un lenguaje ni una tecnología — es una forma de organizar el trabajo.

### Los roles formales de Scrum

Scrum define **tres roles oficiales** dentro del equipo:

1. **Product Owner (PO)** — decide qué se construye y en qué orden.
2. **Scrum Master (SM)** — facilita que el equipo siga el método y elimina obstáculos.
3. **Development Team** — los que efectivamente construyen el software (devs, QA, etc.).

Esto es importante porque **muchos roles que aparecen en el mundo profesional NO son de Scrum** — son roles que existen igual en cualquier empresa, usando cualquier metodología. Eso suele confundir.

> **Recordá que** la clase 1 mencionó las ceremonias de Scrum (planning, daily/weekly, retro) sin profundizar. Lo que ves acá es exactamente esa misma idea, expandida lo justo para que entiendas el resto del documento.

---

## Parte 3 — El flujo completo en una empresa GRANDE 🔴

Ahora sí, el panorama. Vamos a ver una empresa idealizada con muchos roles diferenciados, donde cada persona hace una cosa. Después simplificamos.

### El esquema general

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   CLIENTE / MERCADO  (la necesidad que origina todo)       │
│                                                             │
└────────────────────────────┬────────────────────────────────┘
                             │
                             │ "Necesito que el sistema haga X"
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│              CAPA DE NEGOCIO / PRODUCTO                     │
│              (deciden QUÉ se construye)                     │
│                                                             │
│   Stakeholders ──► Product Manager ──► Product Owner        │
│                                              │              │
│                                              │              │
│                          Analista Funcional ─┤              │
│                                              ▼              │
└────────────────────────────┬────────────────────────────────┘
                             │
                             │ Requerimientos detallados
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│              CAPA DE GESTIÓN                                │
│              (deciden CÓMO y CUÁNDO se construye)           │
│                                                             │
│   Project Manager  ◄──►  Scrum Master  ◄──►  Tech Lead      │
│                                                             │
└────────────────────────────┬────────────────────────────────┘
                             │
                             │ Tareas asignadas + plazos
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│              CAPA DE EJECUCIÓN TÉCNICA                      │
│              (los que construyen)                           │
│                                                             │
│   UX/UI Designer ──► Frontend Dev ──► Backend Dev           │
│                                ▲             │              │
│                                │             ▼              │
│                              QA / Tester ◄── DevOps         │
│                                                             │
└────────────────────────────┬────────────────────────────────┘
                             │
                             │ Software funcionando
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│          USUARIO FINAL  (usa el producto)                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

> **Aclaración importante:** este diagrama es una idealización para que entiendas dónde se ubica cada rol. En la realidad las flechas no son tan limpias — hay idas y vueltas constantes entre todas las capas (un dev pregunta al PO, el PO renegocia con el cliente, el QA detecta un bug que vuelve al dev, etc.).

Ahora vamos rol por rol.

---

### 3.1 Cliente / Mercado 🔴

**Quién es:** la persona o empresa que tiene una necesidad y va a pagar (directa o indirectamente) para que se la resuelvan con software.

**Tipos de cliente:**
- **Cliente externo:** una empresa contrata a otra empresa para que le haga un sistema. Ejemplo: una clínica contrata a una consultora de software para que le haga la app de turnos.
- **Cliente interno:** un departamento de una empresa pide algo al departamento de tecnología de la misma empresa. Ejemplo: el área de Recursos Humanos de un banco le pide al área de IT del mismo banco un sistema de liquidación de sueldos.
- **Mercado:** cuando una empresa hace un producto para vender al público (ejemplo: Spotify, Mercado Libre), no hay UN cliente puntual — hay un mercado de millones de usuarios. La "necesidad" la define la empresa interpretando lo que el mercado quiere.

**Lo importante:** el cliente NO habla directamente con los programadores. Hay una cadena de intermediarios que traducen su necesidad en algo que el equipo técnico pueda implementar.

---

### 3.2 Stakeholder 🟡

**El término:** "stakeholder" significa literalmente "el que tiene una participación/interés". Se traduce como **"interesado"** o **"parte interesada"**.

**Quién es:** cualquier persona que tiene **interés** en cómo termina el producto, aunque no lo construya. Pueden ser:
- El dueño de la empresa cliente.
- Un gerente que va a usar el sistema.
- Un inversor que financia el desarrollo.
- El área legal que se asegura que cumpla regulaciones.
- El área de marketing que va a vender el producto.

**Por qué importa:** los stakeholders son los que **opinan** sobre el producto sin necesariamente saber programar. El Product Manager y el Product Owner se la pasan negociando con ellos.

> **Recordá:** el cliente es el que paga. Los stakeholders son todos los interesados (incluido el cliente). Todo cliente es stakeholder, pero no todo stakeholder es cliente.

---

### 3.3 Product Manager 🟡

**Foco:** estrategia del **producto** a largo plazo.

**Qué hace:**
- Define la **visión** del producto: ¿hacia dónde va? ¿qué problema resuelve? ¿quién lo usa?
- Estudia el **mercado** y la **competencia**.
- Arma el **roadmap** (mapa de ruta a futuro: qué grandes hitos vienen en los próximos 6/12/18 meses).
- Decide **qué proyectos** vale la pena emprender dentro del producto.
- Es el "CEO del producto" (frase que se repite mucho en la industria).

**Cuánto dura su rol:** mientras exista el producto. Es un rol continuo.

**Donde se ubica:** muy arriba en la cadena. Habla con stakeholders, clientes, dirección de la empresa, marketing, ventas. Casi no habla con programadores directamente — eso lo hace el Product Owner.

---

### 3.4 Product Owner (PO) 🔴

**Foco:** ejecución del producto **dentro del equipo de desarrollo**.

**Qué hace:**
- Mantiene el **product backlog**: la lista priorizada de TODO lo que falta hacer (features nuevas, bugs por arreglar, mejoras pendientes).
- **Prioriza:** decide qué se hace primero, qué después, y qué se descarta. Esta es su responsabilidad clave.
- Está **disponible para el equipo de desarrollo**: cuando un dev tiene una duda sobre cómo debería comportarse algo, el PO responde.
- **Acepta o rechaza** lo que se construye al final de cada sprint (en Scrum).
- Es el puente entre los stakeholders y el equipo de desarrollo.

**Cuánto dura su rol:** continuo, mientras exista el producto.

**Diferencia con el Product Manager:** el PM mira hacia afuera (mercado, competencia, visión). El PO mira hacia adentro del equipo (qué hacemos esta semana, qué priorizamos en este sprint). En empresas chicas suele ser la misma persona.

> **Para retenerlo con una analogía:**
> Si el producto fuera una película:
> - **Product Manager** = el productor ejecutivo (decide qué película hacer, qué presupuesto, qué público).
> - **Product Owner** = el director (en el set, decidiendo qué escena se filma hoy y cómo).

---

### 3.5 Analista Funcional / de Negocio / de Sistemas 🟡

Acá hay tres nombres que se usan, a veces como sinónimos, a veces con matices. Te aclaro la sutileza:

**Analista Funcional / Analista de Negocio:**
- **Foco:** entender el **negocio del cliente** y traducir sus necesidades a **requerimientos** que el equipo técnico pueda implementar.
- **Qué hace:** se sienta con el cliente, entiende cómo funciona su empresa, qué procesos tiene, qué dolor quiere resolver, y escribe un documento (o lo carga en un sistema) que diga: "el sistema debe permitir que el usuario haga X, después Y, y muestre Z".
- **No decide qué hacer** (eso es del PO/PM), sino que **detalla cómo debe comportarse** lo que ya se decidió hacer.

**Analista de Sistemas:**
- Es un rol más antiguo/tradicional, más cercano a lo técnico.
- Toma los requerimientos del Analista Funcional y los traduce a una especificación técnica: qué tablas de base de datos hacen falta, qué endpoints, qué pantallas.
- En empresas modernas/ágiles, este rol fue desapareciendo o fundiéndose con el de los desarrolladores y arquitectos.

**En la práctica de hoy:**
- Si trabajás en una empresa ágil moderna, lo más probable es que el rol que veas se llame **"Analista Funcional"** o **"Business Analyst"** (en inglés).
- En empresas más tradicionales (banca, gobierno) aún sobrevive el "Analista de Sistemas".
- El profe los va a usar más o menos como sinónimos. Para fines de la materia, alcanza con saber que es **el que traduce las necesidades del cliente en requerimientos detallados**.

> **Recordá que** en la clase 1 el profe dijo: *"el requerimiento llega a través del PO o PM, que es la persona que representa al cliente. Antes de llegar al equipo de desarrollo, puede haber pasado por un Analista Funcional que evaluó el impacto del pedido."*  
> Ahora ya entendés exactamente qué quiso decir.

---

### 3.6 Project Manager (¡acá está el otro PM!) 🔴

**Foco:** ejecución exitosa de un **proyecto** (acordate: cosa con inicio y fin).

**Qué hace:**
- Define el **alcance** del proyecto: qué entra y qué no entra.
- Arma el **cronograma**: qué se hace cuándo, en qué orden, qué depende de qué.
- Gestiona el **presupuesto**: cuánto se gasta, en qué, si alcanza.
- Coordina **recursos**: cuántas personas hacen falta, con qué perfiles, en qué momento.
- Maneja **riesgos**: qué cosas pueden salir mal, cómo prevenirlas.
- **Reporta** a la dirección y a los stakeholders sobre el avance.

**Cuánto dura su rol:** acotado. Cuando el proyecto termina, su responsabilidad sobre ese proyecto termina (puede pasar a otro proyecto distinto).

**Diferencia clave con el PO:**
- El **PO** se pregunta: *"¿qué construimos primero, qué vale más para el negocio?"*
- El **PM** se pregunta: *"¿llegamos a tiempo? ¿alcanza la plata? ¿quién hace qué tarea?"*

**Compatibilidad con Scrum:**
- En equipos puramente Scrum, el rol de Project Manager **no existe formalmente** — sus responsabilidades se reparten entre el PO (qué) y el Scrum Master (cómo se trabaja).
- En empresas grandes, el Project Manager **convive con Scrum**, especialmente cuando hay múltiples equipos coordinándose.
- En empresas no ágiles (cascada, tradicional), el PM es el rey indiscutido.

---

### 3.7 Los dos "PM": tabla de desambiguación 🔴

Acá está el quilombo de la sigla:

| Rol | Foco | Eje de tiempo | Pregunta clave |
|---|---|---|---|
| **Product Manager** | El producto entero, su estrategia | Continuo (años) | ¿Hacia dónde va el producto? |
| **Project Manager** | Un proyecto específico | Acotado (meses) | ¿Llegamos a tiempo y dentro del presupuesto? |

**Cómo distinguirlos en la conversación:** generalmente por contexto. Si hablan de roadmap, mercado, visión → Product Manager. Si hablan de cronograma, deadline, presupuesto → Project Manager.

**Cuando el profe dijo "PO o PM":** se estaba refiriendo al **Product Manager** o al **Product Owner** (los dos del lado del producto/negocio), NO al Project Manager. Es una simplificación válida para fines introductorios — lo que quería transmitir es "el lado del negocio", sin meterse en la fina diferencia.

---

### 3.8 Scrum Master (SM) 🟡

**Foco:** que el equipo siga bien la metodología Scrum y no tenga obstáculos.

**Qué hace:**
- Facilita las ceremonias de Scrum (planning, daily, review, retro).
- **Quita obstáculos** al equipo: si un dev necesita acceso a un sistema y no lo consigue, el SM lo persigue. Si dos áreas se pelean por una decisión, el SM la destraba.
- **Protege** al equipo de interrupciones externas (que no le metan trabajo no planificado en el medio del sprint).
- **Educa** al equipo y a la organización sobre cómo funciona Scrum.

**No es:** un jefe del equipo. Es un facilitador. No le manda a nadie qué hacer.

**Existe solo en equipos Scrum.** Si la empresa no usa Scrum, este rol no existe.

---

### 3.9 Tech Lead (Líder Técnico) 🟡

**Foco:** las decisiones técnicas del equipo de desarrollo.

**Qué hace:**
- Define la **arquitectura** del sistema (cómo está organizado el código a alto nivel).
- Decide qué **tecnologías** se usan (lenguajes, frameworks, bases de datos).
- Hace **mentoring** a los devs más juniors.
- Es referente técnico para resolver problemas complejos.
- Hace **code review** crítico de los pull requests importantes.

**Diferencia con el PM/PO:** el PM/PO decide QUÉ hacer (desde lo de negocio). El Tech Lead decide CÓMO hacerlo a nivel técnico.

> **Recordá que** el código review apareció en la semana 2 práctica — cuando se mergea una PR, alguien la revisa. En equipos con Tech Lead, la PR importante pasa por sus ojos.

---

### 3.10 El equipo de desarrollo 🔴

Estos son los que efectivamente construyen el software. Aparecen varios sub-roles según la especialización:

**UX / UI Designer (Diseñador):**
- **UX (User Experience)** = experiencia de usuario. Diseña cómo se siente usar el producto: qué flujos, qué decisiones tiene que tomar el usuario, qué pantallas en qué orden.
- **UI (User Interface)** = interfaz de usuario. Diseña cómo se ve: colores, tipografías, tamaños, espaciados, layouts.
- A veces son dos personas distintas, a veces es la misma persona (UX/UI Designer).
- Entrega **mockups** (maquetas estáticas de las pantallas) o **prototipos** (versiones interactivas) que después los devs implementan.

**Frontend Developer:**
- Programa la parte visible del sistema: lo que el usuario ve en su navegador o app.
- Tecnologías típicas hoy: HTML, CSS, JavaScript, React, Vue, Angular.
- En el TP de la materia van a trabajar con **React**.

**Backend Developer:**
- Programa la parte invisible del sistema: la lógica de negocio, las bases de datos, las APIs (los servicios que el frontend consume).
- Tecnologías muy variadas: Node.js, Java, Python, .NET, Go, Ruby, PHP, etc.
- En el TP van a trabajar con **Node.js + MongoDB**.

**Full Stack Developer:**
- Una persona que hace ambas cosas: frontend Y backend.
- En empresas chicas es muy común que todos sean full stack.
- En empresas grandes hay especialización.

**QA / Tester:**
- **QA (Quality Assurance)** = aseguramiento de calidad.
- Su trabajo es **encontrar bugs antes que los encuentre el usuario**.
- Hace tests manuales (probar la app paso a paso) y/o automatizados (escribir código que prueba el código).
- Puede haber QA Manual, QA Automation, o roles mixtos.

**DevOps / SRE:**
- **DevOps** = combinación de "Development" + "Operations". Persona que se ocupa de que el software corra bien en los servidores de producción.
- **SRE (Site Reliability Engineering)** = rol parecido al DevOps, con foco en confiabilidad/disponibilidad.
- Configuran los **ambientes** (recordá los de la semana 1: dev, staging, producción), automatizan los **deploys**, monitorean el sistema, y corren a apagar fuegos cuando algo se rompe en producción.

> **Para retenerlo:**
> El equipo de desarrollo es como una cocina:
> - **UX/UI** diseña el menú y el plato.
> - **Frontend** plata el plato (lo presenta lindo).
> - **Backend** prepara el plato en la cocina (lógica, ingredientes, recetas).
> - **QA** prueba el plato antes de servirlo, para que no tenga errores.
> - **DevOps** se ocupa del salón, los hornos, las heladeras y la limpieza para que la cocina pueda funcionar todos los días.

---

## Parte 4 — El flujo en acción: un ejemplo concreto 🟡

Para que veas cómo se conectan todos estos roles, te tiro un caso concreto:

**Escenario:** la clínica "Sweet Medical" quiere agregar a su app de turnos la posibilidad de pagar online.

```
1. CLIENTE
   Director de la clínica: "Necesitamos que los pacientes
   puedan pagar el turno por Mercado Pago al reservarlo."
                          │
                          ▼
2. PRODUCT MANAGER
   "OK, esto se alinea con la visión: digitalización
   completa del flujo. Vale la pena hacerlo. Lo agrego
   al roadmap del Q3 como un proyecto."
                          │
                          ▼
3. PROJECT MANAGER
   "Para Q3 tengo 3 devs disponibles. Estimación: 8 semanas.
   Costo aproximado: $X. Cronograma: arrancamos el 1/7."
                          │
                          ▼
4. PRODUCT OWNER
   "Lo divido en historias para el backlog:
    - Pantalla de pago
    - Integración con Mercado Pago
    - Manejo de errores de pago
    - Notificación al paciente al confirmar el pago"
                          │
                          ▼
5. ANALISTA FUNCIONAL
   "Detallo cada historia: qué inputs, qué validaciones,
   qué pasa si el pago falla, qué pasa si el paciente
   abandona el flujo en el medio, etc."
                          │
                          ▼
6. UX/UI DESIGNER
   "Diseño los mockups de las pantallas de pago siguiendo
   el manual de marca. Hago un prototipo y lo valido con
   el PO antes de pasarlo a los devs."
                          │
                          ▼
7. EQUIPO DE DESARROLLO (sprint a sprint, dirigido por SM/Tech Lead)
   - Backend dev: implementa la integración con Mercado Pago.
   - Frontend dev: implementa las pantallas según los mockups.
   - QA: prueba todos los caminos posibles.
                          │
                          ▼
8. DEVOPS
   "Configuro el ambiente de staging con credenciales de
   prueba de Mercado Pago. Cuando esté aprobado, lo subo
   a producción con las credenciales reales."
                          │
                          ▼
9. USUARIO FINAL
   El paciente paga su turno por la app.
```

**¿Quién habla con quién en el medio?**
- El **PO** está hablando todo el tiempo con devs, QA, designer, y con el cliente/PM.
- El **PM** está hablando con dirección, recursos humanos (para conseguir los devs), finanzas (presupuesto), y el PO.
- El **Tech Lead** está hablando con devs, decidiendo arquitectura y haciendo code reviews.
- El **Scrum Master** está facilitando ceremonias y desbloqueando obstáculos.
- Los **devs** están hablando entre ellos, con el PO (dudas funcionales), con el Tech Lead (dudas técnicas), con QA (cuando aparecen bugs).

---

## Parte 5 — La realidad: en empresas chicas, una persona hace muchos roles 🟡

Todo lo que viste hasta ahora es el caso ideal de empresa grande. La realidad para la mayoría de la gente que trabaja en software es muy distinta.

### Empresa muy chica (startup de 5 personas)

```
┌─────────────────────────────────────────────┐
│  El fundador                                │
│  → Es el cliente (sabe qué necesita).       │
│  → Es el Product Manager (define visión).   │
│  → Es el Product Owner (prioriza).          │
│  → A veces hasta hace marketing y ventas.   │
└────────────────────┬────────────────────────┘
                     │
┌────────────────────▼────────────────────────┐
│  Tech Lead / Co-fundador técnico            │
│  → Hace arquitectura.                       │
│  → Codea backend.                           │
│  → A veces también frontend.                │
│  → Hace DevOps.                             │
└────────────────────┬────────────────────────┘
                     │
┌────────────────────▼────────────────────────┐
│  2-3 devs                                   │
│  → Hacen frontend Y backend (full stack).   │
│  → Cada uno se ocupa de su QA.              │
│  → No hay QA dedicado, no hay PM, no hay    │
│    Scrum Master, no hay analista funcional. │
└─────────────────────────────────────────────┘
```

### Empresa mediana (50-200 personas)

Ya empieza a haber especialización. Aparecen los PO y PM, los QA dedicados, los DevOps, los UX/UI. Pero todavía es común que:
- El Product Manager y el Product Owner sean la misma persona.
- El Tech Lead sea también el arquitecto y haga code review en todo.
- Los devs sigan siendo bastante full stack.

### Empresa grande (1000+ personas, tipo Despegar, Mercado Libre, bancos)

Roles totalmente separados, equipos especializados, múltiples PO por producto, múltiples PM coordinando entre equipos, áreas de QA, áreas de DevOps, áreas de UX, etc. Lo más cercano al diagrama "ideal" de la Parte 3.

> **Lo importante:**
> En el TP de la materia ustedes son **un equipo de 4** que está haciendo de todo. Es exactamente la situación de una startup chica. **Cada uno va a ser, en distintos momentos, PO + dev + QA + DevOps**. Tener claros los roles te ayuda a saber **qué sombrero te estás poniendo** en cada decisión.

---

## Parte 6 — Mapa final de todos los términos que aparecieron

Para que tengas una referencia rápida:

| Término | Qué es | ¿Es de Scrum? |
|---|---|---|
| **Producto** | La cosa que vive en el tiempo (Spotify, una app de turnos). | No |
| **Proyecto** | Esfuerzo acotado con inicio y fin. | No |
| **Cliente** | Quien paga / tiene la necesidad. | No |
| **Stakeholder** | Cualquier interesado en el resultado. | No |
| **Product Manager** | Estrategia del producto a largo plazo. | No (pero se complementa) |
| **Product Owner (PO)** | Quien prioriza y representa al negocio dentro del equipo. | Sí |
| **Project Manager** | Quien gestiona alcance, tiempo y plata de un proyecto. | No (suele convivir mal con Scrum puro) |
| **Analista Funcional** | Quien traduce necesidades del cliente en requerimientos. | No |
| **Analista de Sistemas** | Versión más vieja/técnica del Analista Funcional. | No |
| **Scrum Master** | Facilitador del método Scrum, quita obstáculos. | Sí |
| **Tech Lead** | Líder técnico del equipo, decide arquitectura. | No |
| **UX Designer** | Diseña la experiencia de uso. | No |
| **UI Designer** | Diseña la apariencia visual. | No |
| **Frontend Dev** | Programa lo visible. | No |
| **Backend Dev** | Programa la lógica del servidor. | No |
| **Full Stack Dev** | Hace front y back. | No |
| **QA / Tester** | Encuentra bugs antes que el usuario. | No |
| **DevOps / SRE** | Mantiene los servidores y el deploy. | No |
| **Sprint** | Ciclo de trabajo (típicamente 2 semanas). | Sí |
| **Backlog** | Lista priorizada de tareas pendientes. | Sí (pero usado en general) |
| **Planning** | Reunión de planificación del sprint. | Sí |
| **Daily** | Reunión diaria de 15 min. | Sí |
| **Review** | Demo al cliente al fin del sprint. | Sí |
| **Retro** | Reunión de mejora al fin del sprint. | Sí |

---

## Parte 7 — Para el parcial 🔴

El profe NO va a evaluar todo este detalle. Lo que efectivamente vio en clase y puede preguntar es lo de la columna "vio en clase" — el resto fue contexto para que entendieras esa parte.

> **Para el parcial, si te preguntan: "¿Cómo nace un requerimiento y cómo llega al equipo de desarrollo?"**
>
> Todo desarrollo de software nace de un requerimiento — alguien necesita algo. El requerimiento llega típicamente a través del Product Owner o Product Manager, que representa al cliente o al negocio frente al equipo de desarrollo. Antes de llegar a los desarrolladores, puede pasar por un Analista Funcional, que evalúa el impacto del pedido y traduce la necesidad del cliente en un requerimiento detallado que el equipo pueda implementar.

> **Para el parcial, si te preguntan: "¿Cuál es la diferencia entre Product Owner y Project Manager?"**
>
> El Product Owner está enfocado en el producto: prioriza qué se construye y representa al negocio dentro del equipo. El Project Manager está enfocado en un proyecto específico: gestiona alcance, cronograma, presupuesto y recursos para que el proyecto se entregue en tiempo y forma. El PO es continuo (mientras exista el producto), el Project Manager es acotado (mientras dure el proyecto).

> **Para el parcial, si te preguntan: "¿Qué es Scrum?"**
>
> Es un framework ágil para organizar el desarrollo de software en ciclos cortos llamados sprints (típicamente de 2 semanas). En cada sprint, el equipo se compromete a entregar funcionalidad concreta, con ceremonias definidas: planning (al inicio), daily (cada día), review y retrospectiva (al final). Define tres roles: Product Owner (prioriza), Scrum Master (facilita) y equipo de desarrollo (construye).

---

## ✅ Checkpoint

Tapate las respuestas e intentá responder:

1. ¿Cuál es la diferencia entre un producto y un proyecto? Dame un ejemplo de cada uno.
2. ¿Qué hace específicamente el Product Owner que no hace el Product Manager?
3. ¿Por qué la sigla "PM" es ambigua? ¿Cómo distinguís a cuál se refieren en una conversación?
4. ¿Qué hace un Analista Funcional y dónde se ubica en el flujo?
5. ¿Cuál es la diferencia entre el Scrum Master y el Project Manager? ¿Pueden coexistir?
6. ¿Qué es un Tech Lead y por qué es distinto del PO?
7. Si trabajás en una startup de 5 personas, ¿qué roles probablemente NO existan como tales?
8. En el ejemplo del pago online de Sweet Medical, ¿quién decide que vale la pena hacerlo y quién decide cuándo se hace?

(Las respuestas las podemos charlar por chat después de que lo proceses, o las paso al complemento de la semana 1 si querés.)

---

## Cierre

Si llegaste hasta acá, **ya tenés el panorama completo**. La luz al final del túnel se ve más cerca, ¿no?

Lo que te puede seguir generando ruido a medida que avances en la cursada es la **terminología nueva** (Architecture, microservicios, monolito, etc.) — pero eso es vocabulario técnico, no roles. Los roles ya los tenés.

Cuando aparezcan en clase frases como:
- *"el PO va a pedir que..."* → ya sabés que es del lado del negocio.
- *"hablen con el PM..."* → preguntá si es Product o Project (el contexto te lo va a decir 9 de cada 10 veces).
- *"esto lo decide el Tech Lead"* → es decisión técnica.
- *"el SM lo destraba"* → es el facilitador de Scrum.

No necesitás memorizar la tabla — alcanza con tener el mapa mental del flujo. Y cuando dudes, volvé a este archivo.

---

**FIN DEL RECORRIDO**
