# user-story-ccc Skill 🚀

[English version](README.en.md)

Skill para transformar requerimientos en **Historias de Usuario** bajo el estándar **CCC (Card, Comprobación, Conversación)** y los criterios de calidad **INVEST**.

## 🎯 Objetivo

Eliminar la ambigüedad en la planificación y fortalecer los SPECS en el marco SDD. Esta habilidad obliga al uso de lenguaje técnico, eliminando adjetivos y asegurando el cierre arquitectónico.

## 🛠️ Instalación

Puedes añadir esta habilidad a tu entorno de agentes utilizando el gestor de habilidades compatible:

```bash
npx skills add JorgeAT227/user-story-ccc # Versión estable 1.1.0
```

## 📋 Estándar de Salida

Toda historia generada bajo esta skill (basado en el modelo de [Ron Jeffries](https://ronjeffries.com/xprog/articles/expcardconfirmationconversation/)) sigue este orden:

1.  **Card (Historia)**: Intención del usuario (`Como [rol], quiero [funcionalidad] para [valor]`).
2.  **Comprobación (Confirmation)**: Checklist o caso de prueba relevante para el PO que hace explícita la validación del PO y QA.
3.  **Conversación (Conversation)**: Registro de acuerdos y detalles técnicos (archivos, lógica, modelos), incluidos los hallazgos durante la implementación. Este bloque integra el **DoD (Definition of Done)** como estándar de cierre.

### 🛡️ Calidad del Estándar (INVEST)

Cada historia generada se valida bajo los criterios **INVEST** de la [Agile Alliance](https://www.agilealliance.org/):
*   **Independent (Independiente)**: Sin dependencias duras hacia otras historias.
*   **Negotiable (Negociable)**: Abierta a discusión y ajustes.
*   **Valuable (Valiosa)**: Aporta valor claro al cliente o negocio.
*   **Estimable (Estimable)**: Permite una estimación viable de esfuerzo.
*   **Small (Pequeña)**: Diseñada para completarse en un único sprint.
*   **Testable (Testeable)**: Verificable a través del bloque de Comprobación.

## 📖 Leyenda de Abreviaturas

En los ejemplos y documentación de esta skill, utilizamos una nomenclatura para optimizar la trazabilidad. Estos términos son los que adoptamos por defecto, pero el estándar es **completamente adaptable** a tu propio flujo:

*   **CCC**: Card, Comprobación, Conversación.
*   **DoD (Definition of Done)**: Criterios de aceptación técnica.
*   **UsrSt (User Story)**: Historia de Usuario.
*   **RQFU**: Requerimiento Funcional (Qué debe hacer).
*   **RQNF**: Requerimiento No Funcional (Atributos de calidad).
*   **RQRN**: Regla de Negocio (Directriz bajo jurisdicción empresarial que traduce leyes o políticas en criterios accionables - Ref: [Business Rules Community](https://www.brcommunity.com/)).
*   **INVEST**: Criterios de calidad de la [Agile Alliance](https://www.agilealliance.org/) para evaluar la efectividad de una Historia de Usuario (Independent, Negotiable, Valuable, Estimable, Small, Testable).

## 💡 Ejemplo de Uso

**Entrada:**
> "Necesito que el usuario pueda recuperar su contraseña si la olvida."

**Salida con la skill:**

### UsrSt: Recuperación de contraseña vía Email
**Card:** Como usuario autenticado, deseo recuperar mi contraseña mediante un enlace seguro enviado a mi correo para restablecer el acceso a mi cuenta.

**Comprobación:**
- [ ] El formulario de "Olvidé mi contraseña" valida el formato del email.
- [ ] Se genera un token único con expiración de 1 hora.
- [ ] El email enviado contiene un enlace a `/reset-password?token=XYZ`.
- [ ] El sistema bloquea múltiples solicitudes en un intervalo corto (Rate Limiting).

**Conversación:**
- **DoD**: Funcionalidad probada en staging y registro de auditoría (logs) generado.
- **Implementación**: `src/features/auth/PasswordReset.tsx`, `api/auth/reset-request.ts`.
- **Lógica**: Uso de `crypto.randomBytes` para tokens y `nodemailer` para el envío.

## 🤝 Hagamos esto mejor

Esta herramienta nació del uso cotidiano. Si tienes una idea para pulirla, eres bienvenido.

## 🧬 Sinergias del Framework

Aunque esta skill es totalmente autónoma, su ADN está diseñado para trabajar en equipo. Estamos afinando la combinación ideal en un workflow integrado:

*   **+ RQ_Classifier**: Para que los RQs lleguen categorizados en el SPEC.
*   **+ Scrum HITL**: Adaptación de roles, eventos y artefactos Scrum (Human in the Loop).

*(Estas piezas adicionales están en fase de refinamiento y pronto se unirán al catálogo).*

---
**Licencia**: MIT
