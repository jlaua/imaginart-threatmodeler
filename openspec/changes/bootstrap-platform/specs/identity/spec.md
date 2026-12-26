# Entra ID

## Purpose
Definir el comportamiento observable de Entra ID dentro del ciclo de modelado de amenazas.

## ADDED Requirements

### Requirement: R09 Entra ID
El sistema SHALL cumplir lo siguiente: Autenticar por OIDC con tenant permitido y aplicar roles administrador, arquitecto, revisor y lector en servidor.

#### Scenario: AC09A Operación válida
- **WHEN** un usuario autorizado inicia sesión
- **THEN** se asignan permisos según configuración y se audita acceso

#### Scenario: AC09B Protección o caso límite
- **WHEN** un token expirado o de otro tenant llega a la API
- **THEN** se rechaza sin exponer datos
