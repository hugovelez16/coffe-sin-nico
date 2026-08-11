# 📐 Módulo 01: Modelado de Datos — Enunciados y Respuestas

---

## 📝 Ejercicio 1 — Identificar entidades y relaciones

### Enunciado
> *"Una academia de idiomas tiene alumnos, que se matriculan en cursos. Cada curso lo imparte un profesor, y un profesor puede impartir varios cursos a la vez. Los alumnos pagan una matrícula por cada curso en el que se inscriben, y esa matrícula puede pagarse en una o varias cuotas."*

### 💡 Solución

#### 1. Entidades identificadas
1. **Alumno**: Estudiante que se matricula en los cursos.
2. **Profesor**: Docente que imparte uno o varios cursos.
3. **Curso**: Materia o nivel ofertado por la academia.
4. **Matricula** (Entidad asociativa / de negocio): La inscripción formal de un alumno a un curso específico.
5. **Cuota / Pago**: Cada uno de los pagos fraccionados asociados a una matrícula.

#### 2. Atributos propuestos por entidad
- **Alumno**: `alumno_id` (PK), `nombre`, `apellidos`, `email`, `telefono`, `fecha_registro`.
- **Profesor**: `profesor_id` (PK), `nombre`, `apellidos`, `email`, `especialidad_idioma`.
- **Curso**: `curso_id` (PK), `profesor_id` (FK), `titulo`, `nivel` (A1, B2, etc.), `precio_total`.
- **Matricula**: `matricula_id` (PK), `alumno_id` (FK), `curso_id` (FK), `fecha_matriculacion`, `estado` (activa, cancelada).
- **Cuota_Pago**: `pago_id` (PK), `matricula_id` (FK), `numero_cuota`, `monto`, `fecha_vencimiento`, `fecha_pago`, `estado` (pendiente, pagado).

#### 3. Relaciones y cardinalidad
- **Profesor ➔ Curso**: Uno a Muchos ($1:N$). Un profesor puede impartir varios cursos; cada curso es impartido por un único profesor.
- **Alumno ➔ Curso**: Muchos a Muchos ($M:N$). Un alumno puede inscribirse a varios cursos y en un curso hay varios alumnos.
- **Matricula ➔ Cuota_Pago**: Uno a Muchos ($1:N$). Una matrícula puede tener una o varias cuotas asociadas.

#### 4. Tabla intermedia / asociativa necesaria
- La relación **Alumno ➔ Curso** es $M:N$.
- Requiere la tabla intermedia **`matriculas`**, no solo para resolver la relación en bases de datos relacionales, sino porque la matrícula tiene atributos propios del negocio (fecha de inscripción, estado) y sirve de anclaje para los pagos/cuotas.

```mermaid
erDiagram
    PROFESOR ||--o{ CURSO : imparte
    ALUMNO ||--o{ MATRICULA : realiza
    CURSO ||--o{ MATRICULA : contiene
    MATRICULA ||--o{ CUOTA_PAGO : fracciona_en
```

---

## 📝 Ejercicio 2 — Normalización a 3FN

### Enunciado
Te dan esta tabla plana, tal cual llega de un export de Excel de ventas:

| pedido_id | fecha_pedido | cliente_nombre | cliente_email | producto_nombre | producto_categoria | cantidad | precio_unitario |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 2026-01-05 | Ana Ruiz | ana@mail.com | Teclado mecánico | Periféricos | 2 | 45.00 |
| 1 | 2026-01-05 | Ana Ruiz | ana@mail.com | Ratón inalámbrico | Periféricos | 1 | 20.00 |
| 2 | 2026-01-06 | Luis Vega | luis@mail.com | Monitor 24" | Pantallas | 1 | 150.00 |

### 💡 Solución

