# Apunte Maestro — Semana 6 Práctica, Parte 1

## Testing: Jest, mocking, Supertest y Postman

> **Semana 6 — Sábado 02/05 — Asueto docente — Material asincrónico — Profe: Valentín**
>
> **Sobre esta parte:** Primera de dos partes del apunte de la semana. Acá cubrimos todo el bloque de testing: filosofía, herramientas (Jest), tests unitarios sobre el dominio, mocking funcional y en objetos, tests de integración con Supertest, el patrón de inyección de dependencias que hace testeable a una app en capas, y la alternativa de testing con Postman. La Parte 2 cubre ESLint (linting) y la documentación con OpenAPI/Swagger.
>
> **Sobre el formato de la clase:** Esta semana no hubo clase presencial por asueto docente. Valentín grabó una clase asincrónica y la dejó por Discord junto con la presentación, el repo `ejercicio-megasuper-2026-clase6-testing` y las docs oficiales de Jest, Supertest y ESLint. El apunte integra todo eso en un solo hilo.
>
> **Sobre lo que asumo:** Que dominás la arquitectura por capas de la semana 4 (Controller → Service → Repository → Domain), el manejo de errores como middleware de la semana 5 (`AppError`, `errorHandler`, `next(err)`), y los conceptos teóricos de testing del martes 21/04 (qué es testing, pirámide básica, BDD, TDD, mocking conceptual). No los voy a re-explicar acá; los retomamos donde haga falta para que el contenido nuevo se ancle bien.

---

## Info operativa

- **Formato de la clase:** asincrónica. Video grabado + presentación + repo + links a docs oficiales (Jest, Supertest, ESLint, Postman).
- **Discord:** canal `#consultas` activo para dudas.
- **Repo de referencia:** `ejercicio-megasuper-2026-clase6-testing` (rama `clase6-testing` del repo del MegaSuper de la cátedra).
- **Dependencias nuevas instaladas en el repo:** `jest`, `supertest`, `eslint` (devDependencies), `swagger-ui-express` (dependencia).
- **Para el TP2 (entrega 26/05, semana 9):** lo de esta clase **pega de lleno**. La consigna pide explícitamente *"Implementación de los Test Unitarios de la capa de servicios y de la capa de dominio"* y *"Documentación de la API REST"* con Swagger. O sea, todo lo que se ve hoy es input directo del TP2.
- **Para el TP1 (ya entregado el 28/04):** se pidieron al menos 2 tests unitarios. Si tu equipo cumplió, ya viste algo de Jest. Si no, esto te recupera todo desde 0.
- **Próxima clase (sábado 09/05, semana 7):** Persistencia con MongoDB y Mongoose (ODM). Tema enorme; conectar bien testing antes ayuda porque persistencia + tests se complica si no tenés el patrón claro.

---

## 0. Por qué testing — el "para qué" que cambia la perspectiva

Esta es la parte que rara vez te explican bien y que cambia cómo te relacionás con los tests para siempre. Vale 90 segundos de tu atención.

Cuando recién aprendés a programar, tenés una sospecha implícita: *"si yo acabo de escribir este código y funciona cuando lo pruebo a mano, ¿para qué pierdo tiempo escribiendo tests?"*. Es una intuición razonable y, en parte, correcta: los tests **no resuelven el problema de hoy**. El código ya funciona, eso ya lo sabés.

Lo que los tests resuelven es el problema de **mañana**: cuando dentro de tres semanas el cliente te pida una funcionalidad nueva que requiere tocar 15 archivos, vos vas a tener que hacer cambios sobre código que ya andaba. Y cada cambio sobre código que andaba es una oportunidad de romper algo accidentalmente — un caso de uso que vos ya ni recordás que existía, una validación que pusiste hace dos meses, un edge case que cubriste pensando en otro problema.

Los tests son **una red de seguridad para el futuro vos**. Cuando hacés un cambio y corrés `npm test`, en 5 segundos sabés si rompiste algo o no. Sin tests, esa misma verificación te lleva 40 minutos de probar a mano cada caso de uso, o directamente la subís a producción y te enterás del error cuando un usuario te lo reporta.

Esta es la mentalidad con la que vas a vivir testing el resto de tu carrera: **no escribís tests para validar lo que ya hiciste; escribís tests para protegerte de lo que vas a hacer**.

Con eso en la cabeza, ahora sí: definamos formalmente qué busca el testing.

### 0.1 🔴 Qué busca el testing

El testing como disciplina apunta a **cinco objetivos simultáneos**:

1. **Encontrar fallas** en el producto. Es la razón de existir.
2. **Ser rápido y barato**. Un test que tarda 10 minutos en correr no se va a correr nunca; uno que tarda 2 segundos se corre 50 veces por día.
3. **Encontrar la **mayor cantidad de fallas** posible**. Cobertura amplia.
4. **No detectar fallas que no lo son** (falsos positivos). Un test que falla "porque sí" se convierte en ruido y se ignora.
5. **Priorizar las fallas más importantes**. No todo bug pesa igual — un bug en el cálculo de precios es crítico; un bug que afecta la apariencia de un mensaje de error, menos.

Estos cinco puntos juntos definen un test *eficiente*. No es solo "que ande": es que sea barato, certero, amplio y enfocado en lo que importa.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué busca el testing? Definilo.*
> El testing busca encontrar fallas en el producto de manera eficiente: rápido, barato, en gran cantidad, sin falsos positivos, y priorizando las fallas más importantes. Su valor real no está en validar el código actual, sino en proteger los cambios futuros.

---

## 1. 🔴 La pirámide de tests, revisitada

Esto ya lo viste en teoría del martes 21/04 (la base ancha de unitarios, el medio de integración, la punta de E2E). Acá la cátedra te la presenta otra vez pero con **dos ejes de lectura** que te conviene incorporar porque aportan información operativa, no solo conceptual.

```
                    ▲ Lentos      ▲
                    │             │
              ┌─────┴─────┐       │
              │           │       │
              │    E2E    │   Homologación
              │           │       │
              ├───────────┤       │
              │           │       │
              │Integración│  Integración
              │           │       │
              ├───────────┤       │
              │           │       │
              │           │       │
              │ Unitarios │  Desarrollo
              │           │       │
              └───────────┘       │
                                  │
        ◄─── Aislamiento ───      ▼ Rápidos
            (más arriba: menos aislado)
```

Los dos ejes son:

- **Aislamiento (eje izquierdo):** los tests unitarios son **muy aislados** — prueban una clase o función en soledad, mockeando todo lo demás. Los de integración prueban **varios componentes juntos**, mockeando solo lo que no podés controlar (como la base de datos). Los E2E **no aíslan nada**: prueban la aplicación completa como la ve el usuario.

- **Ejecución (eje derecho):** los unitarios corren en el ambiente de **desarrollo** (tu compu, mientras programás). Los de integración pueden correr en desarrollo o en un ambiente dedicado de **integración** (típicamente un CI/CD). Los E2E corren en **homologación**, un ambiente lo más parecido posible a producción, donde ya hay frontend, backend y base real conectados.

La forma piramidal (muchos unitarios, menos integración, pocos E2E) tiene una razón económica clara: los unitarios son baratos de escribir y baratos de correr, así que conviene tener muchos. Los E2E son caros de escribir (requieren setup de ambiente completo) y caros de correr (tardan minutos), así que conviene tener pocos pero estratégicos.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué dos dimensiones diferencian los tres tipos de tests de la pirámide?*
> **Aislamiento** (los unitarios son aislados, los E2E no lo son) y **velocidad de ejecución / ambiente** (los unitarios corren en desarrollo, los E2E en homologación). La pirámide es ancha en la base porque los tests unitarios son baratos y rápidos, y angosta en la punta porque los E2E son caros y lentos — esa proporción optimiza el costo de mantener la suite.

### 1.1 🟡 Qué tipos cubrimos en esta clase

- **Unitarios (base de la pirámide):** vamos a testear las clases del dominio (`Producto`, `Descuento`) en aislamiento. Sin servidor levantado, sin Express, sin HTTP.
- **Integración (medio):** vamos a testear el backend completo (controller + service + rutas + middlewares) con el repository **mockeado**. La base de datos queda fuera del test.
- **E2E (punta):** **no se cubren en esta clase**. Quedan para más adelante cuando exista el frontend.

---

## 2. 🔴 Jest: setup técnico

Jest es **el framework de testing que vamos a usar todo el cuatrimestre**. Lo eligió la cátedra y el TP2 lo pide explícitamente. Es el estándar de facto en el mundo JS/Node.

### 2.1 Instalación

Una sola línea, como devDependency (porque no se necesita en producción):

```bash
npm install --save-dev jest
```

Eso te agrega `jest` al `package.json` bajo `devDependencies` y baja la biblioteca a `node_modules`.

### 2.2 Configuración para ESM (módulos modernos)

El MegaSuper usa **ECMAScript Modules** (los `import`/`export` modernos, no los viejos `require`). Esto se ve en el `package.json` por la línea `"type": "module"`.

Jest todavía considera ESM como "experimental", así que para correr tests con ESM necesitás un script especial. Este es el que va en `package.json` del repo:

```json
{
  "scripts": {
    "start": "node ./server/server.js",
    "test": "node --experimental-vm-modules node_modules/jest/bin/jest.js",
    "test:watch": "node --experimental-vm-modules node_modules/jest/bin/jest.js --watch",
    "lint": "eslint ."
  }
}
```

Tres scripts relevantes:

- **`npm test`** corre **todos los tests** del proyecto una vez y termina. Es el que vas a usar para verificar antes de un commit, o el que va a correr el CI en GitHub.
- **`npm run test:watch`** corre los tests en modo "watch": cada vez que guardás un archivo, vuelve a correr los tests que pudieron verse afectados. Es el modo que usás mientras estás escribiendo tests activamente.
- **`npm run lint`** corre ESLint. Lo vemos en la Parte 2.

> **🟡 Detalle: `--experimental-vm-modules`**
> Esa flag de Node activa el soporte experimental para ESM dentro de las máquinas virtuales internas de Jest. Sin ella, Jest no entiende los `import`/`export` y los tests rompen apenas arranca. Si en algún momento Jest oficializa el soporte ESM (probable, dentro de algunas versiones), esta flag desaparece. Por ahora, va.

> **🟢 Dos formas equivalentes de escribir el script `test`**
> Las slides oficiales de la cátedra muestran una forma más corta del mismo script usando `NODE_OPTIONS`:
>
> ```json
> "test": "NODE_OPTIONS=--experimental-vm-modules jest"
> ```
>
> Y el repo del MegaSuper usa la forma larga, invocando el binario directamente:
>
> ```json
> "test": "node --experimental-vm-modules node_modules/jest/bin/jest.js"
> ```
>
> **Son funcionalmente equivalentes** — ambas dicen "ejecutá Jest con la flag de ESM activada". La forma corta es más limpia (recomendada en muchos tutoriales y en la doc oficial de Jest); la forma larga del repo es más explícita (ves exactamente qué binario se llama y con qué flags). Usá la que prefieras, pero **mantené consistencia** dentro del proyecto. Si copiás scripts de las slides y otros del repo, asegurate de no mezclar formatos en el mismo `package.json`.

### 2.3 Configuración del entorno de Jest

Otra cosa que está en el `package.json` y que es importante saber por qué está:

```json
{
  "jest": {
    "testEnvironment": "node"
  }
}
```

Por default, Jest asume que estás testeando código que corre **en un navegador** (con `window`, `document`, etc.). Eso es porque Jest se usa muchísimo para React. Como nosotros testeamos un **backend** en Node, le decimos explícitamente `testEnvironment: "node"`. Sin esto, Jest te puede tirar errores raros sobre objetos del browser que no existen.

