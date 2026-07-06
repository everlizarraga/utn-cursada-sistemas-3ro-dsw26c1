# Recorrido Capas — Punto 6

## La capa Domain

> **Sobre este documento:** Sexto punto del recorrido. Llegamos al corazón del negocio: las entidades. Vamos a ver `Producto.js` y `Descuento.js`, cómo una entidad se auto-valida en el constructor, por qué las reglas propias de una entidad viven en ella misma, y cómo se aplica polimorfismo para manejar distintos tipos de descuentos (conexión directa con Paradigmas). Al final hacemos un ejercicio con los **dos bugs** que tiene `DescuentoPorCantidad` en el repo — uno lo mencioné yo en el mapeo inicial, el otro salió cuando lo miré con más detalle.
>
> **De dónde venís:** Del Punto 5 sabés que el Repository almacena instancias de `Producto`. Pero, ¿qué es un `Producto`? ¿Por qué se instancia con `new Producto(...)` y no es simplemente un objeto literal? Esas son las preguntas que responde este punto.

---

## 1. Qué es la capa Domain 🔴

El Domain es **el corazón del sistema**. Son las entidades del negocio con sus reglas propias. Cuando Valentín decía en clase "esta es la capa que vienen trabajando desde Paradigmas", se refería exactamente a esto: las clases con propiedades y comportamientos que modelan conceptos del mundo real (o del negocio).

En el MegaSuper, las entidades son:

- **`Producto`** — el objeto central. Tiene nombre, precio, cantidad, categoría, y puede tener descuentos aplicados.
- **`Descuento`** — una familia de objetos polimórficos: descuento fijo, porcentual, por cantidad. Cada tipo calcula su valor a descontar de distinta manera.

### Responsabilidades del Domain

1. **Definir las entidades del negocio** como clases con propiedades y métodos.
2. **Auto-validar en el constructor.** Garantizar que una entidad nunca exista en estado inválido.
3. **Contener la lógica pura de cada entidad.** Por ejemplo, `producto.precioFinal()` calcula el total aplicando descuentos — esa es lógica del producto, no del Service.
4. **Ser independiente de la infraestructura.** No sabe de HTTP, Express, bases de datos, JSON. Podrías usar estas clases en un script standalone, en un test, en otro framework, y funcionarían igual.

### Qué NO hace

- **No sabe quién lo usa.** No le importa si lo invoca un Controller, un Service, un test, o un script.
- **No se persiste a sí mismo.** No tiene método `guardar()` ni sabe que existe una base de datos.
- **No conoce otras entidades fuera de las que usa en sus métodos.** `Producto` conoce `Descuento` porque lo usa en `precioFinal()`, pero no sabe que existe `Carrito` o `Usuario`.

---

## 2. El archivo `Producto.js` desarmado 🔴

```js
// server/domain/Producto.js

import { UnprocessableEntityError } from "../errors/AppError.js"

export class Producto {
  id;
  nombre;
  precio;
  cantidad;
  categoria;
  descuentos;

  constructor(nombre, precio, cantidad, categoria) {
    this.validarNombre(nombre);
    this.validarPrecio(precio);
    this.validarCantidad(cantidad);
    this.validarCategoria(categoria);

    this.nombre = nombre.trim();
    this.precio = precio;
    this.cantidad = cantidad;
    this.categoria = categoria.trim();
    this.descuentos = [];
  }

  precioFinal() {
    const precioBaseTotal = this.precio * this.cantidad;

    const precioFinal = this.descuentos.reduce((precioAnterior, descuento) => {
      const valorDescuento = descuento.valorDescontado(this);

      if (!Number.isFinite(valorDescuento) || valorDescuento < 0) {
        throw new UnprocessableEntityError("El descuento aplicado no es válido");
      }

      return precioAnterior - valorDescuento;
    }, precioBaseTotal);

    return Math.max(0, precioFinal);
  }

  agregarDescuento(nuevoDescuento) {
    if (!nuevoDescuento || typeof nuevoDescuento.valorDescontado !== "function") {
      throw new UnprocessableEntityError("El descuento es inválido");
    }

    this.descuentos.push(nuevoDescuento);
  }

  agregarDecuento(nuevoDescuento) {
    this.agregarDescuento(nuevoDescuento);
  }

  validarNombre(nombre) { ... }
  validarPrecio(precio) { ... }
  validarCantidad(cantidad) { ... }
  validarCategoria(categoria) { ... }
}
```

