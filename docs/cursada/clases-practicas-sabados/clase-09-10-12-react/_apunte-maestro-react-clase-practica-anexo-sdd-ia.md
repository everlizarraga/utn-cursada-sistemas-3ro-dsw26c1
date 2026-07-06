# 📎 ANEXO ADICIONAL — Clase 12

## Desarrollo con IA y Spec-Driven Development (SDD)

---

> ⚠️ **Esto es contenido ADICIONAL, no evaluable.**
> En la clase 12, después de la parte técnica de React (CSS-in-JS, Context y custom hooks — que va en el apunte maestro de práctica, parte 4), hubo un bloque "bonus": una demo y un debate sobre **desarrollo con inteligencia artificial** y una metodología llamada **Spec-Driven Development**. No es contenido de React ni entra en el parcial ni en el TP. Lo dejo documentado, como pediste, para no dejar nada al aire — es **contexto de industria** interesante y vale la pena tenerlo registrado.
>
> Buena parte de este anexo es **debate y opinión** (no hechos cerrados), y el panorama de herramientas de IA **cambia muy rápido**. Tomalo como una foto de "de qué se habló", no como verdad establecida.

---

## 1. El debate: cómo se usa la IA para programar

Antes de la demo, se abrió la pregunta de cómo cada uno usa (o no) la IA para programar. Aparecieron dos formas, que conviene distinguir porque tienen propósitos distintos:

- **La IA como herramienta de consulta.** Le preguntás algo, te da código o una explicación, lo leés, lo entendés, lo retocás. Vos seguís al volante. Es el modo recomendado **para aprender**: como cuando te sentás a estudiar un tema y te lo tenés que grabar en la cabeza, no le delegás eso a una máquina.
- **La IA como herramienta de producción** (modo "agente"). Herramientas que **tocan el código directamente** (Copilot, Claude Code, Codex, Open Code, etc.): les pasás los casos de uso, una idea de la arquitectura, ejemplos de proyectos anteriores, y te generan algo bastante avanzado solas. Es el modo más "industrial".

El consenso del debate fue matizado: la IA como **eficiencia** está buenísima, pero **delegar todo** tiene dos costos claros — **no aprendés**, y podés generar **código que no entendés**, así que cuando aparece un bug estás en problemas.

### La anécdota de la entrevista (vale la pena)

Uno contó que en una entrevista de trabajo le preguntaron sobre el uso de IA. La empresa la respetaba, pero exigía que **el desarrollo viniera acompañado de conocimiento**. El motivo, contado crudo: era una empresa que facturaba mucho; si a las 3 de la mañana de un domingo aparecía un bug que le hacía perder, digamos, 100 mil dólares, **tenías que saber resolverlo vos**. Si dependías de la IA y la IA no podía, la empresa perdía plata.

> 💡 **La moraleja honesta, y por qué te importa a vos:** todo este bloque, sin quererlo, **valida exactamente lo que estás haciendo**. Vos frenaste a aprender React de cero, entendiéndolo, en vez de delegarlo a una herramienta. La industria —según esta charla— premia justamente eso: entender el sistema, no solo producir código. El conocimiento es lo que te distingue de "apretar un botón".

---

## 2. Qué es Spec-Driven Development (SDD)

**Spec-Driven Development** (desarrollo guiado por especificaciones) es una metodología de desarrollo con IA que se viene hablando mucho. La idea central:

> El **código deja de ser la fuente de la verdad**. La fuente de la verdad pasan a ser las **especificaciones** (los requerimientos) que vos definís. No importa tanto *cómo* está implementado; importa *qué* tiene que hacer el sistema. La especificación se vuelve, entre comillas, "ejecutable": vos definís bien el requerimiento y la herramienta genera el código a partir de ahí.

La metodología viene a **poner orden** al "vibe coding" (tirarle a la IA lo primero que se te ocurre y ver qué sale). En vez de eso, primero escribís una especificación estructurada y a partir de ella se genera el código.

### El debate (a favor y en contra)

Como en clase, te dejo las dos puntas, porque ninguna es la "correcta":

**A favor:** te obliga a **conocer tu producto de manera integral**. Como ingeniero, tenés que tener la idea general del proyecto y el *por qué* de las cosas; SDD te empuja a especificar muy bien el producto y traducir requerimientos a algo técnico — que es trabajo interdisciplinario real (gente de producto, etc.). Pesa más el **conocimiento técnico** que tengas, aunque no escribas el código.

