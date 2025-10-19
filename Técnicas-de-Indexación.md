## 🕵🏻 Comparación Teórica de Técnicas

| Técnica | Inserción | Búsqueda | Eliminación | Búsqueda por Rango |
|---------|-----------|----------|-------------|-------------------|
| Sequential File | | | | |
| ISAM | | | | |
| Extendible Hash | | | | N/A |
| B+ Tree (Unclustered) | `O(log_M N)`  | `O(log_M N)` | `O(log_M N)` | `O(log_M N + T)` |
| R-Tree | | | | |


| Operación              | Tiempo (claves)      | I/O (páginas)                                        |
|------------------------|----------------------|------------------------------------------------------|
| Inserción              |         | ≈ altura; + I/O si hay splits                        |
| Búsqueda               |         | ≈ altura                                             |
| Búsqueda por rango     |      | ≈ altura + `O(#hojas leídas)`                        |
| Eliminación            |        | ≈ altura; + I/O por rotación/fusión                  |
| ScanAll (`getAllRecords`) | `O(N)`            | ≈ `#hojas` (una pasada por hojas; +altura inicial)   |
| ClearAll (`clear_all`) | `O(1)` (truncate) / `O(P)` si cuenta antes | `O(1)` (borrado) / `O(P)` si recorre páginas para conteo |
