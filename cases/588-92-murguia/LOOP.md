# LOOP.md — Configuración del Loop de Investigación
## Caso 588/92 — Meliton Murguia Quintero (Sucesorio)

---

## Loop Definition

**Nombre:** Civil Case Legal Research — Succession Case 588/92 (Complex Heir Dispute)  
**Descripción:** Deep research en jurisprudencia sucesoria, cesiones de derechos hereditarios, errores formales en actas notariales, y coordinación de expedientes superpuestos  
**Cadencia:** Every 3 days (while active)  
**Nivel de Automatización:** L1 (Report only - until abogado validates strategy)  
**Status:** AWAITING ABOGADO APPROVAL TO ACTIVATE

---

## Pre-Loop Requirements (Must Resolve Before Activation)

**DO NOT ACTIVATE until abogado confirms:**

1. ✅ Decision on Acta 8,739 error strategy (rectify vs defend)
2. ✅ Decision on cesion alcance (complementary vs new)
3. ✅ Decision on Javier's heirs strategy (engage vs defensive)

**See:** CASE.md Section VII (Escalaciones Pendientes)

---

## Skill Sequence (Orden de Ejecución)

### 1. **Case Discovery** (5-10 min)
- Lee CASE.md + TODO.md
- Identifica qué preguntas legales faltan respuesta
- Genera lista de investigación con prioridades
- Output: Updated TODO.md

### 2. **Legal Researcher** (30-40 min)
- Lee TODO.md (qué investigar)
- Deep research: jurisprudencia cesiones hereditarias
- Busca precedentes de errores formales en actas
- Analiza cada pregunta
- Output: FINDINGS.md

### 3. **Verify Findings** (15-20 min)
- Lee FINDINGS.md
- Valida citas legales
- Busca contradicciones
- Escribe devil's advocate
- Marca qué es READY para CASE.md
- Output: VERIFIED.md

### 4. **State Writer** (5 min)
- Lee VERIFIED.md
- Integra hallazgos ✅ en CASE.md
- Marca escalaciones ⚠️
- Actualiza TODO.md
- Commit automático
- Output: CASE.md actualizado + commit

---

## Escalation Rules

**Escalate to abogado when:**
- Precedentes contradictorios sin claridad
- Confidence < 70% en precedente
- Nueva pregunta legal emerge (ej: prescripción)
- Ambigüedad en interpretación de norma
- Cambio legislativo post-2003 afecta caso
- Implicaciones de muerte de Javier (2023) unclear

**Where escalations land:**
- CASE.md Sección VII: "Escalaciones Pendientes de Abogado"
- Format: Clear description + options + recommendation
- Notification: Email to abogado (if critical)

---

## Human Gates (Decisiones que requieren tu análisis)

### BEFORE First Loop Run
- [ ] Revisar CASE.md Secciones I-IV (hechos + hallazgos documentales)
- [ ] Confirmar preguntas legales en TODO.md
- [ ] **APPROVE ESCALATIONS en CASE.md Section VII**
- [ ] Confirmar estrategia general

### AFTER Each Run
- [ ] Abogado lee TODO.md → aprueba prioridades
- [ ] Abogado lee FINDINGS.md → valida hallazgos
- [ ] Abogado lee VERIFIED.md → decide sobre ambigüedades
- [ ] Abogado reads CASE.md → valida integraciones

### WEEK 1: Report Only
- ✅ Loop investiga jurisprudencia
- ✅ Loop reporta hallazgos
- ✅ Loop marca escalaciones
- ❌ Loop NO COMMIT (espera tu aprobación)
- ✅ Abogado revisa + valida

### WEEK 2+: Assisted Integration
- Si todo es correcto, loop puede:
- ✅ Auto-update CASE.md
- ✅ Auto-commit con mensaje descriptivo
- ✅ Slack/email notification para review
- ❌ Aún NO: Filings o documentos legales

---

## Configuration

### Tool
- **Primary:** Grok or Claude Code
- **Backup:** Codex
- **Sub-agents:** Discovery, Researcher, Verifier (pueden ser instrucciones diferentes del mismo agente)

### Scheduling
- **Status:** AWAITING ACTIVATION
- **Start Date:** TBD (after abogado approval)
- **Frequency:** Every 3 days
- **Fire immediately:** Yes (first run on enable)
- **Off-hours:** N/A

### Budget
- **Estimated tokens per run:** 80,000 - 120,000 (deep research + jurisprudence)
- **Max runs per week:** 3 (if 3-day cadence)
- **Weekly budget:** ~$150
- **Kill switch:** If spend > $50/run, pause and investigate

---

## Grok Command (Once Activated)

```
/loop 3d Run legal research loop for succession case 588/92.

Steps:
1. Read CASE.md (facts + open questions + escalations)
2. Read TODO.md (what to research)
3. Use @case-discovery skill → ensure priorities correct
4. Use @legal-researcher skill → deep dive on jurisprudence
   Focus: cesiones hereditarias, errores formales, precedentes 2020-2026
5. Use @verify-findings skill → validate citations, devil's advocate
6. Use @state-writer skill → integrate verified findings into CASE.md

IMPORTANT:
- If pending abogado decision on escalations: STOP and notify
- Report findings only (no auto-commit yet)
- Escalate ambiguities to CASE.md Section VII
- Wait for abogado review before next run
```

---

## Success Metrics

- **Hallazgos por corrida:** 3-5 nuevos precedentes relevantes
- **Confidence promedio:** Target > 75%
- **Escalaciones:** Expected (significa pensamiento crítico)
- **Time to review:** Abogado lee TODO + FINDINGS dentro de 24h
- **Cost per run:** Monitor, alert if > $25/run

---

## Next Steps (For Abogado)

**REQUIRED BEFORE ACTIVATION:**

1. ✅ Read CASE.md entire (focus on Sections I-IV + VII)
2. ✅ Confirm facts are correct
3. ✅ Review the 3 ESCALACIONES in Section VII
4. ✅ Approve ONE strategy per escalation
5. ✅ Email approval to enable loop

**Once approved:**

6. Loop activates on 2026-07-12
7. First discovery run: identify research priorities
8. Week 1: Report only
9. Week 2+: Conditional auto-updates

---

*Loop configured: 2026-07-09*  
*Status: AWAITING ABOGADO APPROVAL*  
*Escalations: 3 CRITICAL (pending your decisions)*  
*First scheduled run: 2026-07-12 (if approved)*