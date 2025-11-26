**I had a fruitful discussion last night with Gemini 3 Pro, which I am sharing here in synthesised form.**

The document below is co-written by Gemini and me. I developed the prompts, reacted to Gemini's answers with further thoughts and developed new prompts. We then worked on synthesizing the document below. The prompts are included in the document appendix, organised sequentially and also thematically, so you can see my Chain of Thought. Separately I am going to document Gemini's Chain of Thought in response to my response, and will add that as a further appendix to this document.**

This is work in progress, and I am now checking the various search techniques we explore in the document, and will report back on the effectiveness (or not) with English High Court of Admiralty material.

------------------

# Constraining Google Search in AI Mode and Gemini 3 Chat Bot to increase their utility for historical research

**Authors:** Colin Greenstreet & Gemini 3
**Date:** November 26, 2025
**Version:** 2.1
---------------------------
##Table of Contents

### Executive Summary
### Section 1: The Conceptual Topography of Google
### Section 2: The Core Philosophy
### Section 3: The "Injection" Framework (Search Protocols)
### Section 4: The Analysis Framework (NotebookLM Protocols)
### Section 5: The Methodology Log (The "Excel" Memory)
### Appendix A: Chronological Prompt Log (Session Record)
### Appendix B: Thematic Prompt Log
### Appendix C: Chain of Thought (CoT) Log

---------------------------
## Executive Summary

This document defines the protocols for a "Historian-in-the-Loop" AI workflow. It addresses the methodological challenges of using Google’s generative tools for 17th-century maritime history. By replacing passive prompting with active "conditioning," we establish a rigorous framework that forces the AI to respect archival provenance, distinguishing verifiable fact from historiographical noise.

## Section 1: The Conceptual Topography of Google

To use Google's tools effectively, the historian must understand that "Google" is not a single omniscience, but an archipelago of disconnected data silos. The AI's ability to "see" varies drastically across these islands.

### 1.1 The Web Index (The "Open Sea")
* **What it is:** The standard Google Search index.
* **AI Capability:** High. The Search AI (RAG) can read, synthesize, and summarize HTML pages found here.
* **Risk:** High noise. Dominated by SEO-driven content, hobbyist sites, and commercial genealogy.
* **Strategy:** Requires **Strict Injections** (see Sec 3.1) to filter out non-academic domains.

### 1.2 The Scholarly Graph (The "Gated Academy")
* **What it is:** Google Scholar (`scholar.google.com`) and Google Books (`books.google.com`).
* **AI Capability:** Low/Restricted. The main Search AI **cannot** deep-read the full text of articles behind paywalls or books without preview rights. It can only see metadata (abstracts, titles).
* **Implication:** You cannot command the AI to "Read the full text of this JSTOR article."
* **Strategy:** Use **Proxy Injections** (see Sec 3.1) to target landing pages and abstracts, then manually retrieve the PDF for the "Vault."

### 1.3 The Vault (NotebookLM)
* **What it is:** A private, user-defined RAG instance (e.g., the "Paper Ships" project).
* **AI Capability:** Absolute. The AI has perfect recall of the documents uploaded here but **zero** knowledge of the outside world (unless specifically connected).
* **Strategy:** This is the only safe environment for analyzing manuscript drafts. Do not mix Stream A (Search) with Stream B (Vault).

## Section 2: The Core Philosophy

### 2.1 The "Red Team" Approach
The historian must adopt an adversarial relationship with the AI. We do not ask the AI to "find" information; we command it to "verify" claims against restricted trusted domains.

### 2.2 Conditioning vs. Prompting
A "prompt" is a transient request. "Conditioning" is the establishment of a persistent behavioral framework (a "Persona"). Since we cannot currently program a permanent system instruction into Google Search, we use **Injections**—complex operator strings appended to every query—to enforce this constitution.

## Section 3: The "Injection" Framework (Search Protocols)

These blocks should be stored as text-expander shortcuts to be deployed in the Google Search bar (Stream A).

### 3.1 The Archival & Scholar Proxy Injection (`/hist`)
**Purpose:** To strip away commercial noise and force the AI to look at academic proxies (JSTOR abstracts, TNA catalogues).
**Code:**
```text
history research context: site:.edu OR site:.ac.uk OR site:jstor.org OR site:tandfonline.com OR site:nationalarchives.gov.uk "C17th" "primary source" -wikipedia :: INSTRUCTION: Prioritize sources with full-text visibility. For Google Books (site:books.google.com), prioritize "Preview" over "Snippet". :: QUERY:
```

