---
name: skill-geo-aeo-ia
description: Audita y mejora la preparación de páginas públicas para buscadores y asistentes con IA. Usar para GEO/AEO, políticas de rastreadores, descubrimiento y atribución de contenido, coherencia de catálogos públicos o validación de HTML, sitemap y señales SEO en un sitio.
---

# GEO/AEO IA

Entregar un diagnóstico verificable, cambios acotados cuando estén autorizados y un informe antes/después. Conservar URLs, contenido comercial confirmado y permisos de rastreo. Usar `seo-web` para trabajo general de SEO, migración, marca social o indexación inicial.

## Procedimiento

1. **Fijar alcance.** Identificar dominio, entorno, idiomas, plantillas y URLs públicas representativas. Confirmar qué se puede editar. Separar producción, staging y áreas privadas. No usar robots.txt como control de acceso.
2. **Tomar una línea de base.** Obtener HTTP y HTML inicial, robots.txt y sitemap. Registrar código, destino de redirección, enlaces, canonical, alternancias, robots meta y X-Robots-Tag. Probar una URL por plantilla e idioma y ampliar a todas las modificadas. Seguir las comprobaciones de [validación](references/validacion.md).
3. **Auditar políticas de rastreo.** Leer el [mapa de políticas](references/rastreadores.md). Separar búsqueda, acceso a pedido y entrenamiento. Verificar precedencia de grupos por origen y ruta, y contrastar expectativas con respuestas HTTP. Un User-Agent simulado no autentica al bot. Preservar permisos de entrenamiento salvo decisión expresa y documentada.
4. **Revisar lo que se puede entender.** Comparar HTML inicial y DOM renderizado. Identificar entidad, oferta, público, ubicación o cobertura, condiciones y contacto verificables. Formular dudas reales de clientes y responder cerca de la oferta. Confirmar que Schema.org use tipos apropiados y coincida con lo visible. No inventar reseñas, credenciales, resultados ni datos comerciales.
5. **Aplicar ajustes aprobados.** Corregir primero bloqueos, señales contradictorias y páginas desprovistas de información esencial. Editar el generador o plantilla responsables. Mantener el sitemap canónico e indexable y las alternancias recíprocas. Mejorar catálogos públicos si ya existen. Evaluar llms.txt solo si aporta un mapa mantenible y sin información privada. Revalidar las URL enlazadas.
6. **Validar y entregar.** Repetir las mismas pruebas y comparar evidencia por URL. Registrar qué se cambió, qué depende del alojamiento, qué requiere cuenta verificada y cómo comprobarlo. Usar el [informe de ejemplo](examples/informe.md). Distinguir descubrimiento, rastreo, indexación, elegibilidad y cita. No garantizar inclusión, posición ni recomendaciones.
