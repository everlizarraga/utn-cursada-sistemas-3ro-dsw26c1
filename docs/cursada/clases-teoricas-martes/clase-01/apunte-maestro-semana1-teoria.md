# Apunte Maestro — Semana 1 Teoría (Martes 31/03)

## Desarrollo de Software — UTN FRBA — 1C 2026

---

## Info Operativa de la Cursada

Antes de meternos en el contenido, lo esencial sobre cómo funciona la materia según lo que dijeron los profes en esta primera clase:

**Equipo docente del martes:** Facu (Facundo Figori, docente principal, trabaja en Despegar hace ~10 años, back en Scala/Java + front en React), Belén, Lucas (Marmo) y Agustín Prediker. Todos ingenieros egresados de UTN, todos trabajan en desarrollo (la mayoría en Despegar, Agustín en energía).

**Modalidad:** Martes presencial casi siempre. Las 4 entregas de TP son virtuales (para no hacerlos ir por 40 minutos). Los sábados son virtuales con todas las comisiones juntas (práctica/código).

**TP — lo más importante de la materia:**
- Grupos de 4 personas.
- 4 entregas progresivas: cada entrega suma sobre la anterior, no pisa lo de antes.
- Entrega 1: esqueleto de la app (modelo de dominio + controller que responda). Entrega 2: tests + persistencia. Entrega 3: front (una pantalla que pegue al backend). Entrega 4: integración completa + deploy (dockerizado).
- Les dan un diagrama de clases tentativo para no perder tiempo — se puede modificar si se justifica.
- Cada entrega tiene un checklist de puntos mínimos. Si no se cumplen, la entrega está mal. Se puede recuperar, pero se pierde la promoción.
- Los profes se van a asignar como parejas tutoras por grupo (fijas todo el cuatrimestre).

**Parcial:** Un solo parcial a fin de cuatrimestre. No es multiple choice ni teórico puro — es una extensión del TP: te tiran un requerimiento nuevo y lo tenés que resolver sobre lo que ya tenés. Aprobar con 8 para promocionar. Hay recuperatorio.

**Comunicación:** Todo por Discord. Canal privado por grupo para consultas. Arrobar con @docente para que llegue la notificación. Usarlo activamente — los grupos que preguntaban todo llegaban bien a las entregas, los que no preguntaban nada llegaban con problemas.

**Tecnologías del TP:** Todo JavaScript. Backend con Node.js, base de datos MongoDB, frontend con React. No se usa TypeScript (decisión de la cátedra para no sumar complejidad de tipado). Se puede usar Next.js opcionalmente para React.

**IA:** Se puede usar libremente. Pero en la defensa del TP van a hacer preguntas a fondo. Si la respuesta es "esto lo hizo la IA y no sé cómo funciona", hay problemas serios. El consejo: pedirle a la IA que haga code review de su propio código, entender cada línea, cuestionar las decisiones.

**Resúmenes:** Los profes suben un resumen después de cada clase. Es lo que ellos usan para preparar la clase, con agregados. Sirve para el parcial.

**Intercurso:** Se puede cambiar al otro curso de martes (el de Roly, que es virtual), pero tiene que ser un cambio completo y balanceado. Hablar con Facu por Discord.

---

## 1. ¿Cómo Arrancamos a Programar? — Requerimientos 🔴

Todo desarrollo de software nace de un **requerimiento**: alguien necesita algo. Nunca programamos "porque sí" — siempre hay un pedido detrás, venga de donde venga.

### Quién trae el pedido

El requerimiento generalmente llega a través del **Product Owner (PO)** o **Project Manager (PM)**, que es la persona que representa al cliente o al negocio. Antes de llegar al equipo de desarrollo, puede haber pasado por un **Analista Funcional** que evaluó el impacto del pedido dentro del producto.

### Tipos de requerimientos

**Requerimientos funcionales:** son los que impactan directamente en la funcionalidad del producto — en lo que el sistema *hace*. Están atados a la actividad principal del cliente (lo que le genera valor o plata). Ejemplo: "Quiero que mi app de zapatillas permita listar productos por color y tipo de tela."

