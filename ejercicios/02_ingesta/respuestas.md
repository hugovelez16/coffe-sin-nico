# 📥 Módulo 02: Ingesta de Datos — Enunciados y Respuestas

---

## 📝 Ejercicio 1 — Extracción y validación básica de un CSV

### Enunciado
Te dan un archivo CSV de ventas con problemas intencionales:

```csv
id,fecha,cliente,importe
1,2026-01-05,Ana Ruiz,45.00
2,2026-01-06,Luis Vega,
3,31-01-2026,Marta Soto,120.50
4,2026-01-07,Ana Ruiz,abc
```

### 💡 Solución

#### 1. Detección de anomalías y justificación de acciones
- **Valores nulos (`importe` vacío en id 2):**
  - *Acción:* **Marcar para revisión / cuarentena**. En ventas, un importe nulo no se puede autocompletar con 0 (falsearía el ticket medio ni sabemos si fue una venta regalada o un fallo de registro).
- **Formatos de fecha inconsistentes (`31-01-2026` vs `2026-01-05` en id 3):**
  - *Acción:* **Corregir automáticamente**. Con `pd.to_datetime(..., dayfirst=True)` se puede parsear y estandarizar al formato ISO `YYYY-MM-DD`.
- **Importes no numéricos (`abc` en id 4):**
  - *Acción:* **Descartar / Cuarentena**. Es un dato corrupto que no puede ser casteado a número.

#### 2. Código Python (`validar_csv.py`)

```python
import io
import pandas as pd

csv_data = """id,fecha,cliente,importe
1,2026-01-05,Ana Ruiz,45.00
2,2026-01-06,Luis Vega,
3,31-01-2026,Marta Soto,120.50
4,2026-01-07,Ana Ruiz,abc"""

# 1. Lectura como texto para no perder nada en la detección
df = pd.read_csv(io.StringIO(csv_data), dtype=str)

def validar_fila(row):
    motivos_error = []
    
    # Validar fecha
    try:
        fecha_parsed = pd.to_datetime(row['fecha'], dayfirst=True, errors='raise')
    except Exception:
        motivos_error.append("Formato de fecha inválido")
        
    # Validar importe numérico y no nulo
    if pd.isna(row['importe']) or row['importe'].strip() == "":
        motivos_error.append("Importe nulo o vacío")
    else:
        try:
            val = float(row['importe'])
            if val < 0:
                motivos_error.append("Importe negativo")
        except ValueError:
            motivos_error.append("Importe no numérico")
            
    return "; ".join(motivos_error) if motivos_error else "OK"

df['validacion'] = df.apply(validar_fila, axis=1)

# Separar en limpios y sospechosos
df_limpios = df[df['validacion'] == "OK"].copy()
df_sospechosos = df[df['validacion'] != "OK"].copy()

# Normalizar formatos en los limpios
df_limpios['fecha'] = pd.to_datetime(df_limpios['fecha'], dayfirst=True).dt.strftime('%Y-%m-%d')
df_limpios['importe'] = df_limpios['importe'].astype(float)
df_limpios.drop(columns=['validacion'], inplace=True)

print("=== FILAS LIMPIAS ===")
print(df_limpios)

print("\n=== FILAS SOSPECHOSAS (CUARENTENA) ===")
print(df_sospechosos)
```

---

## 📝 Ejercicio 2 — Carga completa vs. carga incremental

### 💡 Solución

#### 1. Carga Full vs. Carga Incremental
- **Carga Full:** Extrae y procesa la totalidad del conjunto de datos histórico en cada ejecución.
  - *Ventaja:* Es simple y corrige discrepancias automáticamente.
  - *Desventaja:* Inviable para grandes volúmenes de datos por tiempo y consumo de recursos.
- **Carga Incremental:** Extrae únicamente los registros creados o modificados desde la última ejecución exitosa (*high watermark*).
  - *Ventaja:* Altamente eficiente y escalable.
  - *Desventaja:* Mayor complejidad y riesgo de desincronización si hay borrados físicos o cambios que eluden la marca de agua.

