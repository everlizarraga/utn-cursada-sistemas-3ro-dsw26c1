# 📚 SEMANA 2 — PARTE 1: GIT AVANZADO Y GITHUB

**Materia:** Desarrollo de Software — UTN FRBA  
**Clase:** Sábado 04/04/2026 (Práctica — asíncrona por Semana Santa)  
**Profes:** Valentín (Git/GitHub), Juanpi (Async)  
**Formato:** Clase grabada + espacio de consultas el sábado 9-10 AM

---

## 1. GIT vs GITHUB — LA DIFERENCIA QUE SIEMPRE PREGUNTAN

🔴 **Central para la materia**

Antes de entrar en las herramientas nuevas, la cátedra marcó la diferencia entre estas dos cosas que se usan juntas pero no son lo mismo.

**Git** es un sistema de control de versiones distribuido. Es la herramienta que instalás en tu máquina y que registra, gestiona y compara cambios en archivos (especialmente código). Te permite volver a versiones anteriores y trabajar en equipo sin perder información. Git funciona **localmente** — no necesita internet para hacer commits, ver historial o crear ramas.

**GitHub** es una plataforma en la nube que **usa Git por debajo**. Aloja repositorios Git de forma remota, permitiendo compartir proyectos y colaborar con otras personas. GitHub agrega herramientas que Git solo no tiene: issues, pull requests, protección de ramas, releases, y todo lo que vimos en esta clase.

La relación es simple: Git es el motor, GitHub es el auto completo con tablero, GPS y aire acondicionado.

**Para el parcial, si te preguntan:**  
Git es un sistema de control de versiones distribuido que funciona localmente. GitHub es una plataforma web que aloja repositorios Git y agrega herramientas de colaboración como issues, pull requests y protección de ramas. No son lo mismo: Git es la herramienta, GitHub es un servicio que la usa.

---

## 2. RAMAS (BRANCHES)

🔴 **Central para la materia**

Una rama es un **espacio de trabajo paralelo** cuyos commits están aislados de las demás ramas. Esto permite que varias personas (o vos mismo) trabajen en cosas diferentes sin pisarse.

### Comandos fundamentales

```bash
# Crear una rama nueva
git branch nombre-de-la-rama

# Moverte a una rama existente
git switch nombre-de-la-rama
git checkout nombre-de-la-rama        # alternativa clásica

# Crear rama Y moverte a ella en un solo paso
git switch -c nombre-de-la-rama
git checkout -b nombre-de-la-rama     # alternativa clásica
```

### ¿Cómo se ve en la práctica?

