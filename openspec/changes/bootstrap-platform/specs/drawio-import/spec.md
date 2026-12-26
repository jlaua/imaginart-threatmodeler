# Draw.io

## Purpose
Definir el comportamiento observable de Draw.io dentro del ciclo de modelado de amenazas.

## ADDED Requirements

### Requirement: R10 Draw.io
El sistema SHALL cumplir lo siguiente: Importar XML Draw.io con previsualización, mapeo explícito de formas y reporte de elementos no soportados.

#### Scenario: AC10A Operación válida
- **WHEN** se importa un diagrama con nodos y conexiones compatibles
- **THEN** se conserva topología y se solicita confirmar el mapeo

#### Scenario: AC10B Protección o caso límite
- **WHEN** un XML contiene entidades externas o excede límites
- **THEN** se rechaza sin acceso a red ni escritura parcial