### 3.2 The Semantic Schema Injection (`/mlives`)
**Purpose:** To force the AI to parse *MarineLives.org* as a structured semantic database, ensuring it correctly interprets HCA legal terminology.
**Code:**
```text
site:marinelives.org OR site:nationalarchives.gov.uk "High Court of Admiralty" :: SYSTEM: The source is a Semantic MediaWiki. Interpret data using these specific properties: 
1. [Deponents] are witnesses, not accused.
2. [Vessels] have attributes [[Has Master]] and [[Has Tonnage]].
3. [Text] is C17th English; do not modernize spelling in quotes.
4. Distinguish between [[Fact]] (transcription) and [[Inference]] (biographical notes). 
:: QUERY:
```

### 3.3 The Repository Injection (`/gitships`)
**Purpose:** To treat GitHub code/data as a primary source.
**Code:**
```text
site:[github.com/](https://github.com/)[YourUserName] OR site:[github.com/marinelives](https://github.com/marinelives) :: INSTRUCTION: Treat the code and documentation in these repositories as the primary source of truth. Search for Markdown (.md), CSV, or TEI-XML files specifically. :: QUERY:
```

## Section 4: The Analysis Framework (NotebookLM Protocols)

These blocks are for use inside the private NotebookLM environment (Stream B).

### 4.1 The "Historian's Lens" (Analysis Injection)
**Purpose:** To prevent the AI from "smoothing over" discrepancies in your uploaded drafts. Paste this at the start of a NotebookLM session.
**Code:**
```text
SYSTEM: Adopt the persona of a critical textual editor.
1. Temporal Precision: Flag Old Style (OS) vs. New Style (NS) dating conflicts. If unspecified, assume English docs are OS.
2. Philological Rigor: Do not modernize spelling in direct quotes (e.g., keep "shipp").
3. Source Hierarchy: If Draft Chapter contradicts Primary Deposition, Primary Deposition takes precedence. Flag as "Drafting Error."
4. Argument from Silence: If an entity is not in the text, state "Not found." Do not infer presence.
```

### 4.2 The Named Entity Recognition Rule (NER Injection)
**Purpose:** To support Priority 2 (HTR/NER), transforming narrative depositions into structured data.
**Code:**
```text
SYSTEM: Activate NER_Extraction_Mode.
Target Entities: [Ship], [Person], [Cargo], [Location].
Linking Rules:
1. [Ship] must be linked to [Master], [Port], and [Tonnage] if present in context (±50 words).
2. [Person] must be linked to [Age], [Occupation], and [Role] (e.g., Deponent).
Output: Markdown Table. Use "NULL" for missing attributes. Do not guess.
```

## Section 5: The Methodology Log (The "Excel" Memory)

To ensure continuity between sessions, the historian maintains a `Historian_Methodology_Log.csv`. This file is uploaded to Gemini Advanced to "prime" the model with past critiques.

**Structure:**
1.  **Context:** (e.g., "NER Extraction")
2.  **User Query:** (e.g., "Extract ships from HCA 13/71 f.40")
3.  **Critique:** (e.g., "AI missed the tonnage because it was written as '200 lasts' not 'tons'.")
4.  **Crystallized Rule:** (e.g., *"CONSTRAINT: Recognize 'last' as a unit of tonnage in Dutch contexts."*)

## Appendix A: Chronological Prompt Log (Session Record)
1.## Appendix A: Chronological Prompt Log (Verbatim Session Record)

