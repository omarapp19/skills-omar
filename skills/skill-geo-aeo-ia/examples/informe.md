# Informe GEO/AEO de ejemplo

Caso ficticio de una web de alojamiento. Los resultados ilustran el formato de entrega.

| URL o control | Evidencia inicial | Trabajo aprobado y verificación | Estado |
| --- | --- | --- | --- |
| `/alojamiento/` y `/en/accommodation/` | La página inglesa enlazaba a sí misma para ambos idiomas. | Se corrigió la variante española y se verificó reciprocidad en HTML. | Corregido en el build |
| `/alojamiento/` | La información sobre mascotas solo aparecía en una imagen. | Se publicó el alcance confirmado en texto visible y se cotejó sin JavaScript. | Corregido en el build |
| robots.txt | La política de entrenamiento estaba documentada y la solicitud simulada de búsqueda obtuvo 200. | Se conservaron las reglas. Falta comprobar visitas reales mediante logs. | Pendiente externo |

## Síntesis de entrega

- Alcance, fecha, entorno y URLs verificadas.
- Hallazgos y prioridades, con evidencias reproducibles.
- Cambios realizados y comparación del antes y después.
- Política efectiva de búsqueda y entrenamiento.
- Pendientes de cuenta, servidor, despliegue o validación.
- Métricas observadas y límites. En este ejemplo no se midieron citas ni se confirmó indexación.
