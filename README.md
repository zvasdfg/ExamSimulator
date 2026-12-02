# Simulador de examenes

Plataforma web para practicar examenes con bancos de preguntas en JSON.

[Abrir simulador publicado](https://examsimulator.isaac11300054.workers.dev/)

## Funcionalidad principal

- Banco por defecto con 120 preguntas de maestria sobre contenedores y orquestacion.
- El titulo visible del examen se toma de la metadata del JSON, por ejemplo
  `title`, `name`, `metadata.title`, `exam.title`, `courseTitle` o `subject`.
- En **Preparación** puedes elegir un tema de **Estudio guiado** o un
  **Simulacro aleatorio**. El cronómetro empieza al iniciar el intento.
- El estudio guiado recorre las preguntas del tema en el orden del banco.
  El banco predeterminado incluye diez temas de doce preguntas cada uno.
- El simulacro permite elegir la cantidad de preguntas y las toma en orden
  aleatorio del banco completo, sin una cuota por tipo.
- Las respuestas se reordenan aleatoriamente en cada intento, por lo que la
  respuesta correcta no queda fija en la misma letra.
- Al elegir una respuesta, la app indica de inmediato si fue correcta o
  incorrecta. En estudio guiado también abre la explicación en ese momento.
- Una pregunta por pantalla, con cronometro, barra de progreso y mapa para
  saltar entre preguntas pendientes, respondidas o marcadas.
- **Revision** muestra todas las preguntas y permite filtrar las pendientes o
  marcadas, y volver directamente a cualquiera. El envio se habilita cuando
  todas estan respondidas.
- El navegador guarda el intento en curso. `Continuar intento` conserva el
  orden de las preguntas y opciones, las respuestas, las marcas y el tiempo.
- Al enviar se genera un reporte flotante. El ultimo resultado se puede abrir
  desde **Preparacion**, incluso despues de recargar en el mismo navegador.
- El reporte muestra calificacion, aciertos, fallos, preguntas marcadas,
  tiempo total y tiempo promedio por pregunta.
- Desde el reporte se pueden filtrar los fallos o las preguntas marcadas y
  revisar la respuesta elegida, la correcta, el tiempo dedicado y la explicacion.
- Incluye selector de tema claro, oscuro y OLED con preferencia guardada en el
  navegador.

## Banco de preguntas

El banco por defecto esta en:

```text
public/question-banks/examen_practica_contenedores_maestria_120.json
```

El banco anterior, `public/question-banks/secdevops-unir.json`, se conserva y se
puede seleccionar con `Cargar JSON`.

## Ejecutar

```bash
cd /Path/To/Project/ExamSimulator
python3 server.py
```

Abre en el navegador:

```text
http://localhost:8000/
```

Para detener el servidor, usa `Ctrl+C` en la terminal.

## Despliegue

Cada `push` a la rama `main` en GitHub activa automaticamente un build de
produccion en Cloudflare Workers Builds. Si el build termina correctamente,
Cloudflare Workers publica la nueva version en la misma URL del simulador.

Para verificar el despliegue, revisa el check `Workers Builds: examsimulator`
del commit en el [historial de `main`](https://github.com/zvasdfg/ExamSimulator/commits/main/).

## Arquitectura

El banco alimenta el intento. El intento genera el reporte al confirmar el
envio. Las vistas muestran el estado del motor y delegan las transiciones.

- `bank-normalizer.js` y `bank-validator.js` adaptan y validan los bancos JSON.
- `attempt-engine.js` selecciona preguntas aleatorias y reordena opciones.
- `attempt-session.js` prepara el orden por tema y controla el avance, el tiempo activo y el envío. Usa
  `scoring.js` para calcular el puntaje y genera una copia del resultado.
- `attempt-store.js` guarda el banco importado seleccionado, el borrador y el
  ultimo resultado en un registro versionado de `localStorage`.
- `app.js` coordina las vistas de preparacion, practica, revision y resultado.

El guardado pertenece al navegador y a la URL del portal. Se recupera un
borrador y el ultimo resultado.

Referencias para el flujo y la separacion entre banco, intento y reporte.
[Moodle Quiz](https://docs.moodle.org/503/en/Using_Quiz),
[revision de Pearson VUE](https://www.pearsonvue.com/content/dam/VUE/vue/en/documents/clients/cpshr/platform-navigation-guide-qme.pdf)
y [modelo de resultados QTI](https://www.imsglobal.org/sites/default/files/spec/qti/v3/rr-bind/index.html).

## Validar

Las pruebas de logica se ejecutan con:

```bash
node tests/run-tests.mjs
```

Validan el formato de los bancos, la aleatorizacion, el puntaje, los temas y
el ciclo de un intento guardado, reanudado y enviado.

## Formato JSON

La app acepta un objeto con `questions`, un objeto con `items` o un arreglo
directo de preguntas. El formato recomendado para un banco completo es:

```json
{
  "title": "Nombre del banco",
  "description": "Descripcion breve del banco de preguntas.",
  "version": "1.0.0",
  "examLevel": "maestria",
  "questions": [
    {
      "id": "q-001",
      "type": "multiple_choice",
      "topic": "SecDevOps",
      "prompt": "Pregunta",
      "options": [
        { "id": "A", "text": "Opcion A" },
        { "id": "B", "text": "Opcion B" },
        { "id": "C", "text": "Opcion C" },
        { "id": "D", "text": "Opcion D" }
      ],
      "answer": "B",
      "explanation": "Explicacion de la respuesta correcta.",
      "difficulty": "maestria"
    },
    {
      "id": "q-002",
      "type": "true_false",
      "topic": "SecDevOps",
      "prompt": "La seguridad debe integrarse desde etapas tempranas del pipeline.",
      "options": [
        { "id": "A", "text": "Verdadero" },
        { "id": "B", "text": "Falso" }
      ],
      "answer": "A",
      "explanation": "La afirmacion es correcta porque SecDevOps desplaza los controles de seguridad hacia el inicio del ciclo de entrega.",
      "difficulty": "maestria"
    }
  ]
}
```

Campos esperados por pregunta:

- `id`: identificador unico. Si falta, la app genera uno automaticamente.
- `type`: `multiple_choice` o `true_false`.
- `topic`: tema o categoria de la pregunta.
- `prompt`: texto de la pregunta.
- `options`: arreglo de opciones con `id` y `text`.
- `answer`: `id` de la opcion correcta.
- `explanation`: explicacion mostrada en feedback y dashboard.
- `difficulty`: opcional; recomendado para clasificar el banco, aunque la app
  actual no filtra por dificultad.

Tambien normaliza variantes comunes:

- Preguntas: `prompt`, `question` o `text`.
- Opciones: `options` o `choices`; tambien acepta opciones como objeto
  `{ "A": "Texto", "B": "Texto" }`.
- Respuesta correcta: `answer`, `correctAnswer`, `correct_answer` o `correct`.
- Explicacion: `explanation`, `rationale` o `feedback`.
- Tema: `topic` o `category`.
- Titulo del banco: `title`, `name`, `metadata.title`, `exam.title`,
  `courseTitle` o `subject`.

Para verdadero/falso, si la respuesta viene como booleano (`true` o `false`) o
el tipo indica booleano, la app puede generar las opciones `Verdadero` y `Falso`.
Para evitar ambiguedad, el formato recomendado sigue siendo declarar las dos
opciones y usar `answer` con el `id` correcto.
