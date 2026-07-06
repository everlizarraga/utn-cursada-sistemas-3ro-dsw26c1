# 📚 SEMANA 1 — PARTE 2: EJERCICIO PRÁCTICO MEGASÚPER (CÓDIGO)

**Materia:** Desarrollo de Software — UTN FRBA  
**Clase:** Sábado 28/03/2026 (Práctica)  
**Ejercicio:** MegaSúper — Plataforma de Compras en Línea

---

## 1. SETUP DE UN PROYECTO JS CON NODE

Para arrancar un proyecto JavaScript con Node, se usa **npm** (Node Package Manager):

```bash
# Inicializar un proyecto (crea package.json)
npm init

# Te hace preguntas: nombre, versión, descripción, autor, etc.
# Podés completarlas o dejar los defaults.
```

Esto genera un archivo `package.json` que describe el proyecto:

```json
{
  "name": "megasuper-ej",
  "version": "1.0.0",
  "description": "",
  "license": "ISC",
  "author": "",
  "type": "module",       // ← IMPORTANTE: habilita import/export moderno
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  }
}
```

**Dato clave:** El campo `"type": "module"` es necesario para usar la sintaxis moderna de `import/export`. Sin esto, tenés que usar `require()`.

### Estructura del proyecto

```
EJERCICIO-MEGASUPER/
├── .gitignore
├── domain.js          ← Clases del dominio (Producto, Descuentos)
├── funciones.js       ← Funciones sueltas que operan sobre listas
├── index.js           ← Main del programa (instancia objetos, prueba)
├── package.json       ← Configuración del proyecto
└── README.md
```

**Convención:** El archivo principal (main) de un proyecto JS se llama `index.js`. Los demás archivos se nombran descriptivamente (domain.js, funciones.js, etc. — el nombre lo elegís vos).

### Ejecutar el programa

```bash
node index.js
```

Esto ejecuta el código del archivo. Si hay errores, aparecen **en tiempo de ejecución** (no antes).

---

## 2. SISTEMA DE MÓDULOS: IMPORT / EXPORT

JavaScript tiene dos sistemas de módulos. La cátedra usa el moderno:

### Sistema moderno (ESM — el que usamos)

```javascript
// ── Exportar (en domain.js) ──
export class Producto { /* ... */ }
export class DescuentoFijo { /* ... */ }

// ── Importar (en index.js) ──
import { Producto, DescuentoFijo } from "./domain.js";
```

### Sistema viejo (CommonJS — mencionado pero NO usado)

```javascript
// ── Exportar ──
module.exports = { Producto, DescuentoFijo };

// ── Importar ──
const { Producto, DescuentoFijo } = require("./domain.js");
```

**Para el examen:** Conocer ambas sintaxis. La cátedra usa ESM (`import/export`). CommonJS (`require`) es el sistema tradicional de Node, cada vez más en desuso. Para usar ESM hay que poner `"type": "module"` en package.json.

---

## 3. VARIABLES: CONST vs LET

```javascript
// ── const: NO se puede reasignar ──
const producto = new Producto("Coca-Cola", 2500, 3, "Bebidas");
producto = "otra cosa";  // ❌ ERROR — no se puede reasignar una constante

// PERO: se pueden modificar las propiedades del objeto
producto.precio = 3000;  // ✅ Esto SÍ funciona

// ── let: SÍ se puede reasignar ──
let precioFinal = 100;
precioFinal = 200;       // ✅ Sin problema
```

**Regla de la cátedra:** Usar `const` por defecto. Solo usar `let` cuando necesitás reasignar la variable.

**Nota:** También existe `var` (la forma antigua), pero no se usa. No se mencionó en clase.

---

## 4. CLASES Y CONSTRUCTOR

### Definir una clase con constructor

```javascript
export class Producto {
  // Atributos declarados (opcional en JS, pero mejora legibilidad)
  nombre;
  precio;
  cantidad;
  categoria;

  constructor(nombre, precio, cantidad, categoria) {
    // Validación: la categoría es obligatoria
    if (categoria === undefined) {
      throw new Error("La categoria debe estar definida");
    }

    // this = la instancia actual del objeto
    this.nombre = nombre;
    this.precio = precio;
    this.cantidad = cantidad;
    this.categoria = categoria;
    this.descuentos = [];   // Inicializada vacía, no viene por parámetro
  }
}
```

### Instanciar un objeto

