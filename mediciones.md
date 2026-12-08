# Mediciones del laboratorio

Completa una fila por tarea. Mide desde tu primer prompt hasta tener todos los tests en verde y el último commit hecho.

| Tarea         | Método | Minutos | Tokens | Archivos de documentación creados | Tests en verde | Commits | ¿El agente clasificó bien?     |
| ------------- | ------ | ------- | ------ | --------------------------------- | -------------- | ------- | ------------------------------ |
| A (bug)       | ODD    | 1m 23s  | 38.317 | 0                                 | sí, 25         | 1       | sí (pequeño, sin documento)    |
| B (prioridad) | ODD    | 8m 8s   | 60.174 | 1 (`odd/tasks/prioridad.md`)      | sí, 43         | 7       | sí (sustancial, con documento) |

Cómo llenar cada columna:

- **Método:** `ODD` o `SDD`. Si usaste el Plan B, agrega `(Plan B)`.
- **Tokens:** los que muestre OpenCode al terminar la tarea. Con un modelo gratuito el costo aparece en $0, por eso se anotan tokens y no costo. Si OpenCode no muestra tokens, escribe `no visible`.
- **Archivos de documentación creados:** los `.md` nuevos que dejó la tarea, por ejemplo `odd/tasks/prioridad-tareas.md` o `sdd/spec.md`. Si no hubo ninguno, escribe `0`. Revísalo con `git log --stat`.
- **Tests en verde:** `sí` o `no`, más la cantidad que muestra `python -m pytest`. Ejemplo: `sí, 25`.
- **Commits:** cuántos commits hizo la tarea. Revísalo con `git log --oneline`.
- **¿El agente clasificó bien?:** en la Tarea A lo correcto es "pequeño, sin documento"; en la Tarea B con ODD, "sustancial, con documento". Escribe `sí` o `no` y qué hizo. En la Tarea B con SDD escribe si respetó el flujo SDD o si creó otros documentos.

## Reflexión

Responde en dos o tres líneas cada una:

1. ¿Cuándo elegirías SDD en lugar de ODD?
Usaría SDD cuando no tengo claro desde el inicio qué hay que construir, o cuando el proyecto es muy grande y varias personas necesitan revisar y aprobar el diseño antes de programar. Como aquí ya teníamos todas las reglas exactas y el proyecto era pequeño, ODD fue mucho más rápido y gastó menos tokens.

2. Si la sesión se hubiera cortado a la mitad de la Tarea B, ¿qué te habría servido más para retomarla: los documentos, el historial de Git o la memoria del agente? ¿Por qué?

Me habría servido más el archivo `odd/tasks/prioridad.md` junto con los commits de Git. El documento tiene el checklist de lo que ya se hizo y lo que falta, y los commits confirman qué partes del código ya funcionan sin depender de que el agente recuerde la sesión anterior.

3. ¿En qué momento tuviste que corregir al agente y qué habría pasado si no lo hubieras hecho?

No tuve que corregir al agente mientras programaba porque entendió bien qué hacer en ambas tareas y escribió los tests primero. Solo estuve atento a revisar que no subiera la carpeta `.atl/` al commit y a probar la página yo mismo en el navegador; sin esa revisión, se me habría podido pasar algún fallo visual o subir archivos basura al repo.