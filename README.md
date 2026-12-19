# Elección imposible · media pública

Vídeos, portadas y cola de publicación del canal @eleccionimposible. Metricool descarga de aquí los archivos.

- `cola.json`: cola de publicación (ver `cola/README.md` en el repositorio privado del kit). Estados: pendiente → aprobado → programado. FIFO por `aprobado_en`.
- `videos/<id>/`: `final.mp4`, `thumb_A.jpg`, `story.jpg`, `PUBLICAR.json`.

Las entradas solo pasan a «aprobado» cuando el dueño escribe «apruebo publicar <id>» en el chat.
