# Consolidado

Guía del Google Sheet "Consolidado interno Circles" donde se gestiona todo el flujo.

## Reglas principales

| Regla | Detalle |
|---|---|
| **NO editar columnas automáticas** | El sistema las actualiza solo. Editarlas causa correos duplicados o datos perdidos |
| **NO borrar filas** | Cambiar estado a "Inscripción no válida" o "Se dio de baja" |
| **NO renombrar ni mover columnas** | El sistema busca cada columna por nombre exacto. Si se renombra, crea una duplicada |
| **NO agregar ni quitar columnas** | Sin consultar primero con Catalina |
| **NO editar "Respuestas de Typeform"** | Pestaña de datos crudos del formulario |

## Pestañas del consolidado

| Pestaña | Uso | Qué hacer |
|---|---|---|
| **Consolidado** | Pestaña principal. Una fila por docente | Editar columnas manuales |
| **Nuevas inscripciones** | Inscripciones del Typeform (sync cada 1h) | Revisar, copiar al Consolidado |
| **Pendientes de revisión** | Respuestas clasificadas por IA | Revisar, corregir, marcar checkbox |
| **Historial aprobados** | Registro de filas aprobadas | No editar |
| **Grabaciones asistidas** | Registro de grabaciones con asistente | No editar |
| **Plantilla crear cuentas TeachView** | Plantilla CSV para crear cuentas | Completar datos, descargar CSV |
| **Respuestas de Typeform** | Datos crudos del formulario | No tocar |

## Pestaña "Nuevas inscripciones"

Cada hora, el sistema copia nuevas inscripciones del Typeform a esta pestaña.

**Estados de la columna B:**

| Estado | Significado | Qué hacer |
|---|---|---|
| **Nueva inscripción** | Pendiente de revisar (auto) | Si es válida: copiar al Consolidado (Cmd+Shift+V) |
| **Duplicada** | Mismo email ya existe (auto) | Comparar ambas, decidir cuál usar |
| **Copiada al consolidado** | Ya transferida (auto-detectado) | No requiere acción |
| **Corregida en consolidado** | Transferida con corrección de email (manual) | Marcar manualmente |
| **No válida** | Descartada (manual) | No requiere acción |

## Columnas automáticas (NO editar)

| Columna | Qué hace el sistema |
|---|---|
| Campus | Se detecta desde Sala/lugar o Unidad académica |
| Fecha correo CDDoc | Cuándo CDDoc envió el correo de bienvenida |
| Fecha correo credenciales | Cuándo se envió el correo de credenciales |
| Respuesta correo credenciales | Clasificación automática de la respuesta (IA) |
| Fecha WhatsApp credenciales | Cuándo se generó la alerta de WhatsApp |
| Último contacto (fecha) | Fecha del último contacto automático |
| Último contacto (canal) | Canal: "Correo", "Correo (recordatorio)", "WhatsApp" |
| Último recordatorio CDDoc | Fecha del último recordatorio al CDDoc |
| Notificación asistentes enviada | Marca que ya se notificó a los asistentes |
| Envíos asistentes | Cantidad de envíos de notificación |
| ID evento Calendar | ID interno del evento Calendar |
| Kit asignado | Kit iPhone, Kit Android, CONFLICTO o vacío |
| Fecha correo reagendamiento | Cuándo se envió el correo de reagendamiento |
| Fecha correo post-grabación | Cuándo se envió el correo post-grabación |
| Fecha entrevista feedback | Fecha de la entrevista agendada |
| Hora entrevista feedback | Hora de la entrevista agendada |
| Fecha recordatorio feedback | Cuándo se envió el último recordatorio de feedback |

## Columnas editables por el equipo

| Columna | Instrucción |
|---|---|
| **Estado** | Lo cambia el sistema en la mayoría de los casos. Cambiar manualmente solo si es necesario |
| **Apoyo** | "Con apoyo", "Retira insumos" o "Sin apoyo". Se detecta automáticamente o se llena a mano |
| **Hora grabación** | Llenar con hora confirmada. Sin esto no se notifica a asistentes ni se crea evento Calendar |
| **Sala/lugar** | Llenar con sala confirmada. El sistema la enriquece con nombre de edificio |
| **Módulos grabación** | Cantidad de módulos de 70 min (para pago). Default: 1 |
| **Asistente asignado** | Se llena automáticamente o a mano. Escribir `REASIGNAR` para forzar reasignación |
| **Próxima acción** | Qué hacer en el próximo seguimiento |
| **Fecha seguimiento** | Cuándo hacer el seguimiento. Si pasa la fecha, aparece en resumen diario |
| **Último contacto WhatsApp** | Anotar fecha cada vez que se contacte por WhatsApp |
| **Comentarios internos** | Notas internas. El sistema no las lee |
| **Comentarios equipo TeachView** | Se muestran en correos a asistentes y se usan para detectar tipo de apoyo |
| **Clave** | Pegar clave de TeachView. Auto-transiciona a "Enviar correo Circles" |

## Dos consolidados

| Sheet | Quién tiene acceso | Qué contiene |
|---|---|---|
| **Consolidado interno (Circles)** | Solo equipo Circles | Todos los datos, incluyendo claves. Fuente de verdad |
| **Consolidado CDDoc** | CDDoc tiene acceso | Se alimenta del interno (sin columna Clave). CDDoc marca checkbox cuando envía correo |