Vamos por partes.

---

## 3. Los atributos declarados 🟡

```js
export class Producto {
  id;
  nombre;
  precio;
  cantidad;
  categoria;
  descuentos;

  constructor(...) { ... }
```

Eso `id;` sin asignación al principio de la clase son **class fields**. Es una sintaxis moderna de JavaScript que declara los atributos antes del constructor.

**¿Para qué sirve declararlos si no se les asigna valor?**

- **Documentación.** Al leer la clase, ves de un vistazo qué atributos tiene.
- **Herramientas.** Editores como VS Code aprovechan esto para ofrecer autocompletado.
- **Claridad.** Hace explícito cuáles son los atributos "oficiales" de la entidad.

En clase 3 no usabas esto — las propiedades se creaban con `this.x = ...` adentro del constructor. Funciona igual. La sintaxis de class fields es más declarativa pero no es obligatoria.

---

## 4. El constructor: auto-validación 🔴

```js
constructor(nombre, precio, cantidad, categoria) {
    this.validarNombre(nombre);
    this.validarPrecio(precio);
    this.validarCantidad(cantidad);
    this.validarCategoria(categoria);

    this.nombre = nombre.trim();
    this.precio = precio;
    this.cantidad = cantidad;
    this.categoria = categoria.trim();
    this.descuentos = [];
}
```

**Dos fases claras:**

### Fase 1: validar todo lo que entra

Cada validación es un método que tira `UnprocessableEntityError` si el dato no cumple la regla. Si cualquiera de las validaciones falla, **el constructor nunca llega a asignar los atributos**.

Eso es la idea central del Domain:

> **Una entidad nunca puede existir en estado inválido.** Si las validaciones no pasan, el objeto no se crea — se tira error.

### Fase 2: asignar atributos

Si todas las validaciones pasaron, asignamos:

- **`this.nombre = nombre.trim()`** — sanitización: quitamos espacios al principio/final.
- **`this.precio = precio`** — asignación directa.
- **`this.cantidad = cantidad`** — asignación directa.
- **`this.categoria = categoria.trim()`** — sanitización.
- **`this.descuentos = []`** — un array vacío. Los descuentos se agregan después con `agregarDescuento`.

**Notá:** el `id` **no se asigna en el constructor**. Queda `undefined` hasta que el Repository lo asigne al guardar. Ese es el patrón: el Domain crea entidades sin id, el Repository les asigna uno al persistirlas.

---

## 5. Los métodos de validación 🟡

```js
validarNombre(nombre) {
    if (typeof nombre !== "string" || nombre.trim().length === 0) {
      throw new UnprocessableEntityError("El nombre del producto es obligatorio");
    }
}

validarPrecio(precio) {
    if (!Number.isFinite(precio) || precio <= 0) {
      throw new UnprocessableEntityError("El precio debe ser un número mayor a 0");
    }
}

validarCantidad(cantidad) {
    if (!Number.isInteger(cantidad) || cantidad <= 0) {
      throw new UnprocessableEntityError("La cantidad debe ser un entero mayor a 0");
    }
}

validarCategoria(categoria) {
    if (typeof categoria !== "string" || categoria.trim().length === 0) {
      throw new UnprocessableEntityError("La categoría del producto es obligatoria");
    }
}
```

**Notá que estas validaciones son más laxas que las del Service:**

- Service: nombre debe tener **al menos 3 caracteres** (`.trim().length < 3`).
- Domain: nombre solo debe ser string no vacío (`.trim().length === 0`).

**¿Por qué el Domain es más permisivo?**

Porque la regla "el nombre debe tener al menos 3 caracteres" es una **política del negocio actual**, no una regla intrínseca del concepto "Producto". Mañana la cátedra podría decir "actualicen la regla: mínimo 5 caracteres" — y eso cambia en el Service. El Domain se queda con lo mínimo que requiere la entidad: "tiene que ser un string no vacío, porque si no, no hay producto".

Pensalo así:

- **Domain:** reglas **esenciales**. Sin esto, no tiene sentido la entidad. "Un producto sin nombre no es un producto".
- **Service:** reglas **políticas**. Con esto, la app cumple con las expectativas del negocio. "Para esta cátedra, el nombre tiene al menos 3 letras".

Si cambiaran las políticas, solo cambia el Service. El Domain no se toca.

