# G0 — revisión documental inicial, 2026-12-26

Estado: en curso. Se verificaron fuentes públicas; no se clonaron ni ejecutaron aplicaciones, no se fijaron commits upstream, no se evaluaron vulnerabilidades ni se aprobó ADR-001.

| Candidato | Evidencia documental | Hipótesis para prueba |
|---|---|---|
| ThreatAtlas | OWASP confirma Apache-2.0, aplicación FastAPI/PostgreSQL/React en threatatlas-app; declara DFD, importación Draw.io, biblioteca, colaboración, roles, riesgos y MCP. | Primera opción para evaluar como base; probar reglas deterministas YAML, Entra ID real, exportación PDF/XLSX, aislamiento, licencia de catálogos. |
| Threat Dragon | OWASP, Apache-2.0, diagramación web/escritorio y amenazas. | Comparar editor y modelo de datos; no asumir paridad en reglas, riesgo ni MCP. |
| Threagile | Modelo YAML y reglas de riesgo, orientado a automatización. | Evaluar adaptador aislado; revisar licencia y límites. |
| StartLeft | Traductor de entradas hacia OTM; no asumir soporte Draw.io. | Evaluar importación y licencia exacta; setup.py no sustituye LICENSE. |
| OpenThreatModel | Especificación de intercambio, CC BY-SA 4.0 según README. | Revisar atribución, compartir igual y alcance de reutilización. |
| PyTM | Marco de modelado desde código Python. | Comparar motor y salida; no ejecutar código de usuario en servicio. |

## Fuentes
- https://owasp.org/projects/threatatlas
- https://github.com/OWASP/www-project-threatatlas/tree/main/threatatlas-app
- https://github.com/OWASP/www-project-threatatlas/blob/main/threatatlas-app/docs/development.md
- https://github.com/OWASP/www-project-threatatlas/blob/main/CHANGELOG.md
- https://owasp.org/projects/threat-dragon
- https://github.com/OWASP/threat-dragon
- https://github.com/Threagile/threagile
- https://github.com/iriusrisk/startleft
- https://github.com/iriusrisk/OpenThreatModel
- https://github.com/OWASP/PyTM

## Prueba reproducible siguiente
1. Clonar candidatos en entorno desechable sin credenciales y fijar SHA exacto; registrar fecha, LICENSE, NOTICE, SBOM, dependencias, alertas de seguridad y versiones de herramientas.
2. Usar datos sintéticos: tres nodos (usuario, API, DB), dos flujos, frontera y modelo revisado. Ejecutar AC03A/B, AC04A/B, AC05A/B, AC06A/B, AC09A/B, AC10A/B, AC11A/B, AC12A/B; ejecutar restantes si están disponibles.
3. Probar persistencia tras reinicio, acceso cruzado entre dos proyectos, OIDC con emisor/tenant incorrecto, importaciones XML sin XXE, mutaciones MCP no autorizadas, exportaciones inertes y trazabilidad.
4. Registrar evidencia (comando, salida, resultado, limitaciones), cobertura MVP, extensibilidad, seguridad, mantenimiento, esfuerzo. Ponderar conforme evaluation.md solo después de evidencias.
5. Presentar ADR-001 con alternativas fork, composición y core propio. No elegir ni implementar hasta aprobación humana.

Conclusión provisional: ThreatAtlas merece primera evaluación por coincidencia funcional y tecnológica documentada. No equivale a una recomendación definitiva de fork. G0 y G2 permanecen abiertos.
