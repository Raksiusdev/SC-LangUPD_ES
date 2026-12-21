# Tracking - SC-LangUPD_ES

Seguimiento de tareas, versiones y pruebas del sistema de auto-actualización de la traducción de Star Citizen.

## Estado actual

- **Versión del script:** 0.4.2
- **Traducción de origen:** [Thord82/Star_citizen_ES](https://github.com/Thord82/Star_citizen_ES)
- **Última actualización de este documento:** 2026-12-21

## Backlog

| ID | Tarea | Prioridad | Estado | Notas |
|----|-------|-----------|--------|-------|
| T-001 | _(ejemplo)_ Describe aquí la tarea | Media | Pendiente | |

Estados: Pendiente · En curso · Bloqueada · Hecha

## Verificación por canal de juego

| Canal | Última prueba | Resultado | Versión de Star Citizen | Notas |
|-------|---------------|-----------|-------------------------|-------|
| LIVE | 2026-12-19 | OK | LIVE 5.0 | Traducción 5.00.00.00 de Thord instalada por la tarea programada (script 0.4.2). Sin revisión de textos dentro del juego |
| HOTFIX | | | | |
| PTU | | | | |
| EPTU | | | | |

## Historial de versiones

| Versión | Fecha | Cambios |
|---------|-------|---------|
| 0.4.0 | 2026-10-04 | Canales HOTFIX/PTU/EPTU, espera de red, verificación SHA256, tests y CI |
| 0.4.1 | 2026-10-10 | Traducción puente mientras Thord no publica |
| 0.4.2 | 2026-12-04 | Elige la release de Thord con la versión más alta, no `releases/latest` |

## Bitácora

<!-- Una entrada por sesión de trabajo, la más reciente arriba. -->

### 2026-12-21
- Thord publicó LIVE 5.0 (`v.5.00.00.00`, 2026-12-19) y se instaló sola.
- El instalador se adjunta a las releases (PR #33). Falta comprobar en la próxima release que el workflow lo adjunta.

### 2026-10-10
- Creado el tracking.
