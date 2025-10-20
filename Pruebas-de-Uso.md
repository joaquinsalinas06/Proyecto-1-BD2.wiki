
## Interfaz Gráfica
La interfaz gráfica implementada permite ejecutar consultas SQL. Se pueden escribir consultas como "CREATE TABLE", "INSERT, DELETE, SELECT" y visualizar los resultados en tiempo real mediante una tabla responsive o un panel de con datos según el tipo de operación. También hay un historial con las consultas ejecutadas, se puede visualizar la estructura de las tablas disponibles y se brinda retroalimentación inmediata sobre el éxito o fallo de las operaciones.

### Funcionalidades del Frontend

- Creación de tablas desde archivo CSV
- Selección de índices (primario y secundarios)
- Ejecución de consultas SQL
- Visualización de resultados en tablas
- Filtrado y búsqueda de datos
- Operaciones CRUD (Create, Read, Update, Delete)
- Búsquedas espaciales (IN, KNN)
- Métricas de rendimiento en tiempo real

---

## Despliegue con Docker

```bash
# Clonar el repositorio
git clone https://github.com/joaquinsalinas06/Proyecto-1-BD2
cd Proyecto-1-BD2

# Levantar los servicios
docker-compose up --build
```

**Acceso al sistema:**
- **Frontend (UI)**: http://localhost:3000
- **API REST**: http://localhost:8000
- **Documentación API**: http://localhost:8000/docs

---