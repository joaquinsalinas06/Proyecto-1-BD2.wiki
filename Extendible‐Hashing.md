# 📊 Extendible Hashing

Estructura de indexación dinámica basada en hashing que utiliza un directorio de punteros y un conjunto de buckets. Permite búsquedas exactas en tiempo O(1) mediante función hash, pero  limita a que las claves esten ordenadas de las claves.

## 📌 Estructura General

**Componentes clave:**
- **Directory**: Array de `2^d` punteros a buckets que crece dinamicamente
- **Buckets**: Bloques de almacenamiento con capacidad fija `B`
- **Hash Function**: Convierte clave → binario, extrae últimos `d` bits para indexar
- **Profundidad Global (d)**: Número de bits utilizados del hash para indexar el directory
- **Profundidad Local (d_i)**: Bits que identifican cada bucket (puede ser ≤ d)

**Ventaja principal:** Acceso directo en **1 I/O** para búsquedas exactas, sin necesidad de recorrer árboles.

---

## ↘️ Algoritmo de Inserción

---

La inserción maneja tres casos según el estado del bucket y las profundidades:

**Proceso general:**
1. Aplicar función hash a la clave: `h(key) → hash_value`
2. Extraer últimos `d` bits del hash: `hash_value & ((1 << d) - 1)`
3. Usar resultado como índice en el directory: `directory[bucket_index]`
4. Acceder al bucket correspondiente

### **Caso 1: Bucket con espacio disponible**
- Se inserta directamente en el bucket
- Se escribe el bucket actualizado en disco
- **Complejidad**: O(1) - Un acceso al directory + una escritura al bucket
- **I/O**: 1 escritura

### **Caso 2: Bucket lleno + `profundidad_local < profundidad_global`**
El directory ya tiene suficientes bits, solo se necesita dividir el bucket:
1. Incrementar profundidad_local del bucket en 1
2. Crear nuevo bucket hermano
3. Redistribuir registros según el bit adicional
4. Actualizar entradas del directory para apuntar al nuevo bucket
5. Insertar el registro nuevo en el bucket correspondiente
- **Complejidad**: O(B) donde B = capacidad del bucket (redistribuir registros)
- **I/O**: 2 escrituras (ambos buckets)

### **Caso 3: Bucket lleno + `profundidad_local == profundidad_global`**
Se necesitan más bits para distinguir buckets:
1. **Duplicar el directory**: `2^d → 2^(d+1)` entradas
2. Incrementar profundidad_global en 1
3. Aplicar split de bucket (Caso 2)
- **Complejidad**: O(2^d + B) - Copiar directory completo + redistribuir bucket
- **I/O**: O(2^d) para actualizar directory + 2 escrituras de buckets

### **Caso Extra: Claves repetidas**

Cuando se aplica este indice a un campo donde dicho valor se repita varias veces (Por ejemplo, el nombre Peru se puede repetir 24 veces entre todos los departamentos) entonces se genera un encadenamiento de overflow, cosa que al ubicar un unico valor, se sigue ese encadenamiento.

---

## 🔎 Algoritmo de Búsqueda

---

La búsqueda exacta aprovecha la función hash para acceso directo al bucket:

**Proceso:**
1. Aplicar función hash a la clave: `h(key) → hash_value`
2. Extraer últimos `d` bits: `hash_value & ((1 << d) - 1) → bucket_index`
3. Acceder directamente al bucket: `directory[bucket_index]`
4. Realizar búsqueda lineal dentro del bucket comparando claves

**Características importantes:**
- **Acceso directo en 1 I/O**: No se requiere recorrer árbol ni índices intermedios
- **Búsqueda lineal en bucket**: Se recorren hasta `B` registros en memoria

### **Complejidad:**
- **Peor caso**: O(B x K) - Encontrar una clave que tenga muchos elementos repetidos y/o explorar todos los elementos de un bucket

Esta es la **ventaja fundamental** de Extendible Hashing: acceso directo en tiempo constante con un solo acceso a disco, ideal para búsquedas por igualdad en tablas grandes.

---

## ➡️ Algoritmo de Búsqueda por Rango

---

### ** Extendible Hash no soporta búsquedas por rango**

1. **La función hash destruye el orden**: Claves consecutivas `k` y `k+1` tienen hashes completamente diferentes
2. **No hay relación espacial**: No existe un orden entre los buckets, unicamente entre las claves y hacia donde van segun su valor hasheado
3. **Distribución aleatoria**: Los registros se distribuyen uniformemente sin preservar secuencialidad
---

## 🗑️ Algoritmo de Eliminación

---
Nuestra implementación utiliza el enfoque más directo de eliminación:

**Proceso:**
1. Aplicar función hash a la clave: `h(key) → hash_value`
2. Calcular índice del directory: `hash_value & ((1 << d) - 1)`
3. Acceder al bucket correspondiente
4. Buscar el registro en el bucket (búsqueda lineal)
5. Eliminar el registro del bucket
6. Reescribir el bucket actualizado en disco

### **Complejidad:**
- **Peor caso**: O(B × k) donde k = número de overflow buckets en la cadena

---

## ⌛️ Análisis de Complejidad

---

| Operación | Mejor Caso | Caso Promedio | Peor Caso | I/O Típico | Observaciones |
|-----------|------------|---------------|-----------|------------|---------------|
| **Inserción** | O(1) | **O(1) | O(2^d + B) | 1-2 escrituras | Splits raros con buen factor de carga |
| **Búsqueda Exacta** | O(1) | **O(B/2)** | O(B) | 1 lectura | Acceso directo sin recorrer árbol |
| **Búsqueda por Rango** | - | - | - |- | No esta implementado, levanta error cuando se invoca a range search para este indice |
| **Eliminación** | O(1) | O(B) | O(2^d) | 1-2 escrituras | Merge opcional para recuperar espacio |

### **Características de Rendimiento:**

✅ **Ventajas clave:**
- **Búsqueda exacta rapida**: O(1) con **1 solo acceso a disco**
- **Escalabilidad dinámica**: Directory crece incrementalmente sin reorganización global
- **Splits locales**: Solo afectan un bucket, no toda la estructura
- **Sin rebalanceo complejo**: A diferencia de B+ Tree, no hay rotaciones

❌ **Desventajas críticas:**
- **No existe busqueda por rangp**: Se tendria que realizar una busqueda lineal, que indirectamente seria lo mismo que no aplicar un indice a esta columna
- **Alto uso de memoria**: Memoria crece exponencialmente (2^d punteros)
- **Splits en cadena**: Un split puede desencadenar múltiples duplicaciones de directory
- **No preserva orden**: Imposible recorrer claves ordenadamente