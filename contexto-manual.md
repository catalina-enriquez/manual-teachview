# Contexto del sitio MkDocs — Manual interno TeachView

Documento de referencia para Claude Code. Leer antes de cada sesión de edición del manual.

## Qué es

Manual interno del equipo TeachView para el piloto UC. Documenta procesos operativos, flujos de automatización, roles del equipo y guías de uso. Publicado como sitio HTML estático con MkDocs Material en GitHub Pages.

## Ubicación de archivos

- **Fuente markdown**: `/Users/catalina/Documents/docs/Operations/manual-teachview/docs/`
- **Configuración**: `/Users/catalina/Documents/docs/Operations/manual-teachview/mkdocs.yml`
- **Estilos personalizados**: `docs/stylesheets/extra.css`
- **Imágenes**: `docs/img/`
- **Repo GitHub**: pendiente de crear
- **URL del sitio**: pendiente de deploy
- **Checklist de pendientes**: `checklist-pendientes.md`

## Documentación fuente (para migrar contenido)

Estos archivos en `TeachView-PUC/Automatización-cata/` son la base del manual:

| Archivo fuente | Capítulo destino |
|---|---|
| `guia-sistema-automatizacion.md` | Sistema completo, estados, flujo |
| `procedimientos-resumen.md` | Operaciones diarias |
| `temporalidad-flujo.md` | Horarios y timing |
| `tareas-manuales.md` | Tareas manuales por rol |
| `instrucciones-consolidado-resumen.md` | Guía del Sheet |
| `Plantillas-correo-credenciales.md` | Plantillas de correo |

Otros archivos de referencia:
- `TeachView-PUC/propuesta-piloto-teachview.md` — contexto del piloto
- `TeachView-PUC/protocolo-puc.md` — protocolo de observación CDDoc
- `TeachView-PUC/informe-puc.md` — informe de progreso con lecciones aprendidas
- `TeachView/Especificaciones TeachView.md` — especificaciones de la plataforma
- `TeachView/consent-forms/` — formularios de consentimiento

## Diseño visual

Mismo diseño que el manual de soporte:
- **Color principal**: `#2f82fe` (azul Circles)
- **Logo header**: logo blanco horizontal de Circles
- **Favicon**: círculo azul
- **Fuente cuerpo**: Montserrat
- **Fuente H1**: League Spartan bold
- **Color títulos**: `#2d2d2d`

## Estructura del sitio (propuesta)

```
docs/
├── index.md                  # Introducción a TeachView y el piloto UC
├── equipo.md                 # Roles, contactos, responsabilidades
├── sistema.md                # Visión general: estados, flujo, automatización
├── operaciones.md            # Rutina diaria, acciones por estado
├── temporalidad.md           # Horarios, feriados, timing de acciones
├── tareas-manuales.md        # Las 20 tareas que requieren intervención humana
├── consolidado.md            # Guía del Google Sheet
├── plantillas.md             # Plantillas de correo
├── protocolo-observacion.md  # Pauta CDDoc
├── plataforma.md             # Guía de uso de la app TeachView
├── consentimiento.md         # Resumen de formularios de consentimiento
├── troubleshooting.md        # Errores frecuentes y soluciones
└── img/
```

## Dependencias

Mismas que manual de soporte:
- Python (venv en `~/Documents/docs/venv/`)
- `mkdocs-material` (ya instalado)
- `gh` CLI (ya instalado)
