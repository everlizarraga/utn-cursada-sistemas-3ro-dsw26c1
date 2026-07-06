# Autoevaluación — Semana 1 Teoría (Martes 31/03)

## Desarrollo de Software — UTN FRBA — 1C 2026

---

## Parte 1: Comprensión Conceptual

---

**1. Verdadero o Falso (justificar las falsas):**

a) Un requerimiento no funcional nunca puede convertirse en funcional.

b) Un hotfix es la solución definitiva a un bug en producción.

c) La deuda técnica se genera exclusivamente por errores de programación.

d) En Scrum, el Scrum Master protege el alcance del sprint para que no se agreguen tareas a mitad de camino.

e) En versionado semántico, pasar de la versión 3.2.1 a la 4.0.0 implica un cambio disruptivo que puede romper compatibilidad.

f) En GitHub Flow, las feature branches salen de una branch intermedia llamada development.

g) El ambiente de sandbox usa datos y transacciones reales para simular producción con la mayor fidelidad posible.

h) Un tablero Kanban requiere sprints de duración fija para funcionar correctamente.

---

**2. Relacionar conceptos. Uní cada término de la columna A con su definición en la columna B:**

| Columna A | Columna B |
|---|---|
| 1. Backlog | A. Documento que describe qué cambió en cada versión |
| 2. Postmortem | B. Arreglo rápido y provisorio para un bug urgente |
| 3. Changelog | C. Todas las tareas pendientes de un proyecto |
| 4. Hotfix | D. Reunión al final del sprint para evaluar qué salió bien y qué mal |
| 5. Retrospectiva | E. Documento post-incidente que explica qué pasó, por qué, y cómo evitarlo |
| 6. UAT | F. Prueba donde el usuario final valida que lo desarrollado cumple sus expectativas |

---

**3. Pregunta de desarrollo corto:**

Un cliente te pide que desarrolles una funcionalidad nueva para su e-commerce: agregar un sistema de cupones de descuento. Listá al menos 3 tipos de trabajo distintos que podrían generarse a partir de este pedido a lo largo del tiempo, identificando si cada uno es un feature, un bug o deuda técnica. Justificá brevemente cada uno.

---

**4. Pregunta de desarrollo corto:**

¿Por qué los profes dicen que "todo se mide en plata y tiempo"? Explicá cómo estas dos variables impactan en al menos tres decisiones concretas del proceso de desarrollo.

---

## Parte 2: Aplicación Práctica

---

**5. Escenario:**

Trabajás en un equipo de 4 personas desarrollando una app de delivery de comida. Tu PO te dice el lunes a la mañana: "Para el viernes necesito que el usuario pueda pagar con Mercado Pago." Actualmente la app solo acepta pago en efectivo.

a) ¿Qué tipo de requerimiento es este? ¿Funcional o no funcional? Justificá.

b) Descomponé este feature en al menos 3 tickets atómicos que podrían aparecer en el backlog.

c) Si al hacer la estimación decís "me lleva 8 horas de codeo", ¿por qué la estimación real debería ser mayor? Mencioná al menos 3 factores adicionales.

d) Llega el viernes, la funcionalidad está en producción y un usuario reporta que al pagar con Mercado Pago le cobran dos veces. ¿Qué hacés primero: un hotfix o un refactor profundo? ¿Por qué?

---

**6. Escenario:**

Tu equipo usa Scrum con sprints de 2 semanas. Están en el día 3 del sprint y el PO llega diciendo: "Surgió algo urgente del directorio, necesito que agreguen esta funcionalidad nueva al sprint."

a) ¿Qué debería pasar según Scrum? ¿Quién interviene?

b) ¿En qué metodología sería más natural aceptar este cambio sin alterar la estructura de trabajo? ¿Por qué?

---

**7. Versionado:**

Tu aplicación está en la versión 2.4.7. Indicá cuál sería la nueva versión en cada caso y justificá:

a) Corregiste un bug que hacía que el botón "Enviar" no respondiera en algunos navegadores.

b) Agregaste una funcionalidad de filtro por categoría en el listado de productos, sin romper nada existente.

c) Rediseñaste completamente la API del backend, cambiando la estructura de los endpoints. Los clientes que consumen la API actual van a tener que modificar su código.

---

**8. Escenario de ambientes:**

Terminaste de desarrollar una feature, corriste los tests, abriste un PR y tu compañero lo aprobó. Describí el recorrido que sigue tu código desde ese momento hasta llegar a producción, mencionando al menos 2 ambientes intermedios y qué se valida en cada uno.

---

---

## Respuestas

---

**1. Verdadero o Falso:**

a) **FALSO.** Un requerimiento no funcional puede convertirse en funcional cuando el cliente lo impone como condición obligatoria. Ejemplo: el cliente exige que se use Java — es una decisión tecnológica (no funcional) que se vuelve un requisito del proyecto (funcional).

b) **FALSO.** Un hotfix es un arreglo rápido y provisorio para resolver la urgencia. La solución definitiva queda como deuda técnica para implementarse cuando haya tiempo.

c) **FALSO.** La deuda técnica se genera por múltiples razones: presión de tiempo, decisiones pragmáticas conscientes ("make it work" primero), hotfixes que quedan como permanentes, dependencias que se desactualizan, cambios de contexto del negocio. No es solo por errores de programación.

d) **VERDADERO.** Una de las funciones del Scrum Master es proteger el alcance del sprint: lo que se definió en la planning entra, lo nuevo va al backlog para el próximo sprint.