**Requerimientos no funcionales:** son los que existen por fuera de la funcionalidad principal. Pueden estar o no. Ejemplo: "¿Usamos Vue o React para el frontend?" — con cualquiera de los dos se puede construir la funcionalidad, no cambia lo que el sistema hace.

**La línea gris:** en la práctica, la frontera entre ambos no siempre es nítida. Un requerimiento no funcional puede transformarse en funcional si el cliente lo exige. Ejemplo: "Quiero que lo hagan en Java" — eso es no funcional (es una decisión tecnológica), pero si el cliente lo impone como condición, se convierte en funcional porque es un requisito obligatorio del proyecto. También pasa con cosas como el color de los botones: rojo para cancelar, verde para avanzar es una convención de usabilidad que puede empezar como no funcional y volverse funcional cuando impacta en la experiencia del usuario.

> **Para el parcial, si te preguntan:**
> *¿Cuál es la diferencia entre un requerimiento funcional y uno no funcional? ¿Puede un no funcional convertirse en funcional?*
> Un requerimiento funcional está directamente relacionado con la funcionalidad principal del producto — lo que el sistema hace para cumplir su propósito de negocio. Un requerimiento no funcional existe por fuera de esa funcionalidad (tecnología, performance, diseño visual). Sí, un no funcional puede convertirse en funcional cuando el cliente lo impone como condición obligatoria del proyecto.

---

## 2. Disparadores de Trabajo: Feature, Bug, Deuda Técnica 🔴

Todo lo que un desarrollador hace en su día a día se origina en una de estas tres cosas. Son los tres disparadores que generan trabajo (y llenan el backlog):

### Feature

Una funcionalidad nueva, un comportamiento deseado. Se asocia generalmente a requerimientos funcionales. Ejemplo: WhatsApp implementando la transcripción de mensajes de voz a texto.

Un feature suele venir acompañado de documentación que lo define: **user stories** (historias de usuario), **casos de uso**, **criterios de aceptación**, **UAT** (User Acceptance Tests) y **tickets**. Un ticket es una unidad pequeña de trabajo dentro de un feature — si el feature es "agregar productos discontinuados con descuento", los tickets serían cosas como "agregar campo descuento al modelo", "modificar el cálculo de precio final", "cambiar la visualización en el front", etc.

### Bug

Un error — un comportamiento **no deseado** del sistema. Algo que debería funcionar de una manera y funciona de otra (o no funciona). Ejemplo: tocás el botón "Comprar" y no pasa nada.

**Un bug en producción es un problema serio.** Cae con urgencia y máxima prioridad. La presión de tiempo generalmente no permite hacer un arreglo profundo, así que se hace un **hotfix**: un arreglo rápido, provisorio, "atado con alambre", que soluciona el problema inmediato pero genera deuda técnica porque no es la solución de fondo.

**¿Un bug puede convertirse en un feature?** Rara vez, pero sí. Pasa cuando hay problemas en la definición de las especificaciones o errores en las pruebas — algo que se implementó de cierta manera y terminó siendo útil aunque no era lo planeado.

**¿Y si lo que parece un bug es en realidad un criterio de aceptación mal definido?** Eso es diferente: vos programaste lo que entendiste, pero el cliente esperaba otra cosa. No es un bug del código — es un problema de comunicación. Por eso los criterios de aceptación son fundamentales: no solo definir lo que el sistema *tiene* que hacer, sino también lo que *no* tiene que hacer. Cuanto antes se detecta, menos cuesta arreglarlo.

### Deuda técnica

Cuando por presión de tiempo (o plata) hacemos las cosas "lo suficientemente bien" pero no de la mejor manera. Sabemos que el código podría ser mejor, más extensible, más limpio, pero hay que salir a producción ya. Esa diferencia entre "cómo está" y "cómo debería estar" es la deuda técnica.

La deuda técnica se paga con **refactors**: modificar código existente para mejorarlo sin cambiar su comportamiento externo. Es como reorganizar tu casa sin cambiarla de lugar.

Causas comunes de deuda técnica: hotfixes que quedan como solución permanente, dependencias desactualizadas, código que se escribió rápido para cumplir un deadline, features que se probaron y dejaron residuos aunque se desactivaron.