#### 2. Lógica de Watermarking (Pseudocódigo / SQL)

```sql
-- 1. Obtener la última marca de agua registrada en la tabla de control
SELECT ultima_marca_agua FROM control_ejecuciones WHERE pipeline = 'ingesta_pedidos';

-- 2. Extraer solo lo nuevo/modificado del origen
SELECT * FROM pedidos_origen 
WHERE updated_at > :ultima_marca_agua 
ORDER BY updated_at ASC;

-- 3. Tras procesar y cargar en destino, actualizar la marca de agua con el MAX(updated_at) extraído
UPDATE control_ejecuciones 
SET ultima_marca_agua = :nuevo_max_updated_at, fecha_ejecucion = CURRENT_TIMESTAMP 
WHERE pipeline = 'ingesta_pedidos';
```

#### 3. Escenarios de fallo silencioso
1. **Borrados físicos (`DELETE FROM pedidos WHERE id = 5`):** Al eliminar la fila del origen, la fila desaparece sin dejar rastro de `updated_at`. En el Data Warehouse la fila seguirá existiendo para siempre.
2. **Actualizaciones sin trigger / `updated_at` desactualizado:** Un `UPDATE` directo en base de datos que no actualice `updated_at`.
3. **Desfase de reloj / transacciones concurrentes:** Un pedido con `updated_at = 10:00:00` pero cuya transacción se confirma a las `10:00:05`, después de que la ingesta de las 10:00:01 haya leído el watermark.

#### 4. Cómo mitigar estos problemas
- **CDC (Change Data Capture):** Leer el log de transacciones de la base de datos (con herramientas como Debezium / Kafka Connect) que captura `INSERT`, `UPDATE` y `DELETE`.
- **Soft Deletes:** Obligar a que los borrados en origen sean lógicos (`is_deleted = TRUE`, `deleted_at = NOW()`).
- **Reconciliación periódica:** Ejecutar una carga full semanal o mensual (o comparación de hashes por clave) para purgar inconsistencias.

---

## 📝 Ejercicio 3 — Consumir una API pública con paginación

### 💡 Solución

#### Código Python con manejo de errores (500, 429) y persistencia en SQLite:

```python
import time
import sqlite3
import requests

API_URL = "https://jsonplaceholder.typicode.com/posts"
DB_PATH = "ingesta_posts.db"

def init_db():
    with sqlite3.connect(DB_PATH) as conn:
        conn.execute("""
            CREATE TABLE IF NOT EXISTS posts (
                id INTEGER PRIMARY KEY,
                user_id INTEGER,
                title TEXT,
                body TEXT,
                ingested_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        """)

def fetch_posts_paginados(limit=20):
    page = 1
    all_posts = []
    
    while True:
        params = {"_page": page, "_limit": limit}
        max_retries = 3
        backoff_seconds = 2
        
        response = None
        for attempt in range(max_retries):
            try:
                response = requests.get(API_URL, params=params, timeout=10)
                
                # Manejo de Rate Limiting (429)
                if response.status_code == 429:
                    retry_after = int(response.headers.get("Retry-After", backoff_seconds))
                    print(f"[WARNING] 429 Too Many Requests. Esperando {retry_after}s...")
                    time.sleep(retry_after)
                    continue
                
                # Manejo de Error de Servidor (500, 502, 503)
                if response.status_code >= 500:
                    print(f"[WARNING] Error {response.status_code}. Reintento {attempt+1}/{max_retries} en {backoff_seconds}s...")
                    time.sleep(backoff_seconds)
                    backoff_seconds *= 2
                    continue
                
                response.raise_for_status()
                break
            except requests.RequestException as e:
                print(f"[ERROR] Error de red: {e}. Reintentando...")
                time.sleep(backoff_seconds)
                backoff_seconds *= 2
        
        if response is None or response.status_code != 200:
            print(f"[ERROR] Imposible obtener datos para la página {page}")
            break
            
        data = response.json()
        if not data:  # Si la página viene vacía, terminamos
            break
            
        all_posts.extend(data)
        print(f"[INFO] Descargada página {page} ({len(data)} registros)")
        page += 1
        
    return all_posts

def save_to_sqlite(posts):
    with sqlite3.connect(DB_PATH) as conn:
        cursor = conn.cursor()
        for p in posts:
            cursor.execute("""
                INSERT OR REPLACE INTO posts (id, user_id, title, body)
                VALUES (?, ?, ?, ?)
            """, (p['id'], p['userId'], p['title'], p['body']))
        conn.commit()
    print(f"[INFO] Guardados {len(posts)} posts en SQLite.")

if __name__ == "__main__":
    init_db()
    posts = fetch_posts_paginados()
    save_to_sqlite(posts)
```

