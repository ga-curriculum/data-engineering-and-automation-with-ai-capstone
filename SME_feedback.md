# SME Feedback: Data Platform Capstone (Lessons 15-16)

**Reviewer:** SME  
**Date:** 2026-02-12  
**Status:** Approved with Recommendations

---

## Overall Assessment

This is a solid capstone that correctly frames the final project as an integration challenge rather than a coding exercise. The DataMart scenario effectively ties together all six modules (9-14) into a coherent business problem with quantified pain points ($2.4M/year wasted, 100K inquiries/day). The production readiness framework — covering performance metrics, cost estimation, reliability assessment, and security controls — prepares students for real-world platform engineering. The instructor guide includes excellent troubleshooting guidance for common issues.

**Verdict:** Approved for use. However, several concerns are documented below for the curriculum team to address either now or in a future iteration.

---

## Strengths

### 1. Integration-First Framing

The materials correctly position this as:
> "This is not just a coding exercise; it is an integration challenge."

Students combine Vector DBs, RAG, Feature Stores, Docker, Terraform, and Monitoring into one cohesive platform. This mirrors real-world data platform work.

### 2. Strong Business Context

The DataMart scenario provides compelling business justification:
- 100K support inquiries/day (80% repetitive)
- 3-5 day ML deployment cycles
- $2.4M/year in wasted infrastructure

The ROI calculation ($650/month cost vs $51K/month value = 77x ROI) teaches students to justify technical decisions with business value.

### 3. Realistic Scope Management

The instructor guide wisely sets expectations:
> "You won't finish everything in 60 minutes—that's okay!"
> "Focus on Part A (RAG) + Part C (Docker) as minimum viable"

This prevents student frustration and prioritizes working software over completeness.

### 4. Production Readiness Framework

The evaluation section covers real-world concerns that junior engineers often overlook:
- Performance metrics (latency p95, faithfulness, feature freshness)
- Cost estimation with actual AWS pricing
- Reliability assessment (single points of failure, disaster recovery)
- Security controls checklist
- Ethical/responsible AI considerations (hallucination, prompt injection, bias)

### 5. Excellent Troubleshooting Guidance

The instructor guide documents common issues with solutions:
- "ChromaDB won't persist!" → use `persist_directory`
- "Services can't talk to each other!" → service names must match connection strings
- "LangChain version conflicts!" → pin versions in requirements.txt

This will significantly reduce instructor support burden during the lab.

---

## Concerns (For Curriculum Team Decision)

### Concern 1: Lab Duration vs Scope Mismatch

**Issue:** The lab has 5 parts (A through E) but only 60 minutes of lab time.

| Part | Focus | Allocated Time |
|------|-------|----------------|
| A | RAG Pipeline | 25 min |
| B | Feature Store | "Homework" |
| C | Docker + Compose | 35 min |
| D | Terraform | "Homework" |
| E | Monitoring | "Homework" |

The instructor guide clarifies that Parts B, D, E are homework, but the README presents all five parts equally, which may confuse students about expectations.

**Recommendation:** Add a clear "In-Class vs Take-Home" section to the README, or visually distinguish required vs optional parts.

---

### Concern 2: No Starter Code Provided

**Issue:** Unlike Labs 12, 13, and 14 (which included Dockerfiles, Terraform configs, Python modules), this capstone provides no starter code. Students are expected to build from scratch while integrating 4+ technologies in 60 minutes.

**Risk:** Students may spend significant time on boilerplate rather than integration logic. Those who struggled in earlier modules may not have working code to build upon.

**Recommendation:** Provide skeleton files:
- `app/main.py` — FastAPI app structure with TODOs
- `Dockerfile` — Template with comments
- `docker-compose.yml` — Service definitions with placeholders
- `feature_repo/` — Basic Feast structure

This allows students to focus on integration rather than setup.

---

### Concern 3: Session 16 Not Defined

**Issue:** The materials reference "Final Presentation" in Session 16, but there is no Session 16 README or instructor guide. Presentation requirements are buried in the Session 15 wrap-up section.

**Risk:** Students and instructors may be unclear on:
- How Session 16 is structured (all presentations? Feedback time?)
- Exact timing per student (7 minutes mentioned, but with how many students?)
- Grading rubric details

**Recommendation:** Either:
- Create a separate Session 16 document, OR
- Rename this as "Sessions 15-16: Capstone Workshop & Presentations" with clear day-by-day breakdown

---

### Concern 4: Missing Sample Deliverables

**Issue:** Students are asked to submit:
- GitHub repository with code, Docker Compose, Terraform, README
- Documentation (architecture diagram, API docs, runbook)
- Presentation deck (5-10 slides)

But no examples of "good" deliverables are provided.

**Risk:** Wide variance in submission quality. Students may under-deliver or over-engineer without a reference point.

**Recommendation:** Provide:
- Sample README structure/template
- Example architecture diagram
- Slide deck template (even just headers)

---

### Concern 5: API Key Dependency

**Issue:** The lab requires OpenAI or Anthropic API keys for the RAG component. The instructor guide mentions "open-source" as an alternative but provides no specific guidance.

**Risk:** Students without API credits (or in regions with restrictions) may be blocked on Part A entirely.

**Recommendation:** Add a section on alternatives:
- HuggingFace Inference API (free tier)
- Ollama for local LLMs
- Pre-computed embeddings provided as fallback

---

### Concern 6: Architecture Diagram is ASCII Only

**Issue:** The workflow diagram is functional but basic ASCII art. For a capstone presentation, students need to create proper visual diagrams.

**Recommendation:** Either:
- Provide a polished reference diagram (PNG/SVG), OR
- Recommend diagramming tools (draw.io, Excalidraw, Mermaid)

---

## Minor Observations (Non-Blocking)

### 1. Inconsistent Terminology

The instructor guide references "Modules 9-14" while earlier course materials use "Lessons." Recommend standardizing on "Lessons" throughout.

### 2. Evaluation Criteria Weightings

Current: 20% each across 5 criteria (Technical Integration, Production Quality, Business Value, Documentation, Presentation).

Consider: Weighting Technical Integration and Production Quality higher (25% each) since this is a technical bootcamp. Documentation and Presentation could be 15% each.

### 3. Time Allocation Discrepancy

The session breakdown totals 120 minutes, but the instructor guide's detailed flow doesn't clearly map to these segments. Minor alignment needed.

---

## Sign-Off

- [x] Integration challenge correctly framed
- [x] Business context compelling and quantified
- [x] Production readiness framework comprehensive
- [x] Instructor troubleshooting guidance excellent
- [x] Evaluation criteria defined
- [ ] Starter code provided (MISSING)
- [ ] Session 16 structure defined (MISSING)
- [ ] Sample deliverables provided (MISSING)

**Status:** Approved with Recommendations

The capstone is ready for use in its current form. The concerns documented above are recommendations for improvement, not blockers. The curriculum team should decide whether to address these issues before the next cohort or iterate based on student feedback from this delivery.

---

## Summary

Lessons 15-16 successfully culminate the course by challenging students to integrate Vector DBs, RAG, Feature Stores, Docker, Terraform, and Monitoring into a production-grade platform. The business framing is strong, the production readiness evaluation is comprehensive, and the instructor guide provides excellent support for common issues.

**Key strengths:**
- Integration-first approach
- Business ROI justification
- Realistic scope management
- Production readiness framework

**Key gaps to consider addressing:**
- No starter code (students build from scratch)
- Session 16 structure undefined
- No sample deliverables for reference
- API key dependency without clear fallback

The curriculum team should decide whether to ship as-is or invest time in addressing the gaps before delivery.
