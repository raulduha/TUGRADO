# Planes, precios y proveedores de IA

Los planes quedaron vacíos el 2026-12-12: se definirán después, con el MVP de cinco modos (FR-040). La decisión anterior (2026-10-25) está en el historial de git y en `correcciones.md` §AD. Cifras en pesos chilenos con IVA incluido. Los costos de IA son estimaciones (~US$1 por hora de interrogación) y deben recalcularse con el uso real.

## Reglas

1. **Ganamos al menos $5.000 por suscriptor al mes en cada plan, aunque use todo su cupo.** Por eso las horas de interrogación tienen tope mensual y no se acumulan.
2. **Solo se cobra por lo que existe.**
3. **No vendemos horas de abogados.** El abogado del equipo revisa el banco de preguntas y las rúbricas con que la IA corrige; eso es lo que se comunica («contenido y criterios revisados por un abogado»), no clases.

## Mercado (precios publicados, octubre de 2026)

| Alternativa | Precio |
|---|---|
| Profesor particular (Superprof, TusClases) | $10.000 a $25.000 por hora |
| Derecho al Grado | $20.000 por interrogación de 1 h |
| Domina Tu Grado | $29.000 la sesión; $105.000 a $195.000 al mes |
| Preparatugrado | $49.990 a $59.990 al mes por 1 interrogación semanal + simulacro |

Una preparación con personas cuesta entre $200.000 y $600.000 en total y da unas 4 horas de interrogación al mes. Se titulan ~4.900 abogados al año (Mineduc 2024).

## Planes

Por definir. No hay nombres, precios, contenidos, cupos, márgenes ni proyecciones vigentes en este documento.

Vaciar este documento no cambia el cobro: la aplicación sigue con el precio y la prueba gratis de su configuración (FR-029), y los planes creados en Flow siguen existiendo.

## Proveedores de IA (pendiente 3 del README)

- **Evaluación:** Claude Sonnet 5.5 (Anthropic), con caché de la rúbrica.
- **Transcripción y embeddings:** OpenAI (`gpt-4o-transcribe` y `text-embedding-3-small`).
- **Voz sintetizada:** no en el MVP; la pregunta se muestra en pantalla y solo habla el estudiante.
- **Umbral para lanzar:** con 30 respuestas reales corregidas por el abogado del equipo, la nota del modelo queda a 0,5 puntos o menos de la suya en al menos el 80 % de los casos, y la transcripción no cambia el sentido jurídico de ninguna. Si Sonnet no lo cumple, se prueba Claude Opus 5.5 y se recalculan los topes de horas para mantener los $5.000.