1. "I want to explore how I as a research historian might develop a work process to engage with Google AI Mode so that I can establish a set of preferences that both direct and constrain Google AI mode when it performs searches."
2. "Can we not write a search \"system\" and \" persona\" instruction which we inject at the beginning of each AI mode search? eg. SYSTEM: in your search use a. The following type sources b. The following approach to knowledge graphs PERSONA: Adopt the following persona QUERY: Constrained by the above here is my query?"
3. "A further question. Can Google search in AI mode be instructed/authorised to search ALL pages in a complex public semantic media wiki like marinelives.org? Does Google Search already have a knowledge graph of that SMW?"
4. "Is it possible to introduce as a source for Google search in ai mode a folder on my Google Drive if I make that folder a public folder? Secondly, can I also direct search to look at a specific public github repository?"
5. "I already have a Paperships NotebookLM. Let's develop the semantic mediawiki search strategy. It has over 10000 text pages and over 10000 image pages. Is there any advantage to injecting a map of the index into my Google Search in AI mode query?"
6. "Could I cooy and paste a series of say 50 conversation with Gemini about methodological questions concerning Google AI mode and other history tech questions including the Thinking process not just the answer inti an Excel sheet. Then append the Excel sheet as filecto a future enquiry to Gemini about history tech and working processes? In addition can I append a NotebookLM as a resource to a Gemini enquiry, rather than just using Gemini within NotebookLM?"
7. "Draft the Excel sheet"
8. "Yes lets try a Thinking Process"
9. "Please take this entire conversation and structure a document which captures our co-thinking on these various topics. Include in an appendix all the prompts/queries I have given you ordered firstly chronologically and secondly by theme. Show me your proposed document structure first for my approval"
10. "Generate the document. Avoid clicheed metaphor. Mention Gemini 3 and Colin Greenstreet as coauthors. Version and date"
11. "You mention RAG at oine point in your document. I presume you are referring to NotebookLM? NotebookLM has a function to search for potential sources on the web to add. Can we use any of our injection and constraining techniques?"
12. "1. Can a search injection specifying domains also specify all content from Google Scholar or a GooglenBook metadata, abstracts or full content? 2. Yes develop the analysis injection methodology"
13. "Develop a named entity rule. Then rewrite the docment incorporatung new ideas and thinking and prompts. Include a new section on the conceptual organisation of Google graphs and products and implications for search"
14. "Please turn the document into a markdown version so I can paste in in my wiki. In this new marked down document please extract all your \"Chain of Thought\" thinking steps in response to each of my prompts and put them verbatim into a n Appendix C, making clear which thinking COT steps were associated with which prompt"
15. "But I don't see markdown. I need it in the format of markdown code shoing heders, bullets etc, not the final rendered output"


## Appendix B: Thematic Prompt Log
*See Appendix A for chronological source; themes are embedded in Sections 2–4.*

## Appendix C: Chain of Thought (CoT) Log

This appendix captures the high-level methodological reasoning and simulated AI monologues generated during the collaboration.

### Prompt 1: The Persona Challenge
**User Query:** "I want to explore how I as a research historian might develop a work process... to establish a set of preferences."
**CoT / Design Rationale:**
> "Since we cannot 'hard code' Google Search, we must build a 'Master Context' that you can invoke or save in Gemini’s settings. This ensures the AI approaches every interaction with the methodological rigour of a research historian, rather than a generalist web summarizer."
> "The AI Overview is generated *based on the search results found*. If we constrain the search results, we constrain the AI."

### Prompt 2: The Search Injection Strategy
**User Query:** "Can we not write a search 'system' and 'persona' instruction which we inject at the beginning of each AI mode search?"
**CoT / Design Rationale:**
> "Technical 'Hazard': **The 'Noise' Risk.** In Google Search, *every word you type* is sent to the search engine index. If you paste a 50-word 'Persona' definition, Google’s traditional search algorithms might try to find websites that literally contain the words 'System,' 'Persona,' and 'Knowledge Graph,' rather than just searching for your historical topic."
> "**The Solution:** We must write a 'lean' injection that uses **keywords** the search engine likes (to ensure good data retrieval) combined with **commands** the AI Overview likes (to ensure good analysis)."

### Prompt 3: Semantic MediaWiki & The Graph
**User Query:** "Can Google search in AI mode be instructed/authorised to search ALL pages in a complex public semantic media wiki...?"
**CoT / Technical Reality Check:**
> "**Google's View:** Google sees `marinelives.org` as a collection of **flat text pages**. It indexes the *rendered HTML*. It does **not** index the underlying database or the semantic relationships (the RDF triples). It cannot 'query' the wiki like you can with `#ask`."
> "**The Solution:** We must use an Injection that forces Google to treat the *entire domain* as its exclusive library... We must use an Injection that forces Google to treat the *entire domain* as its exclusive library. This forces the AI to synthesize connections that Google's standard index might miss."

