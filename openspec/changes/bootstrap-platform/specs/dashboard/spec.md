# Dashboard

## Purpose
Definir el comportamiento observable de Dashboard dentro del ciclo de modelado de amenazas.

## ADDED Requirements

### Requirement: R01 Dashboard
El sistema SHALL cumplir lo siguiente: Mostrar métricas calculadas sobre modelos autorizados, con filtros y fecha de cálculo.

#### Scenario: AC01A Operación válida
- **WHEN** un proyecto tiene 3 amenazas, 2 abiertas
- **THEN** el dashboard muestra 3 totales y 2 abiertas

#### Scenario: AC01B Protección o caso límite
- **WHEN** un usuario filtra un proyecto ajeno
- **THEN** no se revela ningún dato
