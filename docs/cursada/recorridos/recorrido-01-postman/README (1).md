# 🚀 Tutorial de Postman para DSW — UTN FRBA

**Materia:** Desarrollo de Software
**Contexto:** Preparación para el TP Integrador (API REST con Node.js + Express)
**Nivel:** Desde cero hasta listo para encarar las entregas del TP con confianza.

---

## 📖 Qué es esto

Una serie de apuntes en formato Markdown que te llevan desde **instalar Postman por primera vez** hasta **tener una colección profesional lista para defender el TP**. Está pensado para alguien que viene cursando DSW y todavía no usó Postman seriamente.

No es un tutorial genérico de YouTube. Cada capítulo conecta con lo que vas a hacer en el TP (CRUD de médicos y turnos, health check, validación de disponibilidad, baja lógica de turnos) y con lo que te preguntan en parcial y final (REST, verbos HTTP, códigos de respuesta, idempotencia).

---

## 🗺️ Orden recomendado de lectura

Los archivos están numerados en el orden en que te sugiero leerlos. Cada uno asume que leíste los anteriores.

| # | Archivo | Qué cubre | Tiempo aprox. |
|---|---|---|---|
| 01 | [Primeros pasos](./01-primeros-pasos.md) | Qué es Postman, instalar, identificar la UI, primer GET | 20 min |
| 02 | [Verbos HTTP y CRUD](./02-verbos-http-crud.md) | GET/POST/PUT/PATCH/DELETE con una API pública de práctica | 45 min |
| 03 | [Organización de colecciones](./03-organizacion-colecciones.md) | Folders, nombres descriptivos, por recurso vs por entrega | 20 min |
| 04 | [Variables y entornos](./04-variables-y-entornos.md) | Environments, `{{baseUrl}}`, secrets, compartir seguro | 30 min |
| 05 | [Collection Runner](./05-collection-runner.md) | Correr la colección entera, leer resultados, defensa del TP | 20 min |
| 06 | [Hacia el TP](./06-hacia-el-tp.md) | Qué cambia al pasar de práctica a Express real, orden sugerido | 25 min |

**Total:** ~2h 40min. Si vas haciendo los ejercicios prácticos en paralelo, contá el doble.

---

## 💡 Convenciones usadas

A lo largo de los apuntes vas a ver estos marcadores:

- 🔴 **Central para la materia** — cae en parcial/final o es crítico para el TP.
- 🟡 **Importante** — vale la pena saberlo, se usa mucho en la práctica.
- 🟢 **Opcional** — avanzado o específico, podés saltearlo al principio.

Y estos bloques:

> 💬 **Para el parcial:** cuando aparece algo que los profes preguntan literalmente en exámenes.

> ⚠️ **Cuidado con esto:** errores clásicos que vas a cometer al menos una vez.

> 🎯 **Aplicación al TP:** cómo conecta lo que estás leyendo con lo que vas a hacer en las entregas.

---

## 🧰 Qué necesitás para seguir

- Una computadora con Postman instalado (capítulo 01 te cuenta cómo).
- Conexión a internet para la API pública de práctica (capítulos 02-05).
- Paciencia para probar en vivo — leerlo sin hacer nada tiene la mitad del valor.

No necesitás tener el TP empezado. De hecho, es mejor que hagas este tutorial **antes** de arrancar con Express, así cuando tengas tu primer endpoint ya sabés cómo probarlo.

---

## 📎 Material complementario

Este tutorial cubre el uso **operativo** de Postman. Hay un segundo archivo que cubre **scripts y tests automatizados** (el objeto `pm`, Chai assertions, cómo encadenar requests):

- `postman-scripts-apunte-maestro.md` — se genera por separado, cubre todo el tema de scripts en profundidad.

Cuándo leerlo: una vez que termines este tutorial y quieras subir de nivel. No es necesario para arrancar.

---

## 🤝 Créditos y uso

Material generado a partir de un entrenamiento 1-a-1 con un tutor AI, para uso personal y de compañeros de la cursada. Sentite libre de compartirlo, adaptarlo y mejorarlo.

Si encontrás errores o cosas que se pueden explicar mejor, editá el archivo correspondiente y pasalo a quien te lo compartió para que se actualice la versión original.

---

**¡Arrancá por [01-primeros-pasos.md](./01-primeros-pasos.md)!**
