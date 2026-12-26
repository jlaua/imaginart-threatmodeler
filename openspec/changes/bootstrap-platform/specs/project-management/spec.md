# Proyectos

## Purpose
Definir el comportamiento observable de Proyectos dentro del ciclo de modelado de amenazas.

## ADDED Requirements

### Requirement: R02 Proyectos
El sistema SHALL cumplir lo siguiente: Crear, editar, archivar y versionar proyectos y modelos con permisos por proyecto.

#### Scenario: AC02A Operación válida
- **WHEN** un arquitecto guarda una revisión
- **THEN** se conserva la versión anterior y el autor

#### Scenario: AC02B Protección o caso límite
- **WHEN** un lector intenta editar
- **THEN** se rechaza sin cambios
