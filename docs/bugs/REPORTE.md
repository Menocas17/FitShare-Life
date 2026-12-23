# Bugs reales de FitShare Life

Doce errores que cometí en este proyecto, escritos como tickets para resolverlos y aprender de ellos.
Los enlaces apuntan al commit con el código original, así que seguirán mostrando el bug después de arreglarlo.

**Cómo usarlo:** lee el ticket y el código, escribe tu hipótesis y solo entonces abre la causa y la solución.
El orden de trabajo está en [PLAN.md](PLAN.md).

**Para LearnReact:** los campos siguen el formato de sus tickets (`where`, `steps`, `actual`, `expected`,
`level`, `moduleId`, `concepts`), y cada bug propone una función pequeña y comprobable con tests.

Las soluciones son propuestas: todavía no están aplicadas ni probadas en la app.

## Lo que se repite

- **Dar por hecho que salió bien** (FS-03, FS-05, FS-06, FS-08): no esperar, o no mirar el resultado.
- **Confundir la identidad de un dato** (FS-01, FS-02, FS-05): usar un identificador que no es único o está incompleto.
- **Interpretar mal un dato ausente** (FS-04, FS-08, FS-10): vacío, `null`, "no enviado" y "no encontrado" no son lo mismo.
- **Mostrar el dato equivocado** (FS-09, FS-11, FS-12): el código funciona, pero responde a otra pregunta.

## Índice

