# Deep Research Methodology: 8-Phase Pipeline

## Overview

This document contains the detailed methodology for conducting deep research. The 8 phases represent a comprehensive approach to gathering, verifying, and synthesizing information from multiple sources.

---

## Phase 1: SCOPE - Research Framing

**Objective:** Define research boundaries and success criteria

**Activities:**
1. Decompose the question into core components
2. Identify stakeholder perspectives
3. Define scope boundaries (what's in/out)
4. Establish success criteria
5. List key assumptions to validate

**Ultrathink Application:** Use extended reasoning to explore multiple framings of the question before committing to scope.

**Output:** Structured scope document with research boundaries

---

## Phase 2: PLAN - Strategy Formulation

**Objective:** Create an intelligent research roadmap

**Activities:**
1. Identify primary and secondary sources
2. Map knowledge dependencies (what must be understood first)
3. Create search query strategy with variants
4. Plan triangulation approach
5. Estimate time/effort per phase
6. Define quality gates

**Graph-of-Thoughts:** Branch into multiple potential research paths, then converge on optimal strategy.

**Output:** Research plan with prioritized investigation paths

---

## Phase 3: RETRIEVE - Parallel Information Gathering

**Objective:** Systematically collect information from multiple sources using parallel execution for maximum speed

**CRITICAL: Execute ALL searches in parallel using a single message with multiple tool calls**

### Query Decomposition Strategy

Before launching searches, decompose the research question into 5-10 independent search angles:

1. **Core topic (semantic search)** - Meaning-based exploration of main concept
2. **Technical details (keyword search)** - Specific terms, APIs, implementations
3. **Recent developments (date-filtered)** - What's new in last 12-18 months (use current date from Step 0)
4. **Academic sources (domain-specific)** - Papers, research, formal analysis
5. **Alternative perspectives (comparison)** - Competing approaches, criticisms
6. **Statistical/data sources** - Quantitative evidence, metrics, benchmarks
7. **Industry analysis** - Commercial applications, market trends
8. **Critical analysis/limitations** - Known problems, failure modes, edge cases

### Parallel Execution Protocol

**Step 0: Get the current date**

Before ANY searches, retrieve today's date using Bash: `date +%Y-%m-%d`
Use the returned year for all date-filtered queries and recency checks. Do NOT assume a year from training data.

**Step 1: Launch ALL searches concurrently (single message)**

**CRITICAL: Use correct tool and parameters to avoid errors. Do NOT use `search-cli` or `search` Bash command — those are not installed in this environment. Use the MCP tools listed below directly.**

This environment provides native MCP tools for search, extraction, crawling, and library docs. Claude Code can invoke them in parallel within a single message — that is how parallelism is achieved here (not via a CLI aggregator).

**Tool routing — decision-table by query signal:**

Pick the most specific tool for each decomposition angle. Parallel use across different signal rows is the norm (this is the whole point of Phase 3). Grounded in the benchmark at `~/Projects/claude-code/mcp-hub/docs/search-tools-benchmark.md` (2026-04-24).

| Query signal | Tool(s) | Key detail |
|---|---|---|
| Semantic / research / technical (core 5–8 angles) | `mcp__exa__web_search_exa` | `numResults=8–15`; optional `category` (`research_paper`, `news`, `company`, `github`, `pdf`, `personal_site`, `linkedin_profile`, `tweet`, `financial_report`) |
| Academic literature (arXiv, PubMed, bioRxiv, medRxiv) | `mcp__firecrawl__firecrawl_research_search_papers` → `..._read_paper` / `..._related_papers` / `..._inspect_paper` | **Free — zero credits.** `search_papers` returns canonical IDs and abstracts; `read_paper` pulls in-body passages answering a specific question; `related_papers` walks the citation graph (`similar` / `citers` / `references`). Several framings of the same question surface different papers. Verified 2026-08-30: 5/5 calls clean |
| Recent news (24h–7d) | `mcp__brave-search__brave_news_search` | `freshness=pd/pw/pm/py`; `count` must be **integer** (strings → InputValidationError); for non-Latin queries set `country=X, search_lang=x` |
| Reddit / HN / forums / developer sentiment | `mcp__brave-search__brave_web_search` | `result_filter: ["web","discussions"]` — finds 5× more forum threads than Exa |
| Corporate / enterprise authority (IBM, Oracle, NVIDIA whitepapers) | `mcp__exa__web_search_exa` + `mcp__tavily__tavily_search` **in parallel** | Tavily is **not** a fallback — run it in parallel for source diversity. Its dependable strengths are the filters (`country`, `time_range`, `include_domains`) and relevance scores. The stronger claim, that it beats Exa on corporate authority, is **contested**: a 2026-08-30 spot check found the opposite on one query. Treat the two as complements, not as a ranking |
| Code / SDK examples | `mcp__exa__web_search_exa` + `mcp__exa__get_code_context_exa` **in parallel** | Complementary, not duplicative (Cat 4 benchmark). `get_code_context_exa` is **not** in Exa's default tool set — our server URL enables it explicitly via `?tools=` |
| Issues, merged PRs, READMEs | `mcp__firecrawl__firecrawl_research_search_github` | Free. Primary-source counterpart to `get_code_context_exa`: returns the actual issue or PR discussion, not an article about it |
| Structured synthesis + citations (output is a report, not a link list) | `mcp__tavily__tavily_research` | **Different tool** from `tavily_search` — a mini deep-research synthesizer. Burns credits — reserve for the final synthesis angle when you need a structured report with 10–14 citations |
| Library / framework / API docs | `mcp__context7__resolve-library-id` → `mcp__context7__query-docs` | Current docs beat training data |
| Single known URL (primary reader) | `WebFetch` | Best table formatting. Does NOT parse PDF — see "Handling PDF sources in results" |
| Single URL with redirect / soft failure | `mcp__exa__web_fetch_exa` | Follows redirects automatically in one call — preferred over retrying WebFetch |
| Single URL that came back as an empty page frame | `mcp__firecrawl__firecrawl_scrape` | **The only reader here that executes client-side JavaScript.** Measured 2026-08-30 on a CSR page: `WebFetch`, `web_fetch_exa` and `rag-web-browser` all returned the static shell, Firecrawl returned the rendered DOM. 1 credit/page. Use `formats: ["summary"]` unless the full text is needed. `waitFor` is not needed by default, but if the markdown comes back suspiciously short — a spinner word, a bare title — retry once with `waitFor: 6000`: measured 2026-09-09, that is the difference between a spinner and the full record on a page that fetches its data after hydration. `statusCode: 200` does not prove success there, and the failed attempt still bills. `proxy` does not help with rendering: it escalates on anti-bot status, and `enhanced` carries no surcharge anyway |
| Same page, still empty after Firecrawl | `mcp__apify__apify--rag-web-browser` | True last resort. Runs a browser but its readability extractor discards SPA content, and the result needs a second `get-dataset-items` call |
| Hard block (Twitter/X, auth-gated, aggressive anti-bot) | — | **Fallback chain is useless** (WebFetch → web_fetch_exa → Firecrawl → Apify all fail on anti-bot pages). Pivot: search the topic/content via `web_search_exa` + `brave_web_search` instead of reading the URL |
| Full-site crawl (index an entire docs site for RAG) | `mcp__apify__call-actor` with `apify/website-content-crawler` | **Different tool** from `rag-web-browser`. ~2.5 min for 30 pages; clean markdown; auto-discovers `llms.txt` |
| Short PDF (≤20 pages) | Built-in `Read` with `pages: "1-20"` | Native PDF parsing |
| Large PDF (>20 pages) | `Task(subagent_type="general-purpose")` + `pdf` skill | Chunked extraction |
| Quick PDF summary (no full parsing) | `mcp__tavily__tavily_extract`, `mcp__exa__web_fetch_exa`, or `mcp__firecrawl__firecrawl_scrape` with `parsers: ["pdf"]` | Fast but less thorough than `Read`. Firecrawl bills **per PDF page** — always pass `pdfOptions.maxPages` |
| Last-resort fallback | Built-in `WebSearch` | Only if all MCP providers are down simultaneously |

**Anti-patterns explicitly removed (per benchmark 2026-04-24):**

- ❌ **Tavily as fallback on Exa 429 / empty results** — dead trigger. Exa practically never returns zero results (semantic search always finds something adjacent, even for nonsense queries), and Tavily is not qualitatively better than Exa. Use Tavily **in parallel** for source diversity and for its filters instead.
- ❌ **`brave_summarizer` / `brave_web_search` with `summary=true`** — requires Pro AI plan, breaks `brave_web_search`. Do not use.
- ❌ **Conflating `apify--rag-web-browser` with `apify/website-content-crawler`** — different Apify Actors with different purposes (single-page fallback vs full-site crawl).

**Tool-name discipline:** Use the MCP tool names **exactly as written** (lowercase `mcp__exa__web_search_exa`, not `mcp__Exa__exa_search`). Never mix parameter styles; follow each tool's schema.

---

### Handling PDF sources in results

Search results often include PDF URLs (arXiv papers, government docs, research reports). WebFetch handles PDF poorly (it converts HTML→markdown and PDFs are not HTML). Routing for PDF URLs:

- **Short PDF (≤20 pages)** — use `Read` tool with `pages: "1-20"` parameter. The built-in Read tool natively parses PDF. Quote relevant passages into `evidence.jsonl` with `locator: "page N"`.
- **Large PDF (>20 pages)** — spawn a subagent: `Task(subagent_type="general-purpose", prompt="Use the 'pdf' skill to extract key findings from <url>, focusing on <angle>. Return structured JSON evidence per the standard format.")`. The `pdf` skill is installed locally and handles chunked page-by-page extraction.
- **Quick summary only (no full parsing)** — `mcp__tavily__tavily_extract({urls: ["<pdf_url>"]})` or `mcp__exa__web_fetch_exa({url: "<pdf_url>"})`. Fast, but less thorough than Read.
- **WebFetch on a PDF URL that returned empty/garbled content** — fall back to `Read` or `tavily_extract` immediately; do NOT retry WebFetch.

### Hard-blocked URLs (Twitter/X, auth-gated, aggressive anti-bot)

> **Renamed 2026-08-30.** The tool formerly called `crawling_exa` is now `web_fetch_exa`, and it takes an array parameter `urls` rather than a single `url` — batch several pages into one call instead of looping. The old name still answers as an alias, but is not in the server's default tool set.

The soft-failure fallback chain `WebFetch` → `mcp__exa__web_fetch_exa` → `mcp__firecrawl__firecrawl_scrape` → `mcp__apify__apify--rag-web-browser` only helps when the page is reachable but the primary tool struggles with it (redirects, client-side rendering). Against hard blocks the whole chain fails:

- `WebFetch` returns `402 Payment Required` or similar,
- `web_fetch_exa` returns `SOURCE_NOT_AVAILABLE`,
- `firecrawl_scrape` renders the anti-bot page rather than the content, and bills a credit for it,
- `rag-web-browser` returns HTTP 200 but the body is just the anti-bot stub (e.g. `"Something went wrong, but don't fret"`).

**Do not retry the chain on hard blocks.** Instead, pivot the angle from "read this URL" to "search for the content": use `mcp__exa__web_search_exa` and `mcp__brave-search__brave_web_search` (with `result_filter: ["web","discussions"]` if the content is forum-like) on the topic or quoted text, and cite the indexed copies that search engines surface. Record the hard-block failure in `evidence.jsonl` so triangulation can account for the gap.

**Step 2: Spawn parallel deep-dive agents**

Use Task tool with general-purpose agents (3-5 agents) for:
- Academic paper analysis (PDFs, detailed extraction)
- Documentation deep dives (technical specs, API docs)
- Repository analysis (code examples, implementations)
- Specialized domain research (requires multi-step investigation)

**Sub-agent output format:** Require all sub-agents to return structured evidence, not free text:
```json
{"claim": "specific claim text", "evidence_quote": "exact quote from source", "source_url": "https://...", "source_title": "...", "confidence": 0.85}
```
This prevents synthesis fatigue when merging results from 3-5 agents.

**Evidence persistence (v3.0):** After each retrieval batch, persist evidence immediately:
```bash
# Register the source first (returns stable source_id)
py scripts/citation_manager.py register-source --json '{"raw_url": "...", "title": "..."}' --dir [folder]

# Then persist each evidence span from that source
py scripts/evidence_store.py add --json '{"source_id": "...", "quote": "exact text", "evidence_type": "direct_quote", "locator": "page 5"}' --dir [folder]
```
Evidence must not live only in model context — it must be persisted to `evidence.jsonl` before synthesis begins. This ensures continuation agents and claim-support verification can access the full evidence trail.

**Example parallel execution (native MCP tools, canonical shape):**
```
[Single message with multiple tool calls — one row per decomposition angle, driven by the decision-table above]
- mcp__exa__web_search_exa(query="quantum computing 2026 state of the art", numResults=10)                    # semantic core
- mcp__exa__web_search_exa(query="quantum computing limitations challenges", numResults=10)                    # critical analysis
- mcp__exa__web_search_exa(query="quantum error correction research", numResults=10, category="research_paper") # academic
- mcp__exa__web_search_exa(query="quantum computing vs classical comparison", numResults=10)                   # alternatives
- mcp__exa__web_search_exa(query="quantum computing commercial applications 2026", numResults=10, category="company") # industry
- mcp__brave-search__brave_news_search(query="quantum computing breakthroughs", freshness="pm", count=10)      # recent news (brave_news_search at most once per batch)
- mcp__brave-search__brave_web_search(query="quantum computing reddit developer opinions", result_filter=["web","discussions"], count=10)  # forum sentiment (separate endpoint from brave_news_search — safe alongside)
- mcp__tavily__tavily_search(query="quantum computing enterprise adoption IBM Oracle", max_results=8)          # corporate sources in parallel (NOT a fallback)
- Task(subagent_type="general-purpose", description="Analyze quantum computing papers", prompt="Deep dive into quantum computing academic papers from [CURRENT_YEAR], extract key findings per structured JSON evidence format")
- Task(subagent_type="general-purpose", description="Industry analysis", prompt="Analyze quantum computing industry reports and market data")
```

**Why this shape:** each search angle is mapped to the tool with the highest evidenced hit rate for that signal (see decision-table above). `brave_web_search` with `discussions` filter and `brave_news_search` hit different endpoints, so both can appear in the same batch — the "≤1 Brave per batch" constraint applies only to `brave_news_search` itself.

**Quality-gated follow-ups, not error-gated retries.** Exa almost never returns zero results (semantic search always finds something adjacent), so "retry on Exa 429/empty" is a dead trigger. Use qualitative signals instead:

- Results are editorial-only when you needed forum voices → add `mcp__brave-search__brave_web_search` with `result_filter: ["web","discussions"]` in the next batch.
- Authoritative corporate sources (IBM, Oracle, NVIDIA) are missing → add `mcp__tavily__tavily_search` in parallel.
- Results feel stale for a time-sensitive query → switch that angle to `mcp__brave-search__brave_news_search` with `freshness=pd/pw`.
- Reformulate once with the same tool before switching tools. See `~/Projects/claude-code/mcp-hub/docs/search-tools-benchmark.md` for the evidence base.

**Step 3: Collect and organize results**

As results arrive:
1. Extract key passages with source metadata (title, URL, date, credibility)
2. Track information gaps that emerge
3. Follow promising tangents with additional targeted searches
4. Maintain source diversity (mix academic, industry, news, technical docs)
5. Monitor for quality threshold (see FFS pattern below)

### First Finish Search (FFS) Pattern

**Adaptive completion based on quality threshold:**

**Quality gate:** Proceed to Phase 4 when FIRST threshold reached:
- **Quick mode:** 10+ sources with avg credibility >60/100 OR 2 minutes elapsed
- **Standard mode:** 15+ sources with avg credibility >60/100 OR 5 minutes elapsed
- **Deep mode:** 25+ sources with avg credibility >70/100 OR 10 minutes elapsed
- **UltraDeep mode:** 30+ sources with avg credibility >75/100 OR 15 minutes elapsed

**Continue background searches:**
- If threshold reached early, continue remaining parallel searches in background
- Additional sources used in Phase 5 (SYNTHESIZE) for depth and diversity
- Allows fast progression without sacrificing thoroughness

### Quality Standards

**Source diversity requirements:**
- Minimum 3 source types (academic, industry, news, technical docs)
- Temporal diversity (mix of recent 12-18 months + foundational older sources)
- Perspective diversity (proponents + critics + neutral analysis)
- Geographic diversity (not just US sources)

**Credibility tracking:**
- Score each source 0-100 using source_evaluator.py
- Flag low-credibility sources (<40) for additional verification
- Prioritize high-credibility sources (>80) for core claims

**Techniques:**

See the Tool-routing decision-table in **Step 1** above for the full signal→tool mapping. Key rules to keep in mind while in Phase 3:

- `mcp__tavily__tavily_search` is used **in parallel with** Exa for source diversity and for its `country` / `time_range` / `include_domains` filters, **NOT** as a fallback when Exa returns 429/empty. The 429/empty trigger is dead — Exa practically never returns zero results.
- `mcp__brave-search__brave_web_search` with `result_filter: ["web","discussions"]` is the right tool for forum/Reddit/HN angles — finds ~5× more forum threads than Exa.
- `mcp__apify__apify--rag-web-browser` and `mcp__apify__call-actor` with `apify/website-content-crawler` are **different tools**: the first is a single-page reader (fallback for heavy-JS pages), the second is a full-site crawler (for indexing entire docs sites for RAG).
- `mcp__exa__web_fetch_exa` belongs in the single-URL fallback chain (between `WebFetch` and Firecrawl) because it follows redirects automatically and accepts an array of `urls`, so several pages batch into one call.
- `mcp__firecrawl__firecrawl_scrape` sits between `web_fetch_exa` and `rag-web-browser`, and is worth reaching for **only** when a page came back as an empty frame: it is the one reader that runs client-side JavaScript. It costs credits from a shared monthly pool, and a failed 403/404 still bills — check `metadata.statusCode` and never retry a blocked URL.
- `mcp__firecrawl__firecrawl_research_*` covers arXiv, PubMed, bioRxiv and medRxiv at zero credits, and should be the first move on any academic angle before general web search.
- Hard-blocked sites (Twitter/X, auth-gated, aggressive anti-bot) have **no working fallback chain** — pivot to searching the topic via `web_search_exa` + `brave_web_search` instead of trying to read the URL.
- `Task` tool spawns 3–5 parallel retrieval agents with structured JSON evidence output (see Step 2 above).
- `Grep`/`Read` for local documentation.
- `WebSearch` is last-resort fallback only (all MCP providers down simultaneously).

**Output:** Organized information repository with source tracking, credibility scores, and coverage map

---

## Phase 4: TRIANGULATE - Cross-Reference Verification

**Objective:** Validate information across multiple independent sources

**Activities:**
1. Identify claims requiring verification
2. Cross-reference facts across 3+ sources
3. Flag contradictions or uncertainties
4. Assess source credibility
5. Note consensus vs. debate areas
6. Document verification status per claim

**Quality Standards:**
- Core claims must have 3+ independent sources
- Flag any single-source information
- Note recency of information
- Identify potential biases

**Output:** Verified fact base with confidence levels

---

## Phase 4.5: OUTLINE REFINEMENT - Dynamic Evolution (WebWeaver 2025)

**Objective:** Adapt research direction based on evidence discovered

**Problem Solved:** Prevents "locked-in" research when evidence points to different conclusions or uncovers more important angles than initially planned.

**When to Execute:**
- **Standard/Deep/UltraDeep modes only** (Quick mode skips this)
- After Phase 4 (TRIANGULATE) completes
- Before Phase 5 (SYNTHESIZE)

**Activities:**

1. **Review Initial Scope vs. Actual Findings**
   - Compare Phase 1 scope with Phase 3-4 discoveries
   - Identify unexpected patterns or contradictions
   - Note underexplored angles that emerged as critical
   - Flag overexplored areas that proved less important

2. **Evaluate Outline Adaptation Need**

   **Signals for adaptation (ANY triggers refinement):**
   - Major findings contradict initial assumptions
   - Evidence reveals more important angle than originally scoped
   - Critical subtopic emerged that wasn't in original plan
   - Original research question was too broad/narrow based on evidence
   - Sources consistently discuss aspects not in initial outline

   **Signals to keep current outline:**
   - Evidence aligns with initial scope
   - All key angles adequately covered
   - No major gaps or surprises

3. **Refine Outline (if needed)**

   **Update structure to reflect evidence:**
   - Add sections for unexpected but important findings
   - Demote/remove sections with insufficient evidence
   - Reorder sections based on evidence strength and importance
   - Adjust scope boundaries based on what's actually discoverable

   **Example adaptation:**
   ```
   Original outline:
   1. Introduction
   2. Technical Architecture
   3. Performance Benchmarks
   4. Conclusion

   Refined after Phase 4 (evidence revealed security as critical):
   1. Introduction
   2. Technical Architecture
   3. **Security Vulnerabilities (NEW - major finding)**
   4. Performance Benchmarks (demoted - less critical than expected)
   5. **Real-World Failure Modes (NEW - pattern emerged)**
   6. Synthesis & Recommendations
   ```

4. **Targeted Gap Filling (if major gaps found)**

   If outline refinement reveals critical knowledge gaps:
   - Launch 2-3 targeted searches for newly identified angles
   - Quick retrieval only (don't restart full Phase 3)
   - Time-box to 2-5 minutes
   - Update triangulation for new evidence only

5. **Document Adaptation Rationale**

   Record in methodology appendix:
   - What changed in outline
   - Why it changed (evidence-driven reasons)
   - What additional research was conducted (if any)

**Quality Standards:**
- Adaptation must be evidence-driven (cite specific sources that prompted change)
- No more than 50% outline restructuring (if more needed, scope was severely mis scoped)
- Retain original research question core (don't drift into different topic entirely)
- New sections must have supporting evidence already gathered

**Output:** Refined outline that accurately reflects evidence landscape, ready for synthesis

**Anti-Pattern Warning:**
- ❌ DON'T adapt outline based on speculation or "what would be interesting"
- ❌ DON'T add sections without supporting evidence already in hand
- ❌ DON'T completely abandon original research question
- ✅ DO adapt when evidence clearly indicates better structure
- ✅ DO document rationale for changes
- ✅ DO stay within original topic scope

---

## Phase 5: SYNTHESIZE - Deep Analysis

**Objective:** Connect insights and generate novel understanding

**Activities:**
1. Identify patterns across sources
2. Map relationships between concepts
3. Generate insights beyond source material
4. Create conceptual frameworks
5. Build argument structures
6. Develop evidence hierarchies

**Ultrathink Integration:** Use extended reasoning to explore non-obvious connections and second-order implications.

**Output:** Synthesized understanding with insight generation

---

## Phase 6: CRITIQUE - Quality Assurance

**Objective:** Rigorously evaluate research quality

**Activities:**
1. Review for logical consistency
2. Check citation completeness
3. Identify gaps or weaknesses
4. Assess balance and objectivity
5. Verify claims against sources
6. Test alternative interpretations

**Red Team Questions:**
- What's missing?
- What could be wrong?
- What alternative explanations exist?
- What biases might be present?
- What counterfactuals should be considered?

**Persona-Based Critique (Deep/UltraDeep only):**
Simulate 2-3 specific critic personas relevant to the topic:
- "Skeptical Practitioner" — Would someone doing this daily trust these findings?
- "Adversarial Reviewer" — What would a peer reviewer reject?
- "Implementation Engineer" — Can these recommendations actually be executed?

**Critical Gap Loop-Back:**
If critique identifies a critical knowledge gap (not just a writing issue), return to Phase 3 with targeted "delta-queries" before proceeding to Phase 7. Time-box to 3-5 minutes. This prevents publishing reports with known blind spots.

**Output:** Critique report with improvement recommendations

---

## Phase 7: REFINE - Iterative Improvement

**Objective:** Address gaps and strengthen weak areas

**Activities:**
1. Conduct additional research for gaps
2. Strengthen weak arguments
3. Add missing perspectives
4. Resolve contradictions
5. Enhance clarity
6. Verify revised content

**Output:** Strengthened research with addressed deficiencies

---

## Phase 8: PACKAGE - Report Generation

**Objective:** Deliver professional, actionable research

**Activities:**
1. Structure report with clear hierarchy
2. Write executive summary
3. Develop detailed sections
4. Create visualizations (tables, diagrams)
5. Compile full bibliography
6. Add methodology appendix

**Output:** Complete research report ready for use

---

## Advanced Features

### Graph-of-Thoughts Reasoning

Rather than linear thinking, branch into multiple reasoning paths:
- Explore alternative framings in parallel
- Pursue tangential leads that might be relevant
- Merge insights from different branches
- Backtrack and revise as new information emerges

### Parallel Agent Deployment

Use Task tool to spawn sub-agents for:
- Parallel source retrieval
- Independent verification paths
- Competing hypothesis evaluation
- Specialized domain analysis

### Adaptive Depth Control

Automatically adjust research depth based on:
- Information complexity
- Source availability
- Time constraints
- Confidence levels

### Citation Intelligence

Smart citation management:
- Track provenance of every claim
- Link to original sources
- Assess source credibility
- Handle conflicting sources
- Generate proper bibliographies
