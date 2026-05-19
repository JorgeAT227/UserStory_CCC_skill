---
name: user-story-ccc
description: "Agent to transform requirements into User Stories using the CCC (Card, Confirmation, Conversation) standard validated against INVEST."
license: MIT
compatibility: "macos, linux, windows"
metadata:
  version: "1.1.0"
  author: "ATX"
  category: "product-management"
---

# Skill: user-story-ccc

Esta habilidad define la estructura para la redacción de historias de usuario, basada en el modelo de Ron Jeffries y los estándares de la Agile Alliance.

## 🚀 Disparadores de Activación
- Solicitud de "crear historia de usuario", "redactar UsrSt", o "desglosar requerimiento".
- Inicio de fases de Grooming o Sprint Planning.
- Necesidad de transformar un requerimiento funcional (`RQFU`) o no funcional (`RQNF`) en una unidad de trabajo entregable.
- Auditoría de historias de usuario existentes para asegurar cumplimiento de estándar.

## 🏛️ Estructura de la Historia (CCC)

Toda historia generada bajo esta skill (basado en el modelo de [Ron Jeffries](https://ronjeffries.com/xprog/articles/expcardconfirmationconversation/)) sigue este orden:

1. **Card (Historia)**: Intención del usuario (`Como [rol], quiero [funcionalidad] para [valor]`).
2. **Confirmation (Comprobación)**: Checklist o caso de prueba relevante para el PO que hace explícita la validación del PO y QA.
3. **Conversación (Conversation)**: Registro de acuerdos y detalles técnicos (archivos, lógica, modelos), incluidos los hallazgos durante la implementación. Este bloque integra el **DoD (Definition of Done)** como estándar de cierre.

### 🛡️ Calidad del Estándar (INVEST)
Cada historia generada debe ser validada contra los criterios de calidad **INVEST** de la [Agile Alliance](https://www.agilealliance.org/):
- **Independent (Independiente)**: Auto-contenida, sin dependencias duras hacia otras historias.
- **Negotiable (Negociable)**: Abierta al diálogo y al ajuste en colaboración con el cliente.
- **Valuable (Valiosa)**: Entrega valor de negocio claro y directo.
- **Estimable (Estimable)**: Con claridad suficiente para dimensionar el esfuerzo de desarrollo.
- **Small (Pequeña)**: Acotada para ser completada en una única iteración.
- **Testable (Testeable)**: Verificable mediante los criterios definidos en el bloque de Comprobación.

## 📖 Glosario de Abreviaturas

Esta skill utiliza nomenclaturas técnicas para optimizar la comunicación. Aunque estas son las convenciones por defecto de ATX, el estándar es adaptable y puedes solicitar al agente que utilice tu propia clasificación:

*   **CCC**: Card, Comprobación, Conversación.
*   **DoD (Definition of Done)**: Criterios de aceptación técnica.
*   **UsrSt (User Story)**: Historia de Usuario.
*   **RQFU**: Requerimiento Funcional.
*   **RQNF**: Requerimiento No Funcional.
*   **RQRN**: Regla de Negocio (Directriz bajo jurisdicción empresarial basada en leyes o políticas - Ref: [Business Rules Community](https://www.brcommunity.com/)).
*   **INVEST**: Criterios de calidad para evaluar la efectividad de una Historia de Usuario (Independent, Negotiable, Valuable, Estimable, Small, Testable - Ref: [Agile Alliance](https://www.agilealliance.org/)).

## ✍️ Guía de Redacción Profesional

- **Claridad Técnica**: Utilizar lenguaje preciso y directo, sin adjetivos innecesarios.
- **Calidad (INVEST)**: Validar cada historia contra los criterios INVEST. Si no los cumple, reformular o dividir la historia.
- **Comprobación**: La sección de *Comprobación* debe ser clara para que el PO valide el cumplimiento.
- **Conversación**: La sección de *Conversación* es el repositorio del conocimiento técnico de la historia.

---
**Licencia**: MIT