**¿Por qué se genera?** Porque todo se mide en plata y tiempo. Los clientes y la gente de producto (PM, PO) generalmente no quieren invertir en refactors porque no agregan funcionalidad visible. Pero si no se paga la deuda técnica, eventualmente el proyecto se vuelve cada vez más doloroso de mantener: el famoso **código legacy** — código que nadie quiere tocar.

> 🟡 **Conceptos satélites mencionados en clase:**
> - **Issue tracker:** sistema/tablero donde se registran los bugs e incidencias con seguimiento (cómo se arregló, cómo debería arreglarse de fondo). Ejemplos: Jira, GitHub Issues.
> - **Postmortem:** documento que se genera después de un incidente grave (ej: la app se cayó un día entero). Explica qué pasó, por qué pasó, cómo se resolvió y qué se va a hacer para que no vuelva a pasar. Sirve para toda la empresa.
> - **Herramientas de monitoreo:** sistemas que alertan cuando algo anda mal en producción (New Relic, por ejemplo). Pueden detectar errores que ningún usuario reportó — métricas de CPU, memoria, tasas de error, etc. También generan backlog.

> **Para el parcial, si te preguntan:**
> *¿Cuáles son los tres disparadores de trabajo en desarrollo de software?*
> Feature (funcionalidad nueva con comportamiento deseado), Bug (error con comportamiento no deseado) y Deuda técnica (mejoras al código existente mediante refactors). Un bug en producción genera urgencia y suele resolverse inicialmente con un hotfix (arreglo rápido y provisorio), lo que a su vez puede generar más deuda técnica.

---

## 3. El Tiempo, la Plata y las Estimaciones 🟡

Estos dos factores — tiempo y plata — aparecieron todo el tiempo en la clase. Son el eje transversal de todo el desarrollo de software profesional.

### Estimaciones

Cuando te piden desarrollar algo, la pregunta siempre es "¿cuánto te va a llevar?". Lo que se estima es **esfuerzo**, no solo tiempo de codeo. Una estimación realista incluye:

- Tiempo de programación (el codeo propiamente dicho).
- Tiempo de tests (escribir tests, correrlos, verificar).
- Tiempo de disponibilización (deploy a ambientes de prueba, verificar que funcione fuera de tu máquina).
- Tiempo de deploy a producción (que puede incluir aprobaciones, comités, procesos).
- Un colchón para imprevistos (dependencias vulnerables, cambios de último momento, problemas de integración).

Esas "3 horas de codeo" pueden convertirse fácilmente en 2 días cuando sumás todo lo demás. Los profes lo enfatizaron mucho con ejemplos reales de Despegar: vulnerabilidades de seguridad que bloquean un deploy, comités que aprueban cambios una vez por semana, dependencias que rompen al actualizar.

### Make it work, make it right, make it fast

Tres etapas del desarrollo en la vida real:

1. **Make it work:** que funcione. Es la prioridad número uno. Si a las 2 de la mañana tenés que aplicar el impuesto país, a las 2 de la mañana tiene que andar — no importa si el código es lindo o no.
2. **Make it right:** que esté bien hecho. Una vez que funciona, refactorear para que sea mantenible, extensible, limpio.
3. **Make it fast:** que performe bien. Optimizar para que no tarde 3 minutos cargando una ruedita.

En la práctica, muchas veces nos quedamos en el paso 1 por falta de tiempo, y ahí se genera la deuda técnica.

> 🟡 **Concepto mencionado: ETA (Estimated Time of Arrival).** Es el tiempo estimado de entrega que le das al cliente/producto. Es importante porque del otro lado se comprometen fechas con directivos, partners, etc. Si decís "2 semanas" y tardás 4, hay un problema.

---

## 4. Metodologías de Desarrollo 🔴

Son marcos de trabajo que definen cómo un equipo organiza su proceso de desarrollo. Los profes fueron claros: ninguna se aplica "tal cual dice el libro" — en la vida real siempre son híbridos adaptados al equipo y al contexto.

### Metodologías Clásicas

**Cascada:** cada fase se completa secuencialmente — no podés arrancar la siguiente hasta terminar la anterior. Requerimientos → Diseño → Desarrollo → Testing → Deploy. Muy rígida: si descubrís un problema en el requerimiento #2 cuando ya estás programando el #108, tenés que volver todo para atrás. Genera ciclos muy largos donde el cliente no ve resultados por meses. Acompañada de mucha documentación. Casi no se usa pura, pero sí en versiones adaptadas.

