# Tareas manuales

Lista completa de las tareas que requieren intervención humana. Todo lo que no está en esta lista se ejecuta automáticamente.

## Inscripción

1. **Procesar nuevas inscripciones** — revisar pestaña "Nuevas inscripciones". Filas "Nueva inscripción" son nuevas; "Duplicada" indica que el email ya existe. Si es válida: copiar al Consolidado (Cmd+Shift+V). Si se corrigió el email → cambiar manualmente a "Corregida en consolidado". Si no es válida → "No válida".
2. **Crear cuenta en TeachView** — crear la cuenta del docente en la plataforma y llenar la columna "Clave" en el consolidado. Sin clave, el sistema no envía el correo de credenciales.

## Correo CDDoc

3. **CDDoc envía el correo de bienvenida** — el CDDoc envía manualmente su correo a cada docente. La detección es automática (Gmail + checkbox), pero el envío es del CDDoc.

## Respuestas de docentes

4. **Aprobar clasificaciones de Gemini** — revisar la pestaña "Pendientes de revisión" y marcar las checkboxes de las clasificaciones correctas. El sistema aplica los cambios aprobados cada 15 minutos.
5. **Enviar WhatsApp de seguimiento** — el sistema genera la alerta con el mensaje pre-redactado, pero se debe enviar manualmente por WhatsApp.

## Coordinación de grabación

6. **Llenar "Hora grabación" y "Sala/lugar"** — cuando un docente confirma, completar estos datos en el consolidado. Sin ellos, el sistema no puede notificar a los asistentes ni crear eventos de calendario.
7. **Asignar asistente (si falla la auto-detección)** — el sistema detecta automáticamente quién responde al correo de asistentes, pero si no funciona, llenar "Asistente asignado" manualmente.

## Día de la grabación

8. **Realizar la grabación** — evento presencial. Asistente va con equipos, docente graba su clase.
9. **Cambiar estado post-grabación** — después de la grabación, cambiar manualmente el estado a "Grabación realizada" (o "Reagendar" si no se realizó).

## Flujo "ya grabó"

10. **Verificar subida del video** — para docentes en "Subir grabación plataforma", verificar que hayan subido el video a TeachView y cambiar estado a "Grabación realizada".

## Entrevista de feedback

11. **Agendar y realizar la entrevista de feedback** — proceso manual.
12. **Marcar como "Docente listo"** — cambiar el estado una vez completada la entrevista.

## Gestión general

13. **Leer el resumen diario (8:00am)** — revisar el correo matutino para saber qué acciones hay pendientes.
14. **Ejecutar seguimientos vencidos** — cuando el resumen diario muestra seguimientos con fecha vencida, actuar según la "Próxima acción" indicada.
15. **Marcar bajas** — cambiar manualmente a "Se dio de baja" cuando un docente se retira.
16. **Reagendar** — coordinar nueva fecha cuando un docente necesita reagendar y actualizar "Fecha grabación". El sistema envía correo de reagendamiento automático cada 7 días, pero la coordinación es manual.
17. **Escribir "Próxima acción" y "Fecha seguimiento"** manualmente para tareas que no vienen de correos clasificados por Gemini.
