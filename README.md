# Alcance de TaskFlow

**Problema:** organizar y consultar las actividades relacionadas con la gestión de una biblioteca, identificando su descripción, prioridad y estado.

**Usuario objetivo:** personal de biblioteca que necesita consultar y organizar actividades de gestión.

## Historias de usuario y criterios de aceptación

1. Como usuario, quiero consultar las tareas registradas para conocer las actividades de gestión de la biblioteca.
   - **Criterio:** la lista muestra las cinco tareas con su título, prioridad y estado.

2. Como usuario, quiero consultar el detalle de una tarea para conocer qué actividad debe realizarse.
   - **Criterio:** al seleccionar una tarea se muestran su título, descripción, prioridad, estado e identificador de usuario.

3. Como usuario, quiero registrar una tarea para incorporar una nueva actividad de gestión.
   - **Criterio:** el formulario permite ingresar título, descripción y prioridad, y la tarea se incorpora al listado después de una respuesta correcta del servidor.

4. Como usuario, quiero modificar una tarea para actualizar la información de una actividad.
   - **Criterio:** el título de una tarea puede actualizarse y el cambio se refleja en el listado después de una respuesta correcta del servidor.

5. Como usuario, quiero eliminar una tarea para retirar actividades que ya no deban mantenerse registradas.
   - **Criterio:** después de confirmar la eliminación y recibir una respuesta correcta del servidor, la tarea deja de aparecer en el listado.

## Modelo de datos

**Task**

- `id`: identificador entero único.
- `title`: título de la tarea.
- `description`: descripción de la actividad.
- `priority`: prioridad (Alta, Media o Baja).
- `isCompleted`: estado de la tarea (completada o pendiente).
- `userId`: identificador entero del usuario asociado.

Los datos de prueba corresponden a cinco actividades relacionadas con usuarios, catálogo de libros, inventario de ejemplares, préstamos y reservas, y multas y políticas de biblioteca.

## Pantallas

- **Lista:** muestra las tareas mediante tarjetas con título, prioridad y estado. Incluye indicadores de carga, mensajes para listas vacías y errores, una acción para reintentar y opciones para actualizar los datos.
- **Detalle:** muestra la información completa de una tarea seleccionada y permite marcarla como completada o pendiente, editar su título y eliminarla mediante confirmación.
- **Formulario:** permite ingresar título, descripción y prioridad. Valida el título antes de preparar una nueva tarea para su envío.

## Requisitos no funcionales

- La interfaz debe presentar textos comprensibles.
- La navegación debe permitir consultar el detalle de cada tarea.
- Un identificador inexistente debe mostrar un mensaje informativo sin cerrar la aplicación.
- Los estados de carga, vacío y error deben distinguirse claramente.
- Las operaciones asíncronas deben mostrar mensajes de resultado únicamente después de recibir la respuesta correspondiente.

## Contrato de API

| Método | Endpoint | Operación |
|---|---|---|
| GET | `/todos` | Consultar tareas. |
| POST | `/todos` | Crear una tarea. |
| PATCH | `/todos/:id` | Actualizar una tarea. |
| DELETE | `/todos/:id` | Eliminar una tarea. |

## API de tareas

TaskFlow utiliza **JSONPlaceholder**, una API pública de prueba, mediante peticiones HTTP asíncronas (`Future` y `async/await`) con **Dio**.

El recorrido de datos sigue la arquitectura:

`TaskApiService` → `RemoteTaskRepository` → `TasksViewModel` → Vista.

- **URL:** `https://jsonplaceholder.typicode.com/todos`
- **Parámetro `userId`:** `2` (valor configurado en la constante `userId` dentro de `TaskApiService`; reemplaza `2` por el valor válido que elegiste entre `1` y `10`).
- **Campos recibidos desde la API:** `userId`, `id`, `title` y `completed`.
- **Valores completados por defecto en `Task.fromJson`:**
  - `isCompleted`: mapeado desde `completed` (o `isCompleted` en datos locales).
  - `description`: `'Sin descripción (API)'` (la API de prueba no incluye este campo).
  - `priority`: `'Sin prioridad (API)'` (la API de prueba no incluye este campo).

