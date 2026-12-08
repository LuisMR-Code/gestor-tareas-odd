# Bitácora de IA

Esta bitácora registra cómo trabajaste con el agente durante el laboratorio: qué le pediste, qué propuso, qué decidiste y cómo lo comprobaste. No se evalúa cuánto código escribió la IA, sino tu criterio: por qué aceptaste, rechazaste o ajustaste cada propuesta. Agrega una entrada por cada tarea del laboratorio y otra cada vez que deshagas un cambio del agente.

## Plantilla

Copia este bloque para cada entrada nueva:

```markdown
### Entrada N

- **Fecha:** AAAA-MM-DD
- **Paso del laboratorio:** (por ejemplo: Tarea A, Tarea B con SDD, Tarea B con ODD)
- **Prompt clave (literal):**
  > Pega aquí el prompt exacto que usaste.
- **Qué propuso el agente:** resumen en una o dos líneas. ¿Clasificó el trabajo como pequeño o sustancial? ¿Creó documentos?
- **Decisión:** aceptado / rechazado / ajustado. Por qué: ...
- **Cómo lo verifiqué:** tests (`python -m pytest`), navegador (`python servidor.py`), lectura del cambio...
```

## Ejemplo

### Entrada 1

- **Fecha:** el día del laboratorio
- **Paso del laboratorio:** Tarea A
- **Prompt clave (literal):**
  > Corrige el bug que se describe en TAREA-A.md. Primero escribe un test que lo reproduzca y comprueba que falla.
- **Qué propuso el agente:** clasificó el trabajo como pequeño, no creó ningún documento, escribió un test que falló por la razón esperada y luego cambió una línea.
- **Decisión:** aceptado. Por qué: el test reproduce exactamente los pasos del reporte y el cambio es mínimo.
- **Cómo lo verifiqué:** `python -m pytest` con todos los tests en verde, y repetí los pasos del reporte en el navegador.

## Entradas

### Entrada 1 — Tarea A

- **Fecha:** 2026-12-07
- **Paso del laboratorio:** Tarea A
- **Prompt clave (literal):**
  > Corrige el bug que se describe en @TAREA-A.md y haz un commit con el cambio.
- **Qué propuso el agente:** clasificó el trabajo como pequeño, no creó ningún documento y escribió primero un test que reprodujo el fallo (`quitadas == [1]` en vez de `[1, 2]`). Después corrigió `limpiar_hechas`: el `for` borraba elementos de la misma lista que recorría, así que al quitar una tarea hecha la siguiente se desplazaba y el bucle la saltaba. Ahora separa `quitadas` y `pendientes` en una pasada y reemplaza el contenido con `tareas[:] = pendientes`, manteniendo la identidad de la lista que usa `servidor.py`.
- **Decisión:** aceptado. Por qué: el test reproduce exactamente los pasos del reporte, el cambio es acotado y conserva el orden y los ids de las tareas pendientes.
- **Cómo lo verifiqué:** `python -m pytest` con 25 tests en verde (24 originales + 1 nuevo), lectura del diff y del commit `2f42fff`, y repetí los pasos de TAREA-A.md en el navegador con el resultado esperado.

### Entrada 2 — Tarea B

- **Fecha:** 2026-12-07
- **Paso del laboratorio:** Tarea B con ODD
- **Prompt clave (literal):**
  > Implementa la feature que describe @TAREA-B.md. Los criterios 1 a 10 y 17 son obligatorios; los de la vista web (11 a 16) son opcionales: hazlos solo si terminas los obligatorios.
- **Qué propuso el agente:** clasificó el trabajo como sustancial y creó `odd/tasks/prioridad.md` antes de escribir código, con las secciones `Specs`, `Tasks` y `Log` (L1 es el pedido literal). Implementó tarea por tarea con el test primero: validación y `agregar` con prioridad, `cambiar_prioridad`, `ordenar_por_prioridad`, `filtrar_por_prioridad`, compatibilidad de `almacen.cargar` y, al final, la vista web opcional. Hizo 7 commits (1 `docs:` y 6 `feat:`). Actualizó `test_agregar_devuelve_la_tarea_y_la_pone_al_final` para incluir `"prioridad": "media"`: es un cambio de requisito del criterio 3, no un test cambiado para que pasara.
- **Decisión:** aceptado. Por qué: respetó los nombres de funciones y los mensajes de error exactos, cubrió los criterios obligatorios con tests antes del código, mantuvo un commit por unidad de trabajo y completó los opcionales solo después de tener todo en verde.
- **Cómo lo verifiqué:** `python -m pytest` con 43 tests en verde; revisión de `odd/tasks/prioridad.md`, de los commits y del diff. Comprobé los criterios 11 a 16 con peticiones HTTP locales y también revisé la vista en el navegador con el resultado esperado.

