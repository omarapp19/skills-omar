# Políticas de rastreo y usos del contenido

Fuentes revisadas el 28 de noviembre de 2026. Confirmar el alcance vigente antes de cambiar una regla.

| Proveedor | Búsqueda y consulta | Entrenamiento y otros usos |
| --- | --- | --- |
| OpenAI | OAI-SearchBot se usa para búsqueda. ChatGPT-User actúa a solicitud de personas y robots.txt puede no aplicar. | GPTBot tiene un control independiente para contenido que podría usarse en entrenamiento. |
| Google | Googlebot participa en Search. Para que una página sea elegible como enlace en las funciones de IA de Search, debe estar indexada y poder mostrar fragmentos. | Google-Extended controla usos descritos por Google fuera de Search. Su decisión no afecta inclusión ni ranking en Google Search. |
| Microsoft Bing | Bingbot participa en Bing. Confirmar los controles vigentes de búsqueda y grounding en la documentación del proveedor. | Revisar la disponibilidad y alcance de los controles anunciados por Microsoft antes de cambiar una política. |
| Anthropic | Claude-SearchBot se usa para búsqueda y Claude-User responde a solicitudes de usuarios. | ClaudeBot corresponde al rastreo que puede contribuir al entrenamiento. |
| Perplexity | PerplexityBot rastrea para descubrimiento en búsqueda. Perplexity-User responde a solicitudes y generalmente no aplica robots.txt. | Perplexity declara que PerplexityBot no se usa para entrenar modelos fundacionales. |

- Registrar entorno, origen, agente, propósito, ruta, regla efectiva, evidencia de acceso HTTP y decisión del propietario.
- Evaluar la precedencia del agente y de la ruta, mayúsculas, comodines y grupos repetidos según el proveedor. Un grupo específico puede cambiar cómo se aplican las reglas generales. Resolver primero restricciones de áreas protegidas y autenticación.
- Si se investiga un posible bloqueo, verificar los logs con el método del proveedor y sus IP oficiales cuando existan. Una solicitud con User-Agent simulado revela diferencias de respuesta, pero no prueba una visita real. No permitir tráfico solo por ese encabezado.

## Fuentes oficiales

- [OpenAI, bots y controles](https://developers.openai.com/api/docs/bots)
- [Google, funciones de IA en Search](https://developers.google.com/search/docs/appearance/ai-features), [optimización para IA](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) y [Google-Extended](https://developers.google.com/crawling/docs/google-extended)
- [Microsoft, Bing Webmaster Guidelines](https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a) y [controles de entrenamiento y grounding](https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/)
- [Anthropic, rastreadores](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)
- [Perplexity, rastreadores e IP](https://docs.perplexity.ai/docs/resources/perplexity-crawlers)
