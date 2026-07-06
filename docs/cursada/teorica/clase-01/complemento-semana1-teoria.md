# Complemento — Semana 1 Teoría (Martes 31/03)

## Desarrollo de Software — UTN FRBA — 1C 2026

---

## Parte A: Aclaraciones Destiladas

### Terminología de herramientas y servicios

Durante la clase los profes mencionaron nombres de herramientas concretas asumiendo familiaridad. Para alguien sin experiencia laboral en desarrollo, estos nombres no significan nada a menos que se los defina:

**Jira** es la herramienta más usada en la industria para gestionar tareas y proyectos — un tablero Kanban con muchas funcionalidades donde se crean tickets, se asignan, se estiman tiempos y se trackea el progreso. **Trello** es una versión mucho más simple y visual del mismo concepto (los profes lo sugirieron como opción para el TP). **New Relic** es una herramienta de monitoreo: se conecta a tu aplicación y muestra métricas en tiempo real (errores, tiempos de respuesta, uso de recursos), con alertas automáticas si algo se rompe.

**Next.js** es un framework que se monta arriba de React y agrega funcionalidades extras. Los profes dijeron que se puede usar opcionalmente para el TP. **Scala** y **Spring** son tecnologías que los profes mencionaron como parte de su experiencia laboral, no aplican a la materia.

### Terminología de ambientes

**Sandbox** (literalmente "cajón de arena") es un ambiente seguro donde se puede probar sin consecuencias reales — una réplica de producción con datos falsos, donde podés simular operaciones sin que se cobre plata ni se afecte a usuarios. En Despegar, por ejemplo, se pueden "comprar vuelos" en sandbox sin gastar un peso.

**Staging** (del inglés "stage", escenario de teatro) es el "ensayo general" antes de producción — el ambiente previo más parecido posible al real, donde se hacen las últimas validaciones.

En la práctica, sandbox, staging, testing y UAT son nombres que distintas empresas usan para ambientes intermedios con distintos niveles de estabilidad. No hay definición universal de cuál es cuál — lo que importa es el concepto: ambientes con niveles crecientes de realismo y exigencia entre tu máquina y producción.

> **Para el parcial, si te preguntan** sobre ambientes: no te van a pedir que distingas entre sandbox y staging como conceptos separados. Lo que importa es saber que existen ambientes intermedios, para qué sirven (probar en etapas antes de llegar al usuario real) y poder dar ejemplos de nombres típicos.

---

## Parte B: Respuestas del Checkpoint

Respuestas en formato examen: concisas, precisas, con terminología correcta.

---

**1. ¿Cuál es la diferencia entre un requerimiento funcional y uno no funcional? ¿Puede un no funcional convertirse en funcional?**

Un requerimiento funcional está directamente relacionado con la funcionalidad principal del producto — lo que el sistema hace para cumplir su propósito de negocio (ejemplo: que una app de zapatillas permita listar productos por color). Un requerimiento no funcional existe por fuera de esa funcionalidad: decisiones tecnológicas, de performance, de diseño visual (ejemplo: elegir React o Vue para el frontend). Sí, un no funcional puede convertirse en funcional cuando el cliente lo impone como condición obligatoria del proyecto.

---

**2. Nombrá los tres disparadores de trabajo en desarrollo de software y explicá brevemente cada uno.**

Los tres son: **Feature** (funcionalidad nueva con comportamiento deseado, asociada a requerimientos funcionales), **Bug** (error con comportamiento no deseado en el sistema) y **Deuda técnica** (mejoras pendientes al código existente, que se resuelven mediante refactors). Los tres generan trabajo y alimentan el backlog del proyecto.

---

**3. ¿Qué es un hotfix y por qué genera deuda técnica?**

Un hotfix es un arreglo rápido y provisorio para resolver un bug urgente, generalmente en producción. Genera deuda técnica porque la presión de tiempo no permite implementar la solución de fondo — se soluciona el problema inmediato pero queda pendiente la corrección definitiva.

---

**4. ¿Por qué el tiempo de estimación de un feature no es solo el tiempo de codeo?**

