# Biblioteca

## Purpose
Definir el comportamiento observable de Biblioteca dentro del ciclo de modelado de amenazas.

## ADDED Requirements

### Requirement: R08 Biblioteca
El sistema SHALL cumplir lo siguiente: Gestionar tipos tecnológicos, propiedades, amenazas y controles versionados con procedencia y licencia.

#### Scenario: AC08A Operación válida
- **WHEN** se publica una nueva versión de un componente
- **THEN** los modelos existentes conservan su versión hasta migración explícita

#### Scenario: AC08B Protección o caso límite
- **WHEN** se importa un catálogo sin licencia conocida
- **THEN** queda en cuarentena sin publicación
