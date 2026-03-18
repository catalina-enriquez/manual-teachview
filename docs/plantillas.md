# Plantillas de correo

Plantillas del correo de credenciales y otros correos del sistema. Todos se envían desde `teachview@getcircles.org`.

## Selección de plantilla

| Apoyo | Fecha pasada | Plantilla |
|---|---|---|
| Sin apoyo | No | **A** |
| Con apoyo | No | **B** |
| Ya grabó | No | **D** |
| Sin apoyo | Sí | **A.3** |
| Con apoyo | Sí | **A.3B** |

## Reglas generales

- **Tratamiento**: siempre "tú" (nunca "usted")
- **Asunto**: `Importante: Piloto CDDoc`
- **Firma**: Catalina Enriquez / TeachView / En coordinación con CDDoc UC
- **Género en saludo**: "Estimado" (masculino), "Estimada" (femenino), "Estimado/a" (ambiguo)

## Plantilla A: flujo estándar, sin apoyo

```
Estimado/a [NOMBRE],

Te escribo de parte de la Dirección de Enseñanza e Innovación Docente - CDDoc
en referencia al Piloto de videograbación de clases con Inteligencia Artificial.

Según indicaste en el formulario de inscripción, planeas grabar tu clase
alrededor del [FECHA_GRABACION]. Por favor, revisa con atención:

Antes del día de grabación:

1. Descarga la app: Android | iPhone
2. Ingresa con:
   - Usuario: [EMAIL]
   - Clave: [CLAVE]
3. (Opcional): Si deseas recibir el reporte por WhatsApp, registra tu número
   en la app (viñeta "Cuenta").
4. Solicita a tus estudiantes completar el formulario de consentimiento
   antes del día de la grabación.

El día de la grabación, puedes:
- Grabar la clase completa o solo un segmento.
- Grabar solo con audio o con video.
- Solicitar cualquier apoyo que requieras.
- Compartir tu grabación con Desarrollo Docente UC.

Por favor responde a este correo:
- confirmando la fecha de tu grabación o indicando si aún no lo tienes claro.
- señalando si deseas algún tipo de apoyo.

Saludos cordiales,
Catalina Enriquez
TeachView / En coordinación con CDDoc UC
```

## Plantilla B: flujo estándar, con apoyo

Igual que Plantilla A, pero:

- Se menciona el apoyo solicitado: "además de [COMENTARIOS_APOYO]"
- Se pide confirmar horario, campus y sala

## Plantilla D: docente que ya grabó

Para docentes que ya tienen grabación propia. Les indica cómo subir el video a TeachView para recibir el reporte de análisis.

## Plantilla A.3: fecha pasada, sin apoyo

Igual que Plantilla A, pero indica que la fecha ya pasó y que el piloto sigue abierto.

## Plantilla A.3B: fecha pasada, con apoyo

Igual que A.3 pero mencionando el apoyo solicitado.

## Plantilla E: correo post-grabación

Se envía automáticamente cuando el estado cambia a "Grabación realizada". Incluye:

- Link al reporte de análisis
- Invitación a agendar entrevista de feedback

## Plantilla F: correo de reagendamiento

Se envía automáticamente cada 7 días a docentes en estado "Reagendar".

## Variables de sustitución

| Variable | Fuente |
|---|---|
| `[NOMBRE]` | Columna Nombre |
| `[FECHA_GRABACION]` | Columna Fecha grabación (texto natural con día de la semana) |
| `[EMAIL]` | Columna Email institucional UC |
| `[CLAVE]` | Columna Clave |
| `[COMENTARIOS_APOYO]` | Columna Comentarios, reformulado (solo Plantilla B) |