```javascript
const cocacola = new Producto("Coca-Cola", 2500, 3, "Bebidas");

// Acceder a atributos directamente (sin getters)
console.log(cocacola.nombre);     // "Coca-Cola"
console.log(cocacola.precio);     // 2500
console.log(cocacola.cantidad);   // 3
console.log(cocacola.categoria);  // "Bebidas"
```

### Particularidades de JS respecto a clases

**Atributos no declarados:** JS te permite acceder a atributos que no definiste. No da error, solo devuelve `undefined`:

```javascript
console.log(cocacola.stock);   // undefined (no existe, pero no da error)
```

**Parámetros opcionales:** Si el constructor espera 4 argumentos pero le pasás 3, el cuarto queda `undefined` (no da error):

```javascript
const fideos = new Producto("Fideos", 1000, 2);
// categoria queda undefined... a menos que lo validemos con throw
```

**Getters y Setters:** La cátedra **no** los usa. Se accede directamente a los atributos. Esto es una decisión de simplicidad (y más adelante ayuda con bases de datos).

**`this`:** Refiere a la instancia actual del objeto. Solo tiene sentido **dentro de una clase**. Fuera de una clase, `this` se comporta de forma diferente (esto generó un error durante la clase con una función sacada fuera de la clase).

---

## 5. COMPARACIÓN: === vs ==

```javascript
// ── == (igualdad débil) — NO compara tipos ──
"2" == 2        // true  (convierte el string a número)
0 == false      // true  (convierte false a 0)
null == undefined  // true

// ── === (igualdad estricta) — SÍ compara tipos ──
"2" === 2       // false (string ≠ número)
0 === false     // false (número ≠ booleano)
null === undefined  // false
```

**Regla de la cátedra:** Siempre usar `===` (triple igual). Es más seguro porque compara valor **y** tipo.

---

## 6. VALIDACIÓN Y ERRORES

```javascript
// Lanzar un error (corta la ejecución)
if (categoria === undefined) {
  throw new Error("La categoria debe estar definida");
}

// Si querés que NO corte la ejecución, usás console.log en vez de throw
// Pero para validaciones obligatorias, se usa throw
```

**`throw` vs `console.log`:**
- `throw new Error(...)` → **detiene** la ejecución del programa (salvo que haya un `try/catch`).
- `console.log(...)` → imprime en consola pero la ejecución **continúa** normalmente.

Para validar que un campo obligatorio fue pasado, se usa `throw`.

---

## 7. POLIMORFISMO SIN CLASES ABSTRACTAS NI INTERFACES

JavaScript **no tiene** clases abstractas ni interfaces. El polimorfismo se logra por **convención**: dos o más clases implementan un método con **la misma firma** (mismo nombre, mismos parámetros).

### Interfaz conceptual (esto NO se escribe en JS, solo es referencia)

```javascript
// abstract class Descuento {
//     valorDescontado(producto) {
//         retorna la cantidad de dinero descontada sobre un producto
//     }
// }
```

### Implementación real: DescuentoFijo

```javascript
export class DescuentoFijo {
  constructor(valor) {
    this.valor = valor;      // Ej: 500 (pesos fijos de descuento)
  }

  // Recibe producto pero NO lo usa (el descuento es fijo, no depende del producto)
  // Convención: _producto con guión bajo = "recibo este parámetro pero no lo uso"
  valorDescontado(_producto) {
    return this.valor;
  }
}
```

### Implementación real: DescuentoPorcentual

```javascript
export class DescuentoPorcentual {
  constructor(porcentaje) {
    this.porcentaje = porcentaje;  // Ej: 10 (significa 10%)
  }

  // Acá SÍ usa el producto (necesita precio y cantidad para calcular)
  valorDescontado(producto) {
    return producto.cantidad * producto.precio * (this.porcentaje / 100);
  }
}
```

### ¿Dónde está el polimorfismo?

Ambas clases tienen el método `valorDescontado(producto)` con la **misma firma**. Cuando Producto itera sus descuentos, no le importa si es fijo o porcentual — solo llama a `valorDescontado()` y cada uno responde de forma diferente:

```javascript
// Dentro de Producto.precioFinal():
this.descuentos.reduce((precioAnterior, descuento) => {
  return precioAnterior - descuento.valorDescontado(this);
  //                       ↑ polimorfismo: no importa qué tipo de descuento sea
}, precioBaseTotal);
```

**Para el examen:** Si preguntan cómo se logra polimorfismo en JS → "Definiendo métodos con la misma firma en diferentes clases. JS no tiene clases abstractas ni interfaces, así que el polimorfismo se logra por convención."

