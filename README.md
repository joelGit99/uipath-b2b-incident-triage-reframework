# SOP Triaje de Incidencias B2B — UiPath (REFramework)

Automatización RPA *end-to-end* diseñada con **UiPath Studio** y **REFramework** para gestionar el triaje, clasificación y reporte de incidencias de soporte B2B en modo desatendido (*Unattended*).

## Objetivo del proyecto
Reducir el tiempo operativo y el error humano en la gestión diaria de tickets de soporte, dividiendo el flujo en una arquitectura modular **Dispatcher → Performer → Reporter** orquestada desde **UiPath Orchestrator**.

## Arquitectura y flujo de ejecución

```text
Time Trigger (Orchestrator)
        │
        ▼
01_Dispatcher  ──(Enqueue items)──►  Orchestrator Queue
        │
        └──(Run Job: Do not wait)──►  02_Performer
                                           │
                                           ├── Clasificación (API / Reglas)
                                           ├── Generación de Excel de salida
                                           │
                                           └──► 99_Reporter
                                                     │
                                                     └── Envío de resumen + adjuntos (Gmail OAuth)
