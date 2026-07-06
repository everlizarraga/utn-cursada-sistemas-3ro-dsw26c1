# Slides — Testing y Documentación

> **Qué es este archivo:** transcripción fiel y liviana de las slides de la clase práctica "Testing y Documentación" (Desarrollo de Software — UTN.BA, Cátedra Desarrollo de Software). Reemplaza al PDF original como insumo para la IA, sin perder contenido y consumiendo una fracción de los tokens.
>
> **Fidelidad:** el texto y el código se transcriben tal cual la slide. No se reescribe ni se "mejora" el material. Las inconsistencias detectadas **no se corrigen dentro del código** (para que siga reflejando lo que mostró el profe); se listan al final, en *Notas de conversión*.
>
> **Fuente:** `DDS_UTN — Clase Práctica - 6 - testing y documentacion.pdf` (19 slides).

---

## Slide 1 — Portada

**Desarrollo de Software**
Testing y Documentación

*(UTN.BA — Facultad Regional Buenos Aires — Cátedra Desarrollo de Software)*

---

## Slide 2 — Testing

- El testing busca **encontrar fallas** en el producto.
- Busca hacerlo lo más **rápido y barato** posible (busca la eficiencia).
- Busca encontrar la **mayor cantidad** de fallas.
- Intenta **no detectar fallas que en realidad no lo son** (falsos positivos).
- Pretende encontrar las fallas **más importantes**.

---

## Slide 3 — Pirámide de testing

Diagrama de pirámide con tres niveles. A la izquierda, un eje "Aislamiento" (ícono de escudo) con flecha hacia abajo. A la derecha, un eje "Ejecución" (ícono de reloj de arena) con flecha hacia abajo, y una columna "Ambiente" que mapea cada nivel a un entorno.

| Nivel (de arriba hacia abajo) | Ambiente asociado |
|---|---|
| **E2E** (cima, más chica) | Homologación |
| **Integración** (medio) | Integración |
| **Unitarios** (base, más grande) | Desarrollo |

**Ejes de la pirámide:**
- **Aislamiento** ↓ : aumenta hacia abajo. Los tests unitarios son los más aislados; los E2E, los menos.
- **Ejecución / Ambiente** ↓ : los unitarios corren en *Desarrollo*, integración en *Integración*, E2E en *Homologación*.

*(La base ancha = muchos tests unitarios; la cima angosta = pocos tests E2E. Interpretación estándar de la pirámide de testing; ver Nota 1.)*

---

## Slide 4 — Jest · Instalación

Para su instalación:

```bash
npm install --save-dev jest
```

Luego agregamos en `package.json` el siguiente script:

```json
{
  "scripts": {
    "test": "NODE_OPTIONS=--experimental-vm-modules jest"
  }
}
```

---

## Slide 5 — Tests Unitarios

- **Condiciones → Ejecución → Resultado obtenido // Resultado esperado.**
- Mockeamos las dependencias de ser necesario.

```javascript
describe("Descuento porcentual", () => {
  test("El valor descontado de un descuento porcentual", () => {
    const descuentoPorcentual = new DescuentoPorcentual(20)
    const valorDescontado = descuentoPorcentual.valorDescontado(100, 2)
    expect(valorDescontado).toBe(40)
  })
})
```

*(Ver Nota 2 sobre los parámetros de `valorDescontado`.)*

---

## Slide 6 — Mocking

El **mocking** es una técnica en la que se crean objetos o funciones falsas (*mock objects* o *mock functions*) que imitan el comportamiento de los componentes reales que interactúan con el código que estamos probando.

El objetivo es **aislar la prueba**, simulando comportamientos de las dependencias sin tener que ejecutarlas realmente, lo que hace que las pruebas sean más rápidas y controlables.

---

## Slide 7 — Mocking en Funcional · Ejemplo en Jest

```javascript
// Función que vamos a probar
function fetchUserData(getUserFromDatabase, userId) {
  return getUserFromDatabase(userId);
}

// Test con Mock Function usando Jest
test('should fetch user data', () => {
  // Crear una mock function
  const mockGetUserFromDatabase = jest.fn().mockResolvedValue({ id: 1, name: 'John Doe' });
  // Usamos mockResolvedValue para funciones async, mockReturnValue para funciones comunes

  // Ejecutar la función con el mock
  const userData = fetchUserData(mockGetUserFromDatabase, 1);

  // Assert: verificar que la mock function fue llamada con el parámetro correcto
  expect(mockGetUserFromDatabase).toHaveBeenCalledWith(1);
  expect(userData).toEqual({ id: 1, name: 'John Doe' });
});
```

*(Ver Nota 3 — este test, tal cual está, no pasaría: falta `await`.)*

---

## Slide 8 — Mocking en Objetos

- En el paradigma orientado a objetos, un **mock object** es un objeto simulado que reemplaza a un objeto real en una prueba.
- Este objeto mock se comporta de la misma manera que el objeto real (aunque de forma controlada), permitiendo realizar pruebas unitarias sin depender de otras partes del sistema que podrían ser costosas de invocar o difíciles de controlar (por ejemplo, bases de datos, servicios externos, etc.).