### Convención del guión bajo ( _ )

```javascript
valorDescontado(_producto) { ... }
```

El guión bajo antes del nombre del parámetro es una **convención** (no del lenguaje, del editor/comunidad) para indicar que el parámetro se recibe pero **no se usa a propósito**. Sin el guión, el editor lo marca grisado como warning. Con el guión, el editor entiende que es intencional.

---

## 8. MÉTODO precioFinal() EN PRODUCTO

Este es el método más complejo de la clase. Calcula el precio total aplicando todos los descuentos:

```javascript
precioFinal() {
  // Paso 1: Calcular precio base (precio unitario × cantidad)
  const precioBaseTotal = this.precio * this.cantidad;

  // Paso 2: Restar todos los descuentos usando reduce
  const precioFinal = this.descuentos.reduce((precioAnterior, descuento) => {
    return precioAnterior - descuento.valorDescontado(this);
  }, precioBaseTotal);
  // ↑ precioBaseTotal es el valor inicial del acumulador

  // Paso 3: No devolver precio negativo (si los descuentos superan el precio)
  return Math.max(0, precioFinal);
}
```

### ¿Cómo funciona el reduce paso a paso?

Ejemplo: Coca-Cola ($2500 × 3 = $7500) con descuento fijo de $500 y descuento porcentual del 10%:

```
Valor inicial (precioBaseTotal): 7500

Iteración 1 (DescuentoFijo de 500):
  precioAnterior = 7500
  descuento.valorDescontado(this) = 500
  retorna: 7500 - 500 = 7000

Iteración 2 (DescuentoPorcentual de 10%):
  precioAnterior = 7000   ← el resultado de la iteración anterior
  descuento.valorDescontado(this) = 3 × 2500 × (10/100) = 750
  retorna: 7000 - 750 = 6250

Resultado final: 6250
```

**Nota importante del profe:** El porcentaje se calcula sobre el **precio base** del producto (cantidad × precio), **NO** sobre el precio ya descontado. Esto hace que el orden de los descuentos no importe en este caso.

### Equivalente con for (el profe lo mostró como alternativa)

```javascript
let precioFinal = precioBaseTotal;
for (let i = 0; i < this.descuentos.length; i++) {
  precioFinal = precioFinal - this.descuentos[i].valorDescontado(this);
}
```

**`Math.max(0, precioFinal)`:** Si los descuentos suman más que el precio, el resultado sería negativo. Con `Math.max` garantizamos que nunca sea menor a 0 (no le devolvemos plata al cliente).

---

## 9. MÉTODOS DE ARRAYS: forEach, map, filter, reduce, sort

Estos son los 5 métodos sobre listas que se usaron en clase. Todos reciben una **función** como argumento (funciones de orden superior).

### 9.1 forEach — Ejecutar algo por cada elemento

```javascript
// Aumentar el precio de todos los productos en un valor
function aumentarPrecioBase(productos, valor) {
  productos.forEach((p) => {
    p.precio = p.precio + valor;
  });
}
```

- Recibe una función que se ejecuta por cada elemento.
- **Modifica** los elementos originales (efecto secundario).
- **No retorna** una nueva lista.

### 9.2 map — Transformar cada elemento en otra cosa

```javascript
// Obtener una lista con solo los precios finales
const precios = productos.map((p) => p.precioFinal());
// [7500, 2000, 800] ← una lista de números, no de productos
```

- Recibe una función que transforma cada elemento.
- **Retorna** una **nueva lista** con los resultados de la transformación.
- **No modifica** la lista original.

**Equivalente en Haskell/Wollok:** `map` es el mismo concepto.

### 9.3 filter — Quedarse solo con los que cumplen una condición

```javascript
// Obtener productos con precio final menor o igual a un tope
function obtenerProductosMasBaratos(productos, precioTope) {
  return productos.filter((p) => p.precioFinal() <= precioTope);
}
```

- Recibe una función que retorna **true/false** (predicado).
- Si retorna true → el elemento **entra** en la lista resultado.
- Si retorna false → el elemento **queda afuera**.
- **Retorna** una **nueva lista** filtrada.
- **No modifica** la lista original.

**Equivalente en Haskell/Wollok:** `filter` es el mismo concepto.

### 9.4 reduce — Reducir una lista a un único valor

```javascript
// Sumar todos los precios finales
function obtenerPrecioTotal(productos) {
  return productos.reduce(function (acumulador, producto) {
    return acumulador + producto.precioFinal();
  }, 0);
  // ↑ 0 es el valor inicial del acumulador
}
```