---

## 📝 Ejercicio 4 — Duplicados e idempotencia

### 💡 Solución

#### 1. ¿Qué es la idempotencia?
La **idempotencia** es la propiedad por la cual ejecutar una operación múltiples veces produce exactamente el mismo resultado y estado final que ejecutarla una sola vez ($f(f(x)) = f(x)$).

#### 2. ¿Qué ocurriría si no fuera idempotente?
- Si usamos un `INSERT` simple sin control de duplicados, la tabla duplicará las filas en cada reintento, corrompiendo métricas y duplicando facturación.
- Si hay una `PRIMARY KEY`, el pipeline fallará con error de clave duplicada (`IntegrityError`), deteniendo la ingesta.

#### 3. Estrategia de Carga Idempotente: `UPSERT` / `INSERT ... ON CONFLICT`
Se elige **`INSERT ... ON CONFLICT (id) DO UPDATE SET ...`** porque:
- Permite actualizar campos si el registro cambió en origen.
- No borra y recrea la fila innecesariamente (evitando bloqueos masivos).

```sql
INSERT INTO posts (id, user_id, title, body)
VALUES (:id, :user_id, :title, :body)
ON CONFLICT(id) DO UPDATE SET
    user_id = excluded.user_id,
    title = excluded.title,
    body = excluded.body,
    ingested_at = CURRENT_TIMESTAMP;
```

#### 4. Consulta SQL para detectar duplicados

```sql
SELECT 
    id, 
    COUNT(*) AS total_ocurrencias
FROM posts
GROUP BY id
HAVING COUNT(*) > 1;
```

---

## 📝 Ejercicio 5 — Cambios de esquema en origen (Schema Drift)

### 💡 Solución

#### 1. ¿Qué es el Schema Drift?
Es la modificación no planificada, imprevista y heterogénea en la estructura de los datos de origen (nuevas columnas, columnas eliminadas, cambios de tipos de datos o nombres).

#### 2. Detección automática
- Validar el esquema del payload JSON contra un contrato esperado (usando bibliotecas como `pydantic` o `jsonschema`).
- Comparar el conjunto de claves del JSON entrante (`set(payload.keys())`) contra las columnas registradas en el metadato del pipeline.

#### 3. Estrategia para **campos nuevos** (`metodo_pago`)
- **Landing flexible (Columna JSON / Raw payload):** Guardar siempre el JSON crudo en una columna `raw_payload JSON/TEXT` o `extra_attributes JSON`. De esta manera ningún dato nuevo se pierde aunque no tenga columna fija todavía.
- **Evolución de esquema:** Si se detecta un campo nuevo, disparar una alerta al equipo de datos y opcionalmente ejecutar un `ALTER TABLE ADD COLUMN` automático si cumple reglas de tipado seguro.

#### 4. Estrategia para **campos que desaparecen** (`descuento`)
- **Manejo de Nulos:** Rellenar con `NULL` en la tabla relacional.
- **Diferenciación:**
  - Si la clave **no existe en el JSON**, registrar un flag o metadato `campo_descuento_presente = FALSE`.
  - Si la clave **viene explícita como `"descuento": null`**, el valor es `NULL` pero la clave sí estuvo presente.

---

## 🏆 Reto Final: Pipeline Robusto Integrado

Script completo en Python (`pipeline_ingesta_robusto.py`):