Porque una estimación realista incluye: el tiempo de programación, el tiempo de escribir y correr tests, el tiempo de disponibilizar en ambientes de prueba, el tiempo de QA y validaciones externas, el tiempo del proceso de deploy a producción, y un margen para imprevistos (vulnerabilidades, dependencias que rompen, aprobaciones pendientes). El codeo es solo una parte del esfuerzo total.

---

**5. Explicá "Make it work, make it right, make it fast" con un ejemplo.**

Son tres etapas del desarrollo: primero que funcione (make it work), después que esté bien hecho y sea mantenible (make it right), y finalmente que performe bien (make it fast). Ejemplo: hay que aplicar un impuesto nuevo a las compras para esta noche. Primero se implementa como sea para que funcione a tiempo (work). La semana siguiente se refactoriza el código para que sea extensible si vienen más impuestos (right). Después se optimiza para que el cálculo no demore la experiencia del usuario (fast). En la práctica, por presión de tiempo muchas veces solo se completa la primera etapa, generando deuda técnica.

---

**6. ¿Qué diferencia hay entre Cascada y Scrum? ¿Por qué se critica Cascada?**

Cascada es secuencial y rígida: cada fase (requerimientos, diseño, desarrollo, testing, deploy) se completa antes de iniciar la siguiente, con mucha documentación. Scrum es ágil e iterativa: trabaja en sprints cortos (2-3 semanas) con ceremonias definidas (planning, daily, retro) que permiten obtener feedback rápido del cliente. Se critica Cascada porque sus ciclos largos implican que si se descubre un error en un requerimiento temprano cuando ya se está en etapas avanzadas, el costo de volver atrás es muy alto. Además, el cliente no ve resultados hasta el final, lo que puede llevar a entregar un producto que no era lo que esperaba.

---

**7. ¿Qué es un tablero Kanban y qué columnas típicas tiene?**

Es un tablero visual que muestra en tiempo real el estado de las tareas de un proyecto. Cada tarea se representa como una tarjeta que se mueve entre columnas según su progreso. Las columnas típicas son **To Do** (por hacer), **Doing / In Progress** (en proceso) y **Done** (terminado), aunque pueden agregarse más según la necesidad del equipo (Waiting Review, Testing, etc.). Herramientas comunes: Jira, Trello.

---

**8. En versionado semántico, ¿qué significa cada número de X.Y.Z?**

X es la versión **MAJOR**: cambios disruptivos que pueden romper compatibilidad con versiones anteriores. Y es la versión **MINOR**: funcionalidad nueva que es retrocompatible. Z es el **PATCH**: correcciones de errores y fixes menores, sin funcionalidad nueva. Ejemplo: en la versión 12.0.5, el 12 es major, el 0 es minor y el 5 es patch. Cada release tiene asociado un changelog que describe los cambios incluidos.

---

**9. ¿Para qué sirven los ambientes intermedios entre desarrollo y producción?**

Sirven para probar la aplicación en etapas, con niveles crecientes de realismo, antes de exponerla al usuario final. Permiten detectar errores en entornos controlados donde el impacto es menor: primero se prueba internamente en un ambiente de desarrollo/sandbox (tolerante a errores), después en testing/staging (más estable, probado por QA y producto con datos de prueba), y finalmente se despliega a producción (el ambiente real). Esto minimiza el riesgo de que lleguen errores al usuario.

---

**10. ¿Cuál es la diferencia entre GitHub Flow y Git Flow? ¿Cuál recomiendan los profes para el TP y por qué?**

En **GitHub Flow** solo existen main y feature branches: cada tarea sale de main, se desarrolla en una branch, se abre un PR con code review, y se mergea directo a main. En **Git Flow** hay una branch intermedia (development) que acumula features terminadas antes de llevarlas a main. Los profes recomiendan GitHub Flow para el TP porque es más simple, más atómico para hacer rollbacks (si algo rompe, se saca solo esa feature) y suficiente para equipos chicos. Git Flow tiene sentido para equipos grandes que necesitan coordinar cuándo llevan múltiples features a producción.

---

**FIN DEL COMPLEMENTO — SEMANA 1 TEORÍA**
