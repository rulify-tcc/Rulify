# Rulify Validation Study — Data Dictionary (Codebook)

This document provides a comprehensive mapping of the raw data collected during the validation of the **Rulify** prototype. The dataset consists of two distinct forms:
1.  **Tester Profile & Recruitment** (`testers-(anonymous).csv`) — Demographic and background data of the 41 participants.
2.  **Satisfaction & Perception Survey** (`satisfaction-form-(anonymous).csv`) — Feedback on usability and perceived capability (N=13).

---

## 1. Tester Profile & Recruitment Data
**Source File:** `testers-(anonymous).csv`
**N:** 41

| Original Column Header (pt-br) | English Mapping (Variable Name) | Description & Question (English) | Data Type | Value Mapping / Codebook |
| :--- | :--- | :--- | :--- | :--- |
| `Id` | `participant_id` | Unique identifier for the participant in the recruitment phase. | Numeric (Integer) | 1 to 41 |
| `Seu cargo atual` | `job_role` | The participant's current professional role or occupation. | Free Text / Categorical | **Common Values:**<br>• `Desenvolvedor` → Developer<br>• `Analista de Dados` → Data Analyst<br>• `Estudante` → Student<br>• `Engenheiro` → Engineer<br>• `Product Owner` → Product Owner<br>• `Microeemprendedor` → Microentrepreneur<br>• `Nenhum` → None / Unemployed<br>• *(See full mapping below for outliers)* |
| `Há quanto tempo trabalha na área?` | `experience_years` | How long have you been working in this area (in years)? | Numeric (Integer) | Ranges from `0` to `30`. |
| `Você já teve contato ou sabe o que é um "motor de regras" ou "motor de decisão"?` | `knowledge_rule_engine` | Have you ever had contact with or do you know what a "rule engine" or "decision engine" is? | Categorical / Boolean | • `Sim` → **Yes**<br>• `Não` → **No** |
| `Você já teve contato ou sabe o que é a técnica de "execução simbólica"?` | `knowledge_symbolic_execution` | Have you ever had contact with or do you know what the "symbolic execution" technique is? | Categorical / Boolean | • `Sim` → **Yes**<br>• `Não` → **No** |
| `Você aceita participar?` | `consent_given` | Informed consent to participate in the study. | Categorical / Boolean | • `Sim` → **Yes** |

**Job Role Detailed Mapping (for `job_role`):**
*Technical Roles:*
*   `Desenvolvedor (Back-end/Front-end/FullStack/RPA)` → **Software Developer**
*   `Software engineer` / `Engenheiro` → **Software Engineer**
*   `Analista de Dados` / `Analista de sistemas` → **Systems/Data Analyst**
*   `Técnico de Informática` / `Suporte HelpDesk` → **IT Support/Technician**
*   `Product Owner` → **Product Owner**

*Non-Technical / Other:*
*   `Estudante` / `Bacharel em S.I` → **Student**
*   `Psicóloga` → **Psychologist**
*   `Financeiro` / `Suprimentos` / `Empresaria` → **Business/Admin**
*   `Esfiheiro` / `Manobrista` → **General Services** (Food Service / Valet)

---

## 2. Satisfaction & Perception Survey
**Source File:** `satisfaction-form-(anonymous).csv`
**N:** 13

| Original Column Header (pt-br) | English Mapping (Variable Name) | Description & Question (English) | Data Type | Value Mapping / Codebook |
| :--- | :--- | :--- | :--- | :--- |
| `Id` | `response_id` | Unique identifier for the survey response. | Numeric (Integer) | 1 to 13 |
| `Você acredita que compreendeu o objetivo e tema deste trabalho?` | `task_comprehension` | Do you believe you understood the goal and theme of this work? | Categorical | • `Sim` → **Yes**<br>• `Mais ou menos` → **Partially / More or less** |
| `Como você avalia a usabilidade do sistema?` | `usability_rating` | How do you rate the system's usability? | Numeric Scale (1-10) | • `1` = Very Poor<br>• `10` = Excellent |
| `Como você avalia a capacidade do sistema de identificar erros lógicos nos fluxos de decisão?` | `error_detection_rating` | How do you rate the system's capability to identify logical errors in decision flows? | Numeric Scale (1-10) | • `1` = Very Poor<br>• `10` = Excellent |
| `Eu acredito que o sistema foi capaz de... identificar redundâncias` | `perceived_redundancy_detection` | I believe the system was capable of identifying **redundancies**. | Likert-type Scale (3-point observed) | • `Concordo totalmente` → **Strongly Agree**<br>• `Concordo em partes` → **Partially Agree**<br>• `Não sei responder` → **Undecided / Don't Know** |
| `Eu acredito que o sistema foi capaz de... identificar nós inalcançáveis` | `perceived_unreachable_detection` | I believe the system was capable of identifying **unreachable nodes** (dead code). | Likert-type Scale (3-point observed) | • `Concordo totalmente` → **Strongly Agree**<br>• `Concordo em partes` → **Partially Agree** |
| `Eu acredito que o sistema foi capaz de... identificar contradições lógicas` | `perceived_contradiction_detection` | I believe the system was capable of identifying **logical contradictions**. | Likert-type Scale (3-point observed) | • `Concordo totalmente` → **Strongly Agree**<br>• `Concordo em partes` → **Partially Agree**<br>• `Não sei responder` → **Undecided** |
| `Por fim, você tem algum comentário que gostaria de fazer sobre a sua experiência testando o Rulify?` | `qualitative_feedback` | Finally, do you have any comments you would like to make about your experience testing Rulify? | Free Text | *(Comments are in Portuguese. Sentiments generally range from praise for the UI to feedback on icon size.)* |
