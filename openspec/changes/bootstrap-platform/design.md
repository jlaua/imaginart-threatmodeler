# Design
## Context
Greenfield. Evaluar ThreatAtlas y alternativas antes de seleccionar core.
## Goals / Non-Goals
MVP de 13 capacidades; no IA generativa, integración corporativa ni Terraform obligatorios.
## Decisions
- ADR-001 pendiente: fork frente a core propio. Si no supera G0, propuesta de core React/TypeScript + React Flow, FastAPI y PostgreSQL; validar compatibilidad y coste.
- Monolito modular inicialmente: identidad, proyectos, diagramas, catálogo, reglas, amenazas, riesgos, controles, cumplimiento, reportes y MCP. Trabajos pesados en cola con límites y cancelación.
- API REST /api/v1: projects, models, revisions, components, flows, boundaries, analyses, threats, risks, controls, rules, catalogs, frameworks, exports. POST analyses/exports devuelve job ID; GET jobs/{id} devuelve estado. Errores 400/401/403/404/409/422/429; paginación y control de concurrencia por revisión.
- Datos: Project 1:N Model 1:N Revision; Revision 1:N Component, Flow, Boundary; Threat vincula entidad y RuleVersion; RiskAssessment y Mitigation conservan historial; ControlVersion N:M FrameworkRequirement; Evidence y AuditEvent inmutables para usuarios normales. IDs UUID; fechas UTC; claves de proyecto en todas las consultas.
- Motor determinista: validar esquema YAML, operadores eq/in/exists, lógica AND/OR acotada, sin eval; clave estable modelo+entidad+regla+variante. Versiones de reglas fijadas por ejecución. Desconocido genera revisión, no equivale a falso. Threagile opcional mediante adaptador tras G0.
- Riesgo: P×I, bandas 1–5 bajo, 6–11 medio, 12–19 alto, 20–25 crítico. Residual por reevaluación de P/I con evidencia; sin descuentos automáticos. Aceptación separada de mitigación.
- Entra OIDC Authorization Code + PKCE, validación issuer/audience/tenant/exp, roles y permisos por proyecto; sesión segura, CSRF y auditoría. MCP usa autorización por recurso y scope, nunca acceso directo a DB; mutaciones requieren confirmación vinculada a operación y usuario.
- Importación Draw.io: parser sin DTD/XXE, límites de bytes/nodos/descompresión, staging y confirmación. PDF sin acceso externo; XLSX neutraliza fórmulas. Catálogos con fuente, licencia y versión.
## Risks / Trade-offs
Madurez OSS, licencias, mapeo incompleto de formas, falsos positivos y datos sensibles. No afirmar cobertura completa ni certificación.
## Migration Plan
G0 investigación; G1 UX; G2 aprobar ADR y contratos; G3 implementar incrementalmente; G4 verificar; G5 despliegue autorizado con backup y rollback.
## Open Questions
Base tecnológica, tenant de prueba, licencias de catálogos, umbrales de rendimiento y política de retención: resolver en G0/G2 antes de implementación afectada.
