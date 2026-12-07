# Escala de Razonamiento General

Test de CI de 47 preguntas en tres partes con tiempo límite:

| Parte | Qué mide | Preguntas | Tiempo |
|---|---|---|---|
| Matrices | Razonamiento fluido no verbal | 16 | 15 min |
| Series numéricas | Razonamiento cuantitativo | 15 | 12 min |
| Analogías verbales | Razonamiento verbal | 16 | 7 min |

**Jugar:** https://bezurbriggengh.github.io/test-ci/

| Inicio | Pregunta de matrices |
|---|---|
| <img src="docs/capturas/inicio.png" alt="Pantalla de inicio del test"> | <img src="docs/capturas/pregunta.png" alt="Pregunta de la parte de matrices con reloj"> |

## Cómo puntúa

Usa un modelo de teoría de respuesta al ítem de tres parámetros (3PL) con estimación EAP. Las preguntas difíciles pesan más que las fáciles y se descuenta el acierto por azar. El resultado se expresa en la escala de CI (media 100, desviación estándar 15), con un intervalo de confianza del 95 %.

## Limitaciones

La dificultad de cada pregunta está estimada a partir de la literatura sobre tareas similares, no calibrada con una muestra normativa propia. El resultado es una aproximación, no un diagnóstico. Para una evaluación clínica se usan pruebas como la WAIS-5 o el Stanford-Binet 5, aplicadas por un psicólogo.

Todo funciona en un solo archivo (`index.html`), sin dependencias.
