# BK-DIA - Diagramas de Infraestructura

## 📋 Resumen del Proyecto

Este repositorio contiene la documentación arquitectónica y diagramas de la infraestructura de sistemas BK. Incluye agentes IA, seguridad de datos, gestión de APIs y componentes físicos con especial énfasis en el procesamiento seguro de datos sensibles.

## 📁 Estructura del Repositorio
BK-DIA/
├── Agentes_IA.drawio.xml # Arquitectura de agentes IA
├── Flujo_Agentes_IA.md # Flujo detallado de procesamiento (NUEVO)
├── Flujo_Agentes_IA.drawio.xml # Fuente del diagrama de flujo
├── Infra_General.drawio.xml # Arquitectura general del sistema
├── Infra_Fisica.drawio.xml # Infraestructura física
├── Seguridad_Datos.drawio.xml # Medidas de seguridad de datos
├── Gestion_API.drawio.xml # Gestión de APIs
└── README.md # Este archivo

## 🆕 NUEVO: Flujo de Agentes IA

Se ha agregado el diagrama **Flujo_Agentes_IA** que detalla el procesamiento seguro de datos sensibles:

### 🔄 Flujo Principal

1. **Cliente** envía datos sensibles
2. **Entrada** recibe y direcciona al ambiente seguro
3. **Virtualización - Ambiente PROD** procesa los datos:
   - Sanitización/Seudonimización (Datos → Tokens)
   - Sistema Multiagente para procesamiento distribuido
   - Local LLM para procesamiento interno
   - Herramientas/MCP (Model Context Protocol)
   - Re-identificación controlada (Tokens → Datos)
4. **Respuesta** segura al cliente

### 🛡️ Características de Seguridad

- **Tokenización**: Datos sensibles convertidos a tokens antes de procesamiento
- **Ambiente Aislado**: Virtualización PROD separada del entorno general
- **Procesamiento Local**: LLM ejecutado internamente sin APIs externas
- **Re-identificación Controlada**: Solo en ambiente seguro y auditado
- **Arquitectura Multiagente**: Distribuida y con comunicación segura

## 📊 Diagramas Disponibles

### 1. Infraestructura General (`Infra_General.drawio.xml`)
Vista global de todos los componentes del sistema y sus interacciones.

### 2. Agentes IA (`Agentes_IA.drawio.xml`)
Arquitectura del sistema de agentes inteligentes, sus componentes y comunicaciones.

### 3. Flujo de Agentes IA (`Flujo_Agentes_IA.drawio.xml`, `Flujo_Agentes_IA.md`)
**NUEVO** - Proceso detallado de tratamiento de datos sensibles con medidas de seguridad.

### 4. Seguridad de Datos (`Seguridad_Datos.drawio.xml`)
Medidas de protección, cifrado, control de acceso y políticas de seguridad.

### 5. Gestión de APIs (`Gestion_API.drawio.xml`)
Arquitectura de APIs, gateways, rate limiting y autenticación.

### 6. Infraestructura Física (`Infra_Fisica.drawio.xml`)
Hardware, redes, centros de datos y componentes físicos del sistema.

## 🔗 Relaciones entre Diagramas
Infraestructura General
├── Agentes IA (detalla componentes de IA)
│ └── Flujo de Agentes IA (detalla procesamiento seguro)
├── Seguridad de Datos (implementa protecciones)
├── Gestión de APIs (controla interfaces)
└── Infraestructura Física (soporte hardware)

## 🛡️ Cadena de Custodia de Datos Sensibles

El sistema implementa una cadena de custodia estricta para datos sensibles:
Cliente
→ [Datos Sensibles]
→ Entrada
→ Tokenización (Datos → Tokens)
→ Ambiente Virtualizado PROD
→ Procesamiento Multiagente
→ Local LLM
→ Re-identificación (Tokens → Datos)
→ Respuesta
→ Cliente

**Puntos críticos de seguridad verificados:**
- ✅ Tokenización obligatoria en punto de entrada
- ✅ Procesamiento exclusivo en ambiente virtualizado aislado
- ✅ Cero datos sensibles expuestos a LLM externos
- ✅ Re-identificación solo en condiciones controladas y auditadas
- ✅ Comunicaciones seguras entre todos los componentes

## 🚀 Cómo Usar los Diagramas

### Visualización
- **Archivos .drawio.xml**: Abrir con [draw.io](https://draw.io) o [Diagrams.net](https://app.diagrams.net)
- **Archivos .md**: Visualizar directamente en GitHub (formato Mermaid)

### Edición
1. **Diagramas XML**: Usar draw.io para edición visual
2. **Diagramas Mermaid**: Editar el código directamente en el archivo .md

### Mantenimiento
- Cuando modifiques un diagrama XML, actualiza también la versión Mermaid si existe
- Verificar que las relaciones entre diagramas se mantengan consistentes
- Documentar cambios en las relaciones arquitectónicas

## 🛠️ Herramientas Recomendadas

- **draw.io / Diagrams.net**: Para editar archivos .drawio.xml
- **Editor de texto**: Para modificar archivos .md con Mermaid
- **GitHub**: Para visualización directa de diagramas Mermaid

## 📈 Estado del Proyecto

| Diagrama | Estado | Última Actualización |
|----------|--------|---------------------|
| Infraestructura General | ✅ Completado | v1.0 |
| Agentes IA | ✅ Completado | v1.0 |
| **Flujo de Agentes IA** | **🆕 NUEVO** | **v1.1** |
| Seguridad de Datos | ✅ Completado | v1.0 |
| Gestión de APIs | ✅ Completado | v1.0 |
| Infraestructura Física | ✅ Completado | v1.0 |

## 📝 Historial de Cambios

### Versión 1.1 (Actual)
- **Agregado**: Diagrama de flujo detallado de agentes IA
- **Agregado**: Documentación de cadena de custodia de datos sensibles
- **Mejorado**: README con estructura clara de diagramas
- **Agregado**: Especificaciones de seguridad del nuevo flujo

### Versión 1.0
- Diagramas base de arquitectura completados
- Documentación inicial del repositorio

## 🤝 Contribuciones y Mantenimiento

### Guías para contribuir:
1. **Consistencia**: Mantener colores y estilos entre diagramas relacionados
2. **Relaciones**: Documentar cómo los cambios afectan otros diagramas
3. **Seguridad**: Validar que nuevos flujos sigan la cadena de custodia
4. **Documentación**: Actualizar README.md cuando se agreguen nuevos diagramas

### Proceso sugerido:
1. Editar diagrama en draw.io
2. Exportar a XML
3. Si aplica, crear versión Mermaid para visualización GitHub
4. Actualizar README.md con cambios
5. Verificar relaciones con otros diagramas

## ⚠️ Consideraciones Importantes

### Seguridad:
- Todos los diagramas que involucren datos sensibles deben seguir el flujo documentado
- El ambiente virtualizado PROD es requisito para procesamiento de datos sensibles
- La tokenización es obligatoria antes de cualquier procesamiento por LLM

### Arquitectura:
- El flujo de agentes IA se integra con la arquitectura general de agentes
- Las medidas de seguridad deben reflejarse en el diagrama de Seguridad de Datos
- Los componentes físicos deben soportar los requisitos de virtualización

---

**📌 Nota Importante**: El flujo de procesamiento de datos sensibles documentado en `Flujo_Agentes_IA` es crítico para la seguridad del sistema y debe seguirse en todas las implementaciones.

**📞 Contacto**: Para preguntas sobre la arquitectura o sugerencias de mejora, consultar con el equipo de arquitectura de sistemas.
