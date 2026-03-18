# Sistema

Visión general del flujo de automatización, los estados del consolidado y las columnas del Sheet.

## El ciclo de vida de un docente

```
1. Se inscribe en el Typeform
        ↓
2. CDDoc le envía correo de bienvenida
        ↓
3. El equipo crea su cuenta en TeachView + llena columna Clave
        ↓
4. El sistema le envía correo con credenciales (al día hábil siguiente)
        ↓
5. El docente responde → IA clasifica → equipo aprueba
        ↓
6. Se coordina la grabación (asistente + kit si necesita)
        ↓
7. Se realiza la grabación
        ↓
8. Sistema envía correo post-grabación (reporte + invitación feedback)
        ↓
9. Entrevista de feedback
        ↓
10. Docente listo — proceso completado
```

No todos pasan por todas las etapas. Algunos ya grabaron (van a "Subir grabación plataforma"). Otros no necesitan apoyo. Otros reagendan o se dan de baja.

## Los 14 estados del consolidado

El estado indica **qué falta hacer** con cada docente. El nombre siempre describe la acción pendiente.

| Estado | Significado | Qué pasa después |
|---|---|---|
| **Falta enviar correo CDDoc** | Docente recién inscrito. Espera correo de bienvenida del CDDoc | Sistema detecta correo CDDoc → "Crear cuenta TeachView" |
| **Crear cuenta TeachView** | CDDoc ya envió su correo. Falta crear la cuenta del docente | Llenar columna Clave → auto-transiciona a "Enviar correo Circles" |
| **Enviar correo Circles** | Cuenta creada. El sistema enviará las credenciales | Se envía automáticamente al día hábil siguiente (8:00am) |
| **Correo Circles Enviado** | Correo de credenciales enviado. Esperando respuesta | Si responde → IA clasifica. Si no responde en 1 día hábil → "Enviar WhatsApp" |
| **Enviar WhatsApp** | Sin respuesta al correo. Se genera alerta para enviar WhatsApp | Alerta a María Ignacia con mensaje pre-redactado. Recordatorio cada 3 días |
| **Asignar asistente de grabación** | Docente confirmó y necesita asistente presencial | Sistema notifica a los 6 asistentes. El primero que responde queda asignado |
| **Grabación confirmada** | Todo listo: fecha, hora, sala y asistente (si aplica) | Recordatorio 1 día antes (10:00am). Evento Calendar para secretarios CDDoc |
| **Grabación realizada** | La grabación se realizó | Sistema envía correo post-grabación + alerta WhatsApp → auto-transiciona a "Entrevista feedback" |
| **Subir grabación plataforma** | Docente que ya grabó por su cuenta. Debe subir el video a TeachView | Cuando lo suba → cambiar a "Grabación realizada" |
| **Entrevista feedback** | Grabación completada. Falta la entrevista | Sistema detecta agendamiento en Calendar + recordatorio cada 3 días si no agenda |
| **Docente listo** | Proceso completado (grabación + entrevista) | Estado final |
| **Reagendar** | Necesita nueva fecha de grabación | Correo de reagendamiento automático cada 7 días |
| **Se dio de baja** | Docente se retiró del piloto | Estado final. Calendar se cancela automáticamente |
| **Inscripción no válida** | Inscripción que no corresponde (duplicada, no es docente, prueba) | Estado final. Anotar motivo en "Comentarios internos" |

!!! note
    "Realizada" es un valor antiguo aceptado por el sistema, equivalente a "Docente listo".

## Columna Apoyo

La columna Apoyo se detecta automáticamente a partir de los comentarios del docente y los comentarios del equipo TeachView, o se llena manualmente.

| Valor | Significado | Consecuencia |
|---|---|---|
| **Con apoyo** | Necesita asistente de grabación presencial | Pasa por "Asignar asistente". Evento Calendar con personas autorizadas para retiro de kit |
| **Retira insumos** | Retira trípode/micrófono en Secretaría CDDoc personalmente | Pasa directo a "Grabación confirmada". Evento Calendar diferenciado |
| **Sin apoyo** | No necesita nada | Pasa directo a "Grabación confirmada". Sin evento Calendar |

