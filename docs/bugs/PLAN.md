# Plan de corrección

Los detalles de cada bug están en [REPORTE.md](REPORTE.md). El orden va de mayor a menor daño, salvo
cuando un arreglo depende de otro.

## Cómo trabajamos cada bug

1. **Leer el ticket** del reporte, sin abrir la causa ni la solución.
2. **Escribir una hipótesis**: qué línea falla y por qué.
3. **Reproducirlo con un test que falle.** Si el test no falla, todavía no entendemos el bug.
4. **Arreglarlo** con el cambio más pequeño que haga pasar el test.
5. **Buscar al gemelo**: ¿se repite el mismo error en otro archivo?
6. **Cerrar**: un commit por bug (`fix(FS-01): ...`), marcar la casilla y anotar en el reporte lo aprendido.

## Fase 0 · Preparación

- [ ] Añadir Vitest y un script `test`. Hoy el proyecto no tiene tests.

## Fase 1 · Bugs que pierden o corrompen datos

- [ ] **FS-01** Guardar un entrenamiento cambia otras rutinas
- [ ] **FS-02** Una sesión abandonada se cuela en otra rutina *(después de FS-01: comparten el identificador)*
- [ ] **FS-03** El progreso se borra antes de confirmar el guardado *(después de FS-02)*
- [ ] **FS-04** Guardar el perfil borra el avatar y los bíceps
- [ ] **FS-05** Borrar una foto no borra el archivo

## Fase 2 · Bugs visibles

- [ ] **FS-06** El ejercicio recién añadido no aparece
- [ ] **FS-07** Error 500 al recargar tres pantallas
- [ ] **FS-08** La app dice que todo salió bien cuando falló
- [ ] **FS-09** "Previous" muestra lo que estás escribiendo
- [ ] **FS-10** "Nunca realizado" en rutinas que sí hiciste
- [ ] **FS-11** El peso actual muestra el peso objetivo
- [ ] **FS-12** "1.6666666666666667 min"

## Fase 3 · Seguridad

Se trabaja en privado y se documenta aquí cuando esté corregida y desplegada, porque el repositorio es público.

## Fase 4 · Rendimiento, y Fase 5 · UI/UX

Se detallan al cerrar las fases anteriores.

## Dos avisos antes de empezar

- **FS-01 no se puede deshacer hacia atrás.** El arreglo evita daños nuevos, pero las series ya
  sobrescritas solo se recuperan desde una copia de la base de datos.
- **FS-01 y FS-02 cambian la clave de `localStorage`.** La pantalla de detalle de ejercicio usa esa misma
  clave para detectar duplicados (`app/(account)/exercises/[id]/page.tsx`), así que hay que cambiarla a la vez.