| Bug | Nivel | Módulo de LearnReact |
|---|---|---|
| [FS-01 · Guardar un entrenamiento cambia otras rutinas](#fs-01--guardar-un-entrenamiento-cambia-otras-rutinas) | intermedio | m22 · Backend esencial |
| [FS-02 · Una sesión abandonada se cuela en otra rutina](#fs-02--una-sesión-abandonada-se-cuela-en-otra-rutina) | intermedio | m04 · DOM |
| [FS-03 · El progreso se borra antes de confirmar el guardado](#fs-03--el-progreso-se-borra-antes-de-confirmar-el-guardado) | intermedio | m05 · Asincronía |
| [FS-04 · Guardar el perfil borra el avatar y los bíceps](#fs-04--guardar-el-perfil-borra-el-avatar-y-los-bíceps) | principiante | m18 · Formularios |
| [FS-05 · Borrar una foto no borra el archivo](#fs-05--borrar-una-foto-no-borra-el-archivo) | principiante | m02 · JS: fundamentos |
| [FS-06 · El ejercicio recién añadido no aparece](#fs-06--el-ejercicio-recién-añadido-no-aparece) | principiante | m05 · Asincronía |
| [FS-07 · Error 500 al recargar tres pantallas](#fs-07--error-500-al-recargar-tres-pantallas) | intermedio | m21 · Next.js a fondo |
| [FS-08 · La app dice que todo salió bien cuando falló](#fs-08--la-app-dice-que-todo-salió-bien-cuando-falló) | intermedio | m03 · JS a fondo |
| [FS-09 · "Previous" muestra lo que estás escribiendo](#fs-09--previous-muestra-lo-que-estás-escribiendo) | principiante | m10 · React: fundamentos |
| [FS-10 · "Nunca realizado" en rutinas que sí hiciste](#fs-10--nunca-realizado-en-rutinas-que-sí-hiciste) | principiante | m02 · JS: fundamentos |
| [FS-11 · El peso actual muestra el peso objetivo](#fs-11--el-peso-actual-muestra-el-peso-objetivo) | principiante | m02 · JS: fundamentos |
| [FS-12 · "1.6666666666666667 min"](#fs-12--16666666666666667-min) | principiante | m02 · JS: fundamentos |

---

## FS-01 · Guardar un entrenamiento cambia otras rutinas

**Nivel:** intermedio · **Módulo:** m22 · Backend esencial  
**Conceptos:** `back.postgres`, `js.objetos`  
**Dónde:** [`lib/server_actions/workouts.ts:77`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/lib/server_actions/workouts.ts#L77-L89)  
**Comprobación:** Reproducido (se comprobó que la petición filtra solo por `exercise_id`)

**Pasos**

1. Ten dos rutinas que incluyan Bench Press.
2. Registra 1 × 999 kg en la primera y guarda.
3. Abre la segunda.

**Resultado actual:** La segunda rutina también tiene 1 × 999 kg. Pasa incluso si es de otra persona.

**Resultado esperado:** Solo cambia el Bench Press de la rutina que guardaste.

```tsx
await supabase
  .from('workout_excercises')
  .update({ sets })
  .eq('exercise_id', excercise_id);
```

<details>
<summary>Causa</summary>

`exercise_id` identifica el ejercicio del catálogo (Bench Press), no la fila de *tu* rutina. Todas las rutinas que lo incluyen comparten ese valor, y el `update` cambia **todas** las filas que cumplen el filtro.

</details>

<details>
<summary>Solución propuesta</summary>

```tsx
// recibe el id de la fila de workout_excercises, no el del catálogo
.update({ sets })
.eq('id', workoutExerciseId);
```

`training-log.tsx` debe pasar `exercise.id` a `LogTable` en lugar de `exercise.exercise_id`.

</details>

**Lección:** Antes de un `update` o `delete`, pregúntate cuántas filas cumplen el filtro. Si la respuesta no es "exactamente una", falta la clave primaria o una condición más.

**Como ejercicio:** `actualizarSeries(filas, id, series)` sobre un array. El test tiene dos rutinas con el mismo `exercise_id` y exige que solo cambie una.

---

## FS-02 · Una sesión abandonada se cuela en otra rutina

**Nivel:** intermedio · **Módulo:** m04 · DOM  
**Conceptos:** `dom.storage`, `js.scope`  
**Dónde:** [`lib/utils.ts:17`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/lib/utils.ts#L17-L72), [`components/workout/log-workout/log-table.tsx:17`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/components/workout/log-workout/log-table.tsx#L17-L21)  
**Comprobación:** Reproducido

**Pasos**

1. Abre una rutina, escribe pesos y sal sin guardar ni descartar.
2. Abre otra rutina y guárdala.
3. Mira el resumen y el historial.

**Resultado actual:** Los pesos de la primera sesión aparecen en la segunda si comparten ejercicio, y además se guardan. Las series marcadas como hechas suman en su total.

**Resultado esperado:** Cada rutina guarda y suma solo sus propios ejercicios.

```tsx
for (let i = 0; i < localStorage.length; i++) {
  const key = localStorage.key(i);
  if (!key || !uuidRegex.test(key)) continue;
  // ...se procesa cualquier clave que parezca un UUID
}
```

<details>
<summary>Causa</summary>

`localStorage` es un único espacio global para toda la web y sobrevive al cierre de la pestaña. El código guarda con el id del ejercicio, sin decir de qué rutina es, y al leer recoge todo lo que *parece* suyo.

</details>

<details>
<summary>Solución propuesta</summary>

```tsx
const clave = (workoutId, rowId) => `workout:${workoutId}:${rowId}`;

// se recorren los ejercicios de ESTA rutina, no todo el almacenamiento
const datos = exercises.map((ex) => ({
  id: ex.id,
  sets: JSON.parse(localStorage.getItem(clave(workoutId, ex.id)) ?? '[]'),
}));
```

Al terminar, sustituye `clear()` por un `removeItem` por cada clave de la rutina. Un borrador ausente no debe guardarse como lista vacía: borraría las series.

</details>

**Lección:** Trata `localStorage` como una variable global: usa claves con prefijo y contexto, y lee o borra solo las que te pertenecen. `localStorage.clear()` borra también lo que no es tuyo.

**Como ejercicio:** `leerSesion(storage, workoutId, ids)`. El test deja en el almacenamiento datos de otra rutina y exige que no aparezcan.

---

## FS-03 · El progreso se borra antes de confirmar el guardado

**Nivel:** intermedio · **Módulo:** m05 · Asincronía  
**Conceptos:** `async.async-await`, `async.combinadores`, `js.errores`  
**Dónde:** [`components/workout/log-workout/training-log.tsx:44`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/components/workout/log-workout/training-log.tsx#L44-L67)  
**Comprobación:** Leído en el código (el orden de las llamadas); no se probó cortando la red

**Pasos**

1. Empieza un entrenamiento y completa varias series.
2. Corta la conexión.
3. Pulsa Save Workout.

**Resultado actual:** Sale el modal de felicitación, pero no se guardó nada y la copia local ya no existe.

**Resultado esperado:** Si el guardado falla, se muestra un error y el progreso sigue ahí para reintentar.

```tsx
clearedData.forEach((exercise) => {
  UpdateWorkout(exercise.id, exercise.sets);   // nadie espera
});
UpdateWorkoutHistory(summaryData, workoutId);  // aquí tampoco
setFinished(true);
localStorage.clear();
```

<details>
<summary>Causa</summary>

Llamar a una función async solo **inicia** el trabajo. Sin `await`, `setFinished` y `clear` se ejecutan enseguida, con las peticiones aún en vuelo. `forEach` lo agrava: ignora las promesas que devuelve su callback.

</details>

<details>
<summary>Solución propuesta</summary>

```tsx
const resultados = await Promise.all(
  datos.map((ex) => UpdateWorkout(ex.id, ex.sets)),
);
if (resultados.some((r) => !r.ok)) {
  toast.error('No se pudo guardar. Tu progreso sigue aquí.');
  return;
}
// solo ahora: historial, modal y limpieza
```

`await` no basta: hoy `UpdateWorkout` atrapa el error y devuelve `[]`, así que primero debe devolver `{ ok }` (ver FS-08). `Promise.all` tampoco deshace lo ya guardado si una petición falla. Para todo o nada hace falta una transacción en la base de datos.

</details>

**Lección:** No destruyas la única copia de un dato hasta tener confirmación de que la otra existe.

**Como ejercicio:** `guardarSesion(api, storage, datos)` con una `api` que falla en la segunda llamada. El test exige que el almacenamiento siga intacto.

---

## FS-04 · Guardar el perfil borra el avatar y los bíceps

**Nivel:** principiante · **Módulo:** m18 · Formularios  
**Conceptos:** `js.coercion`, `dom.formularios`, `forms.uploads`  
**Dónde:** [`lib/server_actions/profileSettings.ts:81`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/lib/server_actions/profileSettings.ts#L81)  
**Comprobación:** Reproducido

**Pasos**

1. Ten un avatar y una medida de bíceps.
2. En Ajustes cambia solo la bio y guarda.

**Resultado actual:** El avatar apunta a un archivo vacío llamado `undefined` y los bíceps pasan a `null`.

**Resultado esperado:** Lo que no tocaste se queda como estaba.

```tsx
const biceps = data.biceps ? Number(data.biceps) : null;

if (avatar) {
  const filename = `${user_id}/${avatar?.name}`;
  // ...se sube y se reemplaza la URL
}
```

<details>
<summary>Causa</summary>

Son dos errores con el mismo síntoma. Un `<input type="file">` vacío **no** manda `null`: manda un `File` de 0 bytes, y todo objeto es truthy, así que `if (avatar)` siempre se cumple. Por otro lado, el formulario no tiene campo de bíceps y el servidor interpreta "no llegó" como "bórralo".

</details>

<details>
<summary>Solución propuesta</summary>

```tsx
if (avatar && avatar.size > 0) {
  // subir
}
```

Para los bíceps, añade el campo al formulario: el inicio ya muestra esa medida.

</details>

**Lección:** `if (x)` pregunta si algo es truthy, no si es útil. Y en una actualización, "no enviado" y "vaciado a propósito" son cosas distintas.

**Como ejercicio:** `debeSubirAvatar(file)` y `combinarMedidas(actuales, enviadas)`. Prueba con `new File([], '')`.

---

## FS-05 · Borrar una foto no borra el archivo

**Nivel:** principiante · **Módulo:** m02 · JS: fundamentos  
**Conceptos:** `js.strings`, `js.arrays`  
**Dónde:** [`components/social/progressPhotos.tsx:93`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/components/social/progressPhotos.tsx#L93-L99)  
**Comprobación:** Reproducido (se comprobó la ruta que se pide borrar)

**Pasos**

1. Sube una foto de progreso.
2. Bórrala.
3. Abre la URL original de la foto.

**Resultado actual:** Desaparece de la galería, pero se pide borrar `1-foto.jpg`, que no es la ruta con la que se subió.

**Resultado esperado:** Se borra `<profileId>/1-foto.jpg`, el archivo real.

```tsx
// al subir
const fileName = `${profileId}/${Date.now()}-${file.name}`;
// al borrar
const filePath = photoUrl.split('/').pop();   // pierde la carpeta
```

<details>
<summary>Causa</summary>

La foto se guarda dentro de una carpeta por perfil, pero al borrar se toma solo el último tramo de la URL. Además no se mira el resultado, así que nadie se entera: el usuario cree que borró una foto personal que sigue almacenada.

</details>

<details>
<summary>Solución propuesta</summary>

```tsx
const marca = '/progress_photos/';
const i = photoUrl.lastIndexOf(marca);
const filePath = decodeURIComponent(photoUrl.slice(i + marca.length));
```

`decodeURIComponent` hace falta porque en la URL un espacio aparece como `%20`. Mejor a la larga: una columna con la ruta. Los archivos huérfanos que ya existen hay que limpiarlos aparte.

</details>

**Lección:** No reconstruyas un identificador a partir de un texto pensado para otra cosa. Si vas a necesitar la ruta, guárdala. Y comprueba el resultado de las operaciones de borrado.

**Como ejercicio:** `rutaDesdeUrl(url)`, con casos de carpeta y de nombre con espacios.

---

## FS-06 · El ejercicio recién añadido no aparece

**Nivel:** principiante · **Módulo:** m05 · Asincronía  
**Conceptos:** `async.async-await`, `async.race-conditions`  
**Dónde:** [`app/(account)/exercises/[id]/page.tsx:100`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/app/%28account%29/exercises/%5Bid%5D/page.tsx#L100-L108)  
**Comprobación:** Reproducido con 700 ms de retraso: la lectura se envió antes de terminar el `INSERT`

**Pasos**

1. Edita una rutina y pulsa Add New Exercise.
2. Elige uno y pulsa Add to Workout, con una conexión lenta.

**Resultado actual:** Vuelves a la rutina y el ejercicio no está. Al recargar, aparece.

**Resultado esperado:** Al volver, el ejercicio ya está en la lista.

```tsx
handleAddingExerciseToDatabase(exercise!.id, workoutId!);
router.push(redirectPath);
```

<details>
<summary>Causa</summary>

Es una carrera entre dos peticiones: el `INSERT` del ejercicio y la lectura de la rutina. Sin `await`, la lectura puede llegar primero. Con una conexión rápida casi siempre funciona, por eso cuesta verlo en local.

</details>

<details>
<summary>Solución propuesta</summary>

```tsx
const handleClick = async () => {
  await handleAddingExerciseToDatabase(exercise!.id, workoutId!);
  router.push(redirectPath);
};
```

Desactiva el botón mientras espera, para no insertar dos veces.

</details>

**Lección:** Si el paso B necesita el resultado de A, espera a A. "En mi máquina funciona" suele significar "en mi máquina A gana la carrera".

**Como ejercicio:** `anadirYVolver(api, navegar)` con una `api` lenta. El test registra el orden de los eventos.

---

## FS-07 · Error 500 al recargar tres pantallas

**Nivel:** intermedio · **Módulo:** m21 · Next.js a fondo  
**Conceptos:** `next.server-client`, `dom.storage`, `react.pureza`  
**Dónde:** [`app/(account)/workout-management/create/page.tsx:34`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/app/%28account%29/workout-management/create/page.tsx#L34-L36), [`app/(account)/exercises/[id]/page.tsx:55`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/app/%28account%29/exercises/%5Bid%5D/page.tsx#L55), [`components/workout/log-workout/log-table.tsx:17`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/components/workout/log-workout/log-table.tsx#L17-L21)  
**Comprobación:** Reproducido

**Pasos**

1. Entra en Crear rutina, en el detalle de un ejercicio o en un entrenamiento.
2. Recarga la página.

**Resultado actual:** El servidor responde 500 con `ReferenceError: sessionStorage is not defined` (o `localStorage`). El navegador se recupera después.

**Resultado esperado:** La página responde 200.

```tsx
'use client';
const [workoutName, setWorkoutName] = useState(
  () => sessionStorage.getItem('workoutName') || ''
);
```

<details>
<summary>Causa</summary>

`'use client'` no significa "solo en el navegador". Next también ejecuta estos componentes en el servidor para generar el primer HTML, y allí `sessionStorage` no existe. Al navegar con un enlace no falla porque ese render ocurre en el navegador.

</details>

<details>
<summary>Solución propuesta</summary>

```tsx
const [workoutName, setWorkoutName] = useState('');

useEffect(() => {
  setWorkoutName(sessionStorage.getItem('workoutName') ?? '');
}, []);
```

Cuidado en `LogTable`: tiene otro efecto que **guarda** al montar y podría pisar el borrador antes de leerlo. Ahí es más seguro cargar el componente con `dynamic(() => import('./log-table'), { ssr: false })`. Comprobar `typeof window` dentro del render evita el 500, pero puede causar un error de hidratación.

</details>

**Lección:** El render debe funcionar sin navegador. Las APIs del navegador van en efectos o en eventos. Y prueba siempre a recargar, no solo a navegar.

**Como ejercicio:** `leerNombre(storage)` que funcione con `storage` indefinido cubre solo una parte. El bug completo necesita un ejercicio con render en servidor.

---

## FS-08 · La app dice que todo salió bien cuando falló

**Nivel:** intermedio · **Módulo:** m03 · JS a fondo  
**Conceptos:** `js.errores`, `js.cortocircuito`, `ts.uniones-discriminadas`  
**Dónde:** [`components/social/PostCreation.tsx:16`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/components/social/PostCreation.tsx#L16-L31), [`components/social/FollowUserButton.tsx:26`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/components/social/FollowUserButton.tsx#L26-L38), [`lib/server_actions/social.ts:98`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/lib/server_actions/social.ts#L98-L109)  
**Comprobación:** Reproducido en ambos casos

**Pasos**

1. Haz que la base de datos rechace la escritura.
2. Publica un post, o pulsa Follow.

**Resultado actual:** "Post was published successfully" y el texto se borra. El botón se queda en "Unfollow".

**Resultado esperado:** Se muestra un error, el texto se conserva y el botón vuelve a "Follow".

```tsx
// servidor: createSocialPost devuelve null y followUser devuelve false
if (error) return null;

// cliente
const newPost = await createSocialPost(profile_id, newPostContent);
if (newPost?.error) { /* ... */ }   // null?.error es undefined
toast.success('Post was published successfully');
```

<details>
<summary>Causa</summary>

El servidor atrapa el error y devuelve un valor normal, así que el `catch` del cliente nunca se ejecuta. En el post, `?.` convierte el `null` en `undefined` y el código sigue como si nada. En Follow, ni siquiera se mira el valor devuelto.

</details>

<details>
<summary>Solución propuesta</summary>

```tsx
type Resultado<T> = { ok: true; data: T } | { ok: false; error: string };

const res = await createSocialPost(profile_id, newPostContent);
if (!res.ok) {
  toast.error(res.error);
  return;
}
toast.success('Post was published successfully');
```

El mismo patrón está en casi todas las server actions. Conviene fijar el tipo aquí y reutilizarlo en FS-03.

</details>

**Lección:** Decide un solo contrato para los fallos: o lanzas, o devuelves un resultado que obligue a comprobarlo. `?.` evita que la app explote, pero también puede esconder el error.

**Como ejercicio:** `publicar(api, avisar)` con una `api` que devuelve `null`. El test exige un aviso de error y ninguno de éxito.

---

## FS-09 · "Previous" muestra lo que estás escribiendo

**Nivel:** principiante · **Módulo:** m10 · React: fundamentos  
**Conceptos:** `react.usestate`, `react.estructura-estado`  
**Dónde:** [`components/workout/log-workout/log-table.tsx:97`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/components/workout/log-workout/log-table.tsx#L97-L99)  
**Comprobación:** Reproducido

**Pasos**

1. Abre un entrenamiento con 50 × 10.
2. Escribe 77 en Weight.

**Resultado actual:** Previous cambia de 50 X 10 a 77 X 10.

**Resultado esperado:** Previous sigue en 50 X 10: es la referencia de la última vez.

```tsx
<div>{set.weight} X {set.reps}</div>
<input value={set.weight} onChange={...} />
```

<details>
<summary>Causa</summary>

La columna y el input leen el mismo estado. Hay dos conceptos distintos (lo que hiciste y lo que estás haciendo) guardados en un solo sitio.

</details>

<details>
<summary>Solución propuesta</summary>

```tsx
const previo = sets?.[index];
<div>{previo ? `${previo.weight} X ${previo.reps}` : '—'}</div>
```

`sets` es la prop con lo guardado y no cambia al escribir. Si se borra una serie intermedia los índices se desplazan: haría falta un id por serie.

</details>

**Lección:** Si dos datos cambian en momentos distintos, son dos datos. Antes de pintar un valor, pregúntate de dónde debe venir.

**Como ejercicio:** `filas(guardadas, actuales)` devuelve `{ previo, actual }`. El test edita la actual y exige que la previa no cambie.

---

## FS-10 · "Nunca realizado" en rutinas que sí hiciste

**Nivel:** principiante · **Módulo:** m02 · JS: fundamentos  
**Conceptos:** `js.fechas-intl`, `js.metodos-array`  
**Dónde:** [`lib/server_actions/workouts.ts:163`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/lib/server_actions/workouts.ts#L163-L179), [`components/workout/WorkoutManagement.tsx:84`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/components/workout/WorkoutManagement.tsx#L84-L101)  
**Comprobación:** Leído en el código; se comprobó que la consulta filtra desde el lunes

**Pasos**

1. Completa una rutina.
2. Vuelve a mirarla la semana siguiente.

**Resultado actual:** "Have not performed this workout yet".

**Resultado esperado:** La fecha de la última vez, aunque sea de hace un mes.

```tsx
// solo trae el historial desde el lunes
.gte('created_at', startOfWeek.toISOString())

const history = weeklyWorkoutHistory.find((h) => h.workout_id === workout_id);
return history ? fecha : 'Have not performed this workout yet';
```

<details>
<summary>Causa</summary>

Se reutiliza la lista de esta semana, que servía para otra tarjeta, para responder a "¿cuándo fue la última vez?". No encontrarlo en esa lista significa "esta semana no", no "nunca".

</details>

<details>
<summary>Solución propuesta</summary>

```tsx
// consulta propia, sin límite de semana
.from('workout_history')
.select('workout_id, created_at')
.eq('profile_id', profileId)
.order('created_at', { ascending: false });
```

Con mucho historial conviene pedir solo la última fecha de cada rutina, con una vista o función en la base de datos.

</details>

**Lección:** La ausencia de un dato solo prueba algo si buscaste en todos los datos. Ojo al reutilizar una lista ya filtrada.

**Como ejercicio:** `ultimaVez(historial, workoutId)` con una sesión de hace tres semanas.

---

## FS-11 · El peso actual muestra el peso objetivo

**Nivel:** principiante · **Módulo:** m02 · JS: fundamentos  
**Conceptos:** `js.objetos`, `react.jsx`  
**Dónde:** [`components/home/StatsOverview.tsx:47`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/components/home/StatsOverview.tsx#L47), [`components/social/Profile.tsx:127`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/components/social/Profile.tsx#L127)  
**Comprobación:** Reproducido

**Pasos**

1. Pon peso actual 80 y objetivo 70.
2. Abre el inicio y luego tu perfil.

**Resultado actual:** El inicio dice "Current Weight 70 Kg" y el perfil "80 lbs".

**Resultado esperado:** 80 kg en las dos pantallas.

```tsx
<h3>Current Weight</h3>
<p>{profile?.weight_goal ? `${profile.weight_goal} Kg` : 'Not set'}</p>
```

<details>
<summary>Causa</summary>

Todo apunta a una tarjeta copiada en la que solo se cambió el título. TypeScript no avisa porque los dos campos son `number | null`. Las unidades están escritas a mano en cada pantalla y por eso no coinciden.

</details>

<details>
<summary>Solución propuesta</summary>

```tsx
export const formatKg = (kg: number | null | undefined) =>
  kg == null ? 'Not set' : `${kg} kg`;

<p>{formatKg(profile?.weight)}</p>
```

Aplica lo mismo a la altura y las medidas (cm frente a pulgadas) y a los `lbs` de los leaderboards.

</details>

**Lección:** Los tipos comprueban la forma, no el significado. Prueba con valores distintos (80 y 70, no 70 y 70) para que un cruce se note. Lo que se repite, como la unidad, va en una función.

**Como ejercicio:** `tarjetas(perfil)` devuelve título y valor. El test usa 80 y 70.

---

## FS-12 · "1.6666666666666667 min"

**Nivel:** principiante · **Módulo:** m02 · JS: fundamentos  
**Conceptos:** `js.numeros`, `js.metodos-array`  
**Dónde:** [`components/workout/workoutCard.tsx:37`](https://github.com/Menocas17/FitShare-Life/blob/9dff712519627f3f5e5b1bc7fafbd04d4d2895be/components/workout/workoutCard.tsx#L37-L40)  
**Comprobación:** Reproducido

**Pasos**

1. Crea una rutina con un ejercicio de 100 s de descanso.
2. Mira su tarjeta.

**Resultado actual:** "1.6666666666666667 min".

**Resultado esperado:** Un número entero de minutos que se acerque a la duración real.

```tsx
const Duration =
  workout.reduce((acc, ex) => acc + (ex.rest_time || 0), 0) / 60;
```

<details>
<summary>Causa</summary>

El fallo visible es que falta redondear. El de fondo es que la cuenta está mal: suma un descanso por ejercicio, no por serie, y no incluye el tiempo de las series.

</details>

<details>
<summary>Solución propuesta</summary>

```tsx
const SEGUNDOS_POR_SERIE = 40; // estimación
const segundos = workout.reduce(
  (acc, ex) => acc + ex.sets.length * ((ex.rest_time ?? 0) + SEGUNDOS_POR_SERIE),
  0,
);
const minutos = Math.round(segundos / 60);
```

`getWorkoutExercises` no pide hoy la columna `sets`: hay que añadirla. Los 40 segundos son una suposición que conviene decidir.

</details>

**Lección:** Redondear puede tapar un cálculo equivocado. Cuando un número salga raro, revisa la fórmula antes que el formato.

**Como ejercicio:** `duracionEstimada(ejercicios)`, con varias series por ejercicio.
