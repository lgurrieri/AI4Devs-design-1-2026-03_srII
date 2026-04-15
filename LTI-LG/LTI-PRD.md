# PRD — ATS (Applicant Tracking System)

**Producto:** ATS “Compliance-First” para empresas medianas y organizaciones con fuerte compliance  
**Autor:** Product Manager (Senior)  
**Fecha:** 2026-04-14  
**Versión:** v1.0 (PRD inicial)

---

## 1. Resumen ejecutivo

### 1.1 Problema
Las empresas medianas y organizaciones con altos requisitos de compliance enfrentan una tensión permanente entre:
- **Velocidad de contratación** (necesidad de cubrir posiciones rápidamente) y
- **Gobernanza / auditoría** (control de accesos, trazabilidad, privacidad, retención, evidencias para auditorías internas/externas).

Los ATS comerciales suelen resolver bien el “happy path”, pero a menudo implican:
- Complejidad de configuración, módulos adicionales costosos, dependencia de consultoras, o
- Integraciones y flujos de aprobación difíciles de adaptar a políticas internas.

Las opciones Open Source, por su parte, ofrecen control y costo, pero típicamente requieren:
- Alto esfuerzo de mantenimiento/seguridad,
- Falta de features modernas (candidate experience, automatización, analytics),
- Trazabilidad y cumplimiento insuficientes sin desarrollo ad-hoc.

### 1.2 Propuesta
Construir un ATS **“compliance-first”** que sea:
- **Ágil para medianas empresas** (setup guiado en días) y
- **Robusto para corporaciones** (controles, auditoría, segregación de funciones, evidencia de cumplimiento, integraciones enterprise),

con diferenciadores que reducen drásticamente el tiempo de implementación y mejoran la experiencia de candidatos y hiring teams.

### 1.3 Objetivo
Entregar un ATS que permita:
- Operar el ciclo end-to-end (requisición → sourcing → entrevistas → oferta → contratación → handoff a HRIS),
- Cumplir con políticas internas y regulaciones de privacidad,
- Producir evidencias de auditoría de forma automática,
- Integrarse al ecosistema empresarial desde el inicio.

---

## 2. Alcance

### 2.1 In-Scope (MVP+)
**Core ATS:**
1) Requisiciones y aprobaciones
2) Publicación y intake de candidatos
3) Pipeline configurable por etapas
4) Perfiles de candidato y parsing de CV
5) Scheduling y coordinación de entrevistas
6) Scorecards y evaluación estructurada
7) Gestión de oferta y e-signature
8) Reporting básico + métricas de funnel

**Compliance & Security (diferencial desde MVP):**
9) Auditoría inmutable (event log) + export “audit pack”
10) Políticas de retención y consentimiento (privacy-by-design)
11) RBAC granular + SoD (segregation of duties)
12) Control de datos sensibles (PII) con masking y acceso por propósito

**Implementación acelerada (diferencial):**
13) Setup Wizard por “patrones” (PyME / Corporación)
14) Plantillas de flujos y mapeos de integraciones
15) Migrador de datos (CSV/Excel/API) + validación

### 2.2 Out-of-Scope (fase posterior)
- Onboarding completo (lo cubre HRIS)
- Performance management / LMS
- Payroll
- Módulos avanzados de recruitment marketing (se cubren con integraciones)

---

## 3. Segmento objetivo y personas

### 3.1 Segmento objetivo
- **Empresas medianas** (200–3.000 empleados), con TA interno o mixto.
- **Organizaciones reguladas / con compliance fuerte:** energía, finanzas, salud, industria con auditorías frecuentes, sector público/mixto.

### 3.2 Personas
1) **Recruiter / Talent Acquisition Specialist**
   - Objetivo: acelerar screening, coordinación y comunicación.
   - Dolor: demasiadas tareas manuales; herramientas desconectadas.

