## 🌳 B+ Tree (Clustered / Índice Primario)

Estructura arbolada balanceada (`M` hijos por nodo interno). En **esta implementación**:

- Cada **página** almacena hasta `K = M - 1` **keys** ordenadas.
- Las **hojas** guardan `DynamicRecord` 1:1 con las keys y están **encadenadas** via `next_page` (rangos eficientes).
- Los **internos** mantienen **claves separadoras** y punteros `children[0..count]`.
- Índice **clustered** ⇒ **clave primaria única** (no se admiten duplicados).

---

#### ↘️ Algoritmo de Inserción (`add` + `_insert`)
**Proceso:**
1. **Construcción del registro** con `DynamicRecord(table_schema, **record)`.
2. **Árbol vacío** (archivo no existe): crear raíz **hoja**, setear `keys[0]=key`, `records[0]=record`, `count=1`, escribir a disco.
3. **Inserción recursiva** `_insert(id, key, record)`:
   - **Descenso** por internos con `i = _lower_bound(keys, count, key)` → `children[i]`.
   - **Unicidad** en hoja: si `keys[i] == key` ⇒ **no inserta** (clustered).
   - **Hoja con espacio**: `_relocate` (shift-right de `keys/records`), persistir con `_set_page_by_id`.
   - **Hoja llena**: **split**:
     - Si `M` **par** ⇒ `_split_par(...)`.
     - Si `M` **impar** ⇒ `_split_impar(...)`.
     - Devuelve `ExtractionResult(key=middle, right_tree=nuevo_pid)` para **promover** al padre.
   - **Interno tras split del hijo**:
     - **Con espacio** ⇒ `_relocate_right` inserta la **clave promovida** y el **puntero derecho**, persistir.
     - **Sin espacio** ⇒ split del **interno** con `_split_par/_split_impar`.
4. **Split en raíz**: si `_insert` retorna `ExtractionResult`, crear **nuevo root interno** con `keys[0]=middle`, `children[0]=old_root`, `children[1]=right_tree`.
> En hojas, el split mantiene el encadenado: `right_node.next_page = node.next_page; node.next_page = right_pid`.

---

#### 🔎 Algoritmo de Búsqueda (`search`)
**Proceso:**
1. Si `root_page < 0` ⇒ `[]`.
2. **Descenso** por internos con `_lower_bound` hasta hoja.
3. En la **hoja**, `i = _lower_bound(keys, count, key)`:
   - Si `i < count` y `keys[i] == key` ⇒ `[{ "primary_key": <pk del record[i]> }]`.
   - Si no ⇒ `[]`.

---

#### ➡️ Algoritmo de Búsqueda por Rango (`rangeSearch`)
**Proceso:**
1. Normalizar límites (`lo ≤ hi`).
2. **Bajar** a la hoja que contendría `lo` usando `_lower_bound` en cada nivel.
3. **Escaneo de hojas**:
   - Desde `i = _lower_bound(leaf.keys, leaf.count, lo)` mientras `key ≤ hi`, emitir `{"primary_key": pk}`.
   - Continuar por `next_page` hasta superar `hi` o no haya más hojas.

---

#### 🗑️ Algoritmo de Eliminación (`remove` + `_remove`)
**Proceso:**
1. **Descenso** recursivo hasta la hoja objetivo.
2. En **hoja**:
   - Si existe la clave, `_pop_element(node, pos)` (shift-left de `keys/records/children`), `count--`, persistir.
3. **Reparación de sub-ocupación** (si `count < ⌊(M-1)/2⌋`):
   - **Rotación** con hermano izquierdo/derecho si puede prestar:
     - Usar `_extract_last/_extract_first` y `_relocate_left/_relocate_right`, **actualizando la separadora del padre**.
   - **Fusión (join)** si no hay préstamo:
     - `_join(left, sep, right)`; ajustar `next_page` en hojas; eliminar separadora y puntero en el padre.
4. **Ajuste de raíz**:
   - Si la raíz queda sin claves y tiene un hijo ⇒ ese hijo pasa a ser la nueva raíz.
   - Si no tiene hijos ⇒ índice vacío (`root_page = -1`).

---

#### ⏱️ Análisis de Complejidad

| Operación              | Tiempo (claves)      | I/O (páginas)                                        |
|------------------------|----------------------|------------------------------------------------------|
| Inserción              | `O(log_M N)`         | ≈ altura; + I/O si hay splits                        |
| Búsqueda               | `O(log_M N)`         | ≈ altura                                             |
| Búsqueda por rango     | `O(log_M N + T)`     | ≈ altura + `O(#hojas leídas)`                        |
| Eliminación            | `O(log_M N)`         | ≈ altura; + I/O por rotación/fusión                  |
| ScanAll (`getAllRecords`) | `O(N)`            | ≈ `#hojas` (una pasada por hojas; +altura inicial)   |
| ClearAll (`clear_all`) | `O(1)` (truncate) / `O(P)` si cuenta antes | `O(1)` (borrado) / `O(P)` si recorre páginas para conteo |


- **Altura**: `O(log_M N)` por alto fan-out.
- **Rangos** eficientes por el encadenado `next_page`.
- **Clustered** ⇒ sin duplicados; `search` retorna a lo sumo **1** resultado.
