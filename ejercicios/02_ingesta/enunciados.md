# 📥 Módulo 02: Ingesta de Datos

Si el modelado es decidir dónde va cada cosa, la ingesta es el arte de conseguir que los datos lleguen ahí sin que se pierdan, se dupliquen, o lleguen con un formato distinto al que esperabas un martes cualquiera a las 3 de la mañana.

Estos ejercicios usan solo Python y SQL genéricos: nada de herramientas específicas de la empresa. La idea es que entendáis los conceptos por debajo, para que luego cualquier herramienta (Airbyte, Fivetran, un script casero) os parezca solo una implementación más de las mismas ideas.

Necesitarás Python con `pandas` y `requests` instalados, y una base de datos SQL cualquiera (SQLite vale perfectamente para practicar).

> [!TIP]
> En ingesta real, el 90% de los problemas no son de código, son de datos que no vienen como esperabas. Acostúmbrate a desconfiar de la fuente antes que de tu script.

---

## 📝 Ejercicio 1 — Extracción y validación básica de un CSV

Te dan un archivo CSV de ventas con esta pinta (puedes crearlo tú mismo con datos inventados, incluyendo algún error a propósito):

```csv
id,fecha,cliente,importe
1,2026-01-05,Ana Ruiz,45.00
2,2026-01-06,Luis Vega,
3,31-01-2026,Marta Soto,120.50
4,2026-01-07,Ana Ruiz,abc
```

### Se pide:
1. Escribe un script en Python que lea el CSV con `pandas` y detecte, sin corregirlos todavía, los siguientes problemas:
   - Valores nulos.
   - Formatos de fecha inconsistentes.
   - Importes no numéricos.
2. Para cada tipo de problema detectado, decide (y justifica) si lo descartarías, lo corregirías automáticamente, o lo marcarías para revisión manual.
3. Escribe la versión final del script que separa las filas "limpias" de las filas "sospechosas" en dos archivos o dos DataFrames distintos.

---

## 📝 Ejercicio 2 — Carga completa vs. carga incremental

Tienes una tabla origen `pedidos` con una columna `updated_at` que se actualiza cada vez que se modifica una fila.

### Se pide:
1. Explica con tus palabras la diferencia entre una **carga full** (todo el histórico cada vez) y una **carga incremental** (solo lo nuevo o modificado).
2. Diseña la lógica (pseudocódigo o SQL) para hacer una carga incremental basada en `updated_at`: ¿qué necesitas guardar entre ejecuciones para saber desde dónde continuar?
3. Menciona un escenario en el que una carga incremental por `updated_at` puede fallar silenciosamente (pista: piensa en updates que no tocan esa columna, o en borrados físicos).
4. ¿Qué añadirías a tu proceso para detectar ese escenario del punto 3?

> [!WARNING]
> Una carga incremental que nunca se ha probado con un borrado físico en origen es una carga incremental que un día te va a dar una sorpresa desagradable.

---

## 📝 Ejercicio 3 — Consumir una API pública con paginación

Vamos a usar una API pública de pruebas: [JSONPlaceholder](https://jsonplaceholder.typicode.com/).

### Se pide:
1. Escribe un script en Python con `requests` que descargue todos los "posts" del endpoint `/posts`.
2. Aunque esta API en concreto no pagina, simula que sí lo hace: escribe la lógica genérica para recorrer páginas hasta que la respuesta venga vacía (piensa en un bucle `while` con un parámetro `page` o `_page` / `_limit` o `offset`).
3. Añade manejo de errores: ¿qué haces si la API responde con un código `500`? ¿Y si responde con un `429` (demasiadas peticiones)?
4. Guarda el resultado final en una tabla SQLite, creando la tabla si no existe.

---

## 📝 Ejercicio 4 — Duplicados e idempotencia

Tu script de ingesta del Ejercicio 3 se ha ejecutado dos veces por error (por ejemplo, un reintento automático que no debería haber ocurrido).

### Se pide:
1. Explica qué es la **idempotencia** en el contexto de un proceso de ingesta y por qué es una propiedad deseable.
2. Identifica qué pasaría con los datos en tu tabla SQLite si el script no fuese idempotente.
3. Modifica el proceso de carga para que sea idempotente, usando alguna de estas estrategias (elige una y justifícala):
   - `INSERT ... ON CONFLICT` / `upsert`.
   - Borrar e insertar por rango de fechas / partición.
   - Deduplicación posterior por clave.
4. Escribe una consulta SQL que detecte si existen duplicados en la tabla final, dado un criterio de clave que tú definas.

---

## 📝 Ejercicio 5 — Cambios de esquema en origen (schema drift)

Llevas tres meses ingestando la API de pedidos y de repente, un día, el JSON que llega incluye un campo nuevo (`metodo_pago`) que antes no existía, y otro campo (`descuento`) ha dejado de aparecer en algunas respuestas.

### Se pide:
1. Explica qué es el **schema drift** y por qué es habitual que aparezca sin previo aviso en fuentes externas.
2. Describe cómo detectarías este cambio de forma automática antes de que rompa tu carga (o antes de que la corrompa silenciosamente).
3. Propón una estrategia para manejar campos nuevos que aparecen (¿los ignoras, los añades automáticamente, los guardas en una columna "extra" tipo JSON?).
4. Propón una estrategia para manejar campos que desaparecen (¿qué valor pones, cómo lo distingues de un valor que sí vino como nulo?).

---

## 🏆 Reto final (opcional)

Junta todo lo anterior en un único script:
- Extrae de la API de JSONPlaceholder (Ejercicio 3).
- Valida y limpia los datos (Ejercicio 1).
- Carga de forma incremental e idempotente (Ejercicios 2 y 4).
- Deja preparado un log o print que avise si detecta un cambio de esquema respecto a la ejecución anterior (Ejercicio 5).

> *"Si tu script sobrevive a que le cambies el JSON de origen a mitad de ejecución y aun así no explota, felicidades: acabas de escribir tu primer pipeline a prueba de becarios del futuro."*
