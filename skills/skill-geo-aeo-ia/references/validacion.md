# Checklist y validación práctica

## Obtener evidencia de solo lectura

Usar el origen auditado y una URL pública acordada. Repetir en rutas, idiomas y entornos pertinentes. Guardar las respuestas en una carpeta de trabajo, sin publicar material sensible.

```sh
origin='https://example.org'
page="$origin/servicios/"
curl -sS -L --max-redirs 5 --max-time 20 -D robots.headers -o robots.txt "$origin/robots.txt"
curl -sS -L --max-redirs 5 --max-time 20 -D page.headers -o page.html "$page"
curl -sS -L --max-redirs 5 --max-time 20 -A 'OAI-SearchBot' -D search.headers -o search.html "$page"
```

Descargar el sitemap que corresponda a robots.txt o a la arquitectura confirmada. Parsear XML y HTML con herramientas del entorno. Comparar estados, URL finales y contenido relevante. Capturar la fecha y registrar qué pruebas corresponden a producción.

## Checklist antes y después

- [ ] Revisar HTTP, redirects, robots meta y X-Robots-Tag. Las URL protegidas requieren control de acceso. Para leer una directiva noindex, el rastreador debe poder acceder a ella.
- [ ] Validar sitemap y sus URL públicas, canónicas, indexables, únicas y exitosas. Comprobar canonical absoluto, señales consistentes y hreflang recíproco cuando existan versiones equivalentes.
- [ ] Comprobar que el HTML inicial presenta el contenido principal, los enlaces navegables y las fuentes, y comparar con el DOM cuando la aplicación necesite JavaScript. Probar la experiencia en móvil.
- [ ] Validar gramática JSON-LD, tipos y referencias por @id. Contrastar nombres, datos de contacto, servicios, ofertas y fechas con su contenido visible. Usar [Schema Markup Validator](https://validator.schema.org/) y [Rich Results Test](https://search.google.com/test/rich-results) para tipos compatibles, si hay acceso.
- [ ] Comprobar que catálogos públicos y llms.txt apunten a información publicada, con URLs canónicas y datos concordantes. Google indica que llms.txt no se usa para Search. Mantenerlo como recurso complementario si aporta valor.
- [ ] Volver a verificar robots de búsqueda y de entrenamiento, enlaces, plantilla, sitemaps e idiomas. Registrar bloqueos externos y pendientes de cuenta.
- [ ] Consultar [Search Console](https://search.google.com/search-console/) y [Bing Webmaster Tools](https://www.bing.com/webmasters/) si hay acceso de solo lectura. Separar impresiones, consultas, citas, clics y conversiones. El muestreo manual de respuestas es exploratorio. Mantener comparables fechas, ubicación, idioma y consulta. [Informe de IA generativa de Google](https://support.google.com/webmasters/answer/16984139) · [Bing AI Performance](https://www.bing.com/webmasters/help/ai-performance-9f8e7d6c)