> **🎯 Para el parcial, si te preguntan:**
> *¿Por qué se configura `testEnvironment: "node"` en Jest?*
> Porque por defecto Jest asume un entorno de navegador (pensado para frontend con DOM). Como estamos testeando un backend en Node, le indicamos explícitamente que el entorno es Node — sin esto, podrían fallar referencias a objetos del browser que no existen del lado del servidor.

### 2.4 Convención de nombres de archivos de test

Jest descubre los tests **automáticamente** buscando archivos con ciertas extensiones. La convención que adopta la cátedra es:

```
nombre-del-test.test.js
```

El `.test.` en el medio es **lo que hace que Jest lo levante**. Si pusieras `Producto-tests.js` o `Producto.spec.js` (otra convención común), Jest no los detectaría con la configuración por defecto del repo.

Estructura de carpetas que adopta el MegaSuper:

```
tests/
├── unitarios/
│   ├── Descuento.test.js
│   └── Producto.test.js
└── integracion/
    ├── productos.test.js
    └── utils/
        └── buildApp.js     ← helper, no es un test
```

Separar `unitarios/` de `integracion/` es **convención del proyecto**, no de Jest. Jest los corre a todos juntos cuando hacés `npm test`, sin importar la carpeta. La separación es por organización mental: vos sabés qué tipo de test es por la carpeta donde está.

---

## 3. 🔴 Anatomía de un test unitario: el patrón AAA (Arrange-Act-Assert)

Antes de tirarnos al código, hay un patrón que tenés que tener internalizado porque **todo test bien escrito lo sigue**. Se llama **Triple A**, o **AAA**, o **Arrange-Act-Assert**. La cátedra lo llama "Condición - Ejecución - Resultado obtenido" — son sinónimos.

### 3.1 Las tres secciones

Todo test se divide mentalmente en tres bloques, en este orden:

1. **Arrange (Condición):** preparás el escenario. Instancias objetos, configurás mocks, definís variables que vas a necesitar. Acá **no probás nada todavía** — solo armás las piezas.
2. **Act (Ejecución):** ejecutás lo que querés probar. Llamás al método, hacés el request HTTP, invocás la función. Suele ser **una sola línea**.
3. **Assert (Resultado obtenido):** verificás que el resultado sea el esperado, usando `expect(...)`. Acá es donde el test "decide" si pasó o falló.

```js
test("nombre descriptivo de lo que prueba", () => {
    // ARRANGE — preparo el escenario
    const descuento = new DescuentoPorcentual(20)
    const producto = new Producto("Coca-Cola", 100, 2, "Bebidas")

    // ACT — ejecuto lo que quiero probar
    const valorDescontado = descuento.valorDescontado(producto)

    // ASSERT — verifico el resultado
    expect(valorDescontado).toBe(40)
})
```

### 3.2 Por qué importa el patrón

No es un detalle estético. Tiene tres beneficios concretos:

1. **Legibilidad.** Cualquiera que lea el test en 3 meses va a entender qué hace en 5 segundos. Sin el patrón, los tests se mezclan con código de preparación y assertions intercaladas y se vuelven ilegibles.
2. **Debuggeo.** Si un test falla, sabés exactamente dónde mirar: si el problema es de setup vas al Arrange, si es de lógica al Act, si es de expectativa al Assert.
3. **Te obliga a pensar en orden.** Forzar este patrón te empuja a saber **qué estás probando** antes de empezar a escribir. Si no sabés qué va en el Act, es porque no tenés claro el caso de prueba.

> **🟡 No siempre hay las tres secciones explícitamente**
> Hay tests donde el Act está "fusionado" con el Assert (por ejemplo, cuando lo que probás es que una función *lance una excepción* — ahí el `expect(() => fn()).toThrow(...)` mete Act y Assert en una sola línea). Eso está bien y no rompe el patrón; lo importante es que la **intención** de las tres secciones esté presente.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué es el patrón AAA en testing?*
> Es la estructura estándar de un test, dividida en tres secciones: **Arrange** (preparar el escenario instanciando objetos y mocks necesarios), **Act** (ejecutar la función o método bajo prueba), y **Assert** (verificar con `expect` que el resultado coincida con el esperado). Mejora la legibilidad, facilita el debugging y obliga a definir el caso de prueba con claridad.

---

## 4. 🔴 Las aserciones de Jest

`expect(...)` es la función central de Jest. Recibe el valor que querés evaluar, y le encadenás un "matcher" (un método) que define qué esperás de ese valor. Si la expectativa se cumple, el test sigue. Si no, el test falla en esa línea y Jest te muestra qué esperaba vs qué recibió.

Estos son los matchers que vas a usar el 90% del tiempo. Los agrupo por categoría:

### 4.1 Igualdad

- **`toBe(valor)`** — compara por **igualdad exacta** (`===`). Sirve para primitivos: números, strings, booleanos, null, undefined.
  ```js
  expect(2 + 2).toBe(4)
  expect(producto.nombre).toBe("Coca-Cola")
  ```

- **`toEqual(valor)`** — compara por **equivalencia estructural**. Sirve para objetos y arrays: recorre las propiedades y verifica que coincidan.
  ```js
  expect(producto.descuentos).toEqual([])
  expect(response.body).toEqual({ status: "success", data: [...] })
  ```

> **🟡 ¿Por qué dos matchers para "igualdad"?**
> En JS, `{a: 1} === {a: 1}` da `false` porque son **dos objetos distintos** aunque tengan el mismo contenido. `toBe` usa esa comparación estricta. `toEqual` hace una comparación **profunda** que recorre las propiedades. Usá `toBe` para primitivos y `toEqual` para objetos/arrays.

### 4.2 Valores nulos / indefinidos

- **`toBeNull()`** — verifica que sea exactamente `null`.
- **`toBeUndefined()`** — verifica que sea exactamente `undefined`.
- **`toBeDefined()`** — verifica que **no** sea `undefined` (cualquier otro valor pasa, incluido `null`).

### 4.3 Booleanos (verdadero / falso)

- **`toBeTruthy()`** — pasa si el valor es "truthy" (cualquier cosa que no sea `false`, `0`, `""`, `null`, `undefined`, `NaN`).
- **`toBeFalsy()`** — pasa si el valor es "falsy" (los que listé arriba).

```js
expect(producto.eliminado).toBe(false)     // estricto: tiene que ser false
expect(producto.eliminado).toBeFalsy()     // permisivo: cualquier valor falsy
```

### 4.4 Comparaciones numéricas

- **`toBeGreaterThan(n)`** — mayor estricto: `valor > n`.
- **`toBeGreaterThanOrEqual(n)`** — mayor o igual: `valor >= n`.
- **`toBeLessThan(n)`** — menor estricto: `valor < n`.
- **`toBeLessThanOrEqual(n)`** — menor o igual: `valor <= n`.
- **`toBeCloseTo(n)`** — comparación de números con decimales, tolerando pequeñas imprecisiones (porque `0.1 + 0.2 !== 0.3` en JS — es `0.30000000000000004`).

```js
expect(producto.precioFinal()).toBeGreaterThan(0)
expect(impuesto).toBeCloseTo(15.25, 2)  // 2 decimales de precisión
```

### 4.5 Colecciones

- **`toHaveLength(n)`** — el array/string tiene `n` elementos.
- **`toContain(valor)`** — el array contiene `valor`.

```js
expect(producto.descuentos).toHaveLength(1)
expect(categorias).toContain("Bebidas")
```

### 4.6 Excepciones

- **`toThrow(ErrorClase)`** o **`toThrow("mensaje")`** — verifica que la función pase como argumento **lance una excepción**. La parte importante: lo que pasás a `expect` tiene que ser **una función**, no la ejecución directa (más sobre esto en la sección 5).

```js
expect(() => new Producto("", 100, 1, "Bebidas"))
    .toThrow(UnprocessableEntityError)
```

### 4.7 Para mocks (lo vemos en detalle en la sección 8)

- **`toHaveBeenCalled()`** — la función mock fue llamada al menos una vez.
- **`toHaveBeenCalledWith(arg1, arg2, ...)`** — fue llamada con esos argumentos exactos.
- **`toHaveBeenCalledTimes(n)`** — fue llamada exactamente `n` veces.
- **`not.toHaveBeenCalled()`** — el `.not.` invierte cualquier matcher. Acá: la función **no** fue llamada.

```js
expect(productoRepository.guardar).toHaveBeenCalledWith(producto)
expect(productoRepository.guardar).not.toHaveBeenCalled()
```

> **🟢 Hay muchas más.** La doc de Jest tiene varias decenas. Estas son las que vas a usar el 95% del tiempo. Cuando necesites una más exótica (matchear contra una regex, comparar fechas con tolerancia, etc.), buscás en `jestjs.io/docs/expect`.

---

## 5. 🔴 Detalle crítico de `toThrow`: el wrap en lambda

Esta sección es chica pero **fundamental**. Si no lo entendés, te vas a frustrar el primer test de excepción que escribas.

### 5.1 El error intuitivo (no funciona)

Cuando recién aprendés `toThrow`, la primera intuición es escribir esto:

```js
// ❌ ESTO NO FUNCIONA — no lo escribas así
test("debe lanzar error si el nombre está vacío", () => {
    expect(new Producto("", 100, 1, "Bebidas")).toThrow(UnprocessableEntityError)
})
```

Parece lógico: "esperá que esto lance la excepción". Pero **falla con un error feo** que dice algo como `UnprocessableEntityError: El nombre del producto es obligatorio` antes de que Jest pueda atrapar nada.

### 5.2 Por qué falla

Cuando JS evalúa esta línea:
```js
expect(new Producto("", 100, 1, "Bebidas")).toThrow(...)
```

Lo primero que hace JS es **evaluar el argumento de `expect`**. O sea, ejecuta `new Producto("", 100, 1, "Bebidas")` para pasarle el resultado a `expect`. Pero esa instanciación **lanza la excepción**, y la excepción se propaga por el stack hasta romper el test antes de que `expect.toThrow(...)` se entere de nada.

Jest no es mágico — no puede atrapar una excepción que ocurre **antes** de que tu código de test entre en ejecución.

### 5.3 La solución: envolver en una arrow function

```js
// ✓ ASÍ SÍ FUNCIONA
test("debe lanzar error si el nombre está vacío", () => {
    expect(() => new Producto("", 100, 1, "Bebidas"))
        .toThrow(UnprocessableEntityError)
})
```

La diferencia es la flecha vacía: `() => new Producto(...)`. Esto le pasa a `expect` una **función que todavía no se ejecutó**. Después, `toThrow` la ejecuta **dentro de un try/catch interno** y atrapa la excepción que se lanza. Por eso la puede verificar.

### 5.4 La regla a internalizar

**Cuando estás testeando que algo lance una excepción, lo que pasás a `expect` tiene que ser una función diferida**, no la ejecución directa. La sintaxis estándar es:

```js
expect(() => /* código que debería tirar error */).toThrow(/* tipo o mensaje */)
```

Esto se aplica a cualquier escenario de excepción: constructores, métodos, funciones sueltas. Siempre va envuelto en `() => `.

> **🎯 Para el parcial, si te preguntan:**
> *¿Por qué `toThrow` requiere envolver la expresión a probar en una arrow function?*
> Porque si pasáramos directamente la expresión, JavaScript la evaluaría antes de que `expect` la reciba, y la excepción se propagaría rompiendo el test antes de que `toThrow` pudiera atraparla. Envolviendo la expresión en `() => ...`, le pasamos a `expect` una **función diferida**: `toThrow` la ejecuta internamente dentro de un try/catch y puede verificar el error correctamente.