**Iterativo incremental:** "mini cascaditas" que se ejecutan de forma iterativa. Cada iteración agrega valor al producto. Minimiza el riesgo de la cascada porque validás más seguido con el cliente.

### Metodologías Ágiles

**Scrum:** iterativa incremental con ciclos cortos llamados **sprints** (generalmente 2-3 semanas). Lo que la distingue son sus **ceremonias**:
- **Planning:** al inicio del sprint, se define qué tareas entran. Se estima el esfuerzo. El **Scrum Master** protege el alcance del sprint — lo que entró, entró, lo nuevo va al backlog.
- **Daily/Weekly:** reuniones cortas de sincronización (en la práctica cada equipo adapta la frecuencia).
- **Retrospectiva (Retro):** al final del sprint, se evalúa qué salió bien, qué salió mal, qué se puede mejorar.

La ventaja principal: feedback rápido. El cliente ve avances cada 2-3 semanas en vez de esperar meses. Maneja mejor la ansiedad del producto y permite corregir el rumbo temprano.

**Kanban:** también iterativo incremental, pero sin sprints fijos ni ceremonias definidas. El foco está en un **tablero** que visualiza el estado de las tareas en tiempo real. Las columnas típicas son **To Do → Doing → Done** (pueden ser más: In Progress, Waiting Review, Testing, etc.). Herramientas: Jira, Trello. Es autogestionado — cada desarrollador toma tareas del backlog a demanda.

El tablero Kanban sirve para: comunicación del equipo (todos ven qué está haciendo quién), medir tiempos (cuánto estuvo una tarea en cada estado), visibilizar el trabajo hacia arriba (métricas de productividad).

**¿Quién decide la metodología?** Depende. A veces la empresa la impone, a veces el equipo la elige. Si trabajás en una software factory para un cliente que usa Cascada, te adaptás. En empresas grandes, suele haber una directiva general y cada equipo ajusta. Lo importante: la metodología tiene que servir al equipo, no al revés. Si estás laburando más para la metodología que lo que la metodología te devuelve, algo está mal.

> 🟢 **Mencionado de pasada:** Q (Quarter) = trimestre. Algunas empresas planifican por quarters (Q1, Q2, Q3, Q4). Software factory = empresa que desarrolla software para terceros.

> **Para el parcial, si te preguntan:**
> *¿Qué diferencia hay entre Cascada, Scrum y Kanban?*
> Cascada es secuencial y rígida: cada fase se completa antes de iniciar la siguiente, con mucha documentación y ciclos largos. Scrum es ágil e iterativa: trabaja en sprints cortos (2-3 semanas) con ceremonias definidas (planning, daily, retro) y roles específicos (Scrum Master, PO). Kanban también es ágil pero se basa en un tablero visual con columnas de estado (To Do, Doing, Done), sin sprints fijos ni ceremonias obligatorias — las tareas se toman a demanda. En la práctica, los equipos suelen usar híbridos adaptados a su contexto.

---

## 5. Versionado Semántico y Releases 🔴

Cuando tu código pasa por todo el proceso (desarrollo, tests, aprobaciones) y está listo para ser entregado, se genera un **release**: un entregable, una versión empaquetada de tu aplicación con un número que la identifica.

### El formato: MAJOR.MINOR.PATCH

Ejemplo: **MiApp 12.0.5**

- **PATCH (el de la derecha — 5):** correcciones de errores, fixes menores. No agrega funcionalidad nueva.
- **MINOR (el del medio — 0):** funcionalidad nueva que es retrocompatible. Los consumidores pueden actualizar sin romper nada.
- **MAJOR (el de la izquierda — 12):** cambios estructurales, disruptivos. Puede haber incompatibilidad con la versión anterior. Un rollback no es trivial.

Cuando hay un cambio de versión major, puede pasar que la nueva versión no sea compatible con la anterior. Por eso en algunos escenarios conviven más de una versión en producción simultáneamente, durante un período de transición.

### Changelog / Release Notes