**En contra (el "ruido"):** al final del día, **lo que se ejecuta en la máquina es el código**, no la especificación. Y la especificación puede ser **ambigua** (algo a lo que la facultad te acostumbra: enunciados ambiguos que hay que resolver). Si el código no representa bien a la especificación, la spec **deja de ser "ejecutable"** y pasan a ser dos cosas separadas. Encima, muchas veces la especificación **también se termina escribiendo con IA** — el problema del huevo y la gallina.

---

## 3. Las herramientas: Spec Kit vs Open Spec

Se mencionaron dos herramientas que implementan SDD, y la diferencia clave entre ellas:

| | **Spec Kit** | **Open Spec** |
|---|---|---|
| Quién | De GitHub | De otra organización |
| Enfoque | **Greenfield** (campo verde): arrancás de cero, solo con especificaciones, construís 100% desde los requerimientos | **Brownfield** (campo marrón): proyectos que **ya tienen una base** |
| Peso | Delega mucho; mínima definición de lo no-funcional | Más liviano |

Como **MegaSuper ya existía**, en la demo se usó **Open Spec** (brownfield): los cambios eran más **no funcionales que funcionales** (no se agregaban features, se mejoraba lo que ya estaba — justamente, refactorizar el carrito a Context).

### El detalle importante de qué SON estas herramientas

> Al final, estas herramientas **no son más que una serie de comandos y archivos `.md`** que se cargan en la terminal, relativamente "curados" para un fin específico, en lugar de mandarle un prompt suelto a la IA. Le ponen estructura y orden al proceso. No es magia.

---

## 4. El workflow de la demo (propose → apply)

Para refactorizar el carrito de MegaSuper a Context, el flujo fue:

1. **`propose`** — armar el **plan de implementación**. Se le tira una "punta" general (ej: *"solucionar el prop drilling usando React Context"*) y la herramienta genera varios **artefactos**: la **propuesta** del cambio, el **diseño** (cómo lo va a implementar), la **spec** (qué tiene que hacer, funcional y no funcional) y una **lista de tareas**. Esas specs **se pueden tocar y cambiar** antes de implementar. (En la demo, además, se iteró pidiendo explícitamente *"que use un custom hook"*, y el plan se ajustó a usar `useCart`.)
2. **`apply`** — implementar. La herramienta agarra el plan ya definido y **genera el código**. Acá ya no hay que decirle mucho: ejecuta lo planeado.
3. **(archive)** — al terminar, se archiva el cambio.

La idea de fondo: **primero pensás y revisás el plan** (la parte importante), **después** se implementa. El humano revisa la spec y, al final, el código.

> Detalle que salió: estas herramientas suelen escribir las specs **en inglés** aunque vos prontees en español, porque rinden mejor y gastan menos *tokens* en inglés. Es un comentario de pasada, no algo central.

---

## 5. Skills y MCPs

Dos términos que aparecieron y que "están de moda":

**Skills.** Son **archivos de texto (`.md`) con instrucciones específicas** sobre cómo hacer algo, que la herramienta carga **dinámicamente** según la tarea. Ejemplo: una skill "para front" describe cómo querés que haga el frontend; cuando le pedís algo de front, la herramienta usa esa skill en vez de leer todo el proyecto y "irse por las ramas". Desmitificado: **no son más que un prompt guardado** que se carga cuando hace falta, en lugar de reescribirlo a mano cada vez. Hay bastante "humo" alrededor del término.

**MCPs (Model Context Protocol).** Son **servidores** (locales o remotos) a los que la herramienta se conecta para **recibir contexto**. Ejemplos mencionados: un MCP que conecta con **Figma** (para leer las plantillas de diseño), uno llamado **Context7** que da contexto de muchos frameworks y lenguajes (para que la IA no invente, porque ya sabe cómo se usan), y MCPs de librerías populares (por ejemplo Tailwind CSS) para que la herramienta sepa usarlas bien. La idea: darle a la IA **contexto confiable** para que no alucine.

---

## 6. Modelos, "effort" y modos (de pasada)

Color sobre cómo se manejan estas herramientas, mencionado al pasar:

- **Modelos:** suele haber uno **de uso general** (gasta menos del límite, sirve para la mayoría de tareas) y uno **más potente** (para tareas complejas o con más contexto). Cada herramienta tiene **límites de uso** (mensuales/semanales).
- **Effort (esfuerzo de razonamiento):** bajo / medio / alto. Más esfuerzo = tarda más y consume más, pero da mejores resultados. En la demo, se usó *high* para **generar el plan** (donde la precisión importa) y se bajó a *medium* para **implementar** (donde el pensamiento ya estaba hecho).
- **Modos:** existe un "auto mode" donde la herramienta avanza sin pedirte permiso a cada paso (pensado para ser seguro). Y se hacen **benchmarks** para comparar qué modelo/herramienta resuelve mejor cada tarea y a qué costo.

> La clase también tocó, como color, **novedades de modelos** que salían esa misma semana y dinámicas de mercado (precios, modelos abiertos, cuestiones geopolíticas). Es chatter de actualidad que envejece rápido; no tiene valor de estudio, así que no lo detallo.

---

## 7. El debate grande: ¿y el trabajo?

La parte más jugosa fue la discusión sobre el **futuro de la profesión**, disparada por la pregunta honesta de un compañero que todavía no trabaja en el rubro: *"¿va a haber trabajo o no?"*. Te dejo las ideas principales que circularon, porque son valiosas para tu cabeza (aunque, otra vez, son **opiniones**, no certezas — "estamos surfeando la ola", se dijo varias veces):

- **Tu rol va a cambiar; si no te adaptás, te come.** Y eso depende de vos, no de otro. El rubro de sistemas siempre exigió estar a la vanguardia (pasó con Angular→React, con un montón de tecnologías). "O te subís a la ola, o te bajan."
- **El rol muta:** de "picadores de código" a algo más cercano a **analista / arquitecto / code reviewer**: relevar bien, entender la necesidad del cliente, modelar casos de uso, decidir la arquitectura y saber **qué pedirle a la IA** — y revisar lo que produce. Justamente lo que la facultad enseña, más allá de picar código.
- **La contracara (cantidad, no solo calidad):** alguien señaló con honestidad que la IA ataca **el bastión donde había más trabajo** (la masa de gente que codeaba, bien paga). Reconvertirte a analista está bien, pero la **cantidad** de puestos de "analista" históricamente fue mucho menor que la de "el que codea". Es una pregunta abierta de verdad.
- **El muro del Junior:** lo más complicado es para los **juniors** — la IA "se comió" ese escalón de entrada, y a muchos les cuesta conseguir el primer laburo. (La discusión se cortó mientras se respondía esto.)
- **La mirada académica:** la carrera está teniendo **reuniones intercátedra** (Algoritmos, Paradigmas, Desarrollo de Software, Diseño de Sistemas, selectivas, Sistemas Operativos) para ver cómo incorporar IA de forma transversal. Todavía **no hay respuestas**, pero la conversación está pasando.
- **La carta fuerte que repitieron varios:** ustedes se reciben de **Ingenieros en Sistemas de Información**, no solo de desarrolladores. La carrera da una **visión amplia** (análisis, testing, seguridad, las habilidades "blandas" de las materias humanísticas, etc.). Esa **formación íntegra** es lo que distingue, justo cuando "el que solo desarrollaba" o "el que hace tareas operativas" queda más expuesto. Una docente con 30 años de experiencia lo resumió: muchas herramientas reemplazaron a otras a lo largo del tiempo, pero **el valor agregado humano** —entender, dar criterio, reconvertirse— es lo que no te reemplaza.

---

## 🧷 Cierre del anexo

Resumen honesto: este bloque **no entra en ningún lado evaluable**. Es contexto de hacia dónde va el desarrollo y una metodología (SDD) que el profe demostró en vivo para refactorizar el carrito. El código resultante de esa demo es el que viste en el repo de Context (el `CartProvider` + `useCart`), y está bien — pero recordá que se generó con IA y, como dijimos al revisar los repos, lo importante es que **vos entendés por qué funciona** (eso lo tenés del recorrido, Módulo 9).

Y quedate con el hilo que cruza todo el debate: en un mundo donde la IA produce código, **lo que te vuelve valioso es entender el sistema** — exactamente lo que estás construyendo al aprender React en serio en vez de delegarlo a ciegas.

---

**FIN DEL ANEXO ADICIONAL — CLASE 12 (NO EVALUABLE)**
