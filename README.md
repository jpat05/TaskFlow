# TaskFlow

TaskFlow es una aplicación Android desarrollada con Flutter para organizar y consultar actividades de gestión de una biblioteca. El proyecto utiliza MVVM, Repository, Provider, `go_router` y una API REST de prueba con Dio.

## Problema y usuario objetivo

**Problema:** organizar y consultar las actividades relacionadas con la gestión de una biblioteca, identificando su descripción, prioridad y estado.

**Usuario objetivo:** personal de biblioteca que necesita consultar y organizar actividades de gestión.

## Funcionalidades implementadas (sesiones 1–14)

| Sesión | Funcionalidad incorporada |
|---|---|
| 1 | Proyecto Flutter y pantalla inicial de TaskFlow. |
| 2 | Estado local con `StatefulWidget` y `setState()`. |
| 3 | Modelo `Task`, datos locales, `TaskCard` y `ListView.builder`. |
| 4 | Navegación listado → detalle con `go_router` y parámetro `:id`. |
| 5 | Historias de usuario, requisitos, modelo de datos y README inicial. |
| 6 | Arquitectura MVVM, Repository, ViewModel y Provider. |
| 7 | Consumo GET con Dio y conversión de JSON a `Task`. |
| 8 | Estados de carga, éxito, vacío, error y reintento. |
| 9 | Formulario de nueva tarea con validación y selector de prioridad. |
| 10 | POST, PATCH y DELETE con actualización de la lista. |
| 11 | Mensajes de error diferenciados y recuperación. |
| 12 | Pruebas de modelo, ViewModel y widgets. |
| 13 | Preferencia de nombre con `shared_preferences` y pantalla de configuración. |
| 14 | Búsqueda por título, filtro de pendientes, limpieza de filtros y accesibilidad básica. |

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

Los datos de prueba de `LocalTaskRepository` corresponden a cinco actividades relacionadas con usuarios, catálogo de libros, inventario de ejemplares, préstamos y reservas, y multas y políticas de biblioteca.

La aplicación en ejecución utiliza `RemoteTaskRepository`, por lo que la lista se obtiene de JSONPlaceholder con `userId = 2`. En ese caso, `description` y `priority` se completan con los valores por defecto indicados en la sección de API.

## Pantallas

- **Lista:** muestra las tareas mediante tarjetas con título, prioridad y estado. Incluye indicadores de carga, mensajes para listas vacías y errores, una acción para reintentar, actualización manual, búsqueda y filtro de pendientes.
- **Detalle:** muestra la información completa de una tarea seleccionada y permite marcarla como completada o pendiente, editar su título y eliminarla mediante confirmación.
- **Formulario:** permite ingresar título, descripción y prioridad. Valida el título antes de preparar una nueva tarea para su envío.
- **Configuración:** permite leer y guardar un nombre de usuario no sensible mediante `shared_preferences`.

## Requisitos

- Flutter SDK compatible con Dart `^3.13.7`.
- Android SDK y un emulador o teléfono con depuración USB.
- Conexión a internet para consultar JSONPlaceholder.
- Dependencias declaradas en `pubspec.yaml`: `go_router`, `provider`, `dio` y `shared_preferences`.

## Requisitos no funcionales

- La interfaz debe presentar textos comprensibles.
- La navegación debe permitir consultar el detalle de cada tarea.
- Un identificador inexistente debe mostrar un mensaje informativo sin cerrar la aplicación.
- Los estados de carga, vacío y error deben distinguirse claramente.
- Las operaciones asíncronas deben mostrar mensajes de resultado únicamente después de recibir la respuesta correspondiente.
- La búsqueda y los filtros deben calcularse sobre la lista original sin modificarla.
- Los botones de solo icono deben incluir `tooltip` o una etiqueta accesible.
- Las preferencias no deben almacenar contraseñas ni tokens.

## Instalación

Desde la raíz del proyecto `taskflow`:

```bash
flutter pub get
flutter run
```

En una primera ejecución, verifica el entorno con `flutter doctor` y el dispositivo con `flutter devices`.

## Arquitectura

```text
View (pantallas y widgets)
  → TasksViewModel (ChangeNotifier + Provider)
  → TaskRepository (contrato)
  → RemoteTaskRepository / LocalTaskRepository
  → TaskApiService (Dio)
  → API REST (JSONPlaceholder)
```

- **View:** pantallas de lista, detalle, formulario y configuración. Muestran datos y capturan acciones.
- **ViewModel:** `TasksViewModel` conserva tareas, carga, error, búsqueda y filtro; notifica cambios con `ChangeNotifier`.
- **Repository:** `TaskRepository` define las operaciones y `RemoteTaskRepository` las implementa con la API. `LocalTaskRepository` conserva una implementación local de práctica.
- **Service:** `TaskApiService` conoce la URL, los métodos HTTP y la conversión de respuestas con Dio.
- **Provider:** entrega una única instancia de `TasksViewModel` a lista y detalle.
- **Rutas:** `go_router` declara `/`, `/task/:id`, `/new` y `/settings`.

Estructura principal:

```text
lib/
  main.dart
  app/taskflow_app.dart
  core/
    app_theme.dart
    settings_screen.dart
    task_failure.dart
    user_preferences.dart
  features/tasks/
    domain/task.dart
    data/
      task_repository.dart
      local_task_repository.dart
      remote_task_repository.dart
      task_api_service.dart
    presentation/
      tasks_view_model.dart
      task_list_screen.dart
      task_detail_screen.dart
      task_form_screen.dart
      task_search_controls.dart
```

## Contrato de API

| Método | Endpoint | Operación |
|---|---|---|
| GET | `/todos` | Consultar tareas. |
| POST | `/todos` | Crear una tarea. |
| PATCH | `/todos/:id` | Actualizar una tarea. |
| DELETE | `/todos/:id` | Eliminar una tarea. |

## API y limitaciones

### API de tareas

TaskFlow utiliza **JSONPlaceholder**, una API pública de prueba, mediante peticiones HTTP asíncronas (`Future` y `async/await`) con **Dio**.

El recorrido de datos sigue la arquitectura:

`TaskApiService` → `RemoteTaskRepository` → `TasksViewModel` → Vista.

- **URL:** `https://jsonplaceholder.typicode.com/todos`
- **Parámetro `userId`:** `2` (valor configurado en la constante `userId` dentro de `TaskApiService`; puede reemplazarse por otro valor válido entre `1` y `10`).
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
- **Error:** muestra el mensaje específico generado por `TaskFailure`: tiempo de espera agotado, respuesta HTTP no exitosa, fallo de conexión o datos inesperados. Incluye el botón **Reintentar**.

La actualización de datos puede realizarse mediante:

- El botón de actualización de la barra superior.
- El gesto de deslizar hacia abajo sobre la lista (`RefreshIndicator`).
- El botón **Reintentar**, disponible después de un error.

El estado de carga evita solicitudes simultáneas. Antes de cada nuevo intento se limpia el mensaje de error. Si la petición falla, el Repository traduce el error de Dio a un mensaje comprensible y el ViewModel lo expone a la vista. Los errores inesperados se registran en la consola para diagnóstico.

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
- **Eliminación exitosa:** vuelve al listado después de que la API confirma la operación.

Los mensajes de éxito aparecen únicamente después de que la operación asíncrona termina correctamente. Si Dio lanza una excepción, se muestra el mensaje de error correspondiente.

### Persistencia simulada de JSONPlaceholder

JSONPlaceholder es un servicio HTTP remoto real, pero sus operaciones de escritura son simuladas:

- Las solicitudes POST, PATCH y DELETE reciben respuestas HTTP.
- Las respuestas permiten practicar las operaciones de escritura y actualizar la lista durante la ejecución.
- Los cambios no se guardan permanentemente en el servidor.
- Una nueva consulta GET o el reinicio de la aplicación recupera los datos originales de JSONPlaceholder.

Por esta razón, las tareas creadas, editadas o eliminadas se reflejan en la lista durante la ejecución, pero no permanecen modificadas después de volver a consultar la API.

La actualización de la lista y del repositorio local de la aplicación se realiza únicamente después de recibir una respuesta correcta del servidor.

### Limitaciones conocidas

- JSONPlaceholder no persiste las escrituras: los cambios se pierden al recargar la lista o reiniciar la aplicación.
- La API de prueba solo entrega `userId`, `id`, `title` y `completed`; por eso `description` y `priority` usan valores por defecto.
- No existe autenticación real ni manejo de tokens. `shared_preferences` solo guarda la preferencia `user_name`.
- No hay base de datos local; las tareas se mantienen en memoria durante la ejecución.
- La aplicación usa `userId = 2` por defecto. Para probar el estado vacío puede cambiarse temporalmente a `9999`.
- Las cinco tareas de biblioteca de `LocalTaskRepository` son datos de práctica y no se muestran cuando la aplicación usa `RemoteTaskRepository`.

## Pruebas

```bash
flutter analyze
flutter test
```

Pruebas incluidas:

- `test/task_model_test.dart`: verifica que `Task.fromJson` convierte `completed` y completa los campos ausentes.
- `test/tasks_view_model_test.dart`: comprueba que el ViewModel queda vacío después de cargar cero tareas.
- `test/task_widgets_test.dart`: valida el formulario sin título y el estado vacío de la lista.
- `test/fake_task_repository.dart`: implementación en memoria usada por las pruebas.

Las pruebas no dependen de internet ni consultan JSONPlaceholder.

## Capturas

| Captura | Contenido esperado | Archivo sugerido |
|---|---|---|
| Lista | Tareas cargadas, búsqueda y filtro de pendientes. | `docs/capturas/lista.png` |
| Detalle | Información completa y acciones de editar, completar y eliminar. | `docs/capturas/detalle.png` |
| Formulario | Validación del título y selector de prioridad. | `docs/capturas/formulario.png` |
| Error | Mensaje de error y botón **Reintentar**. | `docs/capturas/error.png` |

Guarda las imágenes en `docs/capturas/` con los nombres indicados antes de la entrega.
