# Riesgos

## Purpose
Definir el comportamiento observable de Riesgos dentro del ciclo de modelado de amenazas.

## ADDED Requirements

### Requirement: R06 Riesgos
El sistema SHALL cumplir lo siguiente: Registrar probabilidad e impacto de 1 a 5, riesgo inherente como producto y riesgo residual mediante reevaluación justificada de ambos factores.

#### Scenario: AC06A Operación válida
- **WHEN** probabilidad 4 e impacto 5 se reevaluan a 2 y 5 con evidencia
- **THEN** se muestran 20 inherente y 10 residual

#### Scenario: AC06B Protección o caso límite
- **WHEN** se intenta aceptar riesgo sin justificación o permiso
- **THEN** se rechaza y audita
