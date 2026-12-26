# Cumplimiento

## Purpose
Definir el comportamiento observable de Cumplimiento dentro del ciclo de modelado de amenazas.

## ADDED Requirements

### Requirement: R13 Cumplimiento
El sistema SHALL cumplir lo siguiente: Mapear controles a requisitos versionados de frameworks con evidencia y estado, sin declarar certificación automática.

#### Scenario: AC13A Operación válida
- **WHEN** un control se vincula a dos requisitos
- **THEN** se muestra trazabilidad y cobertura sin doble conteo

#### Scenario: AC13B Protección o caso límite
- **WHEN** no existe evidencia de un requisito
- **THEN** se muestra pendiente, no conforme verificado