---

## Slide 9 — Mocking en Objetos · Ejemplo (planteo)

Imaginemos que tenemos una clase `UserService` que depende de un objeto `DatabaseService` para interactuar con la base de datos. Queremos probar `UserService` **sin realizar consultas reales** a la base de datos.

---

## Slide 10 — Mocking en Objetos · Ejemplo en Jest (clase)

```javascript
// Clase que vamos a probar
class UserService {
  constructor(databaseService) {
    this.databaseService = databaseService;
  }

  getUserById(id) {
    return this.databaseService.query(`SELECT * FROM users WHERE id = ${id}`);
  }
}
```

*(Ver Nota 5 sobre la interpolación en la query.)*

---

## Slide 11 — Mocking en Objetos · Ejemplo en Jest (test)

```javascript
test('should fetch user by id', () => {
  // Crear el mock del DatabaseService
  const mockDatabaseService = {
    query: jest.fn().mockResolvedValue({ id: 1, name: 'John Doe' })
    // Usamos mockResolvedValue para funciones async, mockReturnValue para funciones comunes
  };

  // Instanciar el UserService con el mock
  const userService = new UserService(mockDatabaseService);

  // Actuar y verificar el comportamiento
  const user = userService.getUserById(1);

  // Assert: verificar que la consulta fue llamada correctamente
  expect(mockDatabaseService.query)
    .toHaveBeenCalledWith('SELECT * FROM users WHERE id = 1');

  expect(user).toEqual({ id: 1, name: 'John Doe' });
});
```

*(Ver Nota 3 — mismo problema de `await` que la Slide 7.)*

---

## Slide 12 — Jest · Implementación (aserciones generales)

¿Qué otras aserciones podemos usar? **Generales:**

- `toBe`: compara los resultados por igualdad — **exacta**.
- `toEqual`: compara los resultados por igualdad — **equivalencia** (se usa con objetos).
- `toBeNull`
- `toBeUndefined`
- `toBeDefined`
- `toBeTruthy`: verifica si el valor es *true*.
- `toBeFalsy`: verifica si el valor es *false*.

*(En la slide figura `toBeBeNull`, un typo; lo correcto es `toBeNull`. Ver Nota 4.)*

---

## Slide 13 — Jest · Implementación (aserciones numéricas)

**Numéricas:**

- `toBeGreaterThan`
- `toBeGreaterThanOrEqual`
- `toBeLessThan`
- `toBeLessThanOrEqual`
- `toBeCloseTo`: se usa para comparar números que contengan decimales.

---

## Slide 14 — Veámoslo en la práctica

*(Slide de transición: "Veámoslo en la práctica".)*

---

## Slide 15 — Tests de integración con Supertest

```bash
npm install --save-dev supertest
```

- Simulamos llamados a la API directamente desde el código.
- ¿Podemos mockear dependencias?

```javascript
test("debe retornar un estado 200 y un producto por pagina", async () => {
  productRepository.findByPage = jest.fn().mockResolvedValue([
    {
      id: 1,
      nombre: "Producto 1",
      precioBase: 100,
      descripcion: "Descripcion 1",
    },
  ])

  const response = await request(server.app).get("/products?page=1&limit=1")

  expect(response.status).toBe(200)
  expect(response.body.page).toBe(1)
  expect(response.body.per_page).toBe(1)
  expect(response.body.total).toBe(2)
  expect(response.body.total_pages).toBe(2)
  expect(response.body.data.length).toBe(1)
})
```

*(Ver Nota 6 sobre `total` = 2 con un mock de un solo elemento.)*

---

## Slide 16 — Tests de integración con Postman

- Podemos probar aplicaciones corriendo en **ambientes externos**.
- Perdemos control sobre las dependencias y el ambiente.

Ejemplo de scripts en la pestaña **Scripts / Post-response** de una request `GET localhost:3000/products?page=1`:

```javascript
pm.test("El código de estado es 200", function () {
  pm.expect(pm.response.to.have.status(200));
});

pm.test("La pagina es la 1", function () {
  const responseData = pm.response.json()
  pm.expect(responseData.page).to.eql(1)
});

pm.test("El limite por defecto es 10", function () {
  const responseData = pm.response.json()
  pm.expect(responseData.per_page).to.eql(10)
});
```

---

## Slide 17 — Documentación

**Documentación → OpenAPI (o Swagger).**

*(Slide de sección.)*

---

## Slide 18 — OpenAPI (Swagger)

- **Archivos estructurados** para la documentación de APIs REST.
- Fácilmente **publicables y visualizables** a través de nuestro servidor.
- Formato **YAML o JSON**.

Ejemplo de documento OpenAPI (fragmento visible en la slide, API "CirBnb"):

