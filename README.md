# EPG GatoTV

Generador automático de XMLTV desde [GatoTV - Guía completa](https://www.gatotv.com/guia_tv/completa).

## Archivos publicados

- `epg.xml`: guía XMLTV.
- `epg.xml.gz`: guía comprimida.
- `channels.json`: catálogo de canales con identificador, nombre, URL de la ficha y campos `images.logo` e `images.icon`.

## Horarios

Todos los horarios de `epg.xml` se publican en UTC con el desplazamiento `+0000`, siguiendo el modelo de los proyectos Movistar.

- Las fichas que identifican un país se interpretan usando la zona horaria IANA de ese país.
- Los canales sin país explícito se interpretan en `America/Lima`, para no inventar un desplazamiento en señales panregionales o ambiguas.
- Después de interpretar el horario local de origen, el extractor convierte el instante a UTC.
- La validación impide publicar el XML si algún inicio o final no termina en `+0000`.

IPTV Pro y otros reproductores compatibles adaptan la hora UTC a la zona horaria del dispositivo. No se aplica un cambio fijo de horas a toda la guía.

## Imágenes de canales

El extractor intenta obtener los logotipos e iconos desde los enlaces de la guía y desde la imagen principal de cada ficha de canal de GatoTV. El catálogo `channels.json` expone ambos campos dentro de `images`. Cuando hay una imagen válida, el XMLTV incluye `<icon src="..."/>` dentro de `<channel>`.

Si GatoTV no proporciona una imagen para un canal, el catálogo conserva el campo como `null` y el XML no inventa una URL.

## Automatización y validación

- GitHub Actions ejecuta la extracción cada 6 horas y permite ejecución manual.
- Se consultan tres días de programación.
- Se conservan hasta 12 tareas concurrentes.
- Se validan cantidades mínimas de canales y programas por día.
- Se valida el XML antes de reemplazar los archivos.
- Los archivos se escriben de forma atómica para evitar publicaciones parciales.
- GitHub Pages publica los archivos de la carpeta `public`.

## URLs

- XML: https://ottlat.github.io/gatotv/epg.xml
- GZIP: https://ottlat.github.io/gatotv/epg.xml.gz
- Catálogo: https://ottlat.github.io/gatotv/channels.json

## Compatibilidad del HTML de GatoTV

El scraper depende de la estructura de la guía y de las fichas de canal de GatoTV. Si la web cambia y la extracción deja de cumplir los controles mínimos, la ejecución falla deliberadamente en vez de publicar una guía vacía o incompleta.

La programación de GitHub Actions puede retrasarse cuando hay alta demanda; cada seis horas es la frecuencia solicitada, no una garantía de ejecución exacta al minuto.
