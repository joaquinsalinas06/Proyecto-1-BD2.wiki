
# 🧪 Configuración de Pruebas

---

## 📈 Dataset Utilizado

---

## 📊 Métricas de Evaluación

---

- Tiempo de ejecución en milisegundos

## ↘️ Resultados de Inserción

---

### 📉 Gráfico Comparativo

---

### 🎯 Tabla de Resultados

---

| Técnica | N=1K (ms) | N=10K (ms) | N=100K (ms) |
|---------|-----------|------------|-------------|
| Sequential File | | | |
| ISAM | | | |
| Extendible Hash | | | |
| B+ Tree (Clustered) | | | |
| B+ Tree (Unclustered) | | | |
| R-Tree | | | |

## 🔎 Resultados de Búsqueda

---

### 📉 Gráfico Comparativo

---

### 🎯 Tabla de Resultados

---

| Técnica | N=1K (ms) | N=10K (ms) | N=100K (ms) |
|---------|-----------|------------|-------------|
| Sequential File | | | |
| ISAM | | | |
| Extendible Hash | | | |
| B+ Tree (Clustered) | | | |
| B+ Tree (Unclustered) | | | |
| R-Tree | | | |

## ➡️ Resultados de Búsqueda por Rango

---

### 📉 Gráfico Comparativo

---

### 🎯 Tabla de Resultados

---

| Técnica | N=1K (ms) | N=10K (ms) | N=100K (ms) |
|---------|-----------|------------|-------------|
| Sequential File | | | |
| ISAM | | | |
| Extendible Hash | - | - | - |
| B+ Tree (Clustered) | | | |
| B+ Tree (Unclustered) | | | |
| R-Tree | | | |

## 🗑️ Resultados de Eliminación

---

### 📉 Gráfico Comparativo

---

### 🎯 Tabla de Resultados

---

| Técnica | N=1K (ms) | N=10K (ms) | N=100K (ms) |
|---------|-----------|------------|-------------|
| Sequential File | | | |
| ISAM | | | |
| Extendible Hash | | | |
| B+ Tree (Clustered) | | | |
| B+ Tree (Unclustered) | | | |
| R-Tree | | | |

## Análisis general
<img width="1000" height="450" alt="tabla1" src="https://github.com/user-attachments/assets/36553989-7a25-4a51-b8c6-b980fe1b4eaa" />

Se observa que el índice hash cumple eficientemente su función de búsqueda exacta, mantiene tiempos bajos (entre 3-9 ms) independientemente del tamaño del dataset. Sin embargo, las operaciones que requieren acceso secuencial muestran un rendimiento inferior con tiempos que se incrementan conforme crece el volumen de la data. Esto demuestra que el índice hash es óptimo exclusivamente para búsquedas por igualdad, mientras que para operaciones de rango esta opción de índice no es la mejor.

<img width="1000" height="450" alt="tabla2" src="https://github.com/user-attachments/assets/caf8082a-aba7-4c36-95c6-7df2eba0597d" />

La combinación de B+Tree con índice hash tiene un rendimiento aceptable. Las búsquedas exactas tienen tiempos excelentes entre 5-13 ms debido al índice hash. Lo más destacable es que las operaciones de eliminación se mantienen eficientes en aproximadamente 63-84 ms independientemente del tamaño del dataset, es una gran mejora comparado al Sequential.

<img width="1000" height="450" alt="tabla6" src="https://github.com/user-attachments/assets/604052d2-4fac-490e-8b5f-3b38069285d3" />

Para este caso, notamos las búsquedas por rango sobre la clave primaria (PK Range) son notablemente más eficientes (26-602 ms) porque aprovechan el ordenamiento del ISAM. Además se puede apreciar que para la inserción y eliminación se mantienen buenos tiempos a pesar del tamaño del dataset, lo cual se puede considerar como una buena ventaja.

<img width="1000" height="450" alt="tabla3" src="https://github.com/user-attachments/assets/03c36c2d-355f-4b32-9f71-89ea99c2042a" />

El R-Tree con sequential es aprovechable para las consultas espaciales. Las búsquedas por clave exacta son muy ineficientes independientemente del tamaño del dataset, pero las operaciones espaciales tienen un rendimiento excelente en general (para cualquier tamaño de data). Esta estructura es efectiva únicamente cuando nuestra prioridad son las consultas espaciales. 

<img width="1000" height="450" alt="tabla4" src="https://github.com/user-attachments/assets/8e742cdc-363a-4bde-8aed-928e85c248f3" />

Aquí se puede evidenciar que las búsquedas exactas son muy rápidas gracias al B+Tree. Y al igual que en la comparación anterior (que involucra B+tree) las inserciones y eliminaciones tienen una mejora en comparación a usar Sequential.

<img width="1000" height="450" alt="tabla5" src="https://github.com/user-attachments/assets/006603c2-890f-4d80-b369-e2134fdc316d" />

Nuevamente se puede apreciar que las búsquedas exactas son muy rápidas y estables. Las inserciones y eliminaciones se mantienen estables pero para la búsqueda espacial el rendimiento se muestra ligeramente peor.