e) **VERDADERO.** Un cambio de versión major (el primer número) indica cambios disruptivos que pueden romper la compatibilidad con versiones anteriores.

f) **FALSO.** Eso es Git Flow. En GitHub Flow, las feature branches salen directamente de main y se mergean directo a main después del PR.

g) **FALSO.** Sandbox usa datos y transacciones de prueba, no reales. Es una réplica de producción pero sin consecuencias reales (no se cobra plata, no se afecta a usuarios).

h) **FALSO.** Kanban no tiene sprints fijos ni ceremonias obligatorias. Las tareas se toman a demanda del backlog y el foco está en el tablero visual con columnas de estado.

---

**2. Relacionar:**

1-C (Backlog = todas las tareas pendientes), 2-E (Postmortem = documento post-incidente), 3-A (Changelog = qué cambió en cada versión), 4-B (Hotfix = arreglo rápido), 5-D (Retrospectiva = evaluación al final del sprint), 6-F (UAT = prueba de aceptación del usuario).

---

**3. Desarrollo — Cupones de descuento:**

Ejemplo de respuesta:

- **Feature:** implementar la funcionalidad de cupones (que el usuario pueda ingresar un código y se le aplique un descuento al total de la compra). Es un comportamiento nuevo deseado.
- **Bug:** después de implementarlo, se detecta que al aplicar un cupón sobre un producto que ya tenía descuento, el precio final queda negativo. Es un comportamiento no deseado.
- **Deuda técnica:** la lógica de descuentos se implementó rápido con un if/else largo y hardcodeado para cumplir el deadline. Queda pendiente refactorear a una solución más extensible (por ejemplo, un patrón de estrategia) para que agregar nuevos tipos de descuento en el futuro sea más fácil.

---

**4. Desarrollo — Plata y tiempo:**

Todo se mide en plata y tiempo porque los recursos son finitos y el negocio necesita resultados. Tres impactos concretos:

1. **Estimaciones:** no se estima solo el codeo — se incluye testing, deploy, imprevistos, porque todo eso consume horas (que el negocio paga).
2. **Deuda técnica:** se genera cuando el negocio prioriza salir rápido (tiempo) sobre salir bien. La gente de producto no quiere invertir plata en refactors porque no agregan funcionalidad visible.
3. **Hotfixes vs soluciones de fondo:** un bug en producción se arregla primero con un hotfix rápido porque cada minuto de error le cuesta plata al negocio. La solución definitiva queda para después.

---

**5. Escenario delivery:**

a) **Funcional.** Impacta directamente en la funcionalidad principal del producto (cómo el usuario paga). No es una decisión tecnológica accesoria — es un comportamiento nuevo que el sistema tiene que soportar.

b) Tickets posibles: (1) Integrar la API de Mercado Pago en el backend (configurar credenciales, endpoint de pago). (2) Agregar la opción "Mercado Pago" en la pantalla de checkout del frontend. (3) Modificar el flujo de confirmación de pedido para manejar la respuesta de Mercado Pago (éxito, error, pendiente).

c) Factores adicionales: tiempo de testing (unitarios + integración con la API de Mercado Pago), tiempo de deploy y pruebas en sandbox/staging, posibles imprevistos con la integración de una API externa (documentación incompleta, errores de autenticación, tiempos de respuesta), validación del PO/QA en un ambiente de prueba antes de llegar a producción.

d) **Hotfix primero.** Hay un bug en producción donde se le está cobrando doble a usuarios reales — eso es urgente y tiene impacto directo en plata y confianza. Se hace un arreglo rápido (por ejemplo, desactivar temporalmente el pago con Mercado Pago o poner un control para evitar el doble cobro) y después, con más tiempo, se investiga la causa de fondo y se implementa la solución definitiva.

---

**6. Escenario Scrum vs Kanban:**

a) Según Scrum, el **Scrum Master** debería proteger el alcance del sprint. La tarea nueva no entra al sprint actual — va al backlog y se prioriza para el próximo sprint. Si es realmente urgente, se negocia sacar algo del sprint actual para hacer espacio.

b) En **Kanban** sería más natural, porque no hay sprints fijos ni alcance cerrado. Las tareas se toman a demanda del backlog, así que se puede priorizar la nueva tarea poniéndola arriba del backlog y tomarla cuando alguien quede libre (o interrumpiendo algo menos prioritario).

---

**7. Versionado:**

a) **2.4.8** — es un fix de bug sin funcionalidad nueva: se incrementa el PATCH.

b) **2.5.0** — es funcionalidad nueva retrocompatible: se incrementa el MINOR y se resetea el PATCH a 0.

c) **3.0.0** — es un cambio disruptivo que rompe compatibilidad: se incrementa el MAJOR y se resetean MINOR y PATCH a 0.

---

**8. Recorrido de código post-PR:**

Después del merge, el código se despliega primero a un ambiente de **desarrollo/sandbox**, donde el equipo verifica que funcione integrado con el resto del sistema en un entorno controlado con datos de prueba (si algo rompe, no pasa nada grave). Después pasa a **testing/staging**, un ambiente más estable y parecido a producción, donde QA y/o el PO prueban la funcionalidad con escenarios más realistas y validan que cumpla los criterios de aceptación. Una vez aprobado, se construye el release (versión empaquetada con su número) y se hace el deploy a **producción**, donde los usuarios finales interactúan con la nueva funcionalidad.

---

**FIN DE LA AUTOEVALUACIÓN — SEMANA 1 TEORÍA**
