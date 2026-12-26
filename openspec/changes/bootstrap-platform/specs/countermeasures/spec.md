# Contramedidas

## Purpose
Definir el comportamiento observable de Contramedidas dentro del ciclo de modelado de amenazas.

## ADDED Requirements

### Requirement: R07 Contramedidas
El sistema SHALL cumplir lo siguiente: Vincular controles a amenazas, asignar responsables, estados y evidencias; exigir revisión antes de declarar verificado.

#### Scenario: AC07A Operación válida
- **WHEN** un responsable adjunta evidencia y un revisor aprueba
- **THEN** el control queda verificado con historial

#### Scenario: AC07B Protección o caso límite
- **WHEN** un control solo está marcado implementado
- **THEN** no se reduce automáticamente el riesgo
