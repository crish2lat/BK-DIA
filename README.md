# Architecture Diagrams - Inbox System v3.2

## 📋 Descripción
Diagramas de arquitectura completos para el sistema Inbox con integraciones omnicanal, IA y seguridad.

## 🗂️ Estructura de Archivos
diagrams/
├── 01-index-architecture-map.mmd # Índice y control de versiones
├── 02-general-architecture.mmd # Arquitectura general PROD/CONT/DEV
├── 03-external-integrations.mmd # Integraciones Twilio/Meta/IA/Email
├── 04-ai-agents-mcp-server.mmd # Agentes IA y MCP Server
├── 05-security-access-control.mmd # Seguridad y control de accesos
├── 06-operations-monitoring-backup.mmd # Operaciones, monitoreo y backup
├── 07-roadmap-2025-2026.mmd # Roadmap de mejoras
├── 08-technical-glossary.mmd # Glosario técnico
└── README.md # Este archivo

## 🎨 Visualización
Los diagramas están creados en **Mermaid.js** y pueden visualizarse en:
- [Mermaid Live Editor](https://mermaid.live/)
- [GitHub Markdown](https://github.com) (renderizado nativo)
- VS Code con extensión Mermaid
- [Mermaid Chart](https://www.mermaidchart.com/)

## 📊 Versiones
| Versión | Fecha | Cambios principales |
|---------|-------|-------------------|
| 3.2 | 2025-12-01 | Nomenclatura unificada, glosario técnico, corrección IIS 443-only |
| 3.1 | 2025-12-01 | Agregado índice, arquitectura IA completa |
| 3.0 | 2025-11-30 | Integraciones externas completas |

## 🔧 Requisitos para Edición
- Editor de texto para archivos .mmd
- Conocimiento básico de sintaxis Mermaid
- Para exportar a PNG/SVG:
  ``bash
  npm install -g @mermaid-js/mermaid-cli
  mmdc -i diagram.mmd -o diagram.png

  📝 Notas Técnicas

    Todos los diagramas usan theme: default
    Sintaxis compatible con Mermaid.js v10+
    Los diagramas están optimizados para GitHub Markdown
    Se incluyen configuraciones específicas por diagrama

📞 Soporte

Para actualizaciones o correcciones:
  1. Editar directamente los archivos .mmd
  2. Mantener consistencia en nomenclatura
  3. Actualizar el control de versiones en 01-index-architecture-map.mmd
  4. Regenerar README.md si hay cambios estructurales

📄 Licencia

Uso interno - Propietario