> **Nota:** en el caso de validar `nombre.trim().length === 0` y `nombre.trim().length < 3`, efectivamente la validación del Service es **más estricta** que la del Domain. Si el nombre tiene 2 caracteres, el Service lo rechaza pero el Domain lo aceptaría. Eso está bien: si el flujo siempre pasa por el Service primero, la validación del Domain funciona como red de seguridad para invariantes esenciales, mientras el Service aplica las políticas actuales.

---

## 6. `precioFinal()` — la lógica de negocio de Producto 🔴

Este es el método que justifica la existencia del Domain. Calcula el precio total del producto aplicando todos los descuentos.

```js
precioFinal() {
    const precioBaseTotal = this.precio * this.cantidad;

    const precioFinal = this.descuentos.reduce((precioAnterior, descuento) => {
      const valorDescuento = descuento.valorDescontado(this);

      if (!Number.isFinite(valorDescuento) || valorDescuento < 0) {
        throw new UnprocessableEntityError("El descuento aplicado no es válido");
      }

      return precioAnterior - valorDescuento;
    }, precioBaseTotal);

    return Math.max(0, precioFinal);
}
```

**Análisis:**

### Paso 1: calcular precio base total

```js
const precioBaseTotal = this.precio * this.cantidad;
```

Si el producto tiene precio 2500 y cantidad 3, el precio base total es 7500.

### Paso 2: aplicar cada descuento

```js
const precioFinal = this.descuentos.reduce((precioAnterior, descuento) => {
    const valorDescuento = descuento.valorDescontado(this);
    // validación...
    return precioAnterior - valorDescuento;
}, precioBaseTotal);
```

Usa `reduce` para ir aplicando descuentos uno a uno:

- **Valor inicial:** `precioBaseTotal` (7500 en el ejemplo).
- **Para cada descuento:** le pide a ese descuento su `valorDescontado(this)`, resta del precio anterior.
- **Resultado:** el precio después de aplicar todos los descuentos.

El método de cada descuento (`valorDescontado`) es polimórfico — cada tipo de descuento lo calcula distinto. Lo vas a ver abajo.

### Paso 3: validar el descuento

```js
if (!Number.isFinite(valorDescuento) || valorDescuento < 0) {
    throw new UnprocessableEntityError("El descuento aplicado no es válido");
}
```

Defensa: si el descuento devuelve algo raro (NaN, negativo), tira error. No queremos que un descuento mal implementado corrompa el cálculo.

### Paso 4: garantizar que el precio no sea negativo

```js
return Math.max(0, precioFinal);
```

Si los descuentos son más grandes que el precio base, en vez de dar un número negativo, devolvemos 0. Tiene sentido del negocio: no regalás plata a alguien que compra un producto con mucho descuento.

### Ejemplo concreto

Producto: Cocacola, precio 2500, cantidad 3 → precioBaseTotal = 7500.

Descuentos aplicados:
- DescuentoFijo(500) → valorDescontado = 500
- DescuentoPorcentual(10) → valorDescontado = 7500 × 0.10 = 750

Ejecución de `reduce`:
- Inicio: precioAnterior = 7500
- Primer iteración: 7500 - 500 = 7000
- Segunda iteración: 7000 - 750 = 6250

Resultado: `Math.max(0, 6250) = 6250`.

Ese es el precio final de la Cocacola con esos descuentos.

---

## 7. `agregarDescuento` y el typo histórico 🟡

```js
agregarDescuento(nuevoDescuento) {
    if (!nuevoDescuento || typeof nuevoDescuento.valorDescontado !== "function") {
      throw new UnprocessableEntityError("El descuento es inválido");
    }

    this.descuentos.push(nuevoDescuento);
}

agregarDecuento(nuevoDescuento) {  // ← typo: le falta una 's'
    this.agregarDescuento(nuevoDescuento);
}
```

**`agregarDescuento`** es el método correcto:

- Chequea que el descuento tenga un método `valorDescontado` (que sea un objeto polimórfico válido).
- Si está bien, lo agrega a la lista.

**`agregarDecuento`** es un alias con typo mantenido por compatibilidad. El typo ("Decuento" en vez de "Descuento") viene de clases anteriores donde se escribió mal por primera vez y quedó usado en varios lugares. Al dejarlo como alias que delega al correcto, se evita romper código viejo que ya usa el typo.

