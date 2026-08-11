# 📐 Módulo 01: Modelado de Datos

Bienvenidos al primer contacto serio con el modelado de datos. Si nunca habéis dibujado una tabla en un papel preguntándoos *"¿esto debería ser una columna o debería ser otra tabla?"*, hoy es vuestro día de suerte.

El modelado es la parte del trabajo que parece aburrida hasta que la haces mal, y entonces se convierte en tu problema durante los próximos dos años. Así que vamos a hacerlo bien desde el principio, con ejercicios pensados para que penséis como modeladores, no solo como gente que escribe `CREATE TABLE`.

No hace falta ninguna herramienta específica: papel, un editor de texto, o algo como [dbdiagram.io](https://dbdiagram.io) si queréis dibujar. Lo importante es el razonamiento, no la herramienta.

> [!TIP]
> En todos los ejercicios, antes de escribir una sola tabla, identifica primero las **entidades** (los "sustantivos" del negocio) y luego las **relaciones** entre ellas (los "verbos"). El 80% del modelado bueno pasa antes de tocar el teclado.

---

## 📝 Ejercicio 1 — Identificar entidades y relaciones

Te dan el siguiente enunciado de negocio:

> *"Una academia de idiomas tiene alumnos, que se matriculan en cursos. Cada curso lo imparte un profesor, y un profesor puede impartir varios cursos a la vez. Los alumnos pagan una matrícula por cada curso en el que se inscriben, y esa matrícula puede pagarse en una o varias cuotas."*

### Se pide:
1. Lista todas las entidades que identifiques (sustantivos relevantes del negocio).
2. Para cada entidad, propón 3-4 atributos que tendría.
3. Dibuja o describe las relaciones entre entidades (uno a muchos, muchos a muchos, etc.) indicando la cardinalidad.
4. Identifica si hay alguna relación muchos-a-muchos que necesite una tabla intermedia, y explica por qué.

---

## 📝 Ejercicio 2 — Normalización a 3FN

Te dan esta tabla plana, tal cual llega de un export de Excel de ventas:

| pedido_id | fecha_pedido | cliente_nombre | cliente_email | producto_nombre | producto_categoria | cantidad | precio_unitario |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 2026-01-05 | Ana Ruiz | ana@mail.com | Teclado mecánico | Periféricos | 2 | 45.00 |
| 1 | 2026-01-05 | Ana Ruiz | ana@mail.com | Ratón inalámbrico | Periféricos | 1 | 20.00 |
| 2 | 2026-01-06 | Luis Vega | luis@mail.com | Monitor 24" | Pantallas | 1 | 150.00 |

### Se pide:
1. Explica qué problemas de redundancia y de integridad tiene esta tabla tal como está (piensa en qué pasa si Ana cambia de email).
2. Normalízala hasta **3ª Forma Normal (3FN)**: define las tablas resultantes, sus claves primarias (PK) y foráneas (FK).
3. Escribe el `CREATE TABLE` de cada tabla resultante (tipos de datos aproximados, no hace falta que sean perfectos).
4. Justifica en una frase por qué cada tabla ya no tiene dependencias transitivas.

> [!WARNING]
> Normalizar no es un ejercicio de *"cuantas más tablas mejor"*. Si te encuentras dividiendo hasta el infinito, para y pregúntate si esa dependencia es real o inventada.

---

## 📝 Ejercicio 3 — De modelo relacional a esquema en estrella

Partiendo de las tablas normalizadas del Ejercicio 2 (o de una versión similar que te propongas), queremos construir un modelo analítico para responder preguntas como:
> *"¿Cuánto facturamos por categoría de producto y mes?"*

### Se pide:
1. Identifica cuál sería la **tabla de hechos** (*fact table*) y qué métrica(s) contendría.
2. Identifica las **dimensiones** necesarias (mínimo 3) y qué atributos descriptivos tendría cada una.
3. Dibuja el esquema en estrella resultante (tabla de hechos en el centro, dimensiones alrededor).
4. Explica con tus palabras la diferencia entre este modelo y el modelo normalizado del Ejercicio 2: ¿por qué no usamos directamente el modelo normalizado para analítica?

---

## 📝 Ejercicio 4 — Claves naturales vs. claves subrogadas

Retomando la dimensión de cliente del ejercicio anterior:

### Se pide:
1. Explica la diferencia entre una **clave natural** (por ejemplo, el email del cliente) y una **clave subrogada** (*surrogate key*, un ID autogenerado sin significado de negocio).
2. Da dos razones concretas por las que en un modelo analítico se prefiere usar claves subrogadas para las dimensiones.
3. Imagina que un cliente cambia de email. ¿Qué pasaría con el histórico de pedidos si hubieras usado el email como clave? ¿Y si usas una clave subrogada?

---

## 📝 Ejercicio 5 — Dimensiones cambiantes (SCD)

Un cliente se muda de Madrid a Barcelona. Tu dimensión de clientes tiene una fila por cliente con su ciudad actual.

### Se pide:
1. Explica qué es una **Slowly Changing Dimension (SCD)** y por qué este caso es un ejemplo típico.
2. Describe cómo resolverías el cambio con **SCD Tipo 1** (sobrescribir) y qué información perderías al hacerlo.
3. Describe cómo resolverías el cambio con **SCD Tipo 2** (nueva fila con histórico) y qué columnas adicionales necesitarías (pista: fechas de validez, flag de fila activa).
4. Con tus propias palabras: ¿en qué situación de negocio elegirías Tipo 1 y en cuál Tipo 2? Da un ejemplo de cada una.

---

## 🏆 Reto final (opcional)

Diseña el **modelo en estrella completo** para la academia de idiomas del Ejercicio 1, pero ahora pensando en analítica: queremos poder responder:
> *"¿Cuántos alumnos se matriculan por mes, por profesor y por tipo de curso?"*

### Se pide:
- Dibuja el esquema completo con tabla de hechos y dimensiones.
- Indica claves primarias, foráneas y la **granularidad** de la tabla de hechos (qué representa exactamente cada fila).