## Correos automáticos del sistema

| Correo | Destinatario | Cuándo |
|---|---|---|
| Correo de credenciales (5 variantes) | Docente | Diario 8:00 |
| Correo post-grabación | Docente | Diario 8:00 |
| Correo de reagendamiento | Docente en "Reagendar" | Diario 8:00, cada 7 días |
| Recordatorio de grabación | Docente | Diario 10:00, 1 día antes |
| Recordatorio al CDDoc | Bastián (CDDoc), CC mjaraa@uc.cl | Diario 8:00 |
| Oferta de grabación a asistentes | Los 6 asistentes | Cada 2h |
| Recordatorio al asistente | Asistente asignado | Diario 10:00, 1 día antes |
| Alerta de WhatsApp post-credenciales | María Ignacia | Diario 9:00 |
| Alerta de WhatsApp post-grabación | María Ignacia | Diario 8:00 |
| Alerta de WhatsApp feedback | María Ignacia | Diario 9:00 |
| Alerta de conflicto de kit | María Ignacia | Cada 2h |
| Resumen diario | Catalina + María Ignacia | Diario 8:00 |
| Resumen semanal ejecutivo | Sebastián (TO), Catalina (CC) | Viernes 16:00 |
| Liquidación mensual | Cada asistente, Catalina (CC) | Día 2 de cada mes |

## Clasificación de respuestas con IA

Cuando un docente responde por correo, Gemini lee la respuesta, la clasifica y propone acciones.

**9 categorías**: Confirma fecha, Cambia fecha, Avisará después, Solicita apoyo, Pregunta, Confirma recepción, Se da de baja, Otro, Propone fecha entrevista.

**Flujo**:

1. Cada 2h, el sistema busca nuevas respuestas → la IA clasifica → escribe en pestaña "Pendientes de revisión"
2. El equipo revisa cada fila. Si es correcta, marca checkbox. Si la IA se equivocó, corrige las celdas antes de marcar
3. Cada 15 min, el sistema aplica las filas aprobadas al Consolidado y las mueve a "Historial aprobados"

## Gestión de kits de grabación

El CDDoc tiene 2 kits (1 iPhone + 1 Android) y 1 celular institucional Android.

- **Asignación automática**: según SO del celular del docente
- **Detección de conflictos**: saturación (3+ simultáneas), mismo kit, SO desconocido, grabaciones consecutivas (<30 min)
- **Alertas**: correo agrupado a María Ignacia con opciones de resolución
- **Auto-resolución**: el conflicto desaparece cuando la condición cambia

## Eventos de Calendar automáticos

Cuando una grabación "Con apoyo" o "Retira insumos" pasa a "Grabación confirmada", se crea un evento en Google Calendar para los secretarios del CDDoc.

- **Invitados**: secretaria CDDoc + asistente asignado (si es "Con apoyo")
- **Descripción**: incluye qué kit preparar y personas autorizadas
- **Horario de colación** (13:00-14:00): advertencia automática de retirar kit antes de las 13:00
- **Actualizaciones**: si cambia fecha, hora o asistente → el evento se actualiza. Si se cancela → se elimina

## Glosario

| Término | Qué es |
|---|---|
| **TeachView** | App de grabación y análisis de clases con IA |
| **CDDoc** | Centro de Desarrollo Docente de la UC. Co-ejecutor del piloto |
| **Typeform** | Formulario online donde los docentes se inscriben al piloto |
| **Consolidado** | Google Sheet central donde se gestiona todo el flujo |
| **Gemini** | IA de Google que clasifica las respuestas de docentes |
| **Kit de grabación** | Trípode + micrófono + accesorios. Hay uno para iPhone y otro para Android |
| **REASIGNAR** | Palabra que se escribe en "Asistente asignado" para forzar una reasignación |