```yaml
openapi: 3.1.1
info:
  title: API de CirBnb
  version: 1.0.0
  description: |
    API para gestionar recursos de alojamientos.
    Basado en las rutas definidas en `alojamientoRoutes.js` y la
    lógica del `AlojamientoController`.
paths:
  /alojamientos:
    get:
      summary: Listar alojamientos paginados
      description: >-
        Retorna una lista paginada de alojamientos. Permite filtrar
        por precio máximo (`maxPrice`).
      parameters:
        - in: query
          name: page
          schema:
            type: integer
            minimum: 1
            default: 1
          description: Número de página (1-indexado)
        - in: query
          name: limit
          schema:
            type: integer
            minimum: 1
            maximum: 100
            default: 10
          description: Cantidad de elementos por página
        - in: query
          # ... (la slide corta acá)
```

La UI de Swagger renderizada muestra los endpoints de "API de CirBnb (OAS 3.1)":

- `GET /alojamientos` — Listar alojamientos paginados
- `POST /alojamientos` — Crear un alojamiento
- `GET /alojamientos/{id}` — Obtener un alojamiento por ID
- `DELETE /alojamientos/{id}` — Eliminar un alojamiento por ID
- `PUT /alojamientos/{id}` — Actualizar un alojamiento por ID

---

## Slide 19 — Publicación en nuestra API

```bash
npm install swagger-ui-express
```

```javascript
import express from "express"
import swaggerUiExpress from "swagger-ui-express"
import { readFile } from "fs/promises"

const swaggerDocument = JSON.parse(
  await readFile(new URL("../docs/api-docs.json", import.meta.url)),
)

export function swaggerRoutes() {
  const router = express.Router()
  router.use("/api-docs", swaggerUiExpress.serve)
  router.get("/api-docs", swaggerUiExpress.setup(swaggerDocument))
  return router
}
```

---

## Notas de conversión (inconsistencias del material)

> Estas notas **no** están en las slides. Se agregan en la conversión para que el material sea usable sin tropezar con los errores del original. El código de arriba se dejó **tal cual la slide**; acá van las correcciones y aclaraciones.

**Nota 1 — Eje "Ejecución" de la pirámide (Slide 3):** el label "Ejecución" con reloj de arena es el par natural de "Aislamiento". La lectura estándar es: hacia la base (unitarios) los tests son **más rápidos** de ejecutar y corren temprano (Desarrollo); hacia la cima (E2E), **más lentos** y en ambientes más productivos (Homologación). La slide no explicita el sentido exacto de la flecha; esta lectura es la interpretación convencional de la pirámide.

**Nota 2 — `valorDescontado(100, 2)` → 40 (Slide 5):** con un descuento del 20% sobre 100, un solo ítem daría 20. El resultado esperado es 40, así que el segundo parámetro (`2`) se interpreta como **cantidad de unidades**: 20% × 100 × 2 = 40. La slide no aclara qué es el segundo argumento; conviene tenerlo presente si te toca reproducir el ejemplo.

**Nota 3 — Falta `await` en los tests con `mockResolvedValue` (Slides 7 y 11):** `mockResolvedValue(...)` hace que el mock devuelva una **Promesa**. Por lo tanto `fetchUserData(...)` / `getUserById(...)` devuelven una Promesa, no el objeto. La aserción `expect(userData).toEqual({...})` (o `expect(user).toEqual({...})`) **compara una Promesa contra un objeto y falla**. Para que pasen, hay dos caminos:
- Marcar el test `async` y hacer `const userData = await fetchUserData(...)` (o `await getUserById(...)`), **o**
- Si la función es sincrónica, usar `mockReturnValue(...)` en lugar de `mockResolvedValue(...)` (justo lo que sugiere el propio comentario de la slide).

La aserción `toHaveBeenCalledWith(...)` sí es correcta en ambos casos; el problema es solo la comparación del valor de retorno.

**Nota 4 — Typo `toBeBeNull` (Slide 12):** la aserción correcta de Jest es `toBeNull`. En la transcripción ya figura corregida en la lista; se aclara acá porque en la slide original está mal escrita.

**Nota 5 — Interpolación en la query SQL (Slide 10):** `query(\`SELECT * FROM users WHERE id = ${id}\`)` arma SQL por interpolación de string. Para el ejemplo (que trata sobre *mocking*, no sobre acceso real a datos) funciona; en código real es un patrón inseguro (riesgo de SQL injection) y se usarían consultas parametrizadas. No afecta el test, solo vale la aclaración.

**Nota 6 — `total: 2` con un mock de un solo elemento (Slide 15):** el mock de `productRepository.findByPage` devuelve **un** producto, pero el test espera `total: 2` y `total_pages: 2`. Esto implica que el total de registros sale de **otra fuente** que el snippet no muestra (por ejemplo un `count()` mockeado aparte). No es necesariamente un error: es un **fragmento incompleto**. Si querés reproducirlo, vas a necesitar mockear también el conteo total, no solo la página.

---

**FIN DE LA TRANSCRIPCIÓN — Testing y Documentación (19 slides)**