#### 1. Problemas de redundancia e integridad
- **Redundancia:** Datos como el nombre y email del cliente, y la categoría del producto, se repiten en múltiples filas.
- **Anomalías de Modificación:** Si Ana cambia de email, tendríamos que actualizarlo en todas las filas donde aparece. Si olvidamos una fila, los datos quedan inconsistentes.
- **Anomalías de Inserción:** No podemos registrar un nuevo cliente si aún no ha hecho un pedido, ni crear un producto si aún no se ha vendido.
- **Anomalías de Eliminación:** Si eliminamos el único pedido de Luis Vega, perdemos también el registro de que Luis Vega existe como cliente.

#### 2. Diseño de tablas en 3FN
Para alcanzar la 3FN se eliminan dependencias parciales (2FN) y dependencias transitivas (3FN):

1. **`clientes`**: Datos propios del cliente.
2. **`categorias`**: Catálogo de categorías de productos.
3. **`productos`**: Datos del producto y referencia a su categoría.
4. **`pedidos`**: Cabecera del pedido (cliente y fecha).
5. **`lineas_pedido` / `ventas`**: Detalle de líneas de cada pedido con cantidad y precio cobrado.

#### 3. Sentencias DDL (CREATE TABLE)

```sql
-- 1. Categorías
CREATE TABLE categorias (
    id VARCHAR(36) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

-- 2. Clientes
CREATE TABLE clientes (
    id VARCHAR(36) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE
);

-- 3. Productos
CREATE TABLE productos (
    id VARCHAR(36) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    categoria_id VARCHAR(36) NOT NULL,
    precio_unitario DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (categoria_id) REFERENCES categorias(id)
);

-- 4. Pedidos (Cabecera)
CREATE TABLE pedidos (
    id VARCHAR(36) PRIMARY KEY,
    cliente_id VARCHAR(36) NOT NULL,
    fecha DATE NOT NULL,
    FOREIGN KEY (cliente_id) REFERENCES clientes(id)
);

-- 5. Detalle de Ventas / Líneas de pedido
CREATE TABLE lineas_pedido (
    pedido_id VARCHAR(36) NOT NULL,
    producto_id VARCHAR(36) NOT NULL,
    cantidad INT NOT NULL,
    precio_unitario DECIMAL(10, 2) NOT NULL,
    PRIMARY KEY (pedido_id, producto_id),
    FOREIGN KEY (pedido_id) REFERENCES pedidos(id),
    FOREIGN KEY (producto_id) REFERENCES productos(id)
);
```

#### 4. Justificación de ausencia de dependencias transitivas
> Cada atributo no clave depende directa y exclusivamente de la clave primaria de su tabla (cumpliendo la máxima: *"cada columna depende de la clave, toda la clave y nada más que de la clave"*).

---

## 📝 Ejercicio 3 — De modelo relacional a esquema en estrella

### Enunciado
Partiendo de las tablas normalizadas del Ejercicio 2, construir un modelo analítico para responder preguntas como *"¿Cuánto facturamos por categoría de producto y mes?"*.

### 💡 Solución

#### 1. Tabla de Hechos (`fact_ventas`)
- **Granularidad**: Una fila por cada línea de producto vendida dentro de un pedido.
- **Claves foráneas**: `cliente_id`, `producto_id`, `fecha_id` (o `tiempo_id`), `pedido_id` (degeneration dimension opcional).
- **Métricas**:
  - `cantidad` (aditiva)
  - `precio_unitario` (no aditiva)
  - `importe_total` = `cantidad * precio_unitario` (completamente aditiva)

#### 2. Dimensiones (mínimo 3)
1. **`dim_productos`** (Desnormalizada):
   - `producto_id` (PK / SK), `nombre_producto`, `categoria_nombre`.
2. **`dim_clientes`**:
   - `cliente_id` (PK / SK), `nombre_cliente`, `email_cliente`, `segmento_cliente`.
3. **`dim_tiempo` / `dim_fecha`**:
   - `fecha_id` (PK / SK, ej: `20260105`), `fecha_completa`, `dia`, `mes`, `nombre_mes`, `trimestre`, `año`, `es_fin_de_semana`.