Valentín lo mostró con la herramienta [Visualizing Git](https://git-school.github.io/visualizing-git/) para que se vea gráficamente. El flujo fue:

```
1. Estoy en main, hago un commit ("Agrego descuentos")
2. Creo rama "carrito" → git branch carrito
3. Me muevo a carrito → git checkout carrito
4. Hago commits en carrito ("Comienzo implementación del carrito")
5. Vuelvo a main → git checkout master
6. Hago un commit en main ("Quick fix")
7. Ahora tengo DOS líneas paralelas: main avanzó y carrito avanzó por separado
```

Esto es lo clave: cada rama avanza de forma independiente. Los commits de una no afectan a la otra hasta que las fusionás.

### Rama nueva que no existe en remoto

Cuando creás una rama local y hacés `git push` por primera vez, Git te avisa que la rama no existe en el remoto. Te da el comando exacto:

```bash
git push --set-upstream origin nombre-de-la-rama
```

Después de la primera vez, `git push` a secas funciona normalmente para esa rama.

**Para el parcial, si te preguntan:**  
Una rama de Git es un espacio de trabajo paralelo cuyos commits están aislados de las demás ramas. Se usa para separar desarrollos y permitir el trabajo en equipo sin conflictos. Se crea con `git branch` y se cambia de rama con `git switch` o `git checkout`.

---

## 3. MERGE — FUSIONAR RAMAS

🔴 **Central para la materia**

Merge es el proceso de **fusionar los cambios de dos ramas**. Cuando terminás de trabajar en una rama y querés integrar esos cambios a main, necesitás un merge.

La cátedra mostró tres estrategias. En todos los casos, te parás en la rama **destino** (la que recibe los cambios) y mergeás la rama **origen** (la que tiene los cambios):

```bash
# Primero me muevo a la rama que va a RECIBIR los cambios
git checkout main

# Después mergeo la rama que TIENE los cambios
git merge nombre-de-la-rama
```

### 3.1 Merge clásico (`git merge`)

Crea un **nuevo commit de merge** que une las dos ramas. Mantiene todo el historial detallado de commits de ambas ramas. Visualmente se ve como dos líneas que convergen en un punto.

### 3.2 Merge Squash (`git merge --squash`)

Combina **todos los commits de la rama en uno solo** antes de fusionar. El resultado es un historial más limpio y lineal — en vez de ver 5 commits de la rama feature, ves uno solo que resume todo.

### 3.3 Rebase (`git rebase`)

Toma los commits de la rama actual y los **reaplica uno por uno** al final de la rama objetivo. El resultado es como si hubieras hecho esos commits directamente en main desde el principio. Historial completamente lineal.

### Comparación visual

```
ANTES del merge:
    main:    A ── B ── C
    feature:      └── D ── E

DESPUÉS de merge clásico:
    main:    A ── B ── C ────── F (commit de merge)
    feature:      └── D ── E ──┘

DESPUÉS de merge squash:
    main:    A ── B ── C ── DE (un solo commit con todo)

DESPUÉS de rebase:
    main:    A ── B ── C ── D' ── E' (commits replicados al final)
```

**Para el parcial, si te preguntan:**  
Existen tres estrategias de merge. El merge clásico crea un commit de merge manteniendo todo el historial. El merge con squash combina todos los commits de la rama en uno solo antes de fusionar, linealizando el historial. El rebase reaplica los commits de una rama al final de la otra, también linealizando el historial. En los tres casos hay que estar parado en la rama destino.

---

## 4. FLOWS — CÓMO ORGANIZAR EL TRABAJO EN EQUIPO

🔴 **Central para la materia** (les piden definir qué flow van a usar en el TP)

Un flow es una **convención de cómo organizar las ramas** en un proyecto para reducir conflictos y mantener orden. La cátedra presentó dos.

### 4.1 Git Flow (más complejo)

Propone **cinco tipos de ramas** con roles específicos:

| Rama | Propósito |
|---|---|
| **main** | Código productivo. Solo recibe merges de release o hotfix. Cada merge se versiona (v0.1, v0.2, v1.0). |
| **develop** | Rama de integración. Todas las features terminan acá. |
| **feature/** | Ramas para cada funcionalidad nueva. Salen de develop y vuelven a develop. |
| **release** | Preparación para producción: testing, code review. Sale de develop y va a main. |
| **hotfix** | Arreglos urgentes que no pueden esperar el ciclo normal. Salen de main y vuelven a main directamente. |

El flujo es: feature → develop → release → main. Los hotfix son el atajo para emergencias.

### 4.2 GitHub Flow (más simple — recomendado para el TP)

Solo tiene **dos tipos de ramas**:

| Rama | Propósito |
|---|---|
| **main** | Código que funciona. La versión productiva. |
| **change** | Cualquier cambio que quieras hacer. Una rama por cambio. |

El flujo es: creás una rama para tu cambio, trabajás, hacés **pull request** para integrar a main. Alguien lo revisa, lo aprueba, se mergea, se borra la rama.

**La cátedra recomienda GitHub Flow para el TP** por su simplicidad. Además, les piden que definan qué flow van a usar, así que hay que saber explicar ambos.

**Para el parcial, si te preguntan:**  
Git Flow usa cinco tipos de ramas (main, develop, feature, release, hotfix) con un proceso formal de integración. GitHub Flow es más simple: solo main y ramas de cambio, integradas mediante pull requests. GitHub Flow es más ágil y adecuado para equipos pequeños o proyectos con entregas frecuentes.

---

## 5. ISSUES — REGISTRAR NECESIDADES

🟡 **Importante pero secundario**

Un issue en GitHub es un recurso que **representa una necesidad**: un bug que arreglar, una feature que agregar, una tarea pendiente. No es código — es documentación de qué hay que hacer.

Valentín mostró el flujo completo en el repo `ejercicio-megasuper-2026`:

1. Ir a la pestaña **Issues** del repo
2. Crear un **New Issue** con título (ej: "Descuento por cantidad") y descripción
3. **Asignar** a una persona (Assignees) — quién se encarga de resolverlo
4. Opcionalmente: labels, proyectos, milestones

El issue queda abierto hasta que se resuelve. Se puede asociar a un pull request para que al mergear el PR, el issue se cierre automáticamente.

---

## 6. PULL REQUESTS — FORMALIZAR UN MERGE

🔴 **Central para la materia**

Un pull request (PR) es la **formalización de un merge**. En vez de mergear directamente desde la terminal, creás un PR en GitHub que permite revisar los cambios antes de integrarlos.

### Flujo completo que mostró Valentín

```
1. Tenés una rama con cambios listos (ej: clase2-04/03-git-alternativa1)
2. En GitHub → Pull Requests → New Pull Request
3. Elegís: base = main (destino) ← compare = tu-rama (origen)
4. Ponés título, descripción, asignados
5. En "Development" podés asociar un issue existente
6. Create Pull Request
```

### Qué podés hacer dentro de un PR

**Pestaña Conversation:** Comentarios generales. Cualquier persona del equipo puede opinar.

**Pestaña Commits:** Ver todos los commits que trae el PR.

**Pestaña Files Changed:** Ver el diff completo — qué líneas se agregaron (verde) y cuáles se borraron (rojo). Acá se pueden hacer:
- **Comentarios sobre un archivo** completo ("Reducí la lógica a una línea")
- **Comentarios sobre una línea específica** (click en el número de línea)
- **Start a Review** para agrupar varios comentarios

**Si no hay conflictos:** Aparece el botón verde "Merge pull request" → Confirm merge → Done. El PR queda en estado **Merged** (violeta).

**Si hay conflictos:** Aparece un aviso de que no se puede mergear automáticamente. Hay que resolver los conflictos primero (se explica en la siguiente sección).

### Asociar un PR a un Issue

En la sección **Development** del PR, podés buscar y linkear un issue. Cuando el PR se mergea, el issue se cierra automáticamente. Esto mantiene la trazabilidad: "este PR resolvió esta necesidad".

### Después del merge

Una vez mergeado, la rama ya no es necesaria. GitHub ofrece un botón "Delete branch" para limpiar. La rama se elimina del remoto pero los commits ya están en main.

---

## 7. RESOLUCIÓN DE CONFLICTOS

🔴 **Central para la materia**

Los conflictos ocurren cuando **dos ramas modificaron el mismo archivo en las mismas líneas**. Git no sabe cuál versión es la correcta, así que te pide que lo resuelvas manualmente.

### ¿Cuándo pasa?

Valentín lo simuló así:
1. Mergeó una primera rama a main (PR sin conflicto, botón verde directo)
2. Creó una segunda rama con una **implementación diferente** del mismo código
3. Al intentar mergear la segunda rama a main → **conflicto**, porque main ya tiene una versión del código que la segunda rama también modificó

### Dos formas de resolverlo

**Opción A — Desde GitHub (web editor):**  
GitHub te muestra el archivo con los marcadores de conflicto. Podés editar directamente, borrar la versión que no querés y marcar como resuelto. Valentín dijo que **no lo recomienda** para cambios grandes porque la interfaz es incómoda.

**Opción B — Desde VS Code (recomendado):**

```bash
# 1. Moverte a main y actualizar
git checkout main
git pull

# 2. Intentar el merge (va a fallar con conflicto)
git merge nombre-de-la-rama-con-conflicto
# → CONFLICT: Auto-merging domain.js failed

# 3. Abrir el archivo en VS Code
# VS Code muestra los dos bloques: "Current Change" (main) vs "Incoming Change" (tu rama)
# Opciones: Accept Current | Accept Incoming | Accept Both | Compare Changes

# 4. Elegir qué conservar, guardar el archivo

# 5. Completar el merge
# VS Code → Source Control → Continue → commit del merge

# 6. Push
git push
```

VS Code marca los conflictos con colores: verde para la versión actual (main) y azul para la versión entrante (la rama que estás mergeando). Podés elegir una, la otra, ambas, o editar manualmente.

**Para el parcial, si te preguntan:**  
Los conflictos de merge ocurren cuando dos ramas modificaron las mismas líneas del mismo archivo. Se resuelven eligiendo qué versión conservar (la actual, la entrante, o una combinación). Se pueden resolver desde el editor web de GitHub o desde un editor local como VS Code, que ofrece una interfaz más cómoda para cambios complejos.

---

## 8. PROTECCIÓN DE RAMAS

🟢 **Mencionado de pasada**

En Settings → Rules del repositorio, se pueden agregar reglas de protección a las ramas. Valentín mencionó algunas:

- **Require a pull request before merging:** Obliga a que todo cambio a main pase por PR. No se pueden pushear commits directamente.
- **Require code scanning results:** Obliga a pasar escaneo de código antes de mergear.
- **Require merge queue:** Los merges tienen que pasar por una cola.
- **Block force pushes:** Impide sobrescribir historial.
- **Restrict deletions:** Impide borrar la rama protegida.

En el ámbito laboral se usa mucho para proteger main: nadie puede pushear directo, todo pasa por PR con revisión de código.

---

## 9. VERSIONADO SEMÁNTICO (SEMVER)

🔴 **Central para la materia**

El versionado semántico es un sistema de reglas para numerar las versiones de un componente de software. Usa el formato **MAJOR.MINOR.PATCH**.

### Los tres números

| Número | Qué indica un incremento | Ejemplo |
|---|---|---|
| **MAJOR** | Cambios **incompatibles** con versiones anteriores. El código del cliente que usaba la versión anterior **puede romperse**. | 1.2.1 → **2**.0.0 |
| **MINOR** | Nuevas funcionalidades **retrocompatibles**. El código del cliente sigue funcionando sin cambios. | 1.2.1 → 1.**3**.0 |
| **PATCH** | Fixes retrocompatibles. Correcciones de bugs que no agregan funcionalidad nueva. Se resetea a 0 con cada cambio de MINOR. | 1.2.1 → 1.2.**2** |

### Reglas importantes

- Se empieza con **0.x.x** durante desarrollo interno (la API todavía no es estable).
- Se pasa a **1.x.x** cuando se define la API pública (primera versión estable).
- Un upgrade de 1.2.1 a 1.3.0 es seguro ✅ (retrocompatible).
- Un upgrade de 1.2.1 a 2.0.0 es riesgoso ❌ (puede romper código existente).

### Versiones pre-release y build

La especificación completa permite sufijos adicionales:

```
<version core> ::= MAJOR.MINOR.PATCH
Opcionalmente:
  - Pre-release: 1.0.0-alpha, 1.0.0-beta (versiones de prueba, no estables)
  - Build: 1.0.0+build123 (información adicional de compilación)
```

### ¿Para qué sirve?

Busca resolver el problema del **version locking**: cuando un cliente que usa tu biblioteca no sabe si puede actualizar a una versión nueva sin romper su código. Con semver, el número le dice exactamente qué tipo de cambios esperar.

**Para el parcial, si te preguntan:**  
El versionado semántico usa el formato MAJOR.MINOR.PATCH. Un incremento en MAJOR indica cambios incompatibles con la API anterior. Un incremento en MINOR indica nuevas funcionalidades retrocompatibles. Un incremento en PATCH indica fixes retrocompatibles. Su propósito es comunicar claramente el impacto de cada actualización y evitar el version locking.

---

## 10. TAGS Y RELEASES EN GITHUB

🟡 **Importante pero secundario**

### Tags

Un tag es un **marcador que apunta a un commit específico** para señalar un punto importante en el historial. Es como poner un banderita en un commit y decir "esta versión es especial".

### Releases

Una release es la **formalización de un cambio de versión** en GitHub. Para crear una:

1. Ir a la sección **Releases** del repo → Create a new release
2. Seleccionar o crear un **tag** (ej: v0.1.0)
3. Elegir la rama target (generalmente main)
4. Poner título (ej: "Agregado de Descuentos por cantidad")
5. Describir los cambios
6. Publish release

La release queda visible en el repo con el tag asociado. Útil para orden, documentación, y en algunos casos para plataformas de deploy que se basan en tags para desplegar nuevas versiones.

---

## 11. CHANGELOG

🟡 **Importante pero secundario**

Un changelog es un archivo (generalmente `CHANGELOG.md`) que documenta **cronológicamente los cambios notables** de cada versión del software. Se escribe en Markdown.

### Categorías estándar de cambios

| Categoría | Qué describe |
|---|---|
| **Added** | Funcionalidades nuevas |
| **Fixed** | Bugs corregidos |
| **Changed** | Cambios en funcionalidad existente |
| **Deprecated** | Features que van a ser removidas en el futuro |
| **Removed** | Features eliminadas |
| **Security** | Correcciones de seguridad |

### Formato estándar (keepachangelog.com)

```markdown
# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added
- v1.1 Brazilian Portuguese translation.
- v1.1 German Translation
- v1.1 Spanish translation.
```

El profe mencionó que el formato Markdown se usa mucho para documentar código y que herramientas modernas de IA (skills, specs) también lo usan.

---

## 12. FLUJO COMPLETO — RESUMEN DE LA DEMO

Para que quede claro cómo encaja todo junto, este fue el flujo que Valentín demostró paso a paso:

```
1. ISSUE: Crear issue "Descuento por cantidad" (documenta la necesidad)
         ↓
2. RAMA: Crear rama feature desde main (aislar el trabajo)
         ↓
3. DESARROLLO: Implementar el código, hacer commits en la rama
         ↓
4. PUSH: Subir la rama al remoto (git push --set-upstream origin rama)
         ↓
5. PULL REQUEST: Crear PR en GitHub (base: main ← compare: tu-rama)
   - Asociar al issue
   - Asignar reviewers
   - Agregar comentarios sobre el código
         ↓
6. REVIEW: Revisión de código (comentarios por archivo, por línea)
         ↓
7. MERGE: Si no hay conflictos → Merge pull request directo
          Si hay conflictos → Resolver (GitHub web o VS Code local)
         ↓
8. CLEANUP: Borrar la rama (ya no se necesita)
         ↓
9. RELEASE: Opcionalmente, crear tag + release con versionado semántico
         ↓
10. CHANGELOG: Documentar los cambios en CHANGELOG.md
```

Este flujo es lo que GitHub Flow propone y lo que la cátedra recomienda para el TP.

---

## CHECKPOINT — SEMANA 2 PARTE 1

Respondé sin mirar el material. Si no podés responder alguna con confianza, volvé a esa sección.

1. ¿Cuál es la diferencia entre Git y GitHub?
2. ¿Qué es una rama y para qué sirve?
3. ¿Cuáles son las tres estrategias de merge y en qué se diferencia cada una?
4. ¿Qué diferencia hay entre Git Flow y GitHub Flow? ¿Cuál recomienda la cátedra para el TP?
5. ¿Qué es un pull request y por qué es mejor que hacer merge directo?
6. ¿Cómo se resuelve un conflicto de merge? ¿Qué dos formas se mostraron en clase?
7. ¿Qué significan los tres números del versionado semántico (MAJOR.MINOR.PATCH)?
8. Si una biblioteca pasa de versión 1.4.2 a 2.0.0, ¿qué implica para el código que la usa?
9. ¿Qué es un issue y cómo se relaciona con un pull request?
10. ¿Para qué sirve un changelog?

---

**FIN DE PARTE 1**