2) **Hiring Manager**
   - Objetivo: visibilidad del pipeline, feedback rápido, decisiones con evidencia.
   - Dolor: entrevistas mal coordinadas; falta de criterios; procesos “opacos”.

3) **Compliance / Legal / DPO**
   - Objetivo: privacidad, retención, auditoría, trazabilidad de decisiones.
   - Dolor: falta de evidencia; data dispersa; accesos indebidos.

4) **HRIS/IT Admin**
   - Objetivo: integración, SSO, roles, mantenimiento, continuidad.
   - Dolor: implementaciones largas; mapeos de datos inconsistentes; falta de APIs.

5) **Candidato**
   - Objetivo: aplicar fácil, comunicación clara, autoservicio de entrevistas, transparencia.
   - Dolor: “ghosting”, formularios largos, reprogramaciones, falta de estado.

---

## 4. Objetivos del producto (OKRs)

### 4.1 Objetivos
- **O1: Reducir tiempo de implementación** sin sacrificar compliance.
- **O2: Mejorar productividad del equipo de reclutamiento** (menos coordinación y data entry).
- **O3: Elevar el estándar de compliance y auditabilidad** (evidencia automática).
- **O4: Mejorar candidate experience** y reducir drop-off.

### 4.2 Resultados clave (ejemplos)
- KR1: Implementación funcional en **≤ 10 días hábiles** para PyME.
- KR2: Implementación corporativa (SSO + SoD + retención + auditoría + integraciones base) en **≤ 8 semanas**.
- KR3: Reducir **≥ 25%** el tiempo dedicado a scheduling por recruiter.
- KR4: Aumentar **≥ 15%** la tasa de finalización de aplicaciones (mobile).
- KR5: 100% de eventos críticos auditables con “audit pack” exportable.

---

## 5. Diferenciadores (más allá de lo comercial y open source)

> **Principio rector:** “Compliance no es un módulo; es una propiedad del sistema”.

### 5.1 Compliance-by-Design (diferencial)
1) **Event Ledger Inmutable (WORM lógico)**
   - Registro de eventos clave: cambios de estado, accesos a PII, ediciones, decisiones, aprobaciones.
   - Firma/encadenamiento (hash chain) para detectar alteración.

2) **Evidence Pack Generator (1-click)**
   - Exporta evidencias por requisición / periodo: aprobaciones, scorecards, comunicaciones, cambios, accesos.
   - Formatos: PDF + JSON + CSV + “control mapping” (ver 5.2).

3) **Policy-as-Code para Recruiting**
   - Motor de reglas declarativas (YAML/GUI) para:
     - Retención (p.ej., 12/24 meses),
     - Consentimiento y base legal,
     - Bloqueos por conflictos (SoD),
     - Reglas de aprobación (rango salarial, área, sindicato, país).

4) **PII Vault + Field-Level Protection**
   - Campos PII (documento, dirección, etc.) con:
     - Masking por rol,
     - Acceso por propósito (“need-to-know”),
     - Logs de acceso.

### 5.2 “Compliance Controls Mapping” (diferencial)
- Biblioteca de controles (plantillas) para marcos típicos (ej.: ISO 27001 / SOC2 / políticas internas).
- Cada feature crítica mapea a controles (p.ej., logging, RBAC, retención, export evidencias).
- Se incluye en Evidence Pack para auditoría.

### 5.3 Implementación acelerada (diferencial)
1) **Setup Wizard por patrones**
   - Selección: “PyME” vs “Corporación” → configura defaults: pipeline, roles, retención, plantillas.

2) **Integration Templates (con validación)**
   - Conectores preconfigurados con mapeos recomendados:
     - Email/Calendario (O365/Google)
     - Teams/Slack
     - LinkedIn/Indeed
     - E-signature
     - HRIS (Workday/SAP/Bamboo/otros vía API)