**Patrón:** si descubrís un typo importante en un método público, podés dejar el nombre viejo como **alias deprecado** que llama al nuevo. Así mantenés compatibilidad sin perpetuar el error.

### Validación con "duck typing"

Fijate cómo se valida el descuento:

```js
if (!nuevoDescuento || typeof nuevoDescuento.valorDescontado !== "function") {
```

No se usa `instanceof Descuento` (ni existe la clase base `Descuento`). Se chequea **que tenga un método `valorDescontado`**. Si lo tiene, se lo considera válido.

Eso se llama **duck typing** ("si camina como pato y hace cuac como pato, es un pato"). Es típico de JavaScript, que al ser dinámico favorece chequear capacidades en vez de tipos concretos.

**Ventaja:** podés agregar nuevos tipos de descuento sin heredar de nada. Solo tenés que asegurarte de que implementan `valorDescontado(producto)`.

---

## 8. El polimorfismo de descuentos 🔴

Ahora saltamos al archivo `Descuento.js`:

```js
// server/domain/Descuento.js

export class DescuentoFijo {
  constructor(valor) {
    this.valor = valor;
  }

  valorDescontado(_producto) {
    return this.valor;
  }
}

export class DescuentoPorcentual {
  constructor(porcentaje) {
    this.porcentaje = porcentaje; // 20
  }

  valorDescontado(producto) {
    return producto.cantidad * producto.precio * (this.porcentaje / 100);
  }
}

export class DescuentoPorCantidad {
  constructor(cantidadComprada, cantidadPagada) {
    this.cantidadComprada = cantidadComprada
    this.cantidadPagada = cantidadPagada
  }

  valorDescontado(producto) {
    const unidadesPagadas = Math.floor(cantidad / this.cantidadComprada) * this.cantidadPagada + producto.cantidad % this.cantidadComprada;
    return unidadesPagadas * producto.precio;
  }
}
```

**Tres clases distintas, misma interfaz.** Todas tienen un método `valorDescontado(producto)` que devuelve cuánto hay que descontar. Eso es **polimorfismo**: la misma operación (calcular descuento) se implementa distinto según el tipo.

### DescuentoFijo

```js
valorDescontado(_producto) {
    return this.valor;
}
```

Siempre devuelve el mismo valor, independientemente del producto. Si el descuento es 500, descuenta 500. Notá el `_producto` con underscore: es una convención para indicar "recibo este parámetro pero no lo uso".

### DescuentoPorcentual

```js
valorDescontado(producto) {
    return producto.cantidad * producto.precio * (this.porcentaje / 100);
}
```

Calcula el porcentaje del precio total:

- Precio base: `producto.cantidad * producto.precio`.
- Multiplicado por el porcentaje como decimal.

Si el producto vale 7500 (2500 × 3) y el descuento es 10%, el valor descontado es 750.

### DescuentoPorCantidad (el polémico)

Este es el que implementa "X por Y" (ej: "3 por 2" — comprás 3, pagás 2). Y tiene **dos bugs**.

---

## 9. Ejercicio: ¿qué le ves mal a `DescuentoPorCantidad`? 🔴

Antes de seguir leyendo, mirá el código otra vez:

```js
export class DescuentoPorCantidad {
  constructor(cantidadComprada, cantidadPagada) {
    this.cantidadComprada = cantidadComprada
    this.cantidadPagada = cantidadPagada
  }

  valorDescontado(producto) {
    const unidadesPagadas = Math.floor(cantidad / this.cantidadComprada) * this.cantidadPagada + producto.cantidad % this.cantidadComprada;
    return unidadesPagadas * producto.precio;
  }
}
```

Parate 30 segundos. Mirá el código. **¿Qué le ves mal?**

Tomate tu tiempo.

---

### Bug 1: `cantidad` sin prefijo

```js
const unidadesPagadas = Math.floor(cantidad / this.cantidadComprada) * ...
//                                  ^^^^^^^^
//                                  ¿de dónde sale esta variable?
```

La variable `cantidad` no está declarada en ningún lugar. Debería ser `producto.cantidad`. Tal como está, si este método se ejecuta:

- Si está en modo estricto (que `"type": "module"` de ES6 implica por defecto): tira `ReferenceError: cantidad is not defined`.
- Si por algún motivo está en modo no-estricto: buscaría `cantidad` en el scope global y encontraría `undefined`, lo que haría el cálculo devolver `NaN`.