---

## 6. 🔴 Tests unitarios del dominio: `Descuento` y `Producto`

Llegamos a código. Vamos a recorrer los tests del repo de la clase, en el orden en que tiene sentido construirlos. La carpeta es `tests/unitarios/`.

### 6.1 Estructura de un archivo de tests con `describe`

Cada archivo de tests arranca con **imports** y luego se organiza en bloques `describe` anidados. Esta es la estructura del `Descuento.test.js`:

```js
// 1. Imports — traemos las funciones de Jest y las clases a testear
import { describe, expect, test } from "@jest/globals"
import { DescuentoFijo, DescuentoPorcentual } from "../../server/domain/Descuento.js"
import { Producto } from "../../server/domain/Producto.js"

// 2. Suite principal — "DescuentoFijo" agrupa todos los tests de esa clase
describe("DescuentoFijo", () => {

    // 3. Sub-suite — "valorDescontado" agrupa los tests de ese método
    describe("valorDescontado", () => {

        // 4. Test individual
        test("debe retornar el valor fijo independientemente del producto", () => {
            // Arrange
            const descuento = new DescuentoFijo(500)
            const producto = new Producto("Leche", 1000, 2, "Lácteos")

            // Act + Assert (combinados)
            expect(descuento.valorDescontado(producto)).toBe(500)
        })

        // ... más tests del mismo método
    })
})
```

Tres conceptos clave:

- **`describe(nombre, callback)`** agrupa tests relacionados. Podés anidar `describe` adentro de otro `describe` para organizar por clase → método → caso. Cuando corrés los tests, Jest muestra esta jerarquía visualmente.
- **`test(nombre, callback)`** define **un caso de prueba individual**. El nombre tiene que ser **una frase descriptiva de qué se está probando** — algo que un humano lea y entienda en 2 segundos qué pasa si ese test falla. Convención: empezá con "debe...". Ejemplo: `"debe retornar el valor fijo independientemente del producto"`. Mal nombre: `"test 1"`.
- **`expect(valor).matcher(esperado)`** es la aserción en sí.

> **🟡 ¿Por qué `import { describe, expect, test } from "@jest/globals"`?**
> Jest inyecta automáticamente `describe`, `test` y `expect` como globales cuando los tests corren — podrías omitir el import y funcionaría igual. Pero importarlos explícitamente tiene dos ventajas: (1) el editor te da autocompletado y tipos; (2) si por algún motivo el archivo corre fuera de Jest, no rompe por referencias indefinidas. La cátedra adopta esta convención.

### 6.2 Tests sobre el dominio puro (sin mocks)

Las clases `DescuentoFijo`, `DescuentoPorcentual` y `Producto` viven en la capa de dominio del MegaSuper. Son **objetos puros**: no dependen de bases de datos, ni de Express, ni de nada externo. Solo tienen lógica de negocio.

Esto los hace **los candidatos perfectos para tests unitarios sin mocking**: instancias el objeto, lo ejecutás, verificás el resultado. Cero dependencias externas que aislar.

### 6.3 `Descuento.test.js` completo, comentado

Acá está el archivo entero del repo. Te lo extraigo con comentarios línea por línea:

```js
// Imports de Jest y de las clases a testear
import { describe, expect, test } from "@jest/globals"
import { DescuentoFijo, DescuentoPorcentual } from "../../server/domain/Descuento.js"
import { Producto } from "../../server/domain/Producto.js"

// Suite para DescuentoFijo
describe("DescuentoFijo", () => {

    // Sub-suite para el método valorDescontado
    describe("valorDescontado", () => {

        // Caso 1: devolver el valor fijo, sin importar el producto
        test("debe retornar el valor fijo independientemente del producto", () => {
            const descuento = new DescuentoFijo(500)
            const producto = new Producto("Leche", 1000, 2, "Lácteos")

            // Esperamos que el descuento fijo devuelva 500 (independiente de los datos del producto)
            expect(descuento.valorDescontado(producto)).toBe(500)
        })

        // Caso 2: el mismo descuento aplica el mismo valor a productos distintos
        test("debe retornar el mismo valor para distintos productos", () => {
            const descuento = new DescuentoFijo(200)
            const productoBarato = new Producto("Pan", 150, 1, "Panadería")
            const productoCaro = new Producto("TV", 50000, 1, "Electrónica")

            // Dos asserts en un solo test — válido cuando ambos forman parte del mismo caso conceptual
            expect(descuento.valorDescontado(productoBarato)).toBe(200)
            expect(descuento.valorDescontado(productoCaro)).toBe(200)
        })

        // Caso edge: descuento de cero
        test("debe retornar cero cuando el valor fijo es cero", () => {
            const descuento = new DescuentoFijo(0)
            const producto = new Producto("Agua", 300, 3, "Bebidas")

            expect(descuento.valorDescontado(producto)).toBe(0)
        })
    })
})

// Suite para DescuentoPorcentual
describe("DescuentoPorcentual", () => {

    describe("valorDescontado", () => {

        // Caso típico: 10% sobre precio * cantidad
        test("debe retornar el porcentaje del precio total (precio * cantidad)", () => {
            const descuento = new DescuentoPorcentual(10)
            const producto = new Producto("Arroz", 1000, 5, "Alimentos")

            // 1000 * 5 = 5000, 10% de 5000 = 500
            expect(descuento.valorDescontado(producto)).toBe(500)
        })

        // Edge: porcentaje cero
        test("debe retornar 0 con descuento del 0%", () => {
            const descuento = new DescuentoPorcentual(0)
            const producto = new Producto("Fideos", 500, 4, "Alimentos")

            expect(descuento.valorDescontado(producto)).toBe(0)
        })

        // Edge: porcentaje 100% (descuento total)
        test("debe retornar el precio total completo con descuento del 100%", () => {
            const descuento = new DescuentoPorcentual(100)
            const producto = new Producto("Coca-Cola", 2500, 2, "Bebidas")

            // 2500 * 2 = 5000, 100% de 5000 = 5000
            expect(descuento.valorDescontado(producto)).toBe(5000)
        })

        // Edge: porcentaje con decimales
        test("debe calcular correctamente con porcentaje decimal", () => {
            const descuento = new DescuentoPorcentual(12.5)
            const producto = new Producto("Aceite", 800, 1, "Alimentos")

            // 800 * 1 = 800, 12.5% de 800 = 100
            expect(descuento.valorDescontado(producto)).toBe(100)
        })
    })
})
```

**Cosas importantes a notar:**

1. **Cobertura de casos edge.** No solo el caso "feliz" (descuento del 10%). Se cubren los extremos: 0%, 100%, decimales. Esos son los puntos donde aparecen bugs típicamente — un `Math.floor` mal aplicado, una división por cero, etc.
2. **Nombres descriptivos.** Cada test se lee como una oración que describe el comportamiento esperado. Si falla, ves el nombre y ya sabés qué se rompió.
3. **Independencia entre tests.** Cada `test` instancia sus propios objetos. No hay variables compartidas que un test pueda ensuciar para el siguiente. Esto es **regla de oro**: los tests tienen que poder correr en cualquier orden.

### 6.4 `Producto.test.js`: validaciones y `toThrow`

El test de `Producto` agrega dos cosas nuevas que no estaban en `Descuento.test.js`:

1. Tests que **verifican que se lanzan excepciones** (todo el grupo de validaciones).
2. El uso de **`beforeEach`** para preparar estado común (lo veo abajo).

Te muestro los fragmentos relevantes:

```js
import { describe, expect, test, beforeEach } from "@jest/globals"
import { Producto } from "../../server/domain/Producto.js"
import { DescuentoFijo, DescuentoPorcentual } from "../../server/domain/Descuento.js"
import { UnprocessableEntityError } from "../../server/errors/AppError.js"

describe("Producto", () => {

    describe("constructor", () => {

        // Caso feliz: producto válido
        test("debe crear un producto correctamente con datos válidos", () => {
            const producto = new Producto("Coca-Cola", 1500, 10, "Bebidas")

            // Verifico cada propiedad con toBe (primitivos) y toEqual (array)
            expect(producto.nombre).toBe("Coca-Cola")
            expect(producto.precio).toBe(1500)
            expect(producto.cantidad).toBe(10)
            expect(producto.categoria).toBe("Bebidas")
            expect(producto.eliminado).toBe(false)
            expect(producto.descuentos).toEqual([])     // array → toEqual
        })

        // Caso de sanitización: trim del nombre y categoría
        test("debe hacer trim del nombre y la categoría", () => {
            const producto = new Producto("  Leche  ", 800, 5, "  Lácteos  ")

            // Verificamos que el constructor haya quitado los espacios
            expect(producto.nombre).toBe("Leche")
            expect(producto.categoria).toBe("Lácteos")
        })

        // Casos de error: cada validación tiene su propio test con toThrow
        test("debe lanzar error si el nombre está vacío", () => {
            // ¡OJO! La instanciación va envuelta en una arrow function
            expect(() => new Producto("", 1000, 5, "Bebidas"))
                .toThrow(UnprocessableEntityError)
        })

        test("debe lanzar error si el precio es cero", () => {
            expect(() => new Producto("Leche", 0, 5, "Lácteos"))
                .toThrow(UnprocessableEntityError)
        })

        test("debe lanzar error si la cantidad es decimal", () => {
            expect(() => new Producto("Leche", 1000, 1.5, "Lácteos"))
                .toThrow(UnprocessableEntityError)
        })

        // Caso de cantidad cero. Conceptualmente clave: la entidad Producto
        // representa el ítem dentro de un carrito. Si registramos un producto
        // que nos llevamos, esperamos al menos una unidad — cantidad 0 no tiene sentido.
        test("debe lanzar error si la cantidad es cero", () => {
            expect(() => new Producto("Leche", 1000, 0, "Lácteos"))
                .toThrow(UnprocessableEntityError)
        })

        // ... más casos: precio negativo, categoría vacía, nombre con caracteres especiales, etc.
    })

    describe("precioFinal", () => {

        // Test sin descuentos
        test("debe retornar precio * cantidad cuando no hay descuentos", () => {
            const producto = new Producto("Arroz", 1000, 3, "Alimentos")

            expect(producto.precioFinal()).toBe(3000)
        })

        // Test con descuento fijo
        test("debe restar un descuento fijo al precio total", () => {
            const producto = new Producto("Arroz", 1000, 3, "Alimentos")
            producto.agregarDescuento(new DescuentoFijo(500))

            // 1000*3 = 3000, menos 500 = 2500
            expect(producto.precioFinal()).toBe(2500)
        })

        // Test con descuento porcentual (el ejemplo que usa Valentín en el video)
        test("debe restar un descuento porcentual al precio total", () => {
            const producto = new Producto("Agua", 500, 4, "Bebidas")
            producto.agregarDescuento(new DescuentoPorcentual(20))

            // 500 * 4 = 2000, 20% de 2000 = 400, 2000 - 400 = 1600
            expect(producto.precioFinal()).toBe(1600)
        })

        // Test edge: descuentos que superan el precio total → debería dar 0, no negativo
        test("no debe retornar precio negativo aunque los descuentos superen el total", () => {
            const producto = new Producto("Pan", 100, 1, "Panadería")
            producto.agregarDescuento(new DescuentoFijo(9999))

            // El método precioFinal hace Math.max(0, ...) para no devolver negativos
            expect(producto.precioFinal()).toBe(0)
        })
    })

    // === Acá aparece beforeEach ===
    describe("agregarDescuento", () => {

        // Variable compartida en este describe
        let producto

        // Antes de cada test de este describe, instancio un producto nuevo
        beforeEach(() => {
            producto = new Producto("Leche", 800, 2, "Lácteos")
        })

        test("debe agregar un descuento a la lista", () => {
            const descuento = new DescuentoFijo(100)

            // El producto ya está instanciado por beforeEach
            producto.agregarDescuento(descuento)

            expect(producto.descuentos).toHaveLength(1)
            expect(producto.descuentos[0]).toBe(descuento)
        })

        test("debe lanzar error si el descuento no tiene el método valorDescontado", () => {
            // No hay que crear el producto: ya lo creó beforeEach
            expect(() => producto.agregarDescuento({ valor: 100 }))
                .toThrow(UnprocessableEntityError)
        })
    })
})
```

