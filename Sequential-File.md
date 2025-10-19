Es una de las primeras estructuras vistas en el curso. Esta técnica mantiene los registros ordenados por una clave específica en un archivo principal, utilizando un archivo auxiliar para las inserciones nuevas. Se ha optimizado las búsquedas manteniendo unn orden claro y usando búsqueda binaria.

## ↘️ Algoritmo de Inserción

---

**Proceso:**
1. Se valida que el registro contenga la columna de indexación
2. El registro se inserta en el **archivo auxiliar** (`aux_file`)
3. Se actualizan los límites mínimo y máximo si es necesario
4. Se verifica si el archivo auxiliar alcanzó el umbral máximo (`max_auxiliary_records`, por defecto 5)
5. Si se alcanza el umbral, se ejecuta el proceso de **reconstrucción**:
   - Se leen todos los registros del archivo principal y auxiliar
   - Se combinan y ordenan por la clave de indexación
   - Se reescribe el archivo principal con todos los registros ordenados
   - Se vacía el archivo auxiliar

Con este procedimiento tenemos inserciones rápidas en O(1) al escribir en el archivo auxiliar. 

## 🔎 Algoritmo de Búsqueda

---

La búsqueda de un registro por clave utiliza búsqueda binaria en el archivo principal y búsqueda lineal en el auxiliar:

**Proceso:**
1. **Búsqueda en archivo principal:**
   - Se aplica búsqueda binaria sobre los registros ordenados
   - Complejidad: O(log n) donde n es el número de registros en el archivo principal
   - Al encontrar una coincidencia, se expande la búsqueda hacia ambos lados para encontrar duplicados
   
2. **Búsqueda en archivo auxiliar:**
   - Se realiza búsqueda lineal en el archivo auxiliar
   - Se agregan todos los registros con clave coincidente

Para el manejo de duplicados, el algoritmo propuesto busca hacia adelante y atrás desde la posición encontrada para obtener todos los registros con la misma clave y de esta forma asegurar que se retornen todos los resultados.


## ➡️ Algoritmo de Búsqueda por Rango

---

Aprovechando que el archivo principal está ordenado, se puede realizar una búsqueda eficiente por rango.

**Proceso:**
1. **Optimización temprana:** Se verifican los límites (`_min_bound`, `_max_bound`) para descartar rangos fuera del conjunto de datos
2. **Búsqueda binaria para límite inferior:**
   - Se encuentra la primera posición que cumple con `begin_key`
   - Se respeta el parámetro `begin_inclusive`
3. **Búsqueda binaria para límite superior:**
   - Se encuentra la última posición que cumple con `end_key`
   - Se respeta el parámetro `end_inclusive`
4. **Extracción de registros:** Se recorren secuencialmente las posiciones entre `start_pos` y `end_pos`
5. **Filtrado en archivo auxiliar:** Se realiza búsqueda lineal aplicando las condiciones del rango

## 🗑️ Algoritmo de Eliminación

---

La eliminación física remueve registros tanto del archivo principal como del auxiliar:

**Proceso:**
1. Se leen todos los registros del archivo principal
2. Se filtran los registros cuya clave no coincide con la clave a eliminar
3. Si se eliminaron registros, se reescribe el archivo principal con los registros filtrados
4. Se actualiza el contador `_main_record_count`
5. Se repite el proceso para el archivo auxiliar
6. Se retorna `True` si se eliminó al menos un registro

Esta implementación realiza eliminación física (reescritura), no eliminación lógica (marcado). Esto garantiza recuperación de espacio pero tiene mayor costo computacional.

## ⌛️ Análisis de Complejidad
---

| Operación | Mejor Caso | Caso Promedio | Peor Caso | Observaciones |
|-----------|------------|---------------|-----------|---------------|
| **Inserción** | O(1) | O(1) | O(n log n) | O(1) cuando no hay reconstrucción. O(n log n) durante reconstrucción (sorting). |
| **Búsqueda** | O(log n) | O(log n + k) | O(n + m) | k = duplicados, m = tamaño auxiliar. Peor caso cuando todos los registros están en auxiliar. |
| **Búsqueda por Rango** | O(log n + r) | O(log n + r) | O(n + m) | r = registros en rango. Búsqueda binaria para encontrar límites. |
| **Eliminación** | O(n) | O(n) | O(n + m) | Requiere leer y reescribir archivos completos. |