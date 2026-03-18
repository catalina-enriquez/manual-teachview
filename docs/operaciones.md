# Operaciones diarias

Versión resumida para consulta rápida. Para la guía completa del sistema, ver la sección **Sistema**.

## Rutina diaria (todas las mañanas)

1. **Leer resumen diario** (llega a las 8:00am por correo)
2. **Revisar "Pendientes de revisión"** → aprobar o corregir clasificaciones de Gemini, luego marcar checkbox
3. **Crear cuentas TeachView** → docentes en "Crear cuenta TeachView": llenar datos en pestaña **Plantilla crear cuentas TeachView**, descargar CSV, subir a teachview.getcircles.org, pegar la clave en columna **Clave**
4. **Enviar WhatsApps pendientes** → copiar mensaje pre-redactado del correo de alerta y enviarlo por WhatsApp
5. **Ejecutar seguimientos vencidos** → leer **Próxima acción**, actuar, actualizar **Fecha seguimiento** y **Próxima acción**
6. **Procesar nuevas inscripciones** → ir a pestaña "Nuevas inscripciones", revisar filas con estado "Nueva inscripción" o "Duplicada":
    - Si es válida → copiar al Consolidado (Cmd+Shift+V). El sistema cambia los estados automáticamente
    - Si corrigió el email al copiar → cambiar estado manualmente a "Corregida en consolidado"
    - Si es prueba, error o no corresponde → cambiar estado a "No válida"
    - Si dice "Duplicada" → comparar ambas inscripciones, decidir cuál usar

## Qué hacer en cada estado

| Estado | Acción manual | Lo que pasa automáticamente |
|---|---|---|
| **Falta enviar correo CDDoc** | Nada | Sistema detecta correo CDDoc y envía recordatorio si faltan ≤10 días |
| **Crear cuenta TeachView** | Crear cuenta + pegar Clave | Al llenar Clave → pasa a "Enviar correo Circles" |
| **Enviar correo Circles** | Nada | Sistema envía correo al día hábil siguiente (8:00am) |
| **Correo Circles Enviado** | Revisar Pendientes si Gemini clasificó algo | Si no responde en 1 día hábil → pasa a "Enviar WhatsApp" |
| **Enviar WhatsApp** | Enviar WhatsApp (mensaje llega por correo) | Alerta cada 3 días mientras no cambie de estado |
| **Asignar asistente** | Verificar que **Hora** y **Sala** estén llenos | Sistema notifica a asistentes y asigna al que responda |
| **Grabación confirmada** | El día de la grabación → cambiar a "Grabación realizada" | Recordatorio al docente 1 día antes (10:00am) |
| **Grabación realizada** | Nada | Sistema envía correo post-grabación → pasa a "Entrevista feedback" |
| **Subir grabación plataforma** | Cuando suba video → cambiar a "Grabación realizada" | — |
| **Entrevista feedback** | Agendar entrevista → luego cambiar a "Docente listo" | Auto-detecta agendamiento en Calendar + recordatorio cada 3 días |
| **Docente listo** | Nada (terminado) | — |
| **Reagendar** | Coordinar nueva fecha | Correo de reagendamiento cada 7 días |
| **Se dio de baja** | Anotar motivo en Comentarios internos | Calendar se cancela automáticamente |
| **Inscripción no válida** | Anotar motivo en Comentarios internos | — |

## Acciones frecuentes — referencia rápida

**Aprobar clasificación de Gemini**: revisar fila en "Pendientes de revisión" → si es correcta, marcar checkbox. Se aplica cada 15 min.

**Corregir clasificación**: editar celdas **antes** de marcar checkbox. El sistema aplica lo que esté al momento de aprobar.

**Registrar info que llegó por WhatsApp:**

| El docente dijo... | Columnas a llenar |
|---|---|
| Confirma fecha/hora | **Hora grabación**, **Sala/lugar**, **Estado** → "Grabación confirmada" o "Asignar asistente de grabación" |
| Necesita insumos (sin asistente) | **Apoyo** → "Retira insumos", **Estado** → "Grabación confirmada" |
| Necesita asistente | **Apoyo** → "Con apoyo", **Estado** → "Asignar asistente de grabación" |
| Cambia fecha | **Fecha grabación** → nueva fecha, o **Estado** → "Reagendar" si no dio fecha |
| Se da de baja | **Estado** → "Se dio de baja" |

Siempre anotar fecha en **Último contacto WhatsApp**.

**Asignar asistente manualmente**: escribir nombre en **Asistente asignado** → pasa automáticamente a "Grabación confirmada".

**Reasignar asistente**: escribir `REASIGNAR` (mayúsculas) en **Asistente asignado**. El sistema limpia todo y reenvía correo a los asistentes.

## Los 14 estados válidos (escribir exactamente así)

`Falta enviar correo CDDoc` · `Crear cuenta TeachView` · `Enviar correo Circles` · `Correo Circles Enviado` · `Enviar WhatsApp` · `Asignar asistente de grabación` · `Grabación confirmada` · `Grabación realizada` · `Subir grabación plataforma` · `Entrevista feedback` · `Docente listo` · `Reagendar` · `Se dio de baja` · `Inscripción no válida`

**Valores de Apoyo:** `Con apoyo` · `Retira insumos` · `Sin apoyo`

**Valores de Campus:** `San Joaquín` · `Lo Contador` · `Casa Central` · `Oriente`