**Arreglo:** cambiar `cantidad` por `producto.cantidad`.

### Bug 2: el método devuelve lo que pagás, no lo que te descontás

Este bug es más sutil y lo agarré cuando revisé el código con más detalle. Fijate:

El método se llama **`valorDescontado`**. Por convención (y por el uso en `precioFinal()`), tiene que devolver **cuánto se le resta al precio total**. Mirá cómo lo usa `Producto`:

```js
precioFinal = this.descuentos.reduce((precioAnterior, descuento) => {
    const valorDescuento = descuento.valorDescontado(this);
    return precioAnterior - valorDescuento;  // ← se RESTA
}, precioBaseTotal);
```

O sea, si el descuento "3 por 2" se aplica a un producto con cantidad 10, el valor descontado debería ser lo que **te ahorraste**, no lo que **pagás**.

Veamos la fórmula (arreglando el bug 1):

```js
const unidadesPagadas = Math.floor(producto.cantidad / this.cantidadComprada) * this.cantidadPagada + producto.cantidad % this.cantidadComprada;
```

Con `cantidadComprada = 3`, `cantidadPagada = 2`, `producto.cantidad = 10`:

- `Math.floor(10 / 3) = 3` — tres grupos completos de 3.
- `3 * 2 = 6` — en esos 3 grupos, pagás 2 por cada uno, total 6.
- `10 % 3 = 1` — queda 1 unidad suelta (no completa un grupo).
- `6 + 1 = 7` — pagás 7 unidades.

OK, esa cuenta está bien calculada: **pagás 7 unidades de las 10 compradas, con ese descuento**. Lo que está mal es lo que hace después:

```js
return unidadesPagadas * producto.precio;
//     ^^^^^^^^^^^^^^^^
//     devuelve lo que PAGÁS, no lo que DESCONTÁS
```

Si `producto.precio = 1000`, devuelve `7 * 1000 = 7000`.

Pero el método tendría que devolver **cuánto te descontaron**: `(10 - 7) * 1000 = 3 * 1000 = 3000`.

### Qué pasa si ejecutás este código con ambos bugs

Bug 1 primero: al no estar `cantidad` declarada, tira `ReferenceError`. El `reduce` de `precioFinal` propaga el error. El Service lo recibe. El Controller lo convierte en 500 (porque no es ninguno de los errores esperados).

Si arreglás solo el bug 1 (cambiás `cantidad` por `producto.cantidad`), ejecuta sin tirar error pero calcula mal:

- Producto 1000 × 10 = precio base 10000.
- `valorDescontado` devuelve 7000 (mal — debería ser 3000).
- `precioFinal` = 10000 - 7000 = 3000. 

Pero el precio correcto con el descuento "3 por 2" debería ser 7 × 1000 = 7000 (pagás 7 unidades). Tendrías que descontar 3000, no 7000.

### Arreglo correcto de ambos bugs

```js
valorDescontado(producto) {
    const unidadesPagadas = Math.floor(producto.cantidad / this.cantidadComprada) * this.cantidadPagada 
                          + producto.cantidad % this.cantidadComprada;
    const unidadesGratis = producto.cantidad - unidadesPagadas;
    return unidadesGratis * producto.precio;
}
```

Con esto:
- `unidadesPagadas = 7` (lo que ya calculaba).
- `unidadesGratis = 10 - 7 = 3`.
- `valorDescontado = 3 * 1000 = 3000`.

El `precioFinal()` sería `10000 - 3000 = 7000`. Correcto.

### Por qué te muestro esto

**Porque el código del profe no es sagrado.** El repo que te dan tiene bugs, y parte de tu trabajo como developer es mirarlo con ojo crítico. Vos ya tenés ese ojo — se notó cuando cuestionaste cada decisión de diseño en los entrenamientos. Acá hay un ejemplo concreto para ejercitarlo en un repo "oficial".

**¿Reportás esto al profe?**

Podés. Pero no es urgente: `DescuentoPorCantidad` no se usa todavía en ningún endpoint. El Service ni siquiera tiene un método `aplicarDescuento`. Está en el repo como pieza del modelo pero no integrada. Es código "en construcción".

Si el TP pide aplicar descuentos, te vas a dar cuenta vos solo cuando lo uses. Si no pide, no afecta.

---