#### 3. Esquema en estrella

```mermaid
erDiagram
    FACT_VENTAS }o--|| DIM_PRODUCTOS : "producto_id"
    FACT_VENTAS }o--|| DIM_CLIENTES : "cliente_id"
    FACT_VENTAS }o--|| DIM_TIEMPO : "fecha_id"

    FACT_VENTAS {
        int venta_sk PK
        int producto_id FK
        int cliente_id FK
        int fecha_id FK
        string pedido_id
        int cantidad
        decimal importe_total
    }

    DIM_PRODUCTOS {
        int producto_id PK
        string nombre
        string categoria
    }

    DIM_CLIENTES {
        int cliente_id PK
        string nombre
        string email
    }

    DIM_TIEMPO {
        int fecha_id PK
        date fecha
        int mes
        string nombre_mes
        int trimestre
        int anio
    }
```

#### 4. ¿Por qué no usamos el modelo normalizado (OLTP) para analítica?
- **Rendimiento y Complejidad:** El modelo normalizado requiere hacer múltiples `JOIN`s (entre ventas, productos, categorías, pedidos, etc.) que penalizan enormemente las consultas de agregación sobre millones de filas.
- **Facilidad de consulta:** El modelo en estrella desnormaliza las jerarquías en dimensiones planas, simplificando la escritura de consultas SQL y herramientas de BI (PowerBI, Tableau, Looker), optimizando agrupaciones temporales y por categorías.

---

## 📝 Ejercicio 4 — Claves naturales vs. claves subrogadas

### 💡 Solución

#### 1. Diferencia
- **Clave Natural:** Un identificador con significado propio de negocio en el mundo real o sistema transaccional (ej: `email`, `DNI`, `código SKU`).
- **Clave Subrogada (*Surrogate Key*):** Un identificador artificial generado por el Data Warehouse (típicamente un entero secuencial `1, 2, 3...` o `bigint`), sin significado de negocio.

#### 2. Dos razones para usar claves subrogadas en analítica
1. **Rendimiento e indexación:** Los `JOIN` sobre enteros (`INT`/`BIGINT`) son mucho más rápidos y ocupan sustancialmente menos espacio y memoria en la tabla de hechos que hacer `JOIN` sobre cadenas (`VARCHAR(100)` como un email).
2. **Gestión de histórico (SCD Tipo 2):** Permite tener múltiples filas para un mismo cliente natural cuando cambian sus datos con el tiempo, manteniendo la unicidad de cada versión.

#### 3. Escenario: El cliente cambia de email
- **Con Clave Natural (Email):**
  - Si actualizas el email en la tabla de hechos, rompes el registro histórico o tienes que hacer un costoso `UPDATE` masivo en millones de transacciones pasadas.
  - Si no lo actualizas, pierdes la coherencia entre pedidos antiguos y nuevos.
- **Con Clave Subrogada:**
  - Los pedidos históricos conservan su `cliente_sk` original. Si se aplica SCD Tipo 2, los pedidos antiguos apuntan a la versión anterior de la dimensión y los nuevos a la nueva versión con el nuevo email, sin tocar la tabla de hechos.

---

## 📝 Ejercicio 5 — Dimensiones cambiantes (SCD)

### 💡 Solución

#### 1. ¿Qué es una SCD?
Una **Slowly Changing Dimension (SCD)** es una dimensión cuyos atributos descriptivos cambian a lo largo del tiempo de forma no predecible ni con frecuencia fija (ej: la ciudad o dirección de un cliente).

#### 2. SCD Tipo 1 (Sobrescribir)
- **Método:** Se actualiza el campo `ciudad` de `Madrid` a `Barcelona` directamente en la fila existente.
- **Información perdida:** Se pierde todo el registro histórico. A nivel analítico, parecerá que los pedidos que el cliente hizo en 2024 se realizaron en Barcelona en lugar de Madrid.

