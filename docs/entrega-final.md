# Presentación escrita de TaskFlow

## 1. Proyecto
- **Repositorio:** https://github.com/jpat05/TaskFlow
- **APK:** [Enlace de descarga o forma de entrega; requiere Flutter SDK compatible con Dart `^3.13.7`, Android SDK y emulador o dispositivo con depuración USB]
- **Problema que resuelve:** TaskFlow es una aplicación Android desarrollada con Flutter para organizar y consultar actividades de gestión de una biblioteca, identificando su descripción, prioridad y estado. Permite consultar el listado, ver el detalle y gestionar operaciones de creación, edición y eliminación de tareas de forma estructurada. La aplicación en ejecución consulta la API remota de prueba y muestra sus respuestas durante la sesión.
- **Usuario objetivo:** Personal de biblioteca que necesita consultar y organizar actividades de gestión.
- **Historial:** El repositorio documenta la evolución del proyecto a lo largo de 14 sesiones funcionales (desde el proyecto inicial y estado local hasta MVVM, Dio, pruebas, preferencias y filtros/accesibilidad).

## 2. Resultado de la aplicación
![Listado remoto de tareas](capturas/lista.png)
![Detalle de una tarea](capturas/detalle.png)
![Formulario y validación](capturas/formulario.png)
![Error recuperable y Reintentar](capturas/error.png)

- **Listado remoto de tareas (`capturas/lista.png`):** Consulta las tareas remotas con `userId = 2` (y permite buscar, filtrar pendientes o actualizar) y muestra las tarjetas con título, prioridad y estado.
- **Detalle de una tarea (`capturas/detalle.png`):** Abre la vista de detalle de una tarea seleccionada y muestra su título, descripción, prioridad, estado e identificador de usuario, con acciones para cambiar su estado, editar su título (mínimo tres caracteres) o eliminarla previa confirmación.
- **Formulario y validación (`capturas/formulario.png`):** Permite ingresar título, descripción y prioridad para crear una tarea, validando el título antes del envío y añadiéndola al listado tras la respuesta del servidor.
- **Error recuperable y Reintentar (`capturas/error.png`):** Muestra el mensaje de error generado por `TaskFailure` ante un fallo (por ejemplo, sin conexión) junto con el botón **Reintentar**, permitiendo recargar la lista al recuperar el servicio sin reiniciar la app.

## 3. Cómo funciona
- **Arquitectura:** `View` (pantallas y widgets con `go_router` en `/`, `/task/:id`, `/new` y `/settings`) → `TasksViewModel` (`ChangeNotifier` entregado vía `Provider`) → `TaskRepository` (`RemoteTaskRepository` en ejecución / `LocalTaskRepository` de práctica) → `TaskApiService` (`Dio`) → API REST (JSONPlaceholder).
- **API y endpoint utilizado:** `https://jsonplaceholder.typicode.com/todos` con `userId = 2` (configurable entre `1` y `10`), mediante `GET /todos`, `POST /todos`, `PATCH /todos/:id` y `DELETE /todos/:id` (`Task.fromJson` asigna `'Sin descripción (API)'` y `'Sin prioridad (API)'` por defecto).
- **Flujo comprobado:** Consulta inicial de tareas (`GET`), apertura del detalle de una tarea y ejecución de una operación de escritura (`POST`, `PATCH` o `DELETE`) actualizando la vista tras la respuesta del servidor.
- **Pruebas:** Se ejecutan con `flutter analyze` y `flutter test` sin conexión a internet ni llamadas a JSONPlaceholder, cubriendo modelo (`test/task_model_test.dart`), ViewModel (`test/tasks_view_model_test.dart`), widgets (`test/task_widgets_test.dart`) y repositorio falso (`test/fake_task_repository.dart`) — *[indicar aquí el resultado exacto de tu ejecución local]*.
- **Limitación conocida:** JSONPlaceholder simula las operaciones de escritura (`POST`, `PATCH` y `DELETE`), por lo que los cambios se ven durante la ejecución pero no persisten al recargar o reiniciar la aplicación; además, no hay base de datos local ni autenticación real.
