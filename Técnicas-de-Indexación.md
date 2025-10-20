## 🕵🏻 Comparación Teórica de Técnicas


| Técnica | Inserción | Búsqueda | Eliminación | Búsqueda por Rango |
|---------|-----------|----------|-------------|-------------------|
| **Sequential File** | `O(N log N)` | `O(log N)` | `O(N)` | `O(log N + K)` |
| **ISAM** | `O(log N)` / `O(log N + k)` overflow | `O(log N)` / `O(log N + k)`  | `O(log N + k)` | `O(log N + K)` |
| **Extendible Hash** |  `O(2^d + B)` | `O(1)` | `O(1)` | **N/A** (Full Scan) |
| **B+ Tree (Clustered)** | `O(log_M N)`  | `O(log_M N)` | `O(log_M N)` | `O(log_M N + K)` |
| **R-Tree** | `O(log_M N)` | `O(log_M N)` | `O(log_M N)` | `O(log_M N + K)` |
