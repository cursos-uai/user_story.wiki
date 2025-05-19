Welcome to the user_story wiki!
## Historia de usuario: Gestión de tareas

**Como** usuario registrado  
**Quiero** gestionar mis tareas (crear, editar, eliminar y consultar)  
**Para** organizar mi trabajo y aumentar mi productividad  

### Funcionalidades y ramas

| Funcionalidad                | Descripción                                    | Rama Git                  |
|------------------------------|------------------------------------------------|---------------------------|
| Creación de tareas           | Creación de nuevas tareas                      | `feature/task-creation`   |
| Edición de tareas            | Modificación de título, descripción y estado   | `feature/task-edit`       |
| Eliminación de tareas        | Eliminación de tareas existentes               | `feature/task-delete`     |
| Listado y filtrado de tareas | Listado de tareas con opción de filtrado       | `feature/task-list`       |

### Criterios de aceptación

- El formulario de creación valida todos los campos obligatorios.  
- La edición persiste los cambios en la base de datos.  
- La eliminación requiere confirmación previa.  
- El listado ordena tareas por fecha y permite filtrado por estado.  