Cada versión tiene asociado un **changelog**: una descripción de todo lo que se incluyó en esa versión (features nuevos, bugs corregidos, cambios). Es el documento que te dice "¿qué cambió entre la versión X y la Y?". Es fundamental para que otros equipos o consumidores sepan qué esperar al actualizar.

> 🟢 **LTS (Long-Term Support):** versiones con soporte extendido para clientes que no pueden migrar rápido. El proveedor sigue dando parches de seguridad sobre esa versión vieja mientras ya existen versiones más nuevas. Ejemplo: Java tiene versiones LTS (8, 11, 17, 21) que reciben soporte por años.

> **Para el parcial, si te preguntan:**
> *¿Qué es el versionado semántico y qué significa cada número?*
> Es un sistema de tres números (MAJOR.MINOR.PATCH) que identifica versiones de software. PATCH se incrementa para correcciones de errores. MINOR para funcionalidad nueva retrocompatible. MAJOR para cambios disruptivos que pueden romper compatibilidad con versiones anteriores. Cada release lleva asociado un changelog que describe los cambios incluidos.

---

## 6. Ambientes 🔴

Antes de que tu código llegue a producción (donde lo usan los usuarios reales), pasa por distintos **ambientes**: computadoras/servidores configurados de formas específicas donde se ejecuta la aplicación para ir validando en etapas.

Los nombres y la cantidad de ambientes varían según la empresa, pero el esquema típico que dieron en clase es:

**Desarrollo / Sandbox:** el ambiente más "bajo". Es tolerante a errores — si rompés algo, no pasa nada grave. Sirve para que vos y tu equipo prueben de primera mano. Es donde desplegás después de que te aprobaron el PR.

**Testing / Staging / UAT:** un ambiente más estable, lo más parecido posible a producción pero con credenciales y datos de prueba. Acá prueban personas externas al equipo: QA, producto, PO. Si rompés algo acá, afectás a otros equipos que también están probando.

**Producción (prod):** el ambiente real. Lo que ven los usuarios finales. Romper algo acá tiene impacto directo en el negocio (plata, reputación, usuarios afectados).

La idea es ir simulando escenarios de prueba cada vez más realistas, con cada vez más validaciones, antes de llegar al usuario real.

> **Para el parcial, si te preguntan:**
> *¿Qué son los ambientes de desarrollo y para qué sirven?*
> Son entornos (servidores/computadoras) configurados de maneras específicas donde se despliega la aplicación antes de llegar a producción. Permiten probar en etapas con distintos niveles de estabilidad y realismo. Los típicos son: desarrollo/sandbox (pruebas internas del equipo, tolerante a errores), testing/staging (pruebas más estables para QA y producto, replica producción con datos de prueba) y producción (ambiente real donde interactúan los usuarios finales).

---

## 7. Etapas del Desarrollo de Software 🔴

El ciclo completo que armaron en el pizarrón, desde que nace un requerimiento hasta que llega a producción:

**Requerimiento** → **Diseño** → **Desarrollo** → **Tests internos** → **Deploy a test/sandbox** → **Tests externos (QA, producto)** → **Construir versión (release)** → **Deploy a producción**

Y después vuelve a empezar: ¿cuál es la próxima tarea del backlog?

Algunas notas sobre este ciclo:
- No es estrictamente lineal en la vida real — hay idas y vueltas, especialmente entre desarrollo y tests.
- El "diseño" incluye diseñar la solución técnica (no solo diseño visual).
- Los tests internos incluyen los tests automatizados que escribís vos + el code review del PR.
- Los tests externos son cuando alguien de fuera de tu equipo (QA, PO) prueba en un ambiente de staging/sandbox.
- Construir la versión es empaquetar todo lo aprobado en un release con su número de versión.

⚠️ **Nota:** En la materia este ciclo se presenta de forma simplificada y lineal. En la práctica real, las etapas se solapan, se hacen en paralelo, y la granularidad depende mucho de la metodología y el equipo. Para el examen: responder con el ciclo que mostró el profe.

---

## 8. Git Flows 🟡

Los profes tocaron brevemente dos formas de organizar el trabajo con Git. No profundizaron mucho (esto lo van a ver más en las clases de los sábados), pero lo que dijeron:

### GitHub Flow (el que recomiendan para el TP)