#### 3. SCD Tipo 2 (Nueva fila con histórico)
- **Método:** Se inserta una nueva fila para el cliente con su nueva ciudad, cerrando la vigencia de la fila anterior.
- **Columnas necesarias:**
  - `fecha_inicio_validez` (`DATE` / `TIMESTAMP`)
  - `fecha_fin_validez` (`DATE` / `TIMESTAMP`, o `NULL` / `9999-12-31` si está activa)
  - `es_actual` / `is_active` (`BOOLEAN` o `INT`: `1` para la fila vigente, `0` para las históricas).

```sql
-- Ejemplo de estructura SCD Tipo 2
CREATE TABLE dim_clientes (
    cliente_sk INT PRIMARY KEY,         -- Clave subrogada
    cliente_id VARCHAR(36) NOT NULL,    -- Clave natural transaccional
    nombre VARCHAR(100) NOT NULL,
    ciudad VARCHAR(100) NOT NULL,
    fecha_inicio DATE NOT NULL,
    fecha_fin DATE,
    es_actual BOOLEAN NOT NULL DEFAULT TRUE
);
```

#### 4. Criterio de elección con ejemplos
- **SCD Tipo 1:** Se usa cuando el cambio es una corrección de un error tipográfico o un dato donde el histórico carece de relevancia analítica.
  - *Ejemplo:* Corregir la ortografía de un apellido (`Gonzales` ➔ `González`) o el teléfono de contacto.
- **SCD Tipo 2:** Se usa cuando el cambio afecta directamente a la atribución analítica o métricas de negocio.
  - *Ejemplo:* Cambio de región geográfica del cliente o cambio del comercial asignado a una cuenta de ventas para atribución de comisiones.

---

## 🏆 Reto Final: Modelo en estrella para la Academia de Idiomas

### 💡 Solución

#### Granularidad de la Fact Table
- **Granularidad:** Una fila por cada evento de **matriculación** de un alumno en un curso.

```mermaid
erDiagram
    FACT_MATRICULAS }o--|| DIM_ALUMNOS : "alumno_sk"
    FACT_MATRICULAS }o--|| DIM_PROFESORES : "profesor_sk"
    FACT_MATRICULAS }o--|| DIM_CURSOS : "curso_sk"
    FACT_MATRICULAS }o--|| DIM_TIEMPO : "fecha_matricula_id"

    FACT_MATRICULAS {
        int matricula_sk PK
        int alumno_sk FK
        int profesor_sk FK
        int curso_sk FK
        int fecha_matricula_id FK
        string matricula_id_origen
        int cantidad_matriculas "Métrica (1)"
        decimal importe_matricula "Métrica"
        int num_cuotas_pactadas "Métrica"
    }

    DIM_ALUMNOS {
        int alumno_sk PK
        string alumno_id
        string nombre
        string email
        string nivel_inicial
    }

    DIM_PROFESORES {
        int profesor_sk PK
        string profesor_id
        string nombre
        string especialidad_idioma
    }

    DIM_CURSOS {
        int curso_sk PK
        string curso_id
        string titulo
        string nivel
        string idioma
        string tipo_curso "Intensivo / Regular"
    }

    DIM_TIEMPO {
        int fecha_id PK
        date fecha
        int mes
        string nombre_mes
        int trimestre
        int anio
    }
```

Con este esquema podemos responder fácilmente consultas analíticas como:
```sql
SELECT 
    t.anio,
    t.nombre_mes,
    p.nombre AS profesor,
    c.tipo_curso,
    SUM(f.cantidad_matriculas) AS total_alumnos_matriculados,
    SUM(f.importe_matricula) AS facturacion_total
FROM fact_matriculas f
JOIN dim_tiempo t ON f.fecha_matricula_id = t.fecha_id
JOIN dim_profesores p ON f.profesor_sk = p.profesor_sk
JOIN dim_cursos c ON f.curso_sk = c.curso_sk
GROUP BY t.anio, t.nombre_mes, p.nombre, c.tipo_curso
ORDER BY t.anio, t.mes;
```