## 10. El Domain como modelo puro 🟡

Una característica clave del Domain es su **independencia**. Mirá los imports de `Producto.js`:

```js
import { UnprocessableEntityError } from "../errors/AppError.js"
```

Solo eso. No importa Express, no importa el Repository, no importa el Service, no importa HTTP. La única dependencia externa es el sistema de errores propio.

**Esto te permite:**

- Usar `Producto` en un test sin levantar el servidor.
- Usar `Producto` en un script separado (un seeder, un generador de datos fake).
- Copiar `Producto.js` a otro proyecto sin traer Express atrás.
- Migrar la app de Express a otro framework sin tocar el Domain.

**Comparalo con los endpoints de clase 3:** en clase 3, la "entidad producto" estaba entremezclada con Express, con Zod, con `req.body`. Si querías usar "productos" fuera de ese archivo, tenías que traer todo el contexto. El Domain resuelve ese problema aislando la entidad.

---

## 11. Para el parcial, si te preguntan 🔴

**¿Qué responsabilidad tiene la capa Domain?**

Contener las entidades del negocio con su lógica pura (reglas, validaciones, operaciones propias). Cada entidad se auto-valida en el constructor, de forma que nunca existe en estado inválido. La capa es independiente de la infraestructura (no conoce HTTP, bases de datos, frameworks).

**¿Qué significa que una entidad sea "autocontenida y validada"?**

Que tiene toda la información y los métodos necesarios para garantizar su integridad, sin depender de contexto externo. Las validaciones viven en el constructor, por lo que cualquier instancia de la clase cumple las reglas básicas del modelo. Si los datos no cumplen las reglas, el constructor tira error y el objeto no se crea.

**¿Qué es polimorfismo y cómo se aplica a los descuentos?**

Polimorfismo es la capacidad de distintas clases de responder al mismo mensaje de manera diferente. En los descuentos, todas las clases (`DescuentoFijo`, `DescuentoPorcentual`, `DescuentoPorCantidad`) implementan el método `valorDescontado(producto)`, pero cada una calcula el valor distinto. El `Producto` puede tratarlos uniformemente porque sabe que todos responden al mismo mensaje.

**¿Por qué las validaciones del Domain son más laxas que las del Service?**

Porque el Domain valida las reglas **esenciales** de la entidad (sin las cuales no tiene sentido que exista — por ejemplo, "un producto debe tener nombre"), mientras que el Service valida las reglas **políticas** del negocio actual (por ejemplo, "en este sistema el nombre debe tener al menos 3 caracteres"). Las reglas políticas pueden cambiar sin que cambie el concepto fundamental de la entidad.

---

## 12. Checkpoint

Antes de pasar al Punto 7, respondete:

1. ¿Qué hace que una entidad del Domain sea "autocontenida y validada"?
2. ¿Por qué el constructor valida antes de asignar los atributos?
3. ¿Qué sucede si las validaciones del Domain fallan? ¿Se crea el objeto?
4. Explicá cómo `precioFinal()` usa los descuentos. ¿Qué pasaría si un descuento devuelve `NaN`?
5. ¿Por qué las validaciones del Domain son más laxas que las del Service?
6. ¿Qué es el polimorfismo? ¿Cómo se aplica a los descuentos?
7. ¿Qué es "duck typing" y cómo se usa en `agregarDescuento`?
8. Nombrá los dos bugs de `DescuentoPorCantidad`. Arreglá cada uno con una línea de código.
9. ¿Por qué el Domain no importa Express, bases de datos ni el Repository?
10. Si querés agregar un `DescuentoDobleJueves` (doble descuento los jueves), ¿dónde lo implementás? ¿Qué tiene que cumplir para funcionar con `Producto`?

---

## 13. Qué viene en el Punto 7

**Punto 7: Jerarquía de errores + flujo end-to-end.** Cierre del recorrido. Vamos a ver en detalle el archivo `AppError.js` y la jerarquía de errores, cómo se comparan con el enfoque Zod de clase 3, y después — lo mejor — hacemos un recorrido **end-to-end** de distintas requests atravesando las 4 capas. Un POST que sale bien, un POST con nombre duplicado, un GET con id inexistente, un GET con page inválida. Cuando veas las 4 capas en movimiento coordinadas, se va a consolidar todo el recorrido en una imagen mental clara.

---

**FIN DEL PUNTO 6**