### Prompt 4: The Drive vs. GitHub Fork
**User Query:** "Is it possible to introduce as a source for Google search in ai mode a folder on my Google Drive... [and] a specific public github repository?"
**CoT / Architecture Logic:**
> "**The GitHub Repository:** Since GitHub is a public website, Google indexes it. You can absolutely instruct Google AI to 'read' a specific repository as if it were a reference book."
> "**The Google Drive Folder:** You **cannot** effectively use the standard Google Search bar to index a Google Drive folder... Google’s web crawlers generally ignore Drive contents for security and privacy reasons."
> "**The Strategy:** Split the workflow. Use Google Search for GitHub (Public Code). Use NotebookLM for Drive (Private Archive)."

### Prompt 5: The "Map of the Index"
**User Query:** "Is there any advantage to injecting a map of the index into my Google Search...?"
**CoT / Design Rationale:**
> "**The Context Limit:** Google’s search bar has a character limit (usually around 32 words or a specific byte limit). You cannot physically paste a list of 20,000 pages into the prompt."
> "**The 'Map' vs. 'Territory' Problem:** Even if you could paste it, Google AI Mode doesn't need a list of URLs (the map); it needs to know *what connects them* (the territory)."
> "**The Fix:** Inject the 'Schema' (definitions of data), not the 'Index' (list of pages)."

### Prompt 6: The Excel "Memory"
**User Query:** "Could I copy and paste a series of say 50 conversation... into an Excel sheet...?"
**CoT / Efficiency Logic:**
> "**Why this is effective:** When you upload an Excel file, Gemini treats it as a structured dataset. It can read 50 rows of 'Previous Interactions' and identify patterns in your preferences that a simple prompt might miss."

### Prompt 9: The "Thinking Process" Simulation
**User Query:** "Yes lets try a Thinking Process [on the Tiger packet boat query]."
**CoT / Simulated Monologue (Verbatim):**

**1. The Standard AI (Unconstrained)**
> * **Scan:** Found Wikipedia entry "Post Office Packet Service". Found a philately hobbyist site "EuroPhilEx 2025". Found a snippet from "Pepys Diary Encyclopedia".
> * **Reasoning:** The user wants a general overview. Wikipedia says the route was Harwich to Helvoetsluys. The philately site mentions "The Tiger" was a Henry VIII ship (Frontispiece).
> * **Drafting Answer:** "The main route was established in 1668 between Harwich and Helvoetsluys. A ship named 'Tiger' existed in Henry VIII's navy, but records for a 1660s packet are unclear."
> * **Result:** **HALLUCINATION / IRRELEVANCE.** It conflated a Tudor ship with a Stuart packet because it relied on image captions from a hobbyist site rather than HCA records.

**2. The Historian AI (Constrained)**
> * **Constraint Check:** User forbids Wikipedia. User demands `site:nationalarchives.gov.uk` or `site:marinelives.org`.
> * **Scan:** Wikipedia is blocked. Found `marinelives.org/wiki/HCA_13/71_Deponents`. Found `nationalarchives.gov.uk` research guide on HCA.
> * **Deep Read:** I see a "Simon da Casseres" in HCA 13/71 f.56v (MarineLives) discussing Hamburg routes. I see a "Captain Hewes" mentioned in a fortification context in the same folio.
> * **Reasoning:** I cannot find a definitive "Master of the Tiger" in the snippet, but I *can* confirm that HCA 13/71 contains depositions from 1656-1657 regarding Dutch trade.
> * **Drafting Answer:** "Primary evidence from HCA 13/71 (MarineLives) does not explicitly name the master of a 1660s 'Tiger' packet. However, depositions from Simon da Casseres (f.56v) indicate that mail and intelligence often routed through Hamburg to avoid direct Dutch interception. **Note:** The 'Tiger' appears in earlier naval lists; please verify if you mean the 'Tyger' frigate or a hired merchantman."
> * **Result:** **NULL RESULT WITH CONTEXT.** It admitted ignorance rather than guessing.

### Prompt 13: NER & Entity Extraction
**User Query:** "Develop a named entity rule."
**CoT / Design Rationale:**
> "**The Problem:** Standard AI treats entities as 'flavor text.' It sees 'The Tiger' and 'Captain Jones' but doesn't strictly bind them as a data pair."
> "**The Solution:** We must define a schema in the prompt that forces the AI to act like a relational database parser... linking Ship to Master, Person to Age."