> **🟢 Más casos en el repo del MegaSuper**
> Los ejemplos que mostré son una selección representativa. El repo (`tests/unitarios/Producto.test.js` y `Descuento.test.js`) tiene **48 tests en total** que cubren más casos. Vale mirarlos cuando arranques con los tests de Sweet Medical, especialmente estos que ilustran patrones que no salen acá explícitos:
>
> - **`debe lanzar error si el nombre es solo espacios`** — pasás `"   "` y, como el constructor hace trim primero, queda vacío y tira `UnprocessableEntityError`. Útil para entender que la validación corre **después** de la sanitización.
> - **`debe lanzar error si el descuento es null` / `undefined`** y **`debe lanzar error si el descuento no tiene método valorDescontado`** — validación de "duck typing" al `agregarDescuento`: el método chequea que el objeto recibido sea un descuento real, no cualquier cosa.
> - **`debe acumular múltiples descuentos`** — verifica que cuando aplicás varios descuentos al mismo producto se sumen correctamente al calcular el precio final.
> - **`DescuentoFijo: debe retornar el mismo valor para distintos productos`** — confirma que un descuento fijo de \$200 descuenta \$200 sin importar el producto al que se aplique (independencia del producto).
>
> No los desarrollo acá para no inflar el apunte, pero **mirá esos tests directamente en el repo** cuando vayas a escribir los tuyos: te van a dar ideas concretas de qué casos cubrir para tus propias entidades (Turno, Médico, Paciente, etc.) en Sweet Medical.

### 6.5 🔴 `beforeEach` y `beforeAll`: setup compartido

Jest te da dos hooks para evitar duplicar código de setup entre tests:

- **`beforeEach(callback)`** corre el callback **antes de cada `test`** dentro del `describe` donde está. Si tenés 5 tests en ese describe, el callback se ejecuta 5 veces (una antes de cada test).
- **`beforeAll(callback)`** corre el callback **una sola vez**, antes de todos los tests del describe.

```js
describe("agregarDescuento", () => {
    let producto

    beforeEach(() => {
        // Esto corre antes de CADA test de este describe
        producto = new Producto("Leche", 800, 2, "Lácteos")
    })

    // ... tests
})
```

**¿Cuándo `beforeEach` vs `beforeAll`?**

- Usá **`beforeEach`** cuando el setup es **mutable** (un objeto que los tests modifican). Cada test recibe una instancia "limpia". Es lo más común.
- Usá **`beforeAll`** cuando el setup es **costoso y read-only** (cargar un archivo grande de fixtures, abrir una conexión que se reutiliza). Casi nunca lo vas a usar en tests unitarios; aparece más en E2E.

> **🟡 La regla: no compartas estado mutable entre tests.**
> El antipatrón clásico es declarar una variable fuera del `describe`, instanciarla una vez, y modificarla en cada test. Eso parece "eficiente" pero **crea dependencia entre tests**: el test 3 puede fallar porque el test 2 dejó el objeto en un estado raro. Con `beforeEach`, cada test arranca con un objeto fresco.

### 6.6 Lectura de la salida de `npm test`

Cuando corrés `npm test`, Jest te imprime algo así:

```
PASS  tests/unitarios/Descuento.test.js
  DescuentoFijo
    valorDescontado
      ✓ debe retornar el valor fijo independientemente del producto
      ✓ debe retornar el mismo valor para distintos productos
      ✓ debe retornar cero cuando el valor fijo es cero
  DescuentoPorcentual
    valorDescontado
      ✓ debe retornar el porcentaje del precio total (precio * cantidad)
      ...

PASS  tests/unitarios/Producto.test.js
  Producto
    constructor
      ✓ debe crear un producto correctamente con datos válidos
      ...

Test Suites: 2 passed, 2 total
Tests:       28 passed, 28 total
```

La jerarquía visual refleja los `describe` anidados. El `✓` verde es un test que pasó.

**Cuando un test falla**, Jest te muestra **exactamente** qué se rompió:

```
FAIL  tests/unitarios/Producto.test.js
  Producto
    precioFinal
      ✗ debe restar un descuento fijo al precio total

  ● Producto › precioFinal › debe restar un descuento fijo al precio total

    expect(received).toBe(expected)

    Expected: 2501
    Received: 2500

      at Object.<anonymous> (tests/unitarios/Producto.test.js:47:38)
```

Tres datos clave en este reporte:
1. **Qué test falló** (ruta `Producto > precioFinal > debe restar...`).
2. **Qué esperaba vs qué recibió** (`Expected: 2501 / Received: 2500`).
3. **En qué línea** del archivo (la `:47:38` final).

Con eso podés ir directo al problema. Si el test estaba mal escrito, lo corregís. Si el código tenía un bug, ahora lo viste.

---

## 7. 🔴 El patrón que hace al código testeable: inyección de dependencias

Antes de pasar a mocking, **tenés que entender bien un patrón que está presente en el código del MegaSuper desde la semana pasada** y que probablemente leíste por arriba en su momento sin notar por qué importaba. Esta semana cobra todo su sentido: **sin este patrón, los tests del Service no podrían existir**.

### 7.1 La versión "ingenua" del constructor (que el código del MegaSuper NO usa)

Imaginate que el `ProductoService` se hubiese escrito de la forma más directa posible — la que probablemente escribirías al principio si no supieras nada de testing:

```js
// Versión "ingenua" — NO es como está en el repo
export class ProductoService {
    constructor() {
        this.productoRepository = new ProductoRepository()  // ← hardcodeado adentro
    }

    // ... métodos
}
```

Esto **funciona perfectamente en producción**: el service crea su propio repository y listo. Es lo más simple posible.

**El problema:** desde un test, no hay forma de meter un "repository falso". El service va a crear el repository real, sí o sí, porque está hardcodeado adentro del constructor. **Esta versión sería imposible de testear con mocks.**

### 7.2 La versión real del MegaSuper (con inyección de dependencias)

El código del repo, desde la semana 5, ya tiene la firma que sí permite mockear:

```js
// Versión REAL del repo (idéntica en clase 5 y clase 6)
export class ProductoService {
    constructor({
        productoRepository = new ProductoRepository()
    } = {}) {
        this.productoRepository = productoRepository
    }

    // ... métodos
}
```

A simple vista es solo "una firma más rara", pero es **el patrón que hace todo lo demás posible**.

> **🟡 Nota:** la cátedra adoptó este patrón **antes** de introducir testing — probablemente porque sabían que iba a venir, o por costumbre profesional. Es un buen recordatorio de que **la testeabilidad se diseña antes de escribir los tests**. Si el código está pensado de entrada para ser testeable, escribir los tests después es fácil. Si no, hay que refactorizar primero (y eso suele doler).

Cuatro detalles a desentrañar de la firma:

1. **`{ productoRepository = ... }`** — destructuring del parámetro. Quien llame al constructor pasa un objeto con propiedad `productoRepository`. Si no pasa nada o no pasa esa propiedad, se usa el default.
2. **`= new ProductoRepository()`** — el valor por defecto. **En producción** (cuando nadie pasa nada), el service sigue creando su propio repository. Compatible con el código viejo.
3. **`} = {}`** — el segundo default. Si quien llama no pasa **ningún argumento** (ni siquiera `undefined`), el destructuring se hace sobre `{}`, lo cual hace que el default interno se aplique. Sin este `= {}`, llamar `new ProductoService()` rompería con "cannot destructure property of undefined".
4. **`this.productoRepository = productoRepository`** — guarda el repository (sea el default o el inyectado).

### 7.3 Lo mismo en el `ProductoController`

```js
export class ProductoController {
    constructor({
        productoService = new ProductoService()
    } = {}) {
        this.productoService = productoService
    }
    // ...
}
```

Mismo patrón: el controller recibe un service por parámetro, con default.

### 7.4 La cadena completa: inyección desde afuera

Cuando llega el momento de testear, podés **inyectar mocks** en lugar de los defaults:

```js
// En código de test:
const repositoryMock = { /* ... métodos falsos ... */ }
const service = new ProductoService({ productoRepository: repositoryMock })
const controller = new ProductoController({ productoService: service })
```

El controller usa **el service que vos le pasaste**, que a su vez usa **el repository falso**. La aplicación se "arma como un lego" desde afuera, con piezas que vos elegís.

### 7.5 🔴 Por qué este patrón se llama "inyección de dependencias"

Es un patrón clásico de diseño orientado a objetos. La idea central:

> **Una clase no debe crear las cosas de las que depende; debe recibirlas desde afuera.**

Ventajas:

1. **Testeabilidad** (la razón #1 hoy). Podés inyectar mocks.
2. **Flexibilidad**. Si mañana cambiás `ProductoRepository` por `ProductoRepositoryMongo`, solo cambiás la línea que **arma** el service, no el service en sí.
3. **Bajo acoplamiento**. El service no depende de una implementación específica del repository; depende de la "forma" (los métodos que el repository expone).

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué es la inyección de dependencias y para qué sirve?*
> Es un patrón de diseño en el que una clase **recibe** sus colaboradores (dependencias) desde afuera, normalmente por el constructor, en lugar de instanciarlos internamente. Esto reduce el acoplamiento, aumenta la flexibilidad para reemplazar implementaciones, y — el motivo principal en testing — **permite inyectar mocks** para aislar la clase bajo prueba de sus dependencias reales.

### 7.6 Bonus relacionado: por qué `app.js` está separado de `server.js`

Otro detalle del repo que conecta con todo esto: el código que **arma la app de Express** vive en `server/app.js`, separado del que **levanta el servidor** en `server/server.js`. Esta separación también existe desde la semana pasada, y el motivo se vuelve evidente ahora que vamos a testear.

`server/app.js` — construye la app pero **no la pone a escuchar**:

```js
import express from "express"
import cors from "cors"
import dotenv from "dotenv"
import router from "./routes/router.js"
import { notFoundHandler } from "./middlewares/notFoundHandler.js"
import { errorLogger } from "./middlewares/errorLogger.js"
import { errorHandler } from "./middlewares/errorHandler.js"
import { createRequire } from "module"
import swaggerUi from "swagger-ui-express"

const require = createRequire(import.meta.url)
const swaggerSpec = require("./docs/swaggerSpec.json")

dotenv.config()

const app = express()

app.use(express.json())
app.use(cors())
app.use("/api-docs", swaggerUi.serve, swaggerUi.setup(swaggerSpec))
app.use(router)

app.use(notFoundHandler)
app.use(errorLogger)
app.use(errorHandler)

export default app   // ← exporta la app, no la levanta
```

`server/server.js` — toma la app exportada y la pone a escuchar en un puerto:

```js
import app from "./app.js"

const port = process.env.PORT || 3000
const host = "localhost"

app.listen(port, host, () => {
    console.log(`🚀 Servidor corriendo en http://${host}:${port}`)
})
```

**¿Por qué separar?** Porque los **tests de integración necesitan la app de Express, pero NO necesitan que esté escuchando un puerto**. Si en los tests importás `server.js`, el listener arranca y se queda colgado. Importando `app.js`, conseguís la app "armada" pero inerte, lista para que Supertest simule HTTP sobre ella.

> **🟢 Lo único que sí cambió esta semana en `app.js`** son las dos líneas relacionadas con Swagger: el import (`import swaggerUi from "swagger-ui-express"` y el `swaggerSpec` cargado con `createRequire`) y la línea `app.use("/api-docs", swaggerUi.serve, swaggerUi.setup(swaggerSpec))` que monta la documentación interactiva. Eso se cubre en la Parte 2.

---

## 8. 🔴 Mocking: concepto general

Mocking es una técnica para **reemplazar una dependencia real por una falsa controlada** durante un test.

### 8.1 Definición

> Un **mock** es un objeto o función simulada que **imita el comportamiento** de un componente real, pero cuyo comportamiento vos controlás desde el test.

Imaginate que estás testeando un `ProductoService` que adentro llama al `ProductoRepository`, que adentro consulta una base de datos MongoDB. Si testeás el service "tal cual", tu test depende de:

- Que MongoDB esté corriendo.
- Que tenga los datos que vos esperás.
- Que la red entre tu compu y la base ande.
- Que el repository esté bien implementado (si tiene un bug, tu test del service falla por una razón ajena al service).

**El mocking corta toda esa cadena**. En vez de usar el repository real, le pasás al service un repository falso que vos definís en el test. Ese repository falso devuelve exactamente lo que vos querés que devuelva, sin tocar la base.

### 8.2 Las tres ventajas concretas

1. **Aislamiento.** Si el test del service falla, sabés que el bug está en el service. No puede ser del repository — el repository es un mock que vos controlás.
2. **Velocidad.** Sin base de datos real, los tests corren en milisegundos.
3. **Control.** Podés simular escenarios difíciles de reproducir: "¿qué pasa si el repository devuelve null? ¿y si lanza un error? ¿y si devuelve un objeto vacío?". Con un mock, configurás cada caso en una línea.

### 8.3 Cuándo mockear y cuándo no

**Mockeá** cuando:
- La dependencia es **lenta** (base de datos, llamada HTTP, lectura de archivo).
- La dependencia es **inestable** (servicios externos, APIs de terceros).
- La dependencia es **costosa** (API de pago, envío de emails).
- La dependencia está **fuera del scope del test** (estás probando el service, no el repository).

**No mockees** cuando:
- La dependencia es **del mismo dominio que estás probando**. Si estás testeando `Producto.precioFinal()` y eso depende de `DescuentoFijo`, no tiene sentido mockear `DescuentoFijo` — es parte de la misma capa, son colaboradores cercanos.
- La dependencia es **trivial** (un `Math.random`, una utilidad).
- **Mockear te oculta el bug.** Si mockeás algo que en realidad debería testearse junto, podés tener tests verdes mientras la integración real falla.

### 8.4 Dos sabores de mocking en Jest

Jest soporta dos formas de mockear que vas a usar según el contexto:

- **Mocking funcional** — reemplazar una función (sola) por una versión falsa. Útil cuando la dependencia es una función pasada como parámetro.
- **Mocking de objetos** — reemplazar un objeto entero (con varios métodos). Útil para el patrón orientado a objetos clásico: cuando una clase depende de otra clase.

Las próximas dos secciones cubren cada uno.

---

## 9. 🔴 Mocking funcional con `jest.fn()`

### 9.1 La función `jest.fn()`

`jest.fn()` crea una **función falsa** (también llamada *spy*) que tiene tres superpoderes:

1. Vos podés decirle qué devolver.
2. Jest registra cada llamada que se le hace (con qué argumentos, cuántas veces, etc.).
3. Podés verificar todo eso con matchers (`toHaveBeenCalled`, `toHaveBeenCalledWith`, etc.).

```js
const miMock = jest.fn()           // crea la función falsa
miMock(1, 2)                       // alguien la llama
miMock("hola")                     // y otra vez

expect(miMock).toHaveBeenCalledTimes(2)
expect(miMock).toHaveBeenCalledWith(1, 2)      // primera llamada
expect(miMock).toHaveBeenCalledWith("hola")    // segunda
```

### 9.2 Los tres métodos para definir qué devuelve

Una `jest.fn()` "sin configurar" devuelve `undefined` cuando la llamás. Para que devuelva algo útil, le encadenás uno de estos:

- **`.mockReturnValue(valor)`** — para funciones síncronas. Devuelve `valor` cada vez que se la llame.
  ```js
  const mock = jest.fn().mockReturnValue(42)
  mock()  // → 42
  mock()  // → 42
  ```

- **`.mockResolvedValue(valor)`** — para funciones asíncronas (que devuelven Promise). Equivale a `mockReturnValue(Promise.resolve(valor))`.
  ```js
  const mock = jest.fn().mockResolvedValue({ id: 1, nombre: "Juan" })
  await mock()  // → { id: 1, nombre: "Juan" }
  ```

- **`.mockImplementation(fn)`** — para casos donde la lógica del mock depende de los argumentos. Le pasás una función que define el comportamiento.
  ```js
  const mock = jest.fn().mockImplementation((id) => {
      if (id === 1) return { nombre: "Juan" }
      if (id === 2) return { nombre: "María" }
      return null
  })
  mock(1)  // → { nombre: "Juan" }
  mock(2)  // → { nombre: "María" }
  mock(99) // → null
  ```

### 9.3 Ejemplo del estilo "funcional puro"

Las slides muestran este ejemplo. Es académico (no es código del repo), pero ilustra el patrón:

```js
// La función que quiero testear: depende de otra función pasada como parámetro
function fetchUserData(getUserFromDatabase, userId) {
    return getUserFromDatabase(userId)
}

// El test
test("debe llamar a getUserFromDatabase con el userId correcto", () => {
    // Arrange: mockeo la función "getUserFromDatabase"
    const mockGetUser = jest.fn().mockResolvedValue({ id: 1, name: "John Doe" })

    // Act: ejecuto la función bajo prueba, pasando el mock
    const userData = fetchUserData(mockGetUser, 1)

    // Assert 1: verificá que el mock fue llamado con el ID correcto
    expect(mockGetUser).toHaveBeenCalledWith(1)
    // Assert 2: el valor devuelto coincide con lo que el mock simuló
    expect(userData).toEqual({ id: 1, name: "John Doe" })
})
```

Notá que `fetchUserData` está diseñada para recibir su dependencia (`getUserFromDatabase`) **como parámetro**. Eso es lo que hace que sea mockeable: la inyección de dependencia versión "funcional".

### 9.4 Conexión con OO

En programación funcional, las dependencias se inyectan **como argumentos de función**. En OO, se inyectan **por constructor**. Es el mismo principio (`dependency injection`) bajado a dos paradigmas distintos.

En el MegaSuper vas a usar la versión OO porque la arquitectura es por capas con clases. Pero conviene tener registrado que **el patrón es el mismo**: dependencia recibida desde afuera = dependencia mockeable.

---

## 10. 🔴 Mocking de objetos

Acá vamos al patrón que más vas a usar en el MegaSuper y en el TP.

### 10.1 El escenario

Tenés un `ProductoService` que depende de un `ProductoRepository`. Querés testear el service sin tocar el repository real. La solución es crear un **objeto mock** con los mismos métodos que el repository, pero falsos.

### 10.2 Ejemplo simplificado (slides)

Empezamos con un caso pequeño para ver el patrón en limpio, y después lo aplicamos al MegaSuper.

```js
// La clase que queremos testear: depende de otro objeto
class UserService {
    constructor(databaseService) {
        this.databaseService = databaseService
    }

    getUserById(id) {
        return this.databaseService.query(`SELECT * FROM users WHERE id = ${id}`)
    }
}

// El test
test("debe obtener un usuario por id", () => {
    // Arrange: creo un objeto mock con el método "query"
    const mockDatabaseService = {
        query: jest.fn().mockResolvedValue({ id: 1, name: "John Doe" })
    }

    // Construyo el service inyectándole el mock
    const userService = new UserService(mockDatabaseService)

    // Act
    const user = userService.getUserById(1)

    // Assert
    expect(mockDatabaseService.query).toHaveBeenCalledWith("SELECT * FROM users WHERE id = 1")
    expect(user).toEqual({ id: 1, name: "John Doe" })
})
```

**Cosas a notar:**

1. **El mock es un objeto literal** (`{ query: jest.fn()... }`), no una instancia de la clase real. Tiene **solo los métodos que el service usa**, no necesita imitar la clase entera.
2. Cada método mockeado es una **`jest.fn()` con un valor configurado**.
3. La inyección por constructor (`new UserService(mockDatabaseService)`) es la que hace que esto funcione.

### 10.3 Cuándo NO necesitás "mockear toda la clase"

Una pregunta común: "¿no debería usar `new ProductoRepository()` y mockear solo algunos métodos?". La respuesta es **no, casi nunca**. Razones:

1. Si instancias el repository real, las dependencias internas del repository también se activan (en el caso del MegaSuper, el `this.productos = {}` y el `this.nextId = 1`). Tu mock pierde control.
2. Crear un objeto literal con solo los métodos que vas a usar es **más explícito**: cualquiera que lea el test ve exactamente qué del repository depende el código bajo prueba.
3. Si el repository real cambia (un método nuevo), tu mock no se entera — y eso está bien, porque el test del service no debería romperse por cambios en el repository.

---

## 11. 🎯 Llenando el gap: testear el `ProductoService` mockeando el `ProductoRepository`

**Esta sección cubre algo que el profe NO mostró en el repo pero que el TP2 pide explícitamente.** El repo del MegaSuper de la clase tiene tests del dominio (`Descuento`, `Producto`) y tests de integración (controller + service contra repo mockeado), pero **no tiene tests unitarios del service en aislamiento**. La consigna del TP2 dice textualmente:

> *"Implementación de los **Test Unitarios de la capa de servicios** y de la capa de dominio."*

Así que hay que saber hacer esto. Le dedico una sección entera porque el patrón se aplica idéntico a las clases del Sweet Medical del TP.

### 11.1 La idea

El service tiene **lógica de negocio**: valida datos, decide cuándo lanzar errores, calcula cosas, orquesta llamadas al repository. Esa lógica vale testearla en aislamiento. Lo que **no** vale testear acá es cómo el repository guarda los datos — eso es responsabilidad del test del repository (o se cubre indirectamente en integración).

### 11.2 Ejemplo completo: testear `ProductoService.crear()`

Mirá el método `crear` del service real (lo extraigo del repo, sección relevante):

```js
crear(datosProducto) {
    this.validarDatosProducto(datosProducto)         // (1) valida los datos
    this.validarNombreDisponible(datosProducto.nombre) // (2) chequea unicidad de nombre

    const producto = new Producto(                    // (3) instancia el dominio
        datosProducto.nombre,
        datosProducto.precio,
        datosProducto.cantidad,
        datosProducto.categoria
    )

    return this.productoRepository.guardar(producto)  // (4) delega al repo
}