3) **Migration Assistant**
   - Import desde CSV/Excel y/o APIs.
   - Deduplicación, normalización, reglas de calidad.
   - “Dry-run” + reporte de inconsistencias.

### 5.4 Candidate Experience “sin fricción” (diferencial)
- Portal candidato con:
  - Estado de postulación (sin exponer datos internos sensibles),
  - Autoservicio de entrevistas (slot booking + reprogramación),
  - Comunicación omnicanal (email + SMS/WhatsApp si aplica),
  - Privacy center (consentimiento, preferencias, descarga/eliminación si aplica).

### 5.5 “Fairness & Structured Hiring” (diferencial)
- Kits de entrevista por rol (scorecards, competencias, preguntas) con versionado.
- Detección de inconsistencias: cuando se evalúa fuera del scorecard.
- Reportes de “pipeline health” con foco en consistencia (sin automatizar decisiones finales).

---

## 6. Requerimientos funcionales

> Formato: **FR-xx** (Funcional) / **NFR-xx** (No funcional)

### 6.1 Gestión de requisiciones y aprobaciones
- **FR-01 Crear requisición** con campos configurables (área, budget, seniority, modalidad, rango salarial, país, sindicato/ convenio si aplica).
- **FR-02 Flujo de aprobación configurable** por reglas (Policy-as-Code): manager → finanzas → compliance → HR.
- **FR-03 Historial y versionado** de requisición.

### 6.2 Publicación e intake
- **FR-04 Publicar vacante** en career site y job boards vía integraciones.
- **FR-05 Formulario de aplicación** configurable, mobile-first, autofill por CV.
- **FR-06 Knockout questions** y screening básico por reglas.

### 6.3 Candidate record & CRM básico
- **FR-07 Perfil de candidato 360**: CV, adjuntos, historial, notas, tags.
- **FR-08 Parsing de CV** y normalización de skills/experiencia.
- **FR-09 Dedupe y merge** de candidatos.

### 6.4 Pipeline y colaboración
- **FR-10 Pipeline configurable** (kanban) con SLAs por etapa.
- **FR-11 Notificaciones** a hiring team por eventos.
- **FR-12 Comentarios internos** y @mentions.

### 6.5 Scheduling & entrevistas
- **FR-13 Integración de calendarios** (O365/Google) + disponibilidad.
- **FR-14 Autoscheduling candidato** (self-service) + reprogramación.
- **FR-15 Video links** (Teams/Zoom/Meet) auto-generados.

### 6.6 Evaluación estructurada
- **FR-16 Scorecards** por etapa/rol, obligatorios antes de avanzar.
- **FR-17 Consolidación de feedback** + decisión con justificación.
- **FR-18 Control de sesgos operativos**: alertas por feedback fuera de plantilla.

### 6.7 Oferta y cierre
- **FR-19 Plantillas de oferta** con tokens (rol, salario, fecha inicio).
- **FR-20 Aprobación de oferta** (SoD: quien aprueba ≠ quien emite).
- **FR-21 E-signature** + tracking de estado.
- **FR-22 Handoff a HRIS** al “hire” (export/API).

---

## 7. Requerimientos de compliance y seguridad (core)

### 7.1 Auditoría y evidencia
- **FR-30 Event Ledger** inmutable para eventos críticos.
- **FR-31 Evidence Pack Generator** exportable por proceso.
- **FR-32 Auditoría de accesos a PII** (quién vio qué y cuándo).

### 7.2 Privacidad y data governance
- **FR-33 Consent & preferences**: consentimiento explícito, base legal, revocación.
- **FR-34 Retención configurable** por país/rol y ejecución automática.
- **FR-35 DSAR**: export y/o eliminación (según política) con trazabilidad.

### 7.3 Control de acceso
- **FR-36 RBAC**: roles y permisos (incluye field-level).
- **FR-37 SoD**: prevención de conflictos (p.ej., recruiter no puede auto-aprobar oferta).
- **FR-38 SSO**: SAML/OIDC y MFA vía IdP.

