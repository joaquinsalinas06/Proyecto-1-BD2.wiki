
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

Se observa que el índice hash cumple eficientemente su función de búsqueda exacta, mantiene tiempos bajos (entre 3-9 ms) independientemente del tamaño del dataset. Sin embargo, las operaciones que requieren acceso secuencial (Publisher, Price Range, PK Range, Positive y Delete) muestran un rendimiento notablemente inferior con tiempos que se incrementan significativamente conforme crece el volumen de datos, alcanzando más de 7 segundos en el dataset de 100,000 registros. Esto demuestra que el índice hash es óptimo exclusivamente para búsquedas por igualdad, mientras que para operaciones de rango esta opción de índice no es la mejor.

<img width="1000" height="450" alt="tabla2" src="https://github.com/user-attachments/assets/caf8082a-aba7-4c36-95c6-7df2eba0597d" />
<img width="1000" height="450" alt="tabla6" src="https://github.com/user-attachments/assets/604052d2-4fac-490e-8b5f-3b38069285d3" />
<img width="1000" height="450" alt="tabla3" src="https://github.com/user-attachments/assets/03c36c2d-355f-4b32-9f71-89ea99c2042a" />
<img width="1000" height="450" alt="tabla4" src="https://github.com/user-attachments/assets/8e742cdc-363a-4bde-8aed-928e85c248f3" />
<img width="1000" height="450" alt="tabla5" src="https://github.com/user-attachments/assets/006603c2-890f-4d80-b369-e2134fdc316d" />