validarNombreDisponible(nombre, idActual = null) {
    const productoExistente = this.productoRepository.obtenerPorNombre(nombre)
    const existeProductoConMismoNombre = productoExistente && productoExistente.id !== idActual

    if (existeProductoConMismoNombre) {
        throw new ConflictError("Ya existe un producto con el mismo nombre")
    }
}
```

Cuatro cosas pasan en `crear`. Las cuatro son responsabilidad del service y vale la pena testearlas en aislamiento. Acá va el archivo de tests completo, que sería el que faltaría en el repo:

```js
// tests/unitarios/ProductoService.test.js
import { describe, expect, test, beforeEach, jest } from "@jest/globals"
import { ProductoService } from "../../server/services/ProductoService.js"
import { ConflictError, UnprocessableEntityError, BadRequestError } from "../../server/errors/AppError.js"
import { Producto } from "../../server/domain/Producto.js"

describe("ProductoService", () => {

    let service
    let mockRepository

    // Antes de cada test: armo un mock limpio del repository y un service nuevo
    beforeEach(() => {
        mockRepository = {
            obtenerPaginados: jest.fn(),
            obtenerPorId: jest.fn(),
            obtenerPorNombre: jest.fn(),
            guardar: jest.fn(),
        }

        // Inyecto el mock al instanciar el service
        service = new ProductoService({ productoRepository: mockRepository })
    })

    describe("crear", () => {

        test("debe crear un producto válido y guardarlo en el repository", () => {
            // Arrange: el mock dice que NO hay producto con ese nombre
            mockRepository.obtenerPorNombre.mockReturnValue(null)
            // Y cuando guardamos, el mock devuelve el producto con id 1
            mockRepository.guardar.mockImplementation((p) => {
                p.id = 1
                return p
            })

            // Act
            const datosProducto = {
                nombre: "Yerba Mate",
                precio: 3200,
                cantidad: 15,
                categoria: "Alimentos"
            }
            const resultado = service.crear(datosProducto)

            // Assert sobre el resultado
            expect(resultado).toBeInstanceOf(Producto)
            expect(resultado.id).toBe(1)
            expect(resultado.nombre).toBe("Yerba Mate")
            expect(resultado.precio).toBe(3200)

            // Assert sobre las llamadas al mock
            expect(mockRepository.obtenerPorNombre).toHaveBeenCalledWith("Yerba Mate")
            expect(mockRepository.guardar).toHaveBeenCalled()
        })

        test("debe lanzar ConflictError si ya existe un producto con el mismo nombre", () => {
            // Arrange: el mock dice que YA hay un producto con ese nombre
            const productoExistente = new Producto("Leche", 800, 10, "Lácteos")
            productoExistente.id = 5
            mockRepository.obtenerPorNombre.mockReturnValue(productoExistente)

            // Act + Assert: esperamos que el service tire ConflictError
            expect(() => service.crear({
                nombre: "Leche",
                precio: 900,
                cantidad: 5,
                categoria: "Lácteos"
            })).toThrow(ConflictError)

            // Importante: si tiró el error, NO debería haber llamado a guardar
            expect(mockRepository.guardar).not.toHaveBeenCalled()
        })

        test("debe lanzar UnprocessableEntityError si el precio es negativo", () => {
            // Arrange: ni siquiera necesitamos configurar el repo, el error es de validación
            // Act + Assert
            expect(() => service.crear({
                nombre: "Producto raro",
                precio: -100,
                cantidad: 5,
                categoria: "Bebidas"
            })).toThrow(UnprocessableEntityError)

            // El service ni siquiera debería haber consultado el repo
            expect(mockRepository.obtenerPorNombre).not.toHaveBeenCalled()
            expect(mockRepository.guardar).not.toHaveBeenCalled()
        })

        test("debe lanzar BadRequestError si los datos del producto son null", () => {
            expect(() => service.crear(null)).toThrow(BadRequestError)
        })
    })

    describe("obtenerPorId", () => {

        test("debe devolver el producto si existe", () => {
            // Arrange
            const productoMock = new Producto("Pan", 500, 20, "Panadería")
            productoMock.id = 7
            mockRepository.obtenerPorId.mockReturnValue(productoMock)

            // Act
            const resultado = service.obtenerPorId(7)

            // Assert
            expect(resultado).toBe(productoMock)
            expect(mockRepository.obtenerPorId).toHaveBeenCalledWith(7)
        })

        test("debe lanzar NotFoundError si el producto no existe", () => {
            // Arrange: repo devuelve null = producto no encontrado
            mockRepository.obtenerPorId.mockReturnValue(null)

            // Act + Assert
            expect(() => service.obtenerPorId(999)).toThrow("no encontrado")
        })

        test("debe lanzar BadRequestError si el id no es entero positivo", () => {
            expect(() => service.obtenerPorId("abc")).toThrow(BadRequestError)
            expect(() => service.obtenerPorId(-1)).toThrow(BadRequestError)
            expect(() => service.obtenerPorId(0)).toThrow(BadRequestError)

            // El repo nunca debería ser consultado
            expect(mockRepository.obtenerPorId).not.toHaveBeenCalled()
        })
    })

    describe("eliminar", () => {

        test("debe marcar el producto como eliminado y guardarlo", () => {
            // Arrange
            const producto = new Producto("Galletas", 600, 20, "Golosinas")
            producto.id = 3
            mockRepository.obtenerPorId.mockReturnValue(producto)
            mockRepository.guardar.mockImplementation((p) => p)

            // Act
            const resultado = service.eliminar(3)

            // Assert
            expect(resultado.eliminado).toBe(true)
            expect(mockRepository.guardar).toHaveBeenCalled()
            // El producto que se pasó a guardar tiene eliminado=true
            const productoGuardado = mockRepository.guardar.mock.calls[0][0]
            expect(productoGuardado.eliminado).toBe(true)
        })
    })
})
```

### 11.3 Patrón a internalizar

Notá lo que hacen estos tests:

1. **`beforeEach` arma el escenario base**: mock repo limpio + service inyectado con ese mock.
2. **Cada test configura el mock** para el caso específico que prueba.
3. **Se verifican dos cosas**: el resultado del service y **cómo el service interactuó con el mock**. La segunda parte (`expect(mock.metodo).toHaveBeenCalledWith(...)`) es lo que valida la **lógica de orquestación** del service.
4. **Se verifican los caminos negativos**: cuando se espera un error, también se verifica que **no se haya llamado al repo**. Esto detecta bugs sutiles del tipo "el service valida tarde y consulta la base antes de tirar el error".

### 11.4 Cómo aplicarlo al TP

Cuando llegues al TP2 (Sweet Medical, semana 9) vas a tener varios services: `MedicoService`, `TurnoService`, `PacienteService`, etc. La estructura va a ser idéntica:

```js
describe("TurnoService", () => {
    let service
    let mockTurnoRepository

    beforeEach(() => {
        mockTurnoRepository = {
            obtenerPorId: jest.fn(),
            guardar: jest.fn(),
            // ... métodos que use el service
        }
        service = new TurnoService({ turnoRepository: mockTurnoRepository })
    })

    describe("reservar", () => {
        test("debe reservar un turno disponible", () => { /* ... */ })
        test("debe rechazar reserva si el médico no está disponible", () => { /* ... */ })
        // ...
    })
})
```

Misma estructura. Cambia el dominio, no el patrón.

> **🎯 Para el parcial, si te preguntan:**
> *¿Por qué se inyecta un mock del repository al testear un service?*
> Para **aislar la lógica del service** y testearla sin depender de la base de datos. Esto cumple tres objetivos: (1) los tests corren rápido (sin I/O real), (2) si un test del service falla, sabemos que el bug está en el service (no en el repository o la base), y (3) podemos simular escenarios difíciles de reproducir, como "el repository devuelve null" o "el repository lanza un error", configurando el mock con una sola línea.

---

## 12. 🔴 Tests de integración con Supertest

Pasamos de unitarios a integración. **Cambio de objetivo:** ahora no queremos probar una clase en aislamiento, sino el comportamiento **HTTP de la API** — incluyendo router, controller, service, validaciones, middlewares y manejo de errores. Lo único que mockeamos es el repository, porque la base no la queremos prender para los tests.

### 12.1 Qué es Supertest

Supertest es una biblioteca que permite **simular requests HTTP contra una app de Express** sin levantar un servidor real. Le pasás la app, hacés `.get("/ruta")` / `.post("/ruta").send(...)` / etc., y obtenés la response completa para inspeccionarla con `expect`.

**Beneficio clave:** el test corre **dentro del mismo proceso de Node** que la app. No hay puerto, no hay red, no hay listener. Esto lo hace muy rápido y le permite **mockear las dependencias internas** de la app (cosa que con un servidor real no se puede).

### 12.2 Instalación

```bash
npm install --save-dev supertest
```

### 12.3 Anatomía de un test con Supertest

La estructura básica de un request en Supertest:

```js
import request from "supertest"

// request(app) toma la app de Express y devuelve un objeto sobre el que se encadenan métodos HTTP
const response = await request(app)
    .get("/productos")          // o .post, .put, .delete, .patch
    .query({ page: 2 })         // (opcional) querystrings
    .send({ campo: "valor" })   // (opcional) body, para POST/PUT/PATCH
    .set("Authorization", "Bearer ...")  // (opcional) headers

// La response trae:
// - response.status   (código HTTP)
// - response.body     (JSON parseado)
// - response.headers
// - response.text     (string crudo, si no es JSON)

expect(response.status).toBe(200)
expect(response.body.status).toBe("success")
```

Notar el `await`. Supertest devuelve una Promise; los tests con Supertest **siempre son async**.

### 12.4 El test de productos completo, comentado

Te recorro el archivo `tests/integracion/productos.test.js` del repo, con foco en los patrones más importantes:

```js
import request from "supertest"
import { describe, expect, jest, test, beforeEach } from "@jest/globals"
import { buildTestApp } from "./utils/buildApp.js"     // ← veremos qué hace en la sección 13
import { Producto } from "../../server/domain/Producto.js"

