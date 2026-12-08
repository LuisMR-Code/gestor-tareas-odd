# Prioridad de las tareas

Feature: prioridad · Estado: completada

## Specs

- **S1** Pedido: "Implementa la feature que describe @TAREA-B.md. Los criterios 1 a 10 y 17 son obligatorios; los de la vista web (11 a 16) son opcionales: hazlos solo si terminas los obligatorios."
- **S2** Prioridades válidas: `alta`, `media` y `baja`; se aceptan con mayúsculas y espacios en los extremos y se guardan en minúsculas (criterio 1). Cualquier otro valor, incluido el texto vacío, lanza `ValueError("La prioridad debe ser alta, media o baja")` (criterio 2).
- **S3** `agregar(tareas, titulo, prioridad="media")` guarda la prioridad en la tarea nueva; sin prioridad queda en `media` (criterio 3). Una prioridad no válida lanza el error del criterio 2 y no agrega nada; las reglas del título no cambian (criterio 4).
- **S4** `cambiar_prioridad(tareas, id_tarea, prioridad)` cambia solo la prioridad y devuelve la tarea (criterio 5). Un id inexistente lanza `ValueError("No existe la tarea 7")`; una prioridad no válida lanza el error del criterio 2 sin cambiar la tarea (criterio 6).
- **S5** `ordenar_por_prioridad(tareas)` devuelve una lista nueva con el orden `alta`, `media`, `baja`; las tareas de la misma prioridad mantienen su orden y la lista recibida no cambia (criterio 7).
- **S6** `filtrar_por_prioridad(tareas, prioridad)` devuelve una lista nueva solo con las tareas de esa prioridad, en el mismo orden; valida la prioridad y no cambia la lista recibida (criterio 8).
- **S7** En `ordenar_por_prioridad` y `filtrar_por_prioridad`, una tarea sin la clave `prioridad` cuenta como `media` (criterio 9).
- **S8** `almacen.cargar()` lee sin errores un `tareas.json` antiguo sin `prioridad`; cada tarea sin esa clave se devuelve con `"prioridad": "media"` y las que ya la tienen la conservan (criterio 10).
- **S9** Cada criterio del 1 al 10 tiene al menos un test y `python -m pytest` termina en verde (criterio 17).
- **S10** (Opcional) Vista web: cada tarea muestra su prioridad, el formulario permite elegirla y cambiarla, la lista se muestra ordenada sin alterar el orden guardado, hay filtros `/?prioridad=alta|media|baja` con aviso rojo ante una prioridad no válida, y un `tareas.json` antiguo abre mostrando `media` (criterios 11 a 16).

Criterios de aceptación:

- [x] Los nombres de funciones y los mensajes de error coinciden literalmente con `TAREA-B.md`.
- [x] `python -m pytest` en verde, con tests que cubren los criterios 1 a 10.
- [x] (Opcional) La vista web cumple los criterios 11 a 16.

## Tasks

- [x] T1 · S2, S3, S9 · Validar la prioridad y agregar tareas con prioridad (criterios 1 a 4) · commit: feat: agregar tareas con prioridad
- [x] T2 · S4, S9 · Implementar `cambiar_prioridad` (criterios 5 y 6) · commit: feat: cambiar la prioridad de una tarea
- [x] T3 · S5, S7, S9 · Implementar `ordenar_por_prioridad` (criterios 7 y 9) · commit: feat: ordenar tareas por prioridad
- [x] T4 · S6, S7, S9 · Implementar `filtrar_por_prioridad` (criterios 8 y 9) · commit: feat: filtrar tareas por prioridad
- [x] T5 · S8, S9 · Compatibilidad de `almacen.cargar` con archivos antiguos (criterio 10) · commit: feat: leer archivos antiguos con prioridad media
- [x] T6 · S10 · Vista web de prioridad (criterios 11 a 16) · commit: feat: vista web con prioridad, orden y filtros

## Log

- **L1** Pedido original, literal: "Implementa la feature que describe @TAREA-B.md. Los criterios 1 a 10 y 17 son obligatorios; los de la vista web (11 a 16) son opcionales: hazlos solo si terminas los obligatorios."
- **L2** Clasificación: sustancial, por varias unidades de trabajo. Documento creado antes del primer cambio de código.
- **L3** El test `test_agregar_devuelve_la_tarea_y_la_pone_al_final` se actualiza para incluir `"prioridad": "media"` porque el criterio 3 cambia el contrato de `agregar`; es un cambio de requisito, no un test cambiado para que pase.
- **L4** Los criterios opcionales 11 a 16 se implementaron después de tener los obligatorios en verde. La vista usa `ordenar_por_prioridad()` para mostrar sin tocar el orden guardado en `tareas.json`, y `filtrar_por_prioridad()` para el filtro; una prioridad inválida en la URL muestra el aviso rojo y no filtra. Verificado con peticiones HTTP locales, incluido un `tareas.json` antiguo.
