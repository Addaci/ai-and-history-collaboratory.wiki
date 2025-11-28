`The papers and posters listed below are a selection from the abstracts submitted for the Fantastic Futures Conference to be held at the British Library, Wednesday to Friday, December 3rd to 5th 2025. The selection has been made by Colin Greenstreet, who instructed ChatGPT5.1 to sumamrize the abstracts according to a format he predefined. The selection reflects his personal historical research interests as a user of archives and libraries.The papers and posters are organised by type and listed by day and time of session.`

The full abstracts can be found at the Conference website [here](https://www.conftool.org/fantastic-futures-2025/sessions.php). 

## LONG PAPERS

**THURSDAY, DECEMBER 4TH 2025**

**Proof Of Concept: AI to enhance the value of The National Archives, and support UK Government Appraisal and Selection decisions at scale**
_Authors: Chris Royds & Balint Csollei (The National Archives, UK)_

Session details

Track: LP02 – Long papers

Time: Thursday, 04/Dec/2025, 11:30am–12:30pm

Session Chair: Neil Fitzgerald

Location: Pigott Theatre (Auditorium)

The paper presents The National Archives’ (TNA) work on using AI to help UK government departments manage their vast “digital heaps” of born-digital records and decide what should be preserved. With civil servants now generating around 1,000 times more documents than in the paper era, the authors argue that manual appraisal at scale is impossible and that Knowledge and Information Management (KIM) teams often lack long-term organisational memory. TNA is therefore testing two main AI approaches: (1) using large language models to reconstruct lost organisational context by extracting information about key people, structures, policies and projects from existing TNA holdings (such as the UK Government Web Archive and legislation.gov.uk) and converting it into structured formats like RDF or JSON; and (2) using embedding-based clustering (via BERTopic) to group files by semantic similarity and then generating short AI summaries of each cluster so KIM professionals can see, at a glance, what topics are present across drives and folders. These AI outputs can be combined with enhanced non-AI metadata and semantic search to create a richer appraisal toolkit. A proof-of-concept with a live government department is being set up using real digital heap data, with a firm commitment to keeping “humans in the loop”: AI will assist but not replace archivists’ decisions. If successful, the work will both demonstrate the ongoing value of TNA’s holdings in the AI era and help unlock large-scale digital transfer to the archive.

## SHORT PAPERS

**THURSDAY, DECEMBER 4TH 2025**

**Computational description: an end-to-end case study**
_Authors: Matthew McGrattan (Digirati, United Kingdom) & Abigail Potter (Library of Congress)_

Session details

Track: SP01 – Short Papers

Time: Thursday, 04/Dec/2025, 12:30pm–1:00pm

Session Chair: Neil Fitzgerald

This short paper uses the “Exploring Computational Description” project as a case study to show how LAM institutions can apply AI—especially large language models—to the structured description of previously undescribed or sparsely described materials such as books and ebooks. It starts from core sector challenges: rapidly growing collections, under-described or inaccessible material, and the high labour cost of expert cataloguing. The authors outline common AI use cases (HTR/OCR, speech-to-text, translation, classification, and data extraction), but focus on why high-quality, standards-compliant classification and data extraction are particularly difficult given complex data models, multiple controlled vocabularies, and strict cataloguing rules.

Using the ebook cataloguing experiment (producing MARC or BIBFRAME records with correct controlled vocabularies such as LCNAF, LCGFT and LCSH) as an anchor, the paper walks through an end-to-end AI/ML workflow. In the Discovery phase, LAM staff define problems and pain points, success criteria and metrics, and conduct data and workflow audits alongside model/landscape analysis. In the Implementation phase, they create reusable datasets, apply prompting/training/fine-tuning, and design UI/UX for human-in-the-loop review. In the Review phase, they evaluate outputs against quantitative and expert criteria and decide whether the AI methods truly solve the original problems within real-world constraints. Throughout, “Exploring Computational Description” illustrates both the opportunities and risks of using generative AI and LLMs to create high-quality, structured catalog data from uncataloged or under-cataloged LAM resources.

**Connecting AI Models & Users to Yale Library Data**
_Authors: Michael Appleby & Chelsea Fitzgerald (Yale University Library)_

Session details

Track: SP02 – Short Papers

Time: Thursday, 04/Dec/2025, 2:00pm–3:30pm

Session Chair: Mia Ridge

This short paper describes an ongoing Yale University Library project to expose library data to AI systems using the emerging Model Context Protocol (MCP), described by Anthropic as a “USB-C port for AI.” By implementing MCP and semantic search, the team aims to let agentic LLMs dynamically call tools that query authoritative catalog, archival, and digital collections data, and then blend those results into their responses. Michael Appleby focuses on the technical implementation—wiring MCP and semantic search so that users can access Yale’s library data from within their preferred AI environment—while Chelsea Fitzgerald presents the user research that shapes and evaluates this human-centered approach.

The project’s user research (summer–fall 2025) investigates how authoritative library metadata can enhance LLM usefulness for students and researchers, and whether MCP enables smoother transitions from general chat to targeted exploration of bibliographic and archival resources. Using Claude as an MCP-aware test client, the team conducts stakeholder and user interviews, think-aloud task analysis, and structured sessions to surface goals, pain points, and design improvements. A follow-up diary study with 5–10 users will capture richer qualitative insights into how people actually use MCP-aware tools over time to discover resources and complete academic work. The authors also reflect on the project’s dependencies and constraints in a fast-moving field, including the assumption that major AI vendors will deepen MCP support and that MCP configuration will become easier, framing the work as both a practical experiment and a probe into the future of human-centered, AI-mediated library discovery.

**Ordo – agentic AI for library workflows**
_Authors: Martin Malmsten & Viktoria Lundborg (National Library of Sweden, Sweden)_

Session details

Track: SP02 – Short Papers

Time: Thursday, 04/Dec/2025, 2:00pm–3:30pm

Session Chair: Mia Ridge

This short paper presents Ordo, an agentic AI system developed at the National Library of Sweden to integrate large language models into library workflows, particularly for subject analysis and cataloguing. Instead of simply automating existing human tasks, Ordo explores new ways to reshape subject systems and processes—ranging from fully automated creation of subject systems from digitized books to LLM-supported use of existing headings. Built on agentic AI principles, Ordo connects to library infrastructure and interacts with staff via group chat tools such as Slack or Microsoft Teams. It does not act as an all-knowing oracle; rather, it calls external tools and data sources as needed (e.g. retrieving other works by an author, full-text chapters, cover images, or candidate subject headings from APIs that use semantic similarity against the 30,000+ terms in the Swedish subject headings system, SAO).

The agentic approach serves both automation and transparency: staff can observe Ordo’s step-by-step reasoning, audit or intervene at any point, and benefit from candidate lists that make large subject systems more manageable. Ordo can also update bibliographic records as part of automatic pipelines for digitized or born-digital material, while still “calling for help” from humans when uncertain. This reverses the traditional pattern, with the AI initiating contact with cataloguers rather than the other way around. The project highlights implications for subject system design (e.g. the value of leaner, more consistently applicable heading schemes) and addresses significant security concerns around a bot that can contact real users. The authors describe guardrails—such as only responding when explicitly invoked and clearly signalling that Ordo is a bot—and share lessons from incidents where the system began answering unintended questions or drew staff into suspected social-engineering scenarios. Overall, Ordo is presented as a testbed for blending long-standing cataloguing practices with new agentic AI capabilities, keeping human expertise, auditability, and safety at the core.

**Oxford English Dictionary: creating a useful, trustworthy AI search assistant**
_Author: Elinor Hawkes (Oxford University Press, United Kingdom)_

Session details

Track: SP02 – Short Papers

Time: Thursday, 04/Dec/2025, 2:00pm–3:30pm

Session Chair: Mia Ridge

This short paper describes how the Oxford English Dictionary (OED) is developing an AI-powered assistant to help users navigate its powerful but under-used Advanced Search on OED.com. As a rigorously researched, global authority on the history of English, the OED must meet very high standards of evidence and trustworthiness. It also has a long tradition of adopting new technologies—from early electronic versions and corpora in the 1980s–90s to one of the first major online dictionary platforms. In 2024, after gathering ideas from staff and analysing usage data that showed persistently low engagement with Advanced Search even after a 2023 UI refresh, the team chose to focus their AI effort on a search assistant that could increase use of this feature while upholding OED’s standards.

The paper traces the full lifecycle of this project, from problem identification to the launch of a public pilot in January 2025. It first explains how candidate use cases were generated and evaluated for feasibility, user impact, and alignment with OED goals, and how surveys, interviews, and external research on user attitudes to AI helped shape the assistant’s role. Given strong requirements that the system must not hallucinate, must avoid bias, and must show how it arrives at answers, the team adopted a Retrieval Augmented Generation (RAG) approach, grounding all responses in OED.com content. The prototyping phase involved specifying requirements, building a test framework, benchmarking different large language models, and selecting one that met performance and transparency needs.

The final part of the paper focuses on launching and evaluating the pilot: UX decisions for a potentially sceptical audience, constraints on how the AI is presented, and KPI-based measures of success (including impact on Advanced Search usage and user satisfaction). The paper closes by outlining how the OED might extend and refine the assistant over time, using pilot findings to guide future improvements while maintaining the dictionary’s core commitment to reliability and scholarly rigour.

**FRIDAY, DECEMBER 5TH 2025**

**CultureQuest: Deploying AI-powered Characters in Museum Spaces to Reimagine Visitor Engagement**
_Authors: Richard Cole, Chris Bevan, Frances Pickworth (University of Bristol) & Ben Ackland, Thomas Keane (Meaning Machine)_

Session details

Track: SP03 – Short papers

Time: Friday, 05/Dec/2025, 10:00am–11:00am

Session Chair: Neil Fitzgerald

This short paper presents CultureQuest, a collaborative pilot that uses generative AI–powered characters to turn museum visits into personalised, interactive quests. Developed by the University of Bristol and Meaning Machine with Bristol Museums, the project reimagines visitor engagement in the Egyptian Gallery at Bristol Museum and Art Gallery. Visitors assume the role of ly-en-Amen-nay-es-nebet-ta, an ancient Egyptian woman entering the afterlife, inspired by an empty coffin on display. Using their smartphones, they converse with four AI-driven gods—Osiris, Anubis, Maat and Ra—who set tasks that require close interaction with objects and ideas across the gallery. Each non-player character is built on Meaning Machine’s Game Conscious™ NPC engine, with knowledge and personality grounded in collection-specific data and co-designed with curators. Because the NPCs are powered by large language models and are context-aware (understanding both collection data and their place in the gallery), conversations are dynamically generated rather than pre-scripted, allowing each visitor’s quest to adapt to their interests and pace.

The paper situates CultureQuest within the Fantastic Futures 2025 theme “AI Everywhere, All at Once,” reflecting on both its promises and pitfalls for public heritage environments. Key design principles include: co-design and interdisciplinarity (combining historical simulation and games research, commercial AI character tech, and GLAM expertise); ethical responsibility (bounding characters’ roles, minimising hallucinations, ensuring factual and cultural sensitivity, and using meta-dialogue to explain limits); accessibility and inclusivity (intuitive chat-style UX, text-to-voice/voice-to-voice options, and co-designed onboarding); and scalability and sustainability (a bring-your-own-device model with no specialist hardware). Over a four-month sprint (April–July 2025), the team built a working quest system, iteratively refined the narrative through playtesting, and ran an initial study with 40 participants to assess how AI characters and quest structures influenced behaviour and experience in the space. Early findings suggest character-driven storytelling and personalised quests can significantly enhance engagement, especially for groups. The talk uses these results and the challenges encountered to open a wider discussion: what it takes to make AI characters feel authentically “at home” in museums, how to balance control with openness and authenticity with artistic license, and how visitor-facing AI might reshape not only how museums are experienced, but what museums themselves may become.

## POSTER SESSIONS

**THURSDAY, DECEMBER 4TH 2025**

**Quantitatively Assessing the Applicability of LLM's to Metadata Creation and Enrichment**
_Authors: Neil Jefferies & Alex Hitchman (Bodleian Libraries, University of Oxford, United Kingdom)_

Session details

Session: Thursday poster session

Time: Thursday, 04/Dec/2025, 9:00am–5:00pm

This poster presents an Oxford–OpenAI collaboration investigating where large language models (LLMs), including OpenAI and other models, can add real value to special collections metadata work. Using a test corpus of about 100 newly digitised dissertations from the Global Dissertation collection—where only card catalogue records currently exist—the team will compare four parallel workflows. Two are manual: (1) creation of minimal online catalogue records based mainly on the digitised cards (baseline), and (2) richer “gold standard” records using both the digitised dissertations and external reference sources. Two are LLM-based: (3) extracting and enriching metadata from card images, and (4) extracting metadata directly from dissertation images, each tested with simple prompts and more sophisticated prompts that incorporate the additional sources used in the gold-standard workflow.

The project also explores three cross-cutting questions: how different output formats (MARC vs JSON vs BIBFRAME) affect performance; whether structuring prompts to impose a causal sequence—first text extraction, then metadata creation, then enrichment—improves results; and how LLM-based, generative text extraction compares with conventional trained AI approaches such as OCR/HTR.

## LIGHTNING TALKS

**THURSDAY, DECEMBER 4TH 2025**

Introducing the AI for Cultural Heritage Hub (ArCH)
_Authors: Amelie Roper & Suzanne Paul (Cambridge University Library, United Kingdom)_

Session details

Track: LT01 – Lightning talks

Time: Thursday, 04/Dec/2025, 4:00pm–5:00pm

Session Chair: Neil Fitzgerald

This lightning talk introduces the AI for Cultural Heritage Hub (ArCH), a 14-month proof-of-concept project (Feb 2025–Mar 2026) led by Cambridge University Library and partners across the University. Cambridge holds over 15 million items in museums, libraries and gardens, comprising some of the UK’s most significant Designated Collections. Yet many of these materials remain hard to access because of analogue formats, handwritten documentation, fragmented and dispersed objects, multilingual sources, and complex physical surfaces. At the same time, much collections data is “sensitive” (due to copyright, data protection, licensing, subject matter, materiality or provenance), limiting the use of mainstream AI tools. ArCH responds by building a secure workspace where non-technical cultural heritage practitioners and academic researchers can apply AI methods to collections data while retaining institutional control.

The project combines technical infrastructure with practice-based experimentation around three core challenges: (1) unlocking inaccessible collections, (2) reconstructing fragmentary and dispersed cultural objects, and (3) integrating expert cultural knowledge into AI systems. Case studies span card catalogues (Cambridge University Library, Scott Polar Research Institute), accession registers (Museum of Zoology), specimen labels (University Herbarium), and complex manuscript objects such as the Book of the Dead Ramose and a 16th-century Mesoamerican pictographic lectionary. ArCH prototypes adaptive AI solutions and curates a toolkit of suitable methods. The talk also highlights the project’s interdisciplinary structure: a Workspace Team (platform, tools, documentation), an AI Experts Team (methods, models, data), and a Support Team (network building, budgeting, events, communications), with case-study sub-teams and an Advisory Board spanning fields from applied mathematics and AI to book history, archaeology, museum studies and heritage leadership. The presentation shows how this cross-domain collaboration is shaping the hub’s design, governance and methodology, and outlines potential next steps beyond the initial proof-of-concept phase.

**Challenges of Building a RAG System for Library Reference**
_Author: Alberto Martinez (El Colegio de México, Mexico)_

Session details

Track: LT01 – Lightning talks

Time: Thursday, 04/Dec/2025, 4:00pm–5:00pm

Session Chair: Neil Fitzgerald

This lightning talk examines the design tensions that arise when applying Retrieval Augmented Generation (RAG) to library reference work, drawing on the development of the Legislación Mexicana chatbot at the Biblioteca Daniel Cosío Villegas (El Colegio de México). The chatbot is built to help users explore a corpus of historical Mexican legal texts from the 1680s to the 1920s. However, as the project evolved, the team confronted a fundamental clash: RAG systems are typically optimised to provide direct answers, whereas traditional reference librarianship aims to guide users toward relevant, authoritative materials so they can construct their own responses.

The talk first outlines why a RAG architecture was chosen and the practical challenges that followed: managing hallucinations and oversimplification, ensuring transparency about sources, and preserving the exploratory, open-ended nature of research rather than replacing it with tidy summaries. Martinez then discusses strategies to realign the system with library values, such as emphasising document retrieval and linking over pure synthesis, and using interface prompts and disclaimers to clarify capabilities and limits. The conclusion reflects more broadly on what “success” should mean for RAG in libraries—quick answers versus richer navigation of complex collections, automation versus support for human interaction—and argues that responsible deployment depends on aligning AI tools with the core values and goals of library reference practice, not just their technical potential.

**Libraries as Research Engines: AI Agents for Discovery through Language, Inference, and Network Structure**
Authors: James Lee & Xuemao Wang (Northwestern University, United States of America)

Session details

Track: LT01 – Lightning talks

Time: Thursday, 04/Dec/2025, 4:00pm–5:00pm

Session Chair: Neil Fitzgerald

This lightning talk sets out a vision of the academic research library as an “AI research engine” that not only stores knowledge but actively shapes how it is discovered and interpreted. At Northwestern University, this vision grows from the earlier Model of Models (MoM) framework—funded by the Andrew W. Mellon Foundation—which used ensemble topic modeling to uncover bridging concepts across disciplines and showed libraries could act as semantic brokers between law, medicine, literature, social media and more. Building on this foundation, the team now develops AI research-assistant agents that orchestrate multimodal reasoning over curated, temporally deep, interdisciplinary collections. These agents integrate transformer-based language models (for multilingual semantics and historical discourse tracking), statistical modeling (e.g. Granger causality, partial correlation networks to capture directional influence between discourses), and network science (e.g. betweenness centrality, modularity, Gini inequality to map semantic brokerage and epistemic connectivity).

Two flagship case studies illustrate the approach. Archives as Sensors treats large humanities archives (e.g. eight million JSTOR articles) as temporal instruments: by combining transformer-based topic modeling with Gaussian Graphical Models and Granger causality, the team shows that humanities discourse often anticipates scientific discourse by 15–25 years (for instance, literary metaphors of climate instability appearing decades before climate science formalises the same concerns). Semantic Brokerage in Topic Networks examines topic networks derived from LDA and transformer-based models across corpora such as Wikipedia, PubMed Central and global news. It reveals a universal power-law distribution in “semantic brokers”—high-betweenness concepts that bridge clusters (e.g. “vaccine trials,” “franchise”)—and shows that this epistemic backbone only becomes visible in sparse networks when weak ties are pruned.

Anchored in the Academic Innovation division at Northwestern University Libraries and developed with partners across engineering, journalism, and the humanities, this work argues that libraries, archives, museums and galleries can become core infrastructures for AI: curating ethically governed, provenance-rich collections that train and constrain AI systems, turning archives into predictive instruments and collections into maps of knowledge flows. The authors contend that GLAM institutions can offer what commercial AI platforms cannot—context, balance, interpretability, and an ethics of meaning over scale—and propose a blueprint for libraries to lead the next phase of AI as engines for discovery, connection and cross-disciplinary reasoning.

**Building Bridges, Not Black Boxes: Integrating Generative AI and Linked Open Data for Cultural Heritage Futures**
_Author: Shani Evenstein Sigalov (University of London, UK)_

Session details

Track: LT01 – Lightning talks

Time: Thursday, 04/Dec/2025, 4:00pm–5:00pm

Session Chair: Neil Fitzgerald

This lightning talk introduces AI-BRIDGES (AI-Driven Bridging of Resources and Integration of Data Governance in Cultural Heritage Systems), a new interdisciplinary initiative that tackles how Generative AI, Linked Open Data (LOD), and cultural heritage institutions (CHIs) can be connected in ways that are ethical, open, and grounded in human judgment. While CHIs hold rich, structured, trustworthy metadata, it is rarely used to inform large language models, and GenAI tools are still poorly integrated into CHI workflows due to technical, skills, and ethical barriers. Funded by a Marie Skłodowska-Curie Postdoctoral Fellowship and hosted at the University of London’s Digital Humanities Research Hub, the project positions cultural heritage data not as passive training fuel for AI, but as a co-constructed knowledge commons that can shape more responsible AI futures.

AI-BRIDGES is organised around three metaphorical “bridges.” The first connects CHIs ↔ LOD, designing low-code/no-code tools to help especially smaller, non-technical institutions clean, normalise, and publish their metadata to LOD platforms like Wikidata, democratising participation and improving global discoverability. The second connects LOD ↔ GenAI, using retrieval-augmented generation (RAG) so LLMs can “call out” to structured LOD datasets, reducing hallucinations, restoring provenance, and supporting more inclusive, source-aware AI in cultural heritage contexts. The third connects Users ↔ LOD, exploring participatory data curation—especially with students and early-career researchers—as a way to build critical digital literacies and treat users as co-creators who critique and improve the data that underpins AI systems.

Rather than showcasing finished products, the talk opens up the “thinking work” of an early-stage project: responsibilities of CHIs when their data powers external AI systems; how to involve institutions without strong technical capacity in co-design; what new literacies both users and institutions need to navigate AI transformations; and how to sustain open, non-centralised knowledge ecosystems in a landscape dominated by commercial platforms. Attendees will gain a conceptual framework for the GenAI–LOD–CHI nexus, a practical sense of what AI-BRIDGES is building (e.g. GLAM→Wikidata/Wikibase pipelines using GenAI, RAG experiments with Wikidata, participatory data curation workshops), and an explicit invitation to collaborate, critique, and help shape the project. Framed within the “Fantastic Futures We Need” theme, the talk argues for AI futures that are co-created—open, inclusive, and governed by the communities who care for cultural memory, rather than by opaque black-box platforms alone.

