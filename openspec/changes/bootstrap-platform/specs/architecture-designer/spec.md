# Diseñador

## Purpose
Definir el comportamiento observable de Diseñador dentro del ciclo de modelado de amenazas.

## ADDED Requirements

### Requirement: R03 Diseñador
El sistema SHALL cumplir lo siguiente: Editar componentes, flujos dirigidos y fronteras de confianza, persistiendo posiciones y propiedades.

#### Scenario: AC03A Operación válida
- **WHEN** se guarda y reabre un diagrama
- **THEN** nodos, aristas y posiciones coinciden

#### Scenario: AC03B Protección o caso límite
- **WHEN** se intenta conectar un nodo inexistente
- **THEN** se rechaza la operación