**`reduce` recibe dos cosas:**
1. Una **función** con dos parámetros: `(acumulador, elementoActual)`
2. Un **valor inicial** para el acumulador

**Paso a paso** (productos con precios finales 7500, 2000, 800):

```
Valor inicial: 0

Iteración 1: acumulador = 0,    producto = Coca-Cola  → 0 + 7500 = 7500
Iteración 2: acumulador = 7500, producto = Fideos     → 7500 + 2000 = 9500
Iteración 3: acumulador = 9500, producto = Harina     → 9500 + 800 = 10300

Resultado: 10300
```

**Equivalente en Haskell:** `foldl`. En Wollok: `fold`.

**Clave:** El primer parámetro de la función siempre es el acumulador. El segundo es el elemento de la lista. El valor que pasás al final del reduce alimenta al acumulador en la primera iteración.

### 9.5 sort — Ordenar la lista

```javascript
// Ordenar de menor a mayor por precio final
function ordenarCarrito(productos) {
  productos.sort((p1, p2) => p1.precioFinal() - p2.precioFinal());
}
```

**`sort` recibe una función comparadora** con dos elementos. Esa función debe retornar un **número**:
- **Negativo** → p1 va **antes** que p2 (p1 es "menor")
- **Positivo** → p1 va **después** que p2 (p1 es "mayor")
- **Cero** → son iguales en orden

**Truco:** La resta `p1.precioFinal() - p2.precioFinal()` produce exactamente eso: negativo si p1 es más barato, positivo si es más caro.

**Importante:** `sort` **modifica la lista original** (no retorna una nueva). Es el mismo array reordenado.

**Documentación oficial:** MDN (Mozilla Developer Network) — `Array.prototype.sort()`.

---

## 10. SPREAD OPERATOR ( ... )

```javascript
const precios = [7500, 2000, 800];

// ❌ Esto NO funciona (Math.max no recibe arrays)
Math.max(precios);        // NaN

// ✅ Esto SÍ funciona (spread "desempaqueta" el array)
Math.max(...precios);     // 7500

// Es equivalente a escribir:
Math.max(7500, 2000, 800);  // 7500
```

El spread operator (`...`) toma un array y lo **desestructura** en argumentos individuales. Es como "sacarle los corchetes" al array.

**Se usó en:** La función `precioMasAlto` para pasarle los precios a `Math.max`:

```javascript
function precioMasAlto(productos) {
  const precios = productos.map((p) => p.precioFinal());
  return Math.max(...precios);
}
```

---

## 11. FUNCIONES: DECLARACIÓN vs FLECHA

```javascript
// ── Función declarada (clásica) ──
function sumar(a, b) {
  return a + b;
}

// ── Función flecha (arrow function) ──
const sumar = (a, b) => {
  return a + b;
};

// ── Función flecha corta (return implícito, sin llaves) ──
const sumar = (a, b) => a + b;
```

Las tres formas son prácticamente equivalentes para uso básico. La diferencia importante es **cómo manejan `this`** (funciones flecha no tienen su propio `this`, heredan el del contexto exterior). El profe mencionó esto brevemente pero dijo que no lo iba a explicar en la primera clase.

**Regla práctica:** En callbacks (map, filter, reduce, sort, forEach) se usan funciones flecha por brevedad.

---

## 12. RESUMEN DE MÉTODOS DE ARRAYS

| Método | Qué hace | Retorna | Modifica original | Equivalente Haskell |
|---|---|---|---|---|
| `forEach` | Ejecuta algo por cada elemento | Nada | Sí (efecto) | — |
| `map` | Transforma cada elemento | Nueva lista | No | `map` |
| `filter` | Filtra por condición | Nueva lista | No | `filter` |
| `reduce` | Reduce a un valor | Un valor | No | `foldl` |
| `sort` | Ordena | Misma lista | **Sí** | `sort` |

---

## 13. EVOLUTIVO 1 (OPCIONAL — NO SE HIZO EN CLASE)

El enunciado incluye un evolutivo que el profe dejó como práctica opcional:

- Crear una clase **Carrito** y una clase **ItemCarrito**.
- ItemCarrito referencia al Producto + cantidad.
- Los descuentos se aplican sobre el ItemCarrito, no sobre el Producto directamente.

Un alumno sugirió esta separación durante la clase y el profe confirmó que es lo correcto para una implementación real (y probablemente lo que se espera en el TP).

---

**FIN DE PARTE 2**
