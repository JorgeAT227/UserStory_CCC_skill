# user-story-ccc Skill 🚀

[Versión en español](README.md)

Skill to transform requirements into **User Stories** under the **CCC (Card, Confirmation, Conversation)** standard and the **INVEST** quality criteria.

## 🎯 Objective

Eliminate ambiguity in planning and strengthen SPECS within the SDD framework. This skill enforces the use of technical language, removing adjectives and ensuring architectural closure.

## 🛠️ Installation

You can add this skill to your agent environment using the compatible skill manager:

```bash
npx skills add JorgeAT227/user-story-ccc # Stable version 1.1.0
```

## 📋 Output Standard

Every story generated under this skill (based on [Ron Jeffries'](https://ronjeffries.com/xprog/articles/expcardconfirmationconversation/) model) follows this order:

1.  **Card**: User intent (`As a [role], I want [functionality] so that [value]`).
2.  **Confirmation**: Checklist or test case relevant to the PO that makes the validation explicit for both PO and QA.
3.  **Conversation**: Record of technical agreements and details (files, logic, models), including findings during implementation. This block integrates the **DoD (Definition of Done)** as the closing standard.

### 🛡️ Quality Standard (INVEST)

Every generated story is validated against the **INVEST** quality criteria from the [Agile Alliance](https://www.agilealliance.org/):
*   **Independent**: Free from hard dependencies on other stories.
*   **Negotiable**: Open to discussion and adjustments.
*   **Valuable**: Delivers clear value to the customer or business.
*   **Estimable**: Clear enough to allow a viable effort estimation.
*   **Small**: Designed to be completed within a single sprint.
*   **Testable**: Verifiable through the Confirmation block.

## 📖 Abbreviations Legend

In the examples and documentation of this skill, we use a specific nomenclature to optimize traceability. These terms are adopted by default, but the standard is **fully adaptable** to your own workflow:

*   **CCC**: Card, Confirmation, Conversation.
*   **DoD (Definition of Done)**: Technical acceptance criteria.
*   **UsrSt (User Story)**: User Story.
*   **RQFU**: Functional Requirement (What it should do).
*   **RQNF**: Non-Functional Requirement (Quality attributes).
*   **RQRN**: Business Rule (Guideline under business jurisdiction that translates laws or policies into actionable criteria - Ref: [Business Rules Community](https://www.brcommunity.com/)).
*   **INVEST**: Quality criteria by the [Agile Alliance](https://www.agilealliance.org/) to evaluate User Story effectiveness (Independent, Negotiable, Valuable, Estimable, Small, Testable).

## 💡 Usage Example

**Input:**
> "I need the user to be able to recover their password if they forget it."

**Output with the skill:**

### UsrSt: Password Recovery via Email
**Card:** As an authenticated user, I want to recover my password through a secure link sent to my email to restore access to my account.

**Confirmation:**
- [ ] The "Forgot my password" form validates the email format.
- [ ] A unique token is generated with a 1-hour expiration.
- [ ] The sent email contains a link to `/reset-password?token=XYZ`.
- [ ] The system blocks multiple requests in a short interval (Rate Limiting).

**Conversation:**
- **DoD**: Functionality tested in staging and audit logs generated.
- **Implementation**: `src/features/auth/PasswordReset.tsx`, `api/auth/reset-request.ts`.
- **Logic**: Use of `crypto.randomBytes` for tokens and `nodemailer` for delivery.

## 🤝 Let's make this better

This tool was born from daily use. If you have an idea to polish it, you are welcome.

## 🧬 Framework Synergies

While this skill is fully autonomous, its DNA is designed for teamwork. We are fine-tuning the ideal combination in an integrated workflow:

*   **+ RQ_Classifier**: So your RQs arrive already categorized in the SPEC.
*   **+ Scrum HITL**: Adaptation of Scrum roles, events, and artifacts (Human in the Loop).

*(These additional pieces are in the refinement phase and will soon join the catalog).*

---
**License**: MIT