describe("Productos API - Integración", () => {

    // Variables compartidas dentro de este describe
    let app
    let productoRepository

    // Antes de cada test: armo un mock fresco del repo y una app con ese mock inyectado
    beforeEach(() => {
        productoRepository = {
            obtenerPaginados: jest.fn(),
            obtenerPorId: jest.fn(),
            obtenerPorNombre: jest.fn(),
            guardar: jest.fn(),
        }

        app = buildTestApp(productoRepository)   // ← arma la app de Express con el repo mockeado
    })

    describe("GET /productos", () => {

        test("debe retornar 200 con lista paginada de productos", async () => {
            // Arrange: preparo la respuesta del repo mockeado
            const productosMock = [
                new Producto("Leche", 800, 10, "Lácteos"),
                new Producto("Arroz", 1200, 5, "Alimentos"),
            ]
            productosMock[0].id = 1
            productosMock[1].id = 2

            // El método obtenerPaginados va a devolver este objeto cuando se lo llame
            productoRepository.obtenerPaginados.mockReturnValue({
                productos: productosMock,
                totalProductos: 2,
            })

            // Act: simulamos un GET /productos
            const response = await request(app).get("/productos")

            // Assert: chequeamos status, estructura y datos
            expect(response.status).toBe(200)
            expect(response.body.status).toBe("success")
            expect(response.body.data).toHaveLength(2)
            expect(response.body.paginacion.numeroPagina).toBe(1)
            expect(response.body.paginacion.limitePorPagina).toBe(10)
            expect(response.body.paginacion.totalProductos).toBe(2)
            expect(response.body.paginacion.totalPaginas).toBe(1)
        })

        test("debe respetar los parámetros de paginación", async () => {
            productoRepository.obtenerPaginados.mockReturnValue({
                productos: [new Producto("Leche", 800, 5, "Lácteos")],
                totalProductos: 25,
            })

            // Act: query string con page y limit
            const response = await request(app).get("/productos?page=2&limit=5")

            expect(response.status).toBe(200)
            expect(response.body.paginacion.numeroPagina).toBe(2)
            expect(response.body.paginacion.limitePorPagina).toBe(5)
            expect(response.body.paginacion.totalPaginas).toBe(5)   // 25 / 5 = 5

            // Importante: verificamos que el controller pasó los argumentos correctos al repo
            expect(productoRepository.obtenerPaginados).toHaveBeenCalledWith(2, 5, {})
        })

        test("debe retornar 400 si page no es un entero positivo", async () => {
            // No configuro el mock — el error tendría que tirarse antes de llegar al repo
            const response = await request(app).get("/productos?page=0")

            expect(response.status).toBe(400)
            expect(response.body.status).toBe("fail")
        })
    })

    describe("POST /productos", () => {

        test("debe retornar 201 con el producto creado", async () => {
            // Arrange: nombre disponible + guardar asigna id
            productoRepository.obtenerPorNombre.mockReturnValue(null)
            productoRepository.guardar.mockImplementation((p) => {
                p.id = 1
                return p
            })

            // Act: POST con body
            const response = await request(app).post("/productos").send({
                nombre: "Yerba Mate",
                precio: 3200,
                cantidad: 15,
                categoria: "Alimentos",
            })

            expect(response.status).toBe(201)
            expect(response.body.status).toBe("success")
            expect(response.body.data.nombre).toBe("Yerba Mate")
            expect(productoRepository.guardar).toHaveBeenCalled()
        })

        test("debe retornar 409 si ya existe un producto con el mismo nombre", async () => {
            // El repo "dice" que ya existe un producto con el nombre Leche
            const productoExistente = new Producto("Leche", 800, 10, "Lácteos")
            productoExistente.id = 1
            productoRepository.obtenerPorNombre.mockReturnValue(productoExistente)

            const response = await request(app).post("/productos").send({
                nombre: "Leche",
                precio: 900,
                cantidad: 5,
                categoria: "Lácteos",
            })

            expect(response.status).toBe(409)               // ← Conflict
            expect(response.body.status).toBe("fail")
            // Y nunca llamamos a guardar
            expect(productoRepository.guardar).not.toHaveBeenCalled()
        })

        test("debe retornar 422 si la cantidad es un decimal", async () => {
            const response = await request(app).post("/productos").send({
                nombre: "Leche",
                precio: 800,
                cantidad: 2.5,         // ← debería fallar en validación
                categoria: "Lácteos",
            })

            expect(response.status).toBe(422)               // ← UnprocessableEntity
            expect(response.body.status).toBe("fail")
        })
    })

    describe("DELETE /productos/:id", () => {

        test("debe retornar 200 con el producto marcado como eliminado", async () => {
            const productoMock = new Producto("Galletas", 600, 20, "Golosinas")
            productoMock.id = 1
            productoRepository.obtenerPorId.mockReturnValue(productoMock)
            productoRepository.guardar.mockImplementation((p) => p)

            const response = await request(app).delete("/productos/1")

            expect(response.status).toBe(200)
            expect(response.body.status).toBe("success")
            expect(response.body.data.eliminado).toBe(true)   // baja lógica
            expect(productoRepository.guardar).toHaveBeenCalled()
        })
    })

    describe("Rutas inexistentes", () => {

        test("debe retornar 404 para rutas que no existen", async () => {
            const response = await request(app).get("/ruta-que-no-existe")

            expect(response.status).toBe(404)
            expect(response.body.status).toBe("fail")
        })
    })
})
```

### 12.5 Qué se está probando exactamente

Los tests de integración del MegaSuper ejercitan **toda la cadena del backend**, excepto el repository:

```
HTTP request → Router → Controller → Service → [Repository MOCK] ← service → controller → response
```

Eso significa que un test verifica:

- Que la **ruta** esté bien registrada (`/productos` existe y acepta GET).
- Que el **controller** parsee bien los query params y el body.
- Que el **controller** llame al service con los datos correctos.
- Que el **service** valide bien (rechace decimales, nombres vacíos, etc.).
- Que el **service** orqueste correctamente las llamadas al repo.
- Que los **middlewares** atrapen los errores y devuelvan el código HTTP y formato correctos.
- Que el **JSON de salida** tenga la estructura esperada.

Todo eso, en cada test. Por eso un solo test de integración cubre mucho terreno — y por eso son tan valiosos.

### 12.6 La diferencia con un test unitario del service

Ya vimos en la sección 11 cómo testear el service mockeando el repo. **¿Cuál es la diferencia con esto?**

| Aspecto | Unitario del Service | Integración con Supertest |
|---|---|---|
| Qué entra | Llamada directa al método del service | Request HTTP |
| Qué se prueba | Solo la lógica del service | Cadena completa: router + controller + service |
| Qué se mockea | Repository | Repository |
| Velocidad | Más rápido | Un poquito más lento (parsing HTTP de Supertest) |
| Cubre validaciones del controller | ❌ No | ✓ Sí |
| Cubre middlewares de error | ❌ No | ✓ Sí |
| Cubre el JSON de respuesta | ❌ No | ✓ Sí |

**Conclusión:** **no se reemplazan, se complementan.** Los tests unitarios del service prueban la lógica fina en aislamiento. Los de integración verifican que la cadena HTTP completa funcione. Para el TP2 conviene tener ambos.

---

## 13. 🔴 El patrón `buildTestApp`: cómo se arma una app testeable

El test del `productos.test.js` importa una función `buildTestApp` que **arma una versión especial de la app de Express** para los tests. Esta función vive en `tests/integracion/utils/buildApp.js`.

### 13.1 El código

```js
import express from "express"
import { ProductoController } from "../../../server/controllers/ProductoController.js"
import { ProductoService } from "../../../server/services/ProductoService.js"
import { notFoundHandler } from "../../../server/middlewares/notFoundHandler.js"
import { errorHandler } from "../../../server/middlewares/errorHandler.js"

export function buildTestApp(productoRepository) {

    // Inyección de dependencias: el repo mockeado va al service, el service al controller
    const productoService = new ProductoService({ productoRepository })
    const productoController = new ProductoController({ productoService })

    // Armo una app de Express limpia
    const app = express()
    app.use(express.json())   // para parsear bodies JSON

    // Defino las rutas a mano (más simples que el router real)
    const router = express.Router()
    router.route("/")
        .get((req, res, next) => productoController.findAll(req, res, next))
        .post((req, res, next) => productoController.create(req, res, next))
    router.route("/:id")
        .get((req, res, next) => productoController.findById(req, res, next))
        .put((req, res, next) => productoController.update(req, res, next))
        .delete((req, res, next) => productoController.delete(req, res, next))

    app.use("/productos", router)

    // Middlewares de cierre
    app.use(notFoundHandler)
    app.use(errorHandler)

    return app
}
```

### 13.2 Qué hace, paso a paso

1. **Recibe el `productoRepository` como parámetro.** Ese repository va a ser **un mock** (un objeto con `jest.fn()` en cada método). Esa es la pieza que el test controla desde afuera.
2. **Inyecta el mock al service**, luego el service al controller. La cadena de inyección de dependencias completa.
3. **Crea una app de Express limpia** y le define las rutas (sin pasar por el `router.js` real del proyecto — más sobre esto abajo).
4. **Registra los middlewares de manejo de errores** (`notFoundHandler` y `errorHandler`). Sin estos, las rutas inexistentes no devolverían 404 con JSON y los errores no se transformarían en responses HTTP correctas.
5. **Devuelve la app.** Lista para Supertest.

### 13.3 Tres diferencias clave con la app real

**1. No incluye `errorLogger`.**

Mirá el `server/app.js` real:
```js
app.use(notFoundHandler)
app.use(errorLogger)      // ← ESTE
app.use(errorHandler)
```

Y el `buildTestApp`:
```js
app.use(notFoundHandler)
app.use(errorHandler)     // ← errorLogger no está
```

**¿Por qué?** El `errorLogger` imprime los errores a la consola con `console.error`. Durante los tests, varios casos esperan errores (probar que un POST inválido tire 422, por ejemplo). Si el errorLogger estuviera activo, la salida de `npm test` se llenaría de mensajes de error rojos asustadores, aunque los tests **estén pasando**. Sacarlo mantiene la consola limpia.

**2. No incluye CORS ni Swagger.**

Los tests no necesitan CORS (no hay frontend pegándole desde otro dominio) ni Swagger (no estamos probando la doc). Sacarlos hace el setup más liviano.

**3. No usa el `router.js` real, define rutas inline.**

El `router.js` real importa el `ProductoRoutes`, que adentro hace `new ProductoController()` **sin parámetros** — y entonces el controller usa los defaults del constructor. Eso significa que el repository sería el real, no el mock. Para evitar eso, el `buildTestApp` arma las rutas manualmente, usando el **controller que recibió el mock inyectado**.

> **🟡 ¿Se podría refactorizar el `router.js` real para aceptar inyección?**
> Sí, y sería una mejora. La cátedra optó por la versión más simple (rutas en archivos sin inyección) para no complicar el aprendizaje. En proyectos profesionales se hace así: el router también recibe el controller como parámetro.

### 13.4 Lo importante: misma forma, dependencias controladas

La app que devuelve `buildTestApp` se comporta **exactamente igual** que la app real **desde el punto de vista del HTTP**: mismas rutas, mismos códigos de estado, mismos formatos de JSON, mismo manejo de errores. La única diferencia es **de dónde vienen los datos**: del repo mockeado, no de la base.

Eso es lo que hace que Supertest pueda golpear esa app con `request(app).get(...)` y obtener responses realistas, pero controladas.

---

## 14. 🟡 Tests de integración con Postman (alternativa)

Postman lo venís usando desde la semana 3 como **cliente HTTP** para pegarle a tu backend mientras lo desarrollás. Pero Postman tiene una sección que probablemente todavía no usaste: **scripts** con código JavaScript que se ejecutan automáticamente para verificar las responses. Eso lo convierte en una herramienta de testing de integración.

### 14.1 La idea

En cada request de Postman podés escribir código en la pestaña **"Scripts"** (subpestaña "Post-response", o "Tests" en versiones más viejas) que se ejecuta **después de recibir la respuesta**. Ese código tiene acceso a la response y puede usar funciones tipo `pm.test(...)` para hacer asserts, muy parecido a Jest.

```js
pm.test("El status es 200", function () {
    pm.response.to.have.status(200)
})

pm.test("El body es success", function () {
    const body = pm.response.json()
    pm.expect(body.status).to.eql("success")
})
```

Sintaxis distinta a Jest, pero conceptualmente el mismo modelo: bloques nombrados que afirman cosas sobre la response.

### 14.2 El patrón del MegaSuper: scripts a nivel colección con switch

El repo de la clase tiene una colección Postman (`postman/Producto-CRUD.postman_collection.json`) con 18 requests. En vez de poner scripts en cada request por separado, **toda la lógica de testing vive en un único script a nivel colección**, con un `switch` que ramifica según el nombre del request.

Estructura del patrón:

```js
// 1. Identificar qué request se acaba de ejecutar
const requestName = pm.info.requestName
let body = null
try {
    body = pm.response.json()
} catch (error) {
    body = null
}

// 2. Funciones helper reutilizables
const ensureStatus = (expectedStatus) => {
    pm.test(`Status ${expectedStatus}`, function () {
        pm.response.to.have.status(expectedStatus)
    })
}

const ensureBodySuccess = () => {
    pm.test("Body success valido", function () {
        pm.expect(body).to.be.an("object")
        pm.expect(body.status).to.eql("success")
        pm.expect(body).to.have.property("data")
    })
}