### 7.4 Seguridad técnica
- **NFR-01 Encriptación** en tránsito y en reposo.
- **NFR-02 Key management** (KMS), rotación de claves.
- **NFR-03 Backups y DR** (RPO/RTO definidos por plan).
- **NFR-04 Logging y monitoring** (SIEM integration opcional).

---

## 8. Integraciones (prioridad)

### 8.1 Esenciales día 1
- Email (O365 / Gmail)
- Calendario (Outlook 365 / Google Calendar)
- Teams (o Zoom/Meet)
- Job boards (LinkedIn / Indeed)

### 8.2 Recomendadas (30–60 días)
- E-signature (DocuSign/Adobe Sign)
- Assessments (HackerRank/CodeSignal/SHL)
- HRIS (Workday/SAP/BambooHR u otro)
- SMS/WhatsApp (Twilio u otro)

### 8.3 Enterprise
- SIEM (Splunk/Sentinel)
- DLP / CASB
- Background checks (según país)

---

## 9. Experiencia de usuario (UX) y flujos

### 9.1 Journey del candidato (diseño)
1) Descubre vacante → aplica (mínimos clicks)
2) Confirmación inmediata + ETA
3) Screening → notificación de avance
4) Self-scheduling para entrevista
5) Entrevistas → actualizaciones de estado
6) Oferta → e-signature
7) Cierre (feedback opcional + consentimiento para talent pool)

### 9.2 Journey del recruiter
- Intake de requisición → publicación → triage → coordinación → scorecards → oferta → handoff

### 9.3 Journey de compliance
- Define políticas → monitorea accesos/retención → exporta evidencias → audita decisiones

---

## 10. Analítica y reporting

### 10.1 Dashboards base
- Funnel: apply → screened → interviewed → offered → hired
- Time-in-stage + aging
- Effectiveness por fuente
- SLA breaches (por etapa)

### 10.2 Compliance dashboards (diferencial)
- Accesos a PII por rol/área
- Export DSAR y retenciones ejecutadas
- Evidencias generadas por auditoría

---

## 11. Requerimientos no funcionales (NFR)
- **NFR-10 Performance:** búsquedas < 2s en datasets medianos.
- **NFR-11 Disponibilidad:** 99.9% (configurable por plan).
- **NFR-12 Escalabilidad:** multi-tenant, aislamiento lógico.
- **NFR-13 Localización:** multi-idioma, multi-país.
- **NFR-14 Accesibilidad:** WCAG AA (objetivo).

---

## 12. Arquitectura conceptual (alto nivel)

### 12.1 Servicios
- ATS Core Service (requisiciones, pipeline, candidatos)
- Scheduling & Comms Service
- Compliance Service (policy engine, retention, DSAR)
- Audit Ledger Service (event chain)
- Integrations Hub (connectors, webhooks)

### 12.2 Datos
- Candidate DB + PII Vault
- Event Ledger (append-only)
- Search index (skills, CV)

---

## 13. Propuestas funcionales diferenciales para asegurar 2 casos exitosos

### 13.1 Caso 1: PyME (implementación rápida)
**Perfil:** 300–800 empleados, TA pequeño (1–3 recruiters), compliance moderado pero exigente (ISO interna, auditoría anual).

**Objetivo de éxito:** ir a producción en 2 semanas, reducir coordinación y ordenar el pipeline.

**Paquete “PyME Success Kit” (propuesta):**
1) **Setup Wizard PyME (día 1)**
   - Pipeline estándar (6–8 etapas)
   - Roles mínimos (Recruiter, Hiring Manager, Interviewer, Admin)
   - Retención default (p.ej. 12 meses) + consentimiento

2) **Integración express (días 1–3)**
   - O365/Google Calendar + Teams
   - LinkedIn/Indeed
   - Plantillas de mail y notificaciones

