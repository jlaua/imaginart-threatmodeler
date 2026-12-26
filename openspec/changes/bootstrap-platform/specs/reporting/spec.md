# Reportes

## Purpose
Definir el comportamiento observable de Reportes dentro del ciclo de modelado de amenazas.

## ADDED Requirements

### Requirement: R11 Reportes
El sistema SHALL cumplir lo siguiente: Exportar PDF y XLSX de una revisión autorizada con amenazas, riesgos, controles y referencias.

#### Scenario: AC11A Operación válida
- **WHEN** se exporta una revisión con seis amenazas
- **THEN** ambos archivos reflejan los mismos IDs y valores

#### Scenario: AC11B Protección o caso límite
- **WHEN** un texto comienza con una fórmula de hoja de cálculo
- **THEN** se exporta como texto inerte
