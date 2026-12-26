# STRIDE

## Purpose
Definir el comportamiento observable de STRIDE dentro del ciclo de modelado de amenazas.

## ADDED Requirements

### Requirement: R04 STRIDE
El sistema SHALL cumplir lo siguiente: Evaluar componentes, flujos y fronteras mediante reglas versionadas y registrar las seis categorías STRIDE aplicables con explicación.

#### Scenario: AC04A Operación válida
- **WHEN** se analiza dos veces un modelo idéntico
- **THEN** se mantienen IDs, evidencias y resultados sin duplicados

#### Scenario: AC04B Protección o caso límite
- **WHEN** una regla deja de aplicar
- **THEN** se marca la amenaza para revisión sin borrar historial
