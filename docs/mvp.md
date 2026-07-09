# Kernel MVP

## Objetivo
Construir un orquestador que consulte dos proveedores de IA sobre una misma pregunta y entregue una única respuesta consolidada.

## Flujo
1. El usuario escribe una pregunta.
2. Kernel envía la misma solicitud a dos proveedores.
3. Se reciben ambas respuestas.
4. El motor de consenso identifica coincidencias y diferencias.
5. Kernel genera una respuesta única indicando el nivel de confianza.

## Módulos
- Orchestrator
- Provider Interface
- ChatGPT Provider
- Gemini Provider
- Consensus Engine
- Conversation History

## Fuera del MVP
- Memoria permanente
- Agentes especializados
- Plugins
- Herramientas externas
- Multiusuario