3) **Automatización operativa (semana 1)**
   - Self-scheduling para entrevistas
   - SLAs por etapa + recordatorios

4) **Evidence Pack “lite” (semana 2)**
   - Auditoría de cambios y aprobaciones
   - Export por requisición

**Métrica de éxito PyME:**
- Time-to-schedule ↓ 25%
- No-shows ↓ 15%
- Implementación ≤ 10 días hábiles

**Diferencial clave vs alternativas:**
- La PyME no necesita consultoría para compliance básico: lo trae “de fábrica”.

---

### 13.2 Caso 2: Corporación con compliance fuerte
**Perfil:** 5.000–30.000 empleados, múltiples unidades, auditorías frecuentes, SoD estricto, DPO activo, SIEM.

**Objetivo de éxito:** estandarizar el proceso con evidencia audit-ready, integrar con IdP/HRIS, minimizar riesgo legal.

**Paquete “Enterprise Compliance Accelerator” (propuesta):**
1) **Blueprint de políticas (semana 1–2)**
   - Policy-as-Code: retención por país, consentimiento, reglas de aprobación por budget
   - SoD: matriz de segregación (aprobación vs emisión vs decisión)

2) **Integración enterprise (semana 2–6)**
   - SSO (SAML/OIDC), MFA
   - HRIS (Workday/SAP) para handoff
   - SIEM export (event streams)

3) **Evidence Pack “audit-grade” (semana 4–8)**
   - Logs de acceso PII + decisiones
   - Mapping de controles + reportes firmados

4) **Governance Operativa**
   - Gestión de plantillas de scorecards versionadas
   - Workflows por unidad de negocio

**Métrica de éxito corporación:**
- 100% de requisiciones con aprobación y trazabilidad
- 0 hallazgos críticos de auditoría por falta de evidencia
- Reducción de re-trabajo por datos inconsistentes (handoff HRIS)

**Diferencial clave vs alternativas:**
- Evidencia audit-ready sin armado manual.
- SoD y PII-by-purpose como feature nativa.

---

## 14. Roadmap propuesto

### 14.1 MVP (0–4 meses)
- Core ATS + pipeline + scheduling + scorecards
- Integraciones base (email/calendar/Teams, job boards)
- Compliance core: RBAC, retención, audit ledger básico, evidence pack lite

### 14.2 V1 (4–8 meses)
- Policy-as-Code completo
- Evidence Pack audit-grade + control mapping
- DSAR y privacy center
- Integrations hub ampliado

### 14.3 V2 (8–12 meses)
- Talent pools + nurturing
- Analytics avanzados (pipeline health, forecasting)
- Marketplace de integraciones

---

## 15. Riesgos y mitigaciones

1) **Complejidad de compliance multi-país**
   - Mitigación: plantillas por país + motor de políticas extensible.

2) **Adopción por hiring managers**
   - Mitigación: UX minimalista + notificaciones en Teams/Slack + scorecards simples.

3) **Integraciones con HRIS enterprise**
   - Mitigación: conector por mapeos configurables, sandbox, validación previa.

4) **Percepción de “automatización sesgada”**
   - Mitigación: IA solo como asistencia, no como decisión; transparencia y audit trail.

---

## 16. Definición de “Done”

- Implementación PyME: flujo end-to-end funcionando, integraciones base, reportes básicos, evidence pack lite.
- Implementación corporación: SSO + SoD + retención + audit ledger + export a SIEM + handoff HRIS + evidence pack audit-grade.
- Pruebas: seguridad (pentest básico), performance, accesibilidad, pruebas de auditoría (export evidencias).

---

## 17. Apéndice A — Glosario
- **ATS:** Applicant Tracking System
- **SoD:** Segregation of Duties
- **PII:** Personally Identifiable Information
- **DSAR:** Data Subject Access Request
- **WORM:** Write Once Read Many (concepto de inmutabilidad)
