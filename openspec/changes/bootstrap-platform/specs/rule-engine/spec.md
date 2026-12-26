# Reglas YAML

## Purpose
Definir el comportamiento observable de Reglas YAML dentro del ciclo de modelado de amenazas.

## ADDED Requirements

### Requirement: R05 Reglas YAML
El sistema SHALL cumplir lo siguiente: Validar reglas declarativas versionadas con predicados permitidos, sin ejecución arbitraria, y distinguir falso de desconocido.

#### Scenario: AC05A Operación válida
- **WHEN** se publica una regla válida para API sin rate limiting
- **THEN** la regla genera una amenaza con referencia a su versión

#### Scenario: AC05B Protección o caso límite
- **WHEN** se carga YAML con etiquetas ejecutables o campos inválidos
- **THEN** se rechaza sin activar la regla
