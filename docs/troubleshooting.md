# Troubleshooting

Errores frecuentes y cómo resolverlos.

## Problemas comunes

| Problema | Verificar |
|---|---|
| Correo de credenciales no se envió | Estado = "Enviar correo Circles" (exacto), Clave llena, Fecha correo CDDoc con fecha, pasó ≥1 día hábil |
| Correo a asistentes no se envió | Estado = "Asignar asistente de grabación" (con "de"), **Hora** y **Sala** llenos, **Fecha grabación** con fecha |
| Fila aprobada no se aplicó | Revisar correo de error. Causa común: estado mal escrito por Gemini. Corregir manualmente en Consolidado |
| Docente estancado | Generalmente falta un dato (Clave, Hora, Sala) o el estado tiene un error de escritura |
| Asistente no fue detectado | El sistema revisa Gmail cada 2h. Si no funciona, asignar manualmente |
| Asistente se desdijo | Escribir `REASIGNAR` en Asistente asignado |
| Docente no agenda entrevista feedback | El sistema envía recordatorio cada 3 días. Si no aparece en Calendar, llenar fecha manualmente o contactar por WhatsApp |
| Conflicto de kit de grabación | Ver correo de alerta. Opciones: cambiar horario, usar celular institucional, o que asistente use su propio celular |

## Buenas prácticas

1. **No modificar columnas automáticas.** El sistema las actualiza solo. Editarlas puede causar correos duplicados, estados incorrectos o datos perdidos.

2. **No borrar filas, no renombrar ni mover columnas.** El sistema busca por nombre exacto.

3. **Siempre llenar "Hora grabación" y "Sala/lugar"** antes de que un docente pase a "Asignar asistente de grabación".

4. **Pendientes de revisión: corregir antes de aprobar.** Si la IA se equivocó, editar las celdas primero y luego marcar la checkbox.
