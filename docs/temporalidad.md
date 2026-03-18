# Temporalidad

Define **cuándo** se ejecuta cada acción del flujo, relativa a la fecha de grabación y a eventos previos.

## Reglas de horario laboral

| Regla | Detalle |
|---|---|
| **Lunes a jueves** | 8:00 – 18:00 |
| **Viernes** | 8:00 – 16:00 |
| **Sábado y domingo** | PROHIBIDO enviar correos o mensajes |
| **Feriados chilenos** | PROHIBIDO (misma regla que fin de semana) |

Si una acción cae fuera de horario laboral, se posterga al **siguiente momento hábil**.

## Módulos horarios UC (desde 2023-2)

Los docentes pueden referirse a sus horarios usando "módulo" o "bloque":

| Módulo | Inicio | Término |
|---|---|---|
| 1 | 8:20 | 9:30 |
| 2 | 9:40 | 10:50 |
| 3 | 11:00 | 12:10 |
| 4 | 12:20 | 13:30 |
| Almuerzo | 13:30 | 14:50 |
| 5 | 14:50 | 16:00 |
| 6 | 16:10 | 17:20 |
| 7 | 17:30 | 18:40 |
| 8 | 18:50 | 20:00 |
| 9 | 20:10 | 21:20 |

Cuando un docente dice "módulo 3", se registra la hora de **inicio** (11:00).

## Horario de colación secretarios CDDoc

| Regla | Detalle |
|---|---|
| **Lunes a viernes** | 13:00 – 14:00 |
| **Restricción** | No se pueden retirar ni devolver kits durante este horario |

Si una grabación está agendada entre 13:00 y 14:30, el kit debe retirarse **antes de las 13:00**. El sistema agrega esta advertencia automáticamente en los eventos Calendar.

## Horario de automatización

| Hora | Acción |
|---|---|
| 8:00 | Envío de correos de credenciales |
| 8:00 | Correo post-grabación + alerta WhatsApp |
| 8:00 | Recordatorio agrupado al CDDoc |
| 8:00 | Correo de reagendamiento (cada 7 días) |
| 8:00 | Resumen diario para Catalina y María Ignacia |
| 8:00 | Registro de grabaciones asistidas |
| 9:00 | Alerta de WhatsApp (docentes sin respuesta) |
| 9:00 | Seguimiento de entrevistas de feedback |
| 9:00 | Liquidación mensual (día 2 de cada mes) |
| 10:00 | Recordatorio de grabación a docentes y asistentes |
| Cada 2h | Detección de correo del CDDoc |
| Cada 2h | Clasificación de respuestas con IA |
| Cada 2h | Coordinación de asistentes |
| Cada 2h | Gestión de eventos Calendar |
| Cada 15min | Aplicación de cambios aprobados |
| Viernes 16:00 | Resumen semanal ejecutivo |

## Diagrama temporal (ejemplo: grabación el miércoles 18 de marzo)

```
Día -14 (mié 4 mar)  → CDDoc envía correo de bienvenida al docente
                        → Estado pasa a "Crear cuenta TeachView"
                        → Catalina crea la cuenta y llena columna Clave
                        → Estado pasa automáticamente a "Enviar correo Circles"

Día -13 (jue 5 mar)  → Se envía correo de credenciales (Plantilla A/B/D)
                        (al día hábil siguiente del correo CDDoc)

Día -6  (jue 12 mar) → Si no hay respuesta al correo:
                        → WhatsApp de seguimiento (1 día hábil después)

Día -1  (mar 17 mar) → Recordatorio de grabación: correo + WhatsApp (10:00am)

Día 0   (mié 18 mar) → GRABACIÓN

Día +1  (jue 19 mar) → Correo post-grabación
```

## Feriados Chile 2026

| Fecha | Nombre |
|---|---|
| 1 enero | Año Nuevo |
| 2 abril | Viernes Santo |
| 3 abril | Sábado Santo |
| 1 mayo | Día del Trabajo |
| 21 mayo | Día de las Glorias Navales |
| 20 junio | Día Nacional de los Pueblos Indígenas |
| 29 junio | San Pedro y San Pablo |
| 16 julio | Día de la Virgen del Carmen |
| 15 agosto | Asunción de la Virgen |
| 18 septiembre | Fiestas Patrias |
| 19 septiembre | Día de las Glorias del Ejército |
| 12 octubre | Encuentro de Dos Mundos |
| 31 octubre | Día de las Iglesias Evangélicas |
| 1 noviembre | Día de Todos los Santos |
| 8 diciembre | Inmaculada Concepción |
| 25 diciembre | Navidad |