Más simple. Solo tenés **main** y **feature branches**:
- Main es la foto de producción (lo que funciona y está aprobado).
- Para cada tarea, salís de main a una feature branch.
- Desarrollás en esa branch, abrís un **Pull Request (PR)**, alguien de tu equipo lo revisa (code review), y si está bien se mergea directo a main.
- Rollback más fácil: si algo rompe, es atómico — sacás esa feature y listo.

### Git Flow

Más complejo. Tiene una branch intermedia **development** entre las features y main:
- Main sigue siendo la foto de producción.
- Development acumula todas las features terminadas.
- Las feature branches salen de development (no de main).
- Cuando hay suficientes features en development, se lleva todo junto a main.
- Rollback más complicado: si algo rompe en el merge a main, no sabés si fue tu feature o la de otro, y volver atrás puede implicar sacar cosas de otros que estaban bien.

**Recomendación de los profes:** GitHub Flow para el TP, por simplicidad. Git Flow tiene sentido para equipos grandes con múltiples squads tocando el mismo repositorio que necesitan coordinar cuándo suben cosas a main.

**Pull Request (PR):** cuando abrís un PR en GitHub, le mostrás a tu equipo las diferencias entre tu branch y main (o development), commit a commit. Alguien revisa el código y la funcionalidad, y lo aprueba (o pide cambios). Es una forma de testeo interno y control de calidad antes de mergear.

> 🔵 **Conexión con práctica (sábados):** En la semana 2 de práctica ya vieron Git avanzado, branching, PRs, issues y merge. Lo que se dio acá en teoría es la visión de proceso — el "por qué" detrás de estas herramientas. El sábado lo vieron desde la herramienta (GitHub), el martes desde el proceso.

---

## 9. Conceptos Sueltos que Conviene Tener Presentes 🟢

Algunos conceptos que se mencionaron durante la clase sin profundizar mucho:

**Backlog:** todas las tareas pendientes de un proyecto. Se compone de features, bugs y deuda técnica. Es el "pozo" de donde se sacan las tareas para trabajar.

**Ticket:** unidad atómica de trabajo. Un feature grande se descompone en varios tickets. Cada ticket es algo que una persona puede tomar y completar en un tiempo acotado.

**User Story:** forma de expresar un requerimiento desde la perspectiva del usuario. "Como [rol], quiero [funcionalidad], para [beneficio]."

**UAT (User Acceptance Test):** cuando el usuario final prueba lo que desarrollaste para validar que es lo que pidió. Es la última línea de defensa antes de dar algo por terminado.

**IDE (Integrated Development Environment):** el entorno donde programamos. Visual Studio Code, IntelliJ, WebStorm, Cursor, etc. Es un editor de texto con superpoderes: autocompletado, debugging, terminal integrada, extensiones.

**Software Factory:** empresa que desarrolla software para terceros (a diferencia de empresas de producto que desarrollan su propio software).

**Código Legacy:** código viejo, acumulado, doloroso de modificar. Resultado de deuda técnica no pagada durante mucho tiempo.

---

## Checkpoint

Preguntas de autoevaluación para verificar que se entendió lo esencial. Las respuestas van en el complemento.

1. ¿Cuál es la diferencia entre un requerimiento funcional y uno no funcional? ¿Puede un no funcional convertirse en funcional?
2. Nombrá los tres disparadores de trabajo en desarrollo de software y explicá brevemente cada uno.
3. ¿Qué es un hotfix y por qué genera deuda técnica?
4. ¿Por qué el tiempo de estimación de un feature no es solo el tiempo de codeo?
5. Explicá "Make it work, make it right, make it fast" con un ejemplo.
6. ¿Qué diferencia hay entre Cascada y Scrum? ¿Por qué se critica Cascada?
7. ¿Qué es un tablero Kanban y qué columnas típicas tiene?
8. En versionado semántico, ¿qué significa cada número de X.Y.Z?
9. ¿Para qué sirven los ambientes intermedios entre desarrollo y producción?
10. ¿Cuál es la diferencia entre GitHub Flow y Git Flow? ¿Cuál recomiendan los profes para el TP y por qué?

---

**FIN DEL APUNTE MAESTRO — SEMANA 1 TEORÍA**
