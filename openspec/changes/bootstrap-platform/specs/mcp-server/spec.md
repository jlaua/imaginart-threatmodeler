# MCP

## Purpose
Definir el comportamiento observable de MCP dentro del ciclo de modelado de amenazas.

## ADDED Requirements

### Requirement: R12 MCP
El sistema SHALL cumplir lo siguiente: Exponer consulta de proyectos, modelos, amenazas, controles y análisis con autenticación, permisos y confirmación para mutaciones.

#### Scenario: AC12A Operación válida
- **WHEN** un cliente autorizado consulta un modelo
- **THEN** recibe datos estructurados limitados a su proyecto

#### Scenario: AC12B Protección o caso límite
- **WHEN** un agente intenta modificar o aceptar riesgo sin autorización
- **THEN** se rechaza y audita
