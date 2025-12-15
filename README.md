# Architecture Diagrams - Inbox System v3.2

## ?? Descripcion
Diagramas de arquitectura completos para el sistema Inbox con integraciones omnicanal, IA y seguridad.

## ??? Estructura de Archivos
diagrams/
¢u¢w¢w 01-index-architecture-map.mmd # Indice y control de versiones
¢u¢w¢w 02-general-architecture.mmd # Arquitectura general PROD/CONT/DEV
¢u¢w¢w 03-external-integrations.mmd # Integraciones Twilio/Meta/IA/Email
¢u¢w¢w 04-ai-agents-mcp-server.mmd # Agentes IA y MCP Server
¢u¢w¢w 05-security-access-control.mmd # Seguridad y control de accesos
¢u¢w¢w 06-operations-monitoring-backup.mmd # Operaciones, monitoreo y backup
¢u¢w¢w 07-roadmap-2025-2026.mmd # Roadmap de mejoras
¢u¢w¢w 08-technical-glossary.mmd # Glosario tecnico
¢|¢w¢w README.md # Este archivo

## ?? Visualizacion
Los diagramas estan creados en **Mermaid.js** y pueden visualizarse en:
- [Mermaid Live Editor](https://mermaid.live/)
- [GitHub Markdown](https://github.com) (renderizado nativo)
- VS Code con extension Mermaid
- [Mermaid Chart](https://www.mermaidchart.com/)

## ?? Versiones
| Version | Fecha | Cambios principales |
|---------|-------|-------------------|
| 3.2 | 2025-12-01 | Nomenclatura unificada, glosario tecnico, correccion IIS 443-only |
| 3.1 | 2025-12-01 | Agregado indice, arquitectura IA completa |
| 3.0 | 2025-11-30 | Integraciones externas completas |

## ?? Requisitos para Edicion
- Editor de texto para archivos .mmd
- Conocimiento basico de sintaxis Mermaid
- Para exportar a PNG/SVG:
  ```bash
  npm install -g @mermaid-js/mermaid-cli
  mmdc -i diagram.mmd -o diagram.png
  ?? Notas Tecnicas

    Todos los diagramas usan theme: default

    Sintaxis compatible con Mermaid.js v10+

    Los diagramas estan optimizados para GitHub Markdown

    Se incluyen configuraciones especificas por diagrama

?? Uso Rapido

    Copia el contenido de cualquier archivo .mmd

    Pegalo en Mermaid Live Editor

    Exporta como PNG/SVG si necesitas imagenes estaticas

?? Soporte

Para actualizaciones o correcciones:

    Editar directamente los archivos .mmd

    Mantener consistencia en nomenclatura

    Actualizar el control de versiones en 01-index-architecture-map.mmd

    Regenerar README.md si hay cambios estructurales

?? Licencia

Uso interno - Propietario

## **INSTRUCCIONES PARA SUBIR A GITHUB:**

1. **Crea la estructura de carpetas:**
```bash
mkdir -p diagrams/source
cd diagrams/source