```python
import sqlite3
import requests
import json
import logging
from datetime import datetime

logging.basicConfig(level=logging.INFO, format="%(asctime)s [%(levelname)s] %(message)s")

API_URL = "https://jsonplaceholder.typicode.com/posts"
DB_PATH = "pipeline_completo.db"

EXPECTED_SCHEMA = {"id", "userId", "title", "body"}

def setup_database():
    with sqlite3.connect(DB_PATH) as conn:
        conn.execute("""
            CREATE TABLE IF NOT EXISTS raw_posts (
                id INTEGER PRIMARY KEY,
                user_id INTEGER,
                title TEXT,
                body TEXT,
                raw_json TEXT,
                schema_version TEXT,
                updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        """)
        conn.execute("""
            CREATE TABLE IF NOT EXISTS pipeline_state (
                pipeline_name TEXT PRIMARY KEY,
                last_watermark INTEGER,
                last_run TIMESTAMP
            )
        """)

def get_watermark():
    with sqlite3.connect(DB_PATH) as conn:
        row = conn.execute(
            "SELECT last_watermark FROM pipeline_state WHERE pipeline_name = 'posts_ingest'"
        ).fetchone()
        return row[0] if row else 0

def update_watermark(new_watermark):
    with sqlite3.connect(DB_PATH) as conn:
        conn.execute("""
            INSERT INTO pipeline_state (pipeline_name, last_watermark, last_run)
            VALUES ('posts_ingest', ?, CURRENT_TIMESTAMP)
            ON CONFLICT(pipeline_name) DO UPDATE SET
                last_watermark = excluded.last_watermark,
                last_run = CURRENT_TIMESTAMP
        """, (new_watermark,))

def extract_and_validate():
    response = requests.get(API_URL, timeout=10)
    response.raise_for_status()
    raw_records = response.json()
    
    clean_records = []
    max_id = get_watermark()
    
    for item in raw_records:
        # 1. Detección de Schema Drift
        current_keys = set(item.keys())
        missing_keys = EXPECTED_SCHEMA - current_keys
        extra_keys = current_keys - EXPECTED_SCHEMA
        
        if missing_keys or extra_keys:
            logging.warning(
                f"[SCHEMA DRIFT] Detectado en post ID {item.get('id')}: "
                f"Faltan={missing_keys}, Nuevas={extra_keys}"
            )
            
        # 2. Validación de datos
        try:
            post_id = int(item['id'])
            user_id = int(item['userId'])
            title = str(item.get('title', '')).strip()
            body = str(item.get('body', '')).strip()
            
            if not title:
                logging.error(f"Fila inválida descartada: título vacío en ID {post_id}")
                continue
                
            clean_records.append({
                "id": post_id,
                "user_id": user_id,
                "title": title,
                "body": body,
                "raw_json": json.dumps(item),
                "schema_version": "v1" if not extra_keys else "drift_detected"
            })
            
            if post_id > max_id:
                max_id = post_id
                
        except (ValueError, KeyError) as e:
            logging.error(f"Error procesando registro: {e}")
            
    return clean_records, max_id

def load_idempotent(records):
    with sqlite3.connect(DB_PATH) as conn:
        cursor = conn.cursor()
        for r in records:
            cursor.execute("""
                INSERT INTO raw_posts (id, user_id, title, body, raw_json, schema_version, updated_at)
                VALUES (?, ?, ?, ?, ?, ?, CURRENT_TIMESTAMP)
                ON CONFLICT(id) DO UPDATE SET
                    user_id = excluded.user_id,
                    title = excluded.title,
                    body = excluded.body,
                    raw_json = excluded.raw_json,
                    schema_version = excluded.schema_version,
                    updated_at = CURRENT_TIMESTAMP
            """, (r['id'], r['user_id'], r['title'], r['body'], r['raw_json'], r['schema_version']))
        conn.commit()
    logging.info(f"[SUCCESS] Ingesta finalizada con éxito: {len(records)} registros procesados.")

if __name__ == "__main__":
    setup_database()
    records, new_watermark = extract_and_validate()
    if records:
        load_idempotent(records)
        update_watermark(new_watermark)
```
