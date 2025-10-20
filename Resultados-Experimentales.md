# Benchmarks

---

## Datasets Utilizado

Se emplearon dos datasets de datos principales, estos fueron extraidos de Kaggle, y con motivos de tomar elementos que resulten interesantes de visualizar, se simplifico algunos campos 

- **[US Airbnb](https://www.kaggle.com/datasets/kritikseth/us-airbnb-open-data)**: Dataset con coordenadas espaciales (latitud, longitud) y atributos categóricos como ciudad, tipo de habitación y precio, donde el indice de la vivenda fue utilizado como indice primario y las coordenadas utilizaban el RTree.

- **[Steam Games](https://www.kaggle.com/datasets/fronkongames/steam-games-dataset)**: Dataset con distintos campos, donde el AppID funciona como clave primaria y el campo de Name como valor unico para el extendible Hashing

Cada dataset fue evaluado con estructuras **Sequential File**, **ISAM**, **B+Tree**, y combinaciones con **R-Tree** o **Hash Index**.

---

## Métricas de Evaluación

Las métricas de rendimiento se midieron para las siguientes operaciones:

- **Bulk Load:** tiempo total de construcción inicial del índice.  
- **Insert / Delete:** tiempos de inserción de registros nuevos a toda la data precargada.  
- **Exact Search / Range Search:** tiempos de búsqueda exacta y por rango.  
- **Consultas espaciales (Spatial IN, KNN):** sólo aplicable al dataset Airbnb.  
- **Consultas específicas (City, Price Range, Room Type, Publisher, etc.):** busquedas sin indexación para uso de operadores de comparación y full scan.  
- **I/O Reads/Writes:** número total de páginas leídas y escritas por operación.  

---

# Resultados de Airbnb Dataset (R-Tree Index)

## Sequential File + R-Tree Index

### Resumen de Rendimiento
| Tamaño | Bulk Load (s) | Insert (ms) | PK Exact (ms) | Spatial IN (ms) | Spatial KNN (ms) | City (ms) | Price Range (ms) | PK Range (ms) | Room Type (ms) | Delete (ms) |
|---------|----------------|--------------|----------------|------------------|------------------|-----------|------------------|----------------|----------------|--------------|
| 1K      | 0.1611 | 15.15 | 7.08 | 1177.84 | 23.66 | 60.68 | 55.58 | 7.54 | 44.75 | 197.39 |
| 10K     | 1.3479 | 96.41 | 12.06 | 8960.53 | 36.31 | 381.93 | 351.15 | 7.01 | 348.91 | 634.67 |
| 100K    | 5.4247 | 328.69 | 9.46 | 9564.30 | 27.67 | 3142.49 | 3115.93 | 11.93 | 3241.27 | 5424.23 |

### Estadísticas de I/O
| Tamaño | Operación | Lecturas | Escrituras | Total I/O |
|---------|------------|-----------|-------------|------------|
| 1K | Insert | 10494 | 10605 | 21099 |
| 1K | Exact Search | 131 | 0 | 131 |
| 1K | Spatial IN | 74239 | 0 | 74239 |
| 1K | Spatial KNN | 1392 | 0 | 1392 |
| 1K | Delete | 20070 | 19770 | 39840 |
| 10K | Insert | 59848 | 59956 | 119804 |
| 10K | Spatial IN | 563111 | 0 | 563111 |
| 100K | Insert | 402426 | 402532 | 804958 |
| 100K | Spatial IN | 655985 | 0 | 655985 |

---

## B+Tree + R-Tree Index

### Resumen de Rendimiento
| Tamaño | Bulk Load (s) | Insert (ms) | PK Exact (ms) | Spatial IN (ms) | Spatial KNN (ms) | City (ms) | Price Range (ms) | PK Range (ms) | Room Type (ms) | Delete (ms) |
|---------|----------------|--------------|----------------|------------------|------------------|-----------|------------------|----------------|----------------|--------------|
| 1K | 0.4539 | 31.10 | 7.67 | 3869.30 | 85.04 | 73.69 | 79.27 | 76.92 | 56.17 | 47.04 |
| 10K | 2.4743 | 34.16 | 11.11 | 28131.46 | 98.61 | 406.82 | 390.46 | 381.29 | 402.20 | 57.40 |
| 100K | 21.2926 | 34.44 | 12.17 | 39183.85 | 130.00 | 3257.29 | 3408.78 | 3177.32 | 3468.02 | 60.32 |

### Estadísticas de I/O
| Tamaño | Operación | Lecturas | Escrituras | Total I/O |
|---------|------------|-----------|-------------|------------|
| 1K | Insert | 200 | 102 | 302 |
| 1K | Spatial IN | 11428 | 0 | 11428 |
| 10K | Insert | 200 | 106 | 306 |
| 10K | Spatial IN | 59510 | 0 | 59510 |
| 100K | Insert | 300 | 110 | 410 |
| 100K | Spatial IN | 89265 | 0 | 89265 |

---

## ISAM + R-Tree Index

### Resumen de Rendimiento
| Tamaño | Bulk Load (s) | Insert (ms) | PK Exact (ms) | Spatial IN (ms) | Spatial KNN (ms) | City (ms) | Price Range (ms) | PK Range (ms) | Room Type (ms) | Delete (ms) |
|---------|----------------|--------------|----------------|------------------|------------------|-----------|------------------|----------------|----------------|--------------|
| 1K | 1.4652 | 39.25 | 18.23 | 3542.00 | 87.03 | 150.65 | 170.69 | 10.15 | 196.11 | 95.91 |
| 10K | 5.6341 | 58.73 | 29.81 | 28584.74 | 82.71 | 389.12 | 393.65 | 5.37 | 426.60 | 80.31 |
| 100K | 23.8010 | 58.55 | 31.70 | 41434.15 | 144.58 | 3525.81 | 3459.43 | 19.45 | 3703.56 | 115.78 |

### Estadísticas de I/O
| Tamaño | Operación | Lecturas | Escrituras | Total I/O |
|---------|------------|-----------|-------------|------------|
| 1K | Insert | 500 | 272 | 772 |
| 1K | Spatial IN | 58050 | 0 | 58050 |
| 10K | Insert | 500 | 300 | 800 |
| 10K | Spatial IN | 201920 | 0 | 201920 |
| 100K | Insert | 700 | 300 | 1000 |
| 100K | Spatial IN | 217051 | 0 | 217051 |

---

# Resultados de Video Games Dataset (Hash Index)

## Sequential File + Hash Index

| Tamaño | Bulk Load (s) | Insert (ms) | PK Exact (ms) | Hash (ms) | Publisher (ms) | Price Range (ms) | PK Range (ms) | Positive (ms) | Delete (ms) |
| ------ | ------------- | ----------- | ------------- | --------- | -------------- | ---------------- | ------------- | ------------- | ----------- |
| 1K     | 0.2085        | 36.5156     | 4.5064        | 3.1879    | 43.9643        | 46.9754          | 21.5159       | 48.8114       | 122.8572    |
| 10K    | 1.2041        | 70.8494     | 6.9066        | 3.7208    | 359.7690       | 359.7635         | 168.1897      | 378.4381      | 712.5882    |
| 100K   | 12.5556       | 433.5717    | 9.5102        | 4.2774    | 3744.2852      | 3769.5647        | 1557.8890     | 3882.8044     | 7229.8545   |

### Estadísticas de I/O

| Tamaño | Bulk Load I/O | Insert I/O | PK Exact I/O | Hash I/O | Publisher I/O | Price Range I/O | PK Range I/O | Positive I/O | Delete I/O |
| ------ | ------------- | ---------- | ------------ | -------- | ------------- | --------------- | ------------ | ------------ | ---------- |
| 1K     | 900           | 21099      | 127          | 460      | 10000         | 5000            | 796          | 3000         | 39846      |
| 10K    | 9000          | 126835     | 248          | 855      | 91000         | 45500           | 6586         | 27300        | 363916     |
| 100K   | 90000         | 1080778    | 225          | 788      | 901000        | 450500          | 59022        | 270300       | 3603970    |

---

## B+Tree + Hash Index

| Tamaño | Bulk Load (s) | Insert (ms) | PK Exact (ms) | Hash (ms) | Publisher (ms) | Price Range (ms) | PK Range (ms) | Positive (ms) | Delete (ms) |
| ------ | ------------- | ----------- | ------------- | --------- | -------------- | ---------------- | ------------- | ------------- | ----------- |
| 1K     | 0.4091        | 53.8338     | 6.7347        | 5.0463    | 47.7715        | 46.9271          | 44.1631       | 59.9968       | 63.5342     |
| 10K    | 3.1727        | 80.7707     | 13.0881       | 9.6349    | 415.8244       | 421.9298         | 407.2215      | 419.3966      | 84.7820     |
| 100K   | 34.1862       | 77.2707     | 13.4740       | 12.3240   | 3986.7038      | 4061.6538        | 4128.1325     | 4062.2326     | 84.1687     |

### Estadísticas de I/O

| Tamaño | Bulk Load I/O | Insert I/O | PK Exact I/O | Hash I/O | Publisher I/O | Price Range I/O | PK Range I/O | Positive I/O | Delete I/O |
| ------ | ------------- | ---------- | ------------ | -------- | ------------- | --------------- | ------------ | ------------ | ---------- |
| 1K     | 16            | 314        | 20           | 70       | 170           | 85              | 85           | 51           | 179        |
| 10K    | 142           | 414        | 20           | 70       | 1300          | 650             | 650          | 390          | 180        |
| 100K   | 1424          | 498        | 30           | 105      | 7570          | 3785            | 3785         | 2271         | 262        |

---

## Rendimiento - ISAM + Hash Index

| Tamaño | Bulk Load (s) | Insert (ms) | PK Exact (ms) | Hash (ms) | Publisher (ms) | Price Range (ms) | PK Range (ms) | Positive (ms) | Delete (ms) |
| ------ | ------------- | ----------- | ------------- | --------- | -------------- | ---------------- | ------------- | ------------- | ----------- |
| 1K     | 1.2699        | 66.4403     | 11.5909       | 7.1928    | 136.3835       | 233.0028         | 26.5357       | 146.9505      | 80.0990     |
| 10K    | 5.8424        | 83.9958     | 19.8927       | 13.0589   | 776.4311       | 799.9201         | 123.2935      | 755.6622      | 83.8528     |
| 100K   | 37.4941       | 92.7341     | 20.4206       | 12.8544   | 4004.5359      | 4169.2374        | 602.0637      | 4225.8751     | 87.3615     |

### Estadísticas de I/O

| Tamaño | Bulk Load I/O | Insert I/O | PK Exact I/O | Hash I/O | Publisher I/O | Price Range I/O | PK Range I/O | Positive I/O | Delete I/O |
| ------ | ------------- | ---------- | ------------ | -------- | ------------- | --------------- | ------------ | ------------ | ---------- |
| 1K     | 200           | 800        | 81           | 286      | 1890          | 945             | 152          | 567          | 356        |
| 10K    | 494           | 800        | 64           | 214      | 3150          | 1575            | 242          | 945          | 313        |
| 100K   | 2463          | 975        | 99           | 246      | 11350         | 5675            | 771          | 3405         | 453        |

---


## Análisis general

### Tiempo de ejecución
#### Steam Games
<img width="1000" height="450" alt="tabla1" src="https://github.com/user-attachments/assets/36553989-7a25-4a51-b8c6-b980fe1b4eaa" />

Se observa que el índice hash cumple eficientemente su función de búsqueda exacta, mantiene tiempos bajos (entre 3-9 ms) independientemente del tamaño del dataset. Sin embargo, las operaciones que requieren acceso secuencial muestran un rendimiento inferior con tiempos que se incrementan conforme crece el volumen de la data. Esto demuestra que el índice hash es óptimo exclusivamente para búsquedas por igualdad, mientras que para operaciones de rango esta opción de índice no es la mejor.

<img width="1000" height="450" alt="tabla2" src="https://github.com/user-attachments/assets/caf8082a-aba7-4c36-95c6-7df2eba0597d" />

La combinación de B+Tree con índice hash tiene un rendimiento aceptable. Las búsquedas exactas tienen tiempos excelentes entre 5-13 ms debido al índice hash. Lo más destacable es que las operaciones de eliminación se mantienen eficientes en aproximadamente 63-84 ms independientemente del tamaño del dataset, es una gran mejora comparado al Sequential.

<img width="1000" height="450" alt="tabla6" src="https://github.com/user-attachments/assets/604052d2-4fac-490e-8b5f-3b38069285d3" />

Para este caso, notamos las búsquedas por rango sobre la clave primaria (PK Range) son notablemente más eficientes (26-602 ms) porque aprovechan el ordenamiento del ISAM. Además se puede apreciar que para la inserción y eliminación se mantienen buenos tiempos a pesar del tamaño del dataset, lo cual se puede considerar como una buena ventaja.

#### Airbnb

<img width="1000" height="450" alt="tabla3" src="https://github.com/user-attachments/assets/03c36c2d-355f-4b32-9f71-89ea99c2042a" />

El R-Tree con sequential es aprovechable para las consultas espaciales. Las búsquedas por clave exacta son muy ineficientes independientemente del tamaño del dataset, pero las operaciones espaciales tienen un rendimiento excelente en general (para cualquier tamaño de data). Esta estructura es efectiva únicamente cuando nuestra prioridad son las consultas espaciales. 

<img width="1000" height="450" alt="tabla4" src="https://github.com/user-attachments/assets/8e742cdc-363a-4bde-8aed-928e85c248f3" />

Aquí se puede evidenciar que las búsquedas exactas son muy rápidas gracias al B+Tree. Y al igual que en la comparación anterior (que involucra B+tree) las inserciones y eliminaciones tienen una mejora en comparación a usar Sequential.

<img width="1000" height="450" alt="tabla5" src="https://github.com/user-attachments/assets/006603c2-890f-4d80-b369-e2134fdc316d" />

Nuevamente se puede apreciar que las búsquedas exactas son muy rápidas y estables. Las inserciones y eliminaciones se mantienen estables pero para la búsqueda espacial el rendimiento se muestra ligeramente peor.

### Lecturas y escrituras en disco

#### Steam Games

<img width="900" height="550" alt="io_total_all" src="https://github.com/user-attachments/assets/ac67749f-ccf1-4909-bbc7-75728d117448" />

En este caso, podemos ver como el numero de operaciones en disco es mucho más alta en el caso de Sequential, el cual sobre todo presenta un pico de operaciones en el delete. Esto ocurre dado que el Sequential tiene que rehacerse despues de cierto numero de elementos eliminados, con el fin de que pueda permanecer su estructura de forma adecuada y sin muchos registros vacios. 

##### Sequential + RTree
<img width="900" height="550" alt="sequential_rtree" src="https://github.com/user-attachments/assets/d6427658-23a2-44e5-b7f8-9526313b7160" />

##### ISAM + RTree
<img width="900" height="550" alt="isam_rtree" src="https://github.com/user-attachments/assets/80591fe6-62dd-492f-a52b-90c5342e8996" />

##### B+ Tree + RTree
<img width="900" height="550" alt="bptree_rtree" src="https://github.com/user-attachments/assets/6828463e-084b-4093-981e-1b259d3259d7" />

##### Consulta tipo "In"
<img width="900" height="550" alt="comparativa_spatial_in" src="https://github.com/user-attachments/assets/bdca7aac-3bb4-4076-8848-352209322841" />

Esta consulta tiene su espacio aparte, dado que trabajamos con RTree como un indice secundario, este guarda las referencias en el indice primario como las primary key, en este caso, dependiendo del comportamiento de los datos, es que el valor del radio influye en cuantos trae de vuelta. Dentro de este contexto, el radio representa la distancia de un punto y cuantos Airbnb's puede encontrar en dicha zona. En ciertas zonas centricas o ciudades, es evidente que la cantidad de puntos recuperados es muy grande, por lo que se requieren realizar muchas consultas en el indice primario, y buscamos que sea el más eficiente posible.

##### Crecimiento de operaciones I/O
<img width="900" height="550" alt="io_tendencia_log" src="https://github.com/user-attachments/assets/80d07d37-f2c2-4664-97e3-723f62ed4777" />

En este caso, podemos observar como el caso de Sequential es inmensamente más grande que ISAM o B+ Tree, esto es evidente, dado que en insersiones o eliminaciones dependemos de hacer reconstructs, dependemos mucho de realizar escrituras de vuelta, por lo que Sequential a pesar de poder presentar alguna ventaja en cuanto otros tipos de indexación, su mantenibilidad resulta altamente costosa, lo cual resulta inutil en casos reales. Por otro lado ISAM y B+ Tree tienen un comportamiento similar, lo cual es logico dado a la idea de guardar referencias e ir distribuyendose en forma de llaves, no tentiendo una interaccion directa. 

#### Airbnb

<img width="900" height="550" alt="io_total_all" src="https://github.com/user-attachments/assets/14da4690-abd5-4d32-ba11-9a2ee9d3d33b" />

En el caso de Airbnb podemos ver un comportamiento casi similar, donde Sequential despunta por el uso de operaciones I/O. Esto se puede deber nuevamente a su costosa reconstrucción. Por otro lado, los indices B+ Tree e ISAM tienen cantidades de operaciones I/O aceptables, siendo asi que no accedes a los registros directamente, sino a referencias a dichos registros

##### Sequential + Hash
<img width="900" height="550" alt="sequential_hash" src="https://github.com/user-attachments/assets/14158cba-7377-41e0-aa7e-ae57c6adb98b" />

##### ISAM + Hash
<img width="900" height="550" alt="isam_hash" src="https://github.com/user-attachments/assets/4309b74c-0638-41f7-9eeb-8e87a5eacfb0" />

##### B+ Tree + Hash
<img width="900" height="550" alt="bptree_hash" src="https://github.com/user-attachments/assets/4a5e250c-0746-4cd3-b00b-ddab5b18125e" />

##### Crecimiento de operaciones I/O
<img width="900" height="550" alt="io_tendencia_log" src="https://github.com/user-attachments/assets/5f00d8b7-4041-4814-afbb-78738269c79b" />

Nuevamente, Sequential tiene un comportamiento donde la cantidad de operaciones de I/O son altas, donde ISAM y B+ Tree mantienen una cantidad de operaciones menor por su propia estructura. En general y unido al otro caso de "Steam Games", podemos entender que B+ Tree genera un balance mucho más adecuado en cuanto a la cantidad de operaciones I/O que realizan los otros índices, en algunos casos en cuanto a su tiempo de ejecución podría ser muy similar a otros, o quizá ser un poco mas costoso por no poder interactuar directamente con los registros, pero este equilibro entre tiempo de ejecución y operaciones lleva a que este método sea uno muy eficiente, y el elegido en motores de bases de datos hoy en día.