### Estados de carga y respuesta

La lista distingue los siguientes estados:

- **Carga:** muestra un `CircularProgressIndicator` mientras se espera la respuesta de la API.
- **Éxito:** presenta las tareas recibidas mediante tarjetas.
- **Vacío:** muestra el mensaje «Todavía no hay tareas para mostrar» cuando la consulta termina correctamente y no devuelve tareas.
- **Error:** muestra el mensaje «No se pudieron cargar las tareas» cuando falla la consulta.

La actualización de datos puede realizarse mediante:

- El botón de actualización de la barra superior.
- El gesto de deslizar hacia abajo sobre la lista (`RefreshIndicator`).
- El botón **Reintentar**, disponible después de un error.

El estado de carga evita solicitudes simultáneas. Antes de cada nuevo intento se limpia el mensaje de error. Si la petición falla, la excepción se registra en la consola y la vista presenta un mensaje comprensible.

Para comprobar los estados:

- **Éxito:** ejecutar la aplicación con conexión a internet y consultar la lista.
- **Vacío:** configurar temporalmente `userId` con el valor `9999` y comprobar el mensaje de lista vacía. Restaurar después el valor válido.
- **Error:** desactivar la conexión a internet del emulador, actualizar la lista y comprobar el mensaje de error.
- **Reintento:** recuperar la conexión y pulsar **Reintentar** para comprobar que la lista vuelve a cargarse sin reiniciar la aplicación.
- **Carga:** observar el indicador mientras se realiza la petición.

### Operaciones de escritura

TaskFlow implementa las tres operaciones de escritura mediante JSONPlaceholder:

- **POST (`createTask`):** envía el título, el estado inicial `completed: false` y el `userId`. El repositorio construye la tarea con su descripción y prioridad locales y la incorpora a la lista después de recibir la respuesta.
- **PATCH (`updateTask`):** envía el título y el estado de completado de la tarea. La actualización del repositorio y de la lista se realiza después de recibir la respuesta.
- **DELETE (`deleteTask`):** envía la solicitud de eliminación utilizando el identificador de la tarea. La tarea se retira de la lista después de recibir la respuesta.

El contrato `TaskRepository` define las operaciones de creación, actualización y eliminación. `RemoteTaskRepository` las implementa utilizando `TaskApiService`, mientras que `LocalTaskRepository` conserva una implementación local de las mismas operaciones.

### Mensajes y confirmaciones

- **SnackBar de éxito:** informa cuando una tarea se crea o actualiza correctamente.
- **SnackBar de error:** informa cuando falla una operación de creación, actualización o eliminación.
- **Diálogo de confirmación:** solicita confirmación antes de eliminar una tarea. La operación solo continúa si el usuario selecciona **Eliminar**.
- **Edición:** permite modificar el título mediante un diálogo y valida que tenga al menos tres caracteres.

Los mensajes de éxito aparecen únicamente después de que la operación asíncrona termina correctamente. Si Dio lanza una excepción, se muestra el mensaje de error correspondiente.

### Persistencia simulada de JSONPlaceholder

JSONPlaceholder es un servicio HTTP remoto real, pero sus operaciones de escritura son simuladas:

- Las solicitudes POST, PATCH y DELETE reciben respuestas HTTP.
- Las respuestas permiten practicar las operaciones de escritura y actualizar la lista durante la ejecución.
- Los cambios no se guardan permanentemente en el servidor.
- Una nueva consulta GET o el reinicio de la aplicación recupera los datos originales de JSONPlaceholder.

Por esta razón, las tareas creadas, editadas o eliminadas se reflejan en la lista durante la ejecución, pero no permanecen modificadas después de volver a consultar la API.

La actualización de la lista y del repositorio local de la aplicación se realiza únicamente después de recibir una respuesta correcta del servidor.
