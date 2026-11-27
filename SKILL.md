---
name: fr-legal-mcp-skill
description: Official France (FR) legislation, multi-tier court precedent research, and citation verification skill.
version: 2.0.0
author: JurisAtlas
license: MIT
---

# France Legal Research & Multi-Tier Case Law Skill (`fr-legal-mcp`)

Use this skill whenever the user asks a legal question, drafts a pleading or contract, or researches case law across any judicial instance in **France (FR)**.

## Verification & Research Rules

1. **Honest Citation Verification:** Never fabricate a statutory provision or case citation. Query `search_legislation`, `search_case_law`, `search_tiered_court_decisions`, or `verify_citation` before citing any authority (e.g., `ECLI:FR:CCASS:2024:C100123 or Code civil art. 1240`). Clearly distinguish `VERIFIED_OFFICIAL_RECORD` (`official_registry_api`) from `UNCONFIRMED_WEB_MATCH` (`web_search_fallback`) and surface any `warnings`.
2. **Multi-Tier Judicial Coverage:**
   - **Tier 1 — First Instance:** Tribunaux judiciaires (TJ), Tribunaux de commerce, Conseils de prud'hommes & Tribunaux administratifs (TA)
   - **Tier 2 — Courts of Appeal (Cours d'appel & CAA):** 36 Cours d'appel (CA — Open Data Judilibre CA) & 9 Cours administratives d'appel (CAA)
   - **Tier 3 — Supreme & Constitutional:** Cour de cassation, Conseil d'État & Conseil constitutionnel
   - **Primary Tiered Database:** Judilibre API (Cour de cassation, 36 Cours d'appel & Tribunaux judiciaires) + ArianeWeb (TA/CAA/CE) (`https://www.courdecassation.fr/recherche-judilibre`)
3. **Built-in MCP Prompts:** Leverage `verify_citations_in_draft`, `research_statute_and_precedent`, and `map_court_hierarchy`.