const ensureBodyFail = () => {
    pm.test("Body fail valido", function () {
        pm.expect(body).to.be.an("object")
        pm.expect(body.status).to.eql("fail")
        pm.expect(body.message).to.be.a("string").and.not.empty
    })
}

const ensurePaginacion = (expectedPage, expectedLimit) => {
    pm.test("Paginacion valida", function () {
        pm.expect(body).to.have.property("paginacion")
        pm.expect(body.paginacion.numeroPagina).to.eql(expectedPage)
        pm.expect(body.paginacion.limitePorPagina).to.eql(expectedLimit)
    })
}

// 3. Switch: para cada request, qué asserts correr
switch (requestName) {
    case "GET /productos - listar":
        ensureStatus(200)
        ensureBodySuccess()
        pm.test("data es array", function () {
            pm.expect(Array.isArray(body.data)).to.eql(true)
        })
        ensurePaginacion(1, 10)
        break

    case "POST /productos - crear":
        ensureStatus(201)
        ensureBodySuccess()
        pm.test("crea producto con id", function () {
            pm.expect(body.data).to.have.property("id")
        })
        // Guardamos el id creado para usarlo en otros requests
        pm.collectionVariables.set("productoId", body.data.id)
        break

    case "POST /productos - nombre duplicado":
        ensureStatus(409)
        ensureBodyFail()
        pm.test("mensaje de duplicado", function () {
            pm.expect(body.message.toLowerCase()).to.include("existe")
        })
        break

    // ... un case por cada request

    default:
        pm.test("Request no contemplado por el script general", function () {
            pm.expect.fail(`No hay validaciones definidas para: ${requestName}`)
        })
}
```

### 14.3 Ventajas de este patrón

1. **No duplicás código de validación.** Los helpers (`ensureStatus`, `ensureBodySuccess`, etc.) se reutilizan en todos los cases.
2. **Toda la lógica de testing está en un solo lugar** (el script de colección), no diseminada en 18 requests distintos.
3. **Variables de colección** (`pm.collectionVariables.set/get`) permiten que un request "deje" información para los siguientes — útil para encadenar: crear un producto, guardar su id, después actualizarlo, después borrarlo.

### 14.4 🔴 Diferencias críticas vs Supertest

Postman como herramienta de testing **se parece** a Supertest pero tiene **dos diferencias estructurales** que cambian todo:

| Aspecto | Supertest | Postman |
|---|---|---|
| Necesita servidor real corriendo | ❌ No | ✓ Sí (`npm start` antes) |
| Puede mockear dependencias | ✓ Sí (cualquier capa) | ❌ No |
| Corre en CI/CD automáticamente | ✓ Trivial | Requiere Newman + setup |
| Útil para pruebas exploratorias | Limitado | ✓ Excelente |
| Test de errores de validación | ✓ Sí | ✓ Sí |
| Velocidad | Milisegundos | Centésimas a décimas de segundo |

**El punto crítico:** **Postman le pega a un servidor real**. Eso significa que:

- Tenés que **levantar la aplicación** antes de correr los tests. Si te olvidás, los tests fallan con timeouts o "no se pudo conectar".
- Los tests usan **la base de datos real** (o el almacenamiento en memoria, en el caso del MegaSuper actual). No podés simular "qué pasa si el repository devuelve null" — el repository es el real.
- Si la base tiene datos viejos, los tests pueden fallar. Por eso la colección tiene un request `POST /productos/seed` al inicio que carga datos limpios.

**Cuándo conviene cada uno:**

- **Supertest** → tests automatizados como parte del flujo de CI/CD. Tests que corren en cada commit/PR. Tests donde necesitás mockear dependencias.
- **Postman** → pruebas manuales mientras desarrollás. Verificar que un endpoint en un ambiente externo (staging, producción) responde como esperás. Documentación viva de la API. Tests de aceptación.

> **🟡 Anécdota pedagógica:** Valentín durante la grabación lanza la colección de Postman **sin levantar el servidor** y los tests fallan. Después se ríe diciendo "yo una de las cosas que le dije era que si nosotros no levantábamos la aplicación, los tests no íbamos a poder testear nada con Postman". Es exactamente la diferencia que destaca este patrón.

> **🎯 Para el parcial, si te preguntan:**
> *¿Cuál es la diferencia principal entre tests de integración con Supertest y con Postman?*
> Supertest **simula los requests HTTP dentro del mismo proceso de Node**, por lo que la app no necesita estar corriendo en un puerto y se pueden inyectar mocks de las dependencias internas (como el repository). Postman **hace requests HTTP reales** contra un servidor que tiene que estar levantado, por lo que no se puede mockear nada interno y la app se prueba "tal cual" corre. Supertest es ideal para tests automatizados en CI/CD; Postman es más útil para pruebas manuales y exploratorias.

---

## 15. 🟢 Mención: CI/CD (adelanto de la semana 13)

Valentín cierra la parte de testing comentando algo que no va al fondo ahora pero que vale la pena tener en el radar: **los tests con Supertest se pueden asociar al flujo de CI/CD**. La idea:

- Cada vez que hacés un **push a `main`** o abrís un **pull request**, GitHub Actions (o similar) corre `npm test` automáticamente.
- Si los tests pasan, el PR queda habilitado para mergear.
- Si fallan, GitHub te avisa y nadie puede mergear código roto.

Esto se va a ver formalmente en la **semana 13** (clase del martes 23/06) cuando se hable de despliegue, CI/CD y Dockerización. Para esa altura ya vas a tener tests escritos y podrás engancharlos al pipeline.

**Por qué importa para hoy:** **escribir los tests pensando que algún día van a correr en CI te empuja a hacerlos buenos**. Tests rápidos, deterministas, que no requieren intervención manual, que no dependen del ambiente local. Todos esos atributos son los que un test "para CI" necesita — y son atributos que también hacen al test bueno cuando lo corrés en tu compu.

---

## 16. 🟡 Lista de chequeo: cómo armar tu suite de tests para TP2

Te dejo un mapa práctico de qué tests deberías tener en el TP2 (Sweet Medical). Sirve como guía para no quedarte corto.

### 16.1 Tests unitarios del dominio (`tests/unitarios/Dominio/*.test.js`)

Por cada clase del dominio (`Turno`, `Medico`, `Paciente`, `Especialidad`, `Plan`, etc.), un archivo de tests con:

- Tests del **constructor** (caso feliz + cada validación con `toThrow`).
- Tests de cada **método de negocio** (caso feliz + casos edge).
- Sin mocks (el dominio no debería tener dependencias externas).

### 16.2 Tests unitarios de los services (`tests/unitarios/Services/*.test.js`)

Por cada service (`TurnoService`, `MedicoService`, etc.):

- `beforeEach` que arma un mock del repository correspondiente.
- Tests por cada método del service (un describe por método).
- Cada test configura el mock para el caso específico y verifica:
  - El resultado del service.
  - Las llamadas al mock (con qué argumentos, cuántas veces).
- Casos negativos: errores de validación que **no** deberían llegar al repository.

### 16.3 Tests de integración (`tests/integracion/*.test.js`)

Por cada recurso de la API (`turnos`, `medicos`, `pacientes`, etc.):

- Un `buildTestApp(...repos)` que arma una app con los repos mockeados.
- Tests por cada endpoint y cada código de respuesta esperado (200, 201, 400, 404, 409, 422).
- Verificación de la estructura del JSON de respuesta.
- Verificación de los códigos de estado.
- Verificación de las llamadas a los repos mockeados.

### 16.4 Colección Postman para pruebas manuales

- Una colección con todos los endpoints.
- Scripts a nivel colección con asserts básicos por endpoint.
- Un endpoint `/seed` para cargar datos de prueba.
- Variables de colección para encadenar requests.

### 16.5 ¿Cuántos tests necesitás para que la consigna del TP2 esté cubierta?

La consigna del TP2 dice: *"Implementación de los Test Unitarios de la capa de servicios y de la capa de dominio"*. La cantidad concreta queda a criterio del equipo, pero apuntá a:

- **Cobertura razonable de happy paths**: cada método público tiene al menos un test que lo prueba con datos válidos.
- **Cobertura de los caminos de error principales**: cada validación o caso negativo del que el service "se entera" (NotFound, Conflict, BadRequest, UnprocessableEntity) está cubierto.
- **No hace falta cubrir cada permutación posible.** El testing es "lo más eficiente posible" — apuntá a los casos donde un bug futuro sería costoso.

Un orden de magnitud razonable: si tu Sweet Medical tiene 5 services con 4-5 métodos cada uno, podrías tener entre **40 y 80 tests unitarios** (dominio + services) y entre **20 y 40 tests de integración**. Es un volumen importante pero alcanzable.

---

## 17. Checkpoint

Probate las siguientes preguntas. Si en alguna dudás, volvé a la sección correspondiente del apunte. Las respuestas modelo van a estar en `complemento-semana6-practica.md` cuando lo generemos.

1. ¿Por qué se dice que el testing "no resuelve problemas de hoy, sino de mañana"? Dá un ejemplo concreto.
2. ¿Cuáles son las dos dimensiones que diferencian los tres niveles de la pirámide de tests? Definí cada nivel.
3. ¿Qué hace la flag `--experimental-vm-modules` en el script de test y por qué es necesaria en este proyecto?
4. ¿Por qué se configura `testEnvironment: "node"` en Jest? ¿Qué pasaría si no se configurara?
5. Explicá el patrón AAA. Dá un ejemplo con código de un test que cubra los tres pasos claramente.
6. ¿Qué diferencia hay entre `toBe` y `toEqual`? Dá un caso donde elegirías cada uno.
7. ¿Por qué `toThrow` requiere envolver la expresión bajo prueba en una arrow function? Explicá qué pasa si no se envuelve.
8. ¿Qué es la inyección de dependencias? Mostrá la diferencia entre la firma vieja (`new ProductoService()`) y la nueva (`new ProductoService({ productoRepository })`) y explicá por qué la nueva es necesaria para testear.
9. ¿Por qué `app.js` y `server.js` están separados en el repo? ¿Qué pasaría si los tests importaran `server.js` directamente?
10. Explicá la diferencia entre `mockReturnValue`, `mockResolvedValue` y `mockImplementation`. ¿Cuándo usarías cada uno?
11. ¿Por qué los tests del `ProductoService` mockean el `ProductoRepository` en lugar de instanciar el repositorio real?
12. En un test de Supertest, ¿qué tres cosas estás verificando simultáneamente cuando hacés `expect(response.status).toBe(200)` + `expect(response.body.data)...`?
13. ¿Por qué el `buildTestApp` no incluye el `errorLogger`? ¿Qué pasaría si lo incluyera?
14. ¿Cuál es la diferencia conceptual entre tests con Supertest y tests con Postman? Mencioná al menos dos diferencias estructurales.
15. Si un test del service falla pero los del controller pasan, ¿qué te dice eso sobre dónde puede estar el bug? Justificá.

---

## Qué viene en la Parte 2

La Parte 2 cubre:

- **ESLint** — análisis estático de código, configuración flat config, reglas usadas en el repo, la anécdota del bug que estuvo 5 clases sin ser detectado, y `npm run lint`.
- **OpenAPI / Swagger** — documentación profesional de la API REST, estructura básica (info / paths / components), schemas y `$ref` reutilizables, publicación con `swagger-ui-express` en `/api-docs`. Esto **no fue dictado en vivo** por Valentín pero está en las slides oficiales y en el repo, y la consigna del TP2 lo pide explícitamente.

---

**FIN DEL APUNTE MAESTRO — SEMANA 6 PRÁCTICA, PARTE 1**



