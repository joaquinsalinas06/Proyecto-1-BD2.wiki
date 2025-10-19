
## 🔡 Gramática SQL en formato EBNF

```ebnf
statement = create_statement | select_statement | insert_statement | delete_statement ;

create_statement = create_table_statement | create_table_from_file_statement ;

create_table_statement = "CREATE" "TABLE" ID "(" column_definition { "," column_definition } ")" ";" ;

create_table_from_file_statement = "CREATE" "TABLE" ID "FROM" "FILE" STRING 
                                   "USING" [ "PRIMARY" ] "INDEX" index_type "(" ID ")" 
                                   { "," "INDEX" index_type "(" ID ")" } ";" ;

column_definition = ID data_type [ "KEY" ] [ "INDEX" index_type ] ;

data_type = "INT" | "FLOAT" | "DATE" | "VARCHAR" "[" INTEGER "]" | "ARRAY" "[" INTEGER "]" "[" base_data_type "]" ;

base_data_type = "INT" | "FLOAT" | "DATE" ;

index_type = "SEQ" | "BTREE" | "HASH" | "ISAM" | "RTREE" ;

select_statement = "SELECT" column_list "FROM" ID [ where_clause ] [ order_clause ] [ limit_clause ] ";" ;

column_list = "*" | ID { "," ID } ;

where_clause = "WHERE" condition ;

order_clause = "ORDER" "BY" ID [ "ASC" | "DESC" ] ;

limit_clause = "LIMIT" INTEGER ;

insert_statement = "INSERT" "INTO" ID "VALUES" "(" value { "," value } ")" ";" ;

delete_statement = "DELETE" "FROM" ID [ where_clause ] ";" ;

condition = or_condition ;

or_condition = and_condition { "OR" and_condition } ;

and_condition = basic_condition { "AND" basic_condition } ;

basic_condition = "(" condition ")" | comparison_condition | between_condition | spatial_in_condition | spatial_knn_condition ;

comparison_condition = ID ( "=" | "!=" | "<" | "<=" | ">" | ">=" ) value ;

between_condition = ID "BETWEEN" value "AND" value ;

spatial_in_condition = ID "IN" "(" point "," number ")" ;

spatial_knn_condition = ID "KNN" "(" point "," INTEGER ")" ;

value = INTEGER | FLOAT | STRING | "(" number_or_string { "," number_or_string } ")" | "[" number_or_string { "," number_or_string } "]" ;

point = "(" number { "," number } ")" ;

number_or_string = INTEGER | FLOAT | STRING ;

number = INTEGER | FLOAT ;
```

## Ejemplos de Consultas

```sql
-- Crear tabla desde archivo CSV con índice primario y secundarios
CREATE TABLE Restaurantes FROM FILE "restaurantes.csv" 
USING PRIMARY INDEX ISAM(id), INDEX BTREE(nombre), INDEX RTREE(ubicacion);

-- Búsqueda específica
SELECT * FROM Restaurantes WHERE id = 100;

-- Búsqueda por rango
SELECT * FROM Restaurantes WHERE nombre BETWEEN "A" AND "M";

-- Inserción de registros
INSERT INTO Restaurantes VALUES (1, "Pizza Hut", "2024-01-15", (12.5, -77.3));

-- Eliminación de registros
DELETE FROM Restaurantes WHERE id = 50;

-- Búsqueda espacial: punto en radio
SELECT * FROM Restaurantes WHERE ubicacion IN ((12.0, -77.0), 5.0);

-- Búsqueda espacial: K vecinos más cercanos
SELECT * FROM Restaurantes WHERE ubicacion KNN ((12.0, -77.0), 10);
```
