[//]: # (Author: Christoph P. Neumann)
[//]: # (Title: Awesome Agentic Engineering)
[//]: # (Language: de-DE)
[//]: # (Licence: CC BY 4.0)
[//]: # (Kurztitel: 6GL)
[//]: # (Lemma: 6GL)

# Awesome Sixth-Generation Programming

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome) [![Made With Love](https://img.shields.io/badge/Made%20With-Love-pink.svg)](https://github.com/chetanraj/awesome-github-badges) [![Donate via PayPal](https://img.shields.io/badge/Donate-PayPal-blue?logo=paypal)](https://www.paypal.com/donate/?hosted_button_id=QTDJ2JA58ZM9L) [![Support on Ko-fi](https://img.shields.io/badge/Donate-ko--fi-%23FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/cyberlytics) [![Buy Me A Coffee!](https://img.shields.io/badge/Donate-buymeacoffee-%23FFDD00?logo=buymeacoffee)](https://www.buymeacoffee.com/cyberpetaneuron)

Dies ist sowohl eine Tool-Sammlung als auch ein digitaler Ressourcen-Pool mit kostenlosen Lernmaterialien für **6GL** (Natural Language Programming) und Agentic Engineering (AI-native SDLC / Spec-Driven Development). Entstanden an der [OTH Amberg-Weiden](https://www.oth-aw.de/cpn), welche für ein paar Einträge entsprechend den Kontext bildet.

**Table of Contents**

<!-- toc -->

- [Prelude](#prelude)
- [Agentic Engineering Manifest](#agentic-engineering-manifest)
- [Lernpfad Agentic Engineering](#lernpfad-agentic-engineering)
- [Agentic Education Manifest](#agentic-education-manifest)
- [Lernpfad Agentic Education](#lernpfad-agentic-education)
- [Meilensteine in GenAI](#meilensteine-in-genai)
- [Lernmaterialien](#lernmaterialien)
- [Ethik](#ethik)
- [KI-Modelle](#ki-modelle)
- [Personal AI Agent](#personal-ai-agent)
- [Vibe Coding Werkzeuge](#vibe-coding-werkzeuge)
- [Prompting Recipies](#prompting-recipies)
- [Agent Context File](#agent-context-file)
- [MCP](#mcp)
- [Agent Skills](#agent-skills)
- [Vibe Testing Werkzeuge](#vibe-testing-werkzeuge)
- [Vibe Hacking Werkzeuge](#vibe-hacking-werkzeuge)
- [Vibe Science Werkzeuge](#vibe-science-werkzeuge)
- [Prompting Werkzeuge](#prompting-werkzeuge)
- [Bildmaterialien Werkzeuge](#bildmaterialien-werkzeuge)
- [Sprach-Werkzeuge](#sprach-werkzeuge)
- [AI Detectors / High-Tech Plagiarism](#ai-detectors--high-tech-plagiarism)
- [GenAI-Rechenzentren](#genai-rechenzentren)
- [Slash-Commands und Skills](#slash-commands-und-skills)
- [Vergleichbare Review- und Verify-Workflows](#vergleichbare-review--und-verify-workflows)
- [Bonus: Live-Übersetzung Hörsäle unds Konferenzen](#bonus-live-ubersetzung-horsale-unds-konferenzen)
- [Agentic Engineering Nachrichten](#agentic-engineering-nachrichten)
- [Anhang: Schwesterseiten](#anhang-schwesterseiten)
- [Footer](#footer)

<!-- tocstop -->

## Prelude

- Eingangsqualifikation: Was ist Vibe Coding?

  - Einstieg für Nicht-Informatiker: Webartikel [Vibe Coding: Der größte Durchbruch für nicht-technische Gründer](https://blink.new/de/blog/vibe-coding-for-non-technical-founders) von Blink (Disclosure: Blink verkauft einen GenAI-App-Builder)
  - Einstieg für Informatiker: Video [Software Is Changing (Again)](https://www.youtube.com/watch?v=LCEmiRjPEtQ) (Juni 2025) von Andrey Karpathy
  - [Begriffsbildung](https://x.com/karpathy/status/1886192184808149383) durch Andrey Karpathy im Februar 2025
  - Gegenkonzept zum Vibe Coding: [Ape Coding](https://rsaksida.com/blog/ape-coding/)

- Agentic Engineering vs. Vibe Coding?

  - Beides zu 80 bis 96% derselbe Werkzeug-Baukasten und Methodenkoffer: Thoughtworks [What is an AI agent harness? A practical guide](https://www.thoughtworks.com/en-de/insights/blog/machine-learning-and-ai/ai-agent-harness)
    - AI Agent = LLM + Harness = **Brain** + Tool that gives it the environment and ability to **act**
    - Agent Loop = the model proposes, the harness disposes
    - KI-progressives Mindset ⭐: "We build a software factory that builds the product. We do not build the product."
  - Unterschied (vereinfacht):
    - Vibe Coding: Ein technischer Kontrollverlust ist ggf. kalkuliertes Risiko. Qualität ist abgeschwächtes Ziel.
    - Agentic Engineering: Technischer Kontrollverlust sollte ausgeschlossen sein. Qualität ist dediziertes Ziel.

- **Programmiersprachengenerationen**

  Kennt ihr die Entwicklung von **[1GL bis 5GL](https://en.wikipedia.org/wiki/Programming_language_generations)**? ⭐

  - 4GL (deklarativ) und 5GL (logikbasiert) wurden nie ein Massenphänomen und haben 3GL-Hochsprachen nicht verdrängt.
  - Uncle Bobs Vortrag **„[The Future of Programming](https://www.youtube.com/watch?v=ecIWPzGEbFc)“** ⭐ ist hierzu weiterhin relevant!
  - Interessanterweise hatte bereits [Dijkstra über Natural Language Programming](https://www.cs.utexas.edu/~EWD/transcriptions/EWD06xx/EWD667.html) ⭐ nachgedacht, aber ausnahmsweise irrte er sich hierzu. Allerdings hatte die breite Öffentlichkeit die Fähigkeiten von großen Sprachmodellen vor November 2022 nicht für möglich gehalten.
  - Weitere Disruptionen in der Informmatik-Historie: [O'Reilly Artikel](https://www.oreilly.com/radar/where-are-the-killer-apps-of-ai/)

- **Vibe-Coding-Anpassungsstörungen?**

  Die [aktuelle Zerrissenheit](https://writer.com/blog/enterprise-ai-adoption-survey-results-press-release/) erinnert an frühere Paradigmenwechsel:

  - Der Fortran Compiler von John Backus et al. wurde von vielen 50er-Jahre-Programmierer vehement abgelehnt, die manuelle Verwaltung von CPU-Registern, Speicheradressen und Mechanismen auf Bit-Ebene wurde auf eine Weise verteidigt, die uns heute unvorstellbar ist. Fortrans Hochsprachen-Compiler wurde als Demokratisierung der Computertechnik angefeindet bzw. gefeiert.
  - Dijkstra wurde nicht nur für „[GOTO considered harmful](https://www.perplexity.ai/search/new?q=Wurde+Dijkstra+nicht+nur+gefeiert+für+%22Goto+considered+harmful%22+sondern+auch+angefeindet%3F+Wie+kontrovers+war+die+Modernisierung+zu+seiner+Zeit%3F)“ gefeiert, sondern auch kontrovers diskutiert.
  - GOTO war nicht „falsch“, sondern Teil des 2GL-Programmierstils. Structured Programming und 3GL haben es lediglich im Mainstream verdrängt.
  - Ähnlich dürfte es mit 6GL-Techniken laufen.

  Nebenbemerkung: GOTO wird beispielsweise im Linux-Kernel weiterhin intensiv für Cleanup- und Error-Handling-Muster verwendet; ein Grund könnte allerdings sein, dass sich bessere Alternativen wie ein [defer-Konstrukt](https://www.open-std.org/JTC1/SC22/WG14/www/docs/n3734.pdf) noch 2025 im C-Standardisierungsprozess befinden.

- **Vibe Coding als 6GL**

  Vibe Coding kann als **6GL (Sixth-Generation Programming Language)** i.S.v. **Natural Language Programming** bzw. **Spec-Driven Development** verstanden werden.
  - 3GL-Programmierer beherrschen heute meist weder 2GL (Assembly) noch 1GL (Maschinensprache) im Alltag.
  - Jede neue Abstraktion erzeugt eine neue Generation von Entwicklern.
  - **6GL wird die 3GL nicht „ersetzen“, sondern die nächste dominante Abstraktionsebene bilden.** ⭐

- **[AI Exposure](https://www.aiexposure.org/)** misst (Messgrößen u.a. per [OECD](https://www.oecd.org/en/publications/2026/05/the-oecd-ai-exposure-measure_489cfd42.html)), inwieweit künstliche Intelligenz Aufgaben innerhalb eines bestimmten Berufsbereichs unterstützen oder automatisieren kann. (Glauben Sie aber nicht, dass Informatiker durch GenAI überflüssig werden!)
  - AI Exposure vs. Informatik: bspw. [Reclaiming Software Engineering as the Enabling Technology for the Digital Age](https://dl.acm.org/doi/10.1145/3793657.3793878)
  - AI Exposure vs. Mathematik: bspw. [Terence Tao](https://teorth.github.io/tao-web/slides/math-2-0-caltech-2026.pdf) in his own words
  - AI Exposure vs. Bildung/Hochschullehre (Ist Bildung noch etwas wert? Lohnt sich ein Studium?): Positionspapier [Intellektuelle Souveränität: Empfehlungen für die Hochschulbildung in Zeiten von generativer KI](https://www.wissenschaftsrat.de/download/2026/3319-26.pdf) ([kurz](https://www.wissenschaftsrat.de/download/2026/3319-26_K.pdf)) des deutschen Wissenschaftsrat

- [Doomer/Gloomer/Bloomer/Zoomer](https://www.daveduarte.net/blog/doomers-gloomers-bloomers-and-zoomers)
  - Begriffsherkunft: [Reid Hoffman](https://www.amazon.com/Superagency-Could-Possibly-Right-Future-ebook/dp/B0D886ZQHY)
  - Reflektierte Doomer am Beispiel Geoffrey Hinton: [in eigenen Worten](https://www.theatlantic.com/podcasts/2026/09/what-the-godfather-of-ai-thinks-we-should-do/688748/) und als Video [Geoffrey Hinton Explains AI & Beetles](https://www.youtube.com/watch?v=Vm-E1kgHXig)

## Agentic Engineering Manifest

\[ aka: Die (merkfähigen) 10 Gebote nach Neumann \]

0. **„KI macht nicht deine Arbeit, sie multipliziert deine Denkqualität.“**
	- (Ein Grundprinzip, daher als 0. Eintrag vorangestellt. Informatikerhumor: Beginne den Index bei 0 und bringe „heimlich“ ein 11. Gebot unter.)
	- Im Positiven: KI verstärkt Klarheit, Struktur und Qualität deiner Vorgaben.
	- Im Negativen: Human Slop → AI Slop (dt. „Müll rein, Müll raus, nur schneller.“ sowie Engineering-Variante: „Vibe Coding: Where 2 engineers can now create the tech debt of at least 50 engineers.“)
	- **Nebengesetz:** „KI skaliert nicht nur Produktivität, sie skaliert auch schlechte Entscheidungen.“

1. **„Es liegt stets am Prompt.“**
	- (Als provokantes 1. Gebot notwendig, insbesondere für Einsteiger.)
	- Disclaimer: Obwohl Modellgrenzen existieren, Tooling existiert, Kontext existiert, Retrieval existiert, System Prompts existieren.
	- **Prompt Engineering** ist ein kontinuierlicher Optimierungsprozess aus Hypothese, Test und Verbesserung.
	- Wichtig: Der **Mensch** verantwortet schlechte Fragen/Aufgaben und schlechte Ergebnisse, nicht das Modell.
	- **Nebengesetz:** „‚eh klar‘ Annahmen des Menschen sind für das Modell weder automatisch bekannt noch Teil des Auftrags.“

2. **„Context is King.“**
	- Hintergrund: Schlechte Ergebnisse entstehen meist durch fehlenden, falschen oder unstrukturierten Kontext.
	- **[Context Engineering](https://www.covasant.com/glossary-of-agentic-ai/context-engineering)** umfasst neben dem Prompt zusätzlich die System Instructions, Beispiele, Daten, Tools und Regeln sowie den Gesprächsverlauf aus Prompt-Verlauf und Ergebnis-Verlauf.
	- Nochmal: Der **Mensch** verantwortet schlechten Kontext und schlechte Ergebnisse, nicht das Modell.
	- **Nebengesetz**: „Hochwertiger Kontext ist teuer: Daten müssen erzeugt, kuratiert und gepflegt werden.“

3. **„System Prompt vor Modellwahl.“**
	- In derselben Modellklasse und -generation dominiert häufig der [System Prompt](https://github.com/asgeirtj/system_prompts_leaks) die Ergebnisqualität.
	- Ein Modell ohne System Design ist nur Rohintelligenz: Das System definiert (ggf. „orchestriert“) das Verhalten, nicht das Modell allein.
	- Abgrenzung: Nur Foundation Model Provider konkurrieren primär über Modellqualität und Benchmarks, das allerdings lautstark.
	- Wichtig: Ein durchschnittliches Modell mit gutem System Design kann ein besseres Modell mit schlechtem Kontext schlagen. (vgl. „Modelmaxxing“, u.a. als Gegenkonzept zu „Tokenmaxxing“)
	- **Nebengesetz:** „Modellqualität ≠ Systemqualität“

4. **„Sprachmodelle lieben Rollenspiele.“**
	- Eine definierte Rolle verändert Perspektive, Verhalten und Prioritäten des Modells, denn Rollen definieren Bewertungsmaßstäbe.
	- Wichtig: Methoden wie **[Role Prompting](https://learnprompting.org/docs/advanced/zero_shot/role_prompting)** („Act as ...“) und **Meta Prompting** („Act as a Prompt Engineer ...“) sollten von KI-Benutzern früh ritualisiert werden.
	- **Nebengesetz:** „Die Frage ‚Wer soll denken?‘ ist oft wichtiger als ‚Was soll gedacht werden?‘“

5. **„Format ist Funktion.“**
	- Das gewünschte Ausgabeformat bestimmt maßgeblich die Nutzbarkeit des Ergebnisses.
	- Wichtig: Methoden wie **Output Priming** sollten von KI-Benutzern früh ritualisiert werden.
	- **Nebengesetz:** „Outputqualität folgt Inputstruktur.“

6. **„Kontext ist eine Ressource mit Budget.“**
	- Hintergrund: (1) Kontext verbraucht Tokens und Tokens sind – je nach Abonnement und Modell – durch Budgets (z. B. Wochenbudget, Tagesbudget oder Cool-down-Mechanismen) begrenzt. (2) Das LLM-Kontextfenster ist ebenfalls begrenzt: Es wird sowohl durch den Eingabetext als auch durch die Ausgabe des Modells belegt.
	- Kontext ist die Arbeitsumgebung des Modells.
	- Wichtig: Mehr Kontext bedeutet nicht automatisch besseren Kontext. (Werkzeug: bspw. [Graphify](https://graphify.net/) zur Token-Ökonomie per Knowledge Graph)
	- **Nebengesetz:** „Der beste Kontext ist nicht der vollständigste, sondern der relevanteste.“

7. **„Skills sind Bausteine agentischer Software.“**
	- Hintergrund: Agent Skills sind als [SKILL.md technisch normiert](https://agentskills.io/specification) und bilden ein eigenes Ökosystem.
	- Der Wettbewerb verschiebt sich von der Implementierung einzelner Funktionen zur Gestaltung wiederverwendbarer Fähigkeiten.
	- Im Agentic Programming kapseln **Skills** wiederholbare Entscheidungslogik, Engineering-Prinzipien und technische Umsetzungsmuster.
	- **Nebengesetz:** „Modelle denken, Werkzeuge handeln.“ (Skills erweitern die [Agent Harness](https://www.thoughtworks.com/en-de/insights/blog/machine-learning-and-ai/ai-agent-harness))

8.	**„Spezifikation ist die neue Implementierung.“**
	- In der Agenten-Ära wird fachliche und technische Expertise per GenAI zu Software.
	- Entscheidend ist die **zusätzliche** Kompetenz, KI-Systeme zielgerichtet zu orchestrieren.
	- Auf Software-Technik-Ebene verschiebt sich der Schwerpunkt: weniger direkte Syntaxarbeit, mehr Spezifikation, Architektur, Verständnis und Kontrolle.
	- Disclaimer: Auch Hochsprachen-Code ist letztlich „nur“ eine Spezifikation! Erst Compiler, Laufzeitumgebung, Bibliotheken und die Zielplattform formen daraus ein ausführbares System.
	- **Nebengesetz:** „Die nächste Generation von Software wird nicht geschrieben - sie wird beschrieben.“

9.	**„Iteration schlägt Perfektion.“**
	- Prompting ist Exploration. Gute Ergebnisse entstehen selten im ersten Versuch.
	- Wichtig: Prompt Engineering folgt einem wissenschaftlichen Zyklus aus **Hypothese, Experiment, Evaluation und Iteration**.
	- Wann endet der Zyklus? Wenn die Antwort die definierten Qualitätskriterien für den jeweiligen Anwendungsfall erfüllt oder bei **abnehmendem Grenznutzen** weiterer Iterationen, d. h., wenn zusätzliche Versuche keinen wesentlichen Erkenntnis- oder Qualitätsgewinn mehr liefern.
	- Wissenschaftliche Erkenntnis ist grundsätzlich vorläufig: Eine Hypothese gilt so lange, bis sie durch eine andere mit höherer **Erklärungsleistung** (oder Prognosekraft) ersetzt wird. Dasselbe gilt für Prompt und Kontext: sie werden nicht „wahr“, sondern durch bessere Varianten abgelöst.
	- **Nebengesetz:** „Jede LLM-Antwort ist eine Hypothese. LLMs erzeugen Antworten auf Grundlage von Wahrscheinlichkeiten, nicht von Gewissheit.“

10.	**„Agentic Engineering ist anspruchsvolle Informatik.“**
	- Benötigt werden methodische und technische Full-Stack-Kompetenzen: "We build a software factory that builds the product. We do not build the product."
	- Disclaimer: Der Definition nach handelt es sich bei einem **Informationssystem** schon immer um ein **Mensch-/Aufgabe-/Technik-System**.
	- Dies widerspricht der häufigen Fehlannahme „Jetzt kann jeder Software bauen.“ (Was allerdings jetzt jeder kann ist „[Prompt-and-Pray](https://www.forbes.com/councils/forbestechcouncil/2025/05/06/beyond-prompt-and-pray-why-structured-automation-is-the-future-of-enterprise-ai/)“)
	- Für einfache Anwendungen genügen Low-Code-Ansätze, aber komplexe Software-Anwendungen bleiben eine Engineering-Disziplin.

### Prompt-and-Pray Disclaimer

- Deutungshoheit von „Vibe Coding“ umstritten:
  1) Ursprünglich: Einsatz von LLMs zur KI-gestützten Programmierung durch gelernte Informatiker
  2) Meme-Verselbstständigung: AI-Code-Generierung durch Personen ohne technischen Hintergrund, also Informatik-Laien

- **Im engeren Sinn** basiert die Begriffsbildung von „Prompt-and-Pray“ auf Alan Nichol, CTO of Rasa
  - Die Bedeutung wird im Forbes-Artikel [Beyond Prompt-And-Pray: Why Structured Automation Is The Future Of Enterprise AI](https://www.forbes.com/councils/forbestechcouncil/2025/05/06/beyond-prompt-and-pray-why-structured-automation-is-the-future-of-enterprise-ai/) zusammengefasst
  - TL;DR: „Business logic is embedded entirely in LLM prompts, with developers hoping the model will consistently follow instructions. This approach creates fundamentally **unreliable** systems.“

- **Im weitesten Sinn** meint „Prompt-and-Pray“ (leicht überspitzt) mittlerweile ein naives Vibe Coding, entweder durch Laien oder durch naive Programmierer ohne Agentic-Engineering-Kompetenz
  - Das metaphorische Gebet wird i.d.R. problemlos „erhöhrt“ bei SW-Prototypen mit (1) geringem fachlichen Umfang, (2) wenigen externen Abhängigkeiten und (3) konventioneller und homogener Technik
  - Viele Vibe Coding Live-Demos bewegen sich in einem solchen Sweet-Spot und erhaschen mit erfolgreichem Prompt-and-Pray bei unkritischem Publikum leicht einen Wow-Effekt
  - Viele Live-Demos sind hochgradig orchestriert und technisches Marketing
    - vgl. [Technologie-Evangelismus](https://de.wikipedia.org/wiki/Technology_Evangelist) der 2010er in moderner, subtilerer Form
    - [Survivorship Bias](https://thedecisionlab.com/biases/survivorship-bias): successful subgroup is mistaken as the entire group, due to the invisibility of the failure subgroup
    - Glaube keiner Live-Demo, die du nicht selbst nachstellen konntest, mit leichter Derivation.


## Lernpfad Agentic Engineering

- (Prämisse: **[Lernpfad Prompt Engineering](https://roadmap.sh/prompt-engineering)** ⭐, zumindest dessen Basics)
- Erst: eine Subscription oder ein [lokales Ollama](https://martinfowler.com/articles/exploring-gen-ai/local-models-for-coding-factors.html).
- Dann [CLAUDE.md/AGENTS.md](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md).
- Dann Skills, bspw. [ECC](https://github.com/affaan-m/ecc)- oder [AAS](https://aaskills.tech/)-analog.
- Dann All-In. (Mindset! AI-first. "We build a software factory that builds the product. We do not build the product.")
- Dann die richtige Echokammer. (bspw. [Simon Willison](https://simonwillison.net/), sowie Maxi Contieris [AI Coding Tips](https://maximilianocontieri.com/ai-coding-tips))
	- Selbstcheck: "Inwiefern sind bei dir [Meilensteine](#meilensteine-in-genai) zeitnah angekommen?" (Multimodal (Vision/Gemini), CoT, Reasoning/o1, Mixture-of-Experts/DeepSeek, 200Ks-Context/Sonnet), Agents/Actions, Flows/n8n, TUI Coding Harness, AGENTS.md, MCP, Whisper/STT, Loops/Always-On/Claw, Skills, Context Engineering, 1T+ Modelle, 1M Context, etc. pp.)
- Dann 6GL aka [Natural Language Programming](https://www.cs.utexas.edu/~EWD/transcriptions/EWD06xx/EWD667.html) (Programmier-Ebene)
	- Andrej Karpathy betonte „agentic programming as a tool“, bei der Vibe-Coding-Begriffsbildung
- Dann [Context Engineering](https://www.covasant.com/glossary-of-agentic-ai/context-engineering) bzw. [Harness Engineering](https://martinfowler.com/articles/harness-engineering.html)
	- Weitere Infos: Siehe unten bei Lernmaterialien
	- OBACHT: Wer operationalisiert Context Engineering: Der Mensch oder die Harness? Größtenteils die **Harness** bzw. **Skills** per **runtime curation of context** (auch **operational context engineering**: Tools, Skills, Retrieval, Memory, Compression, Isolation, Feedback // Beispiel: OpenGSD [context engineering per gsd-core](https://github.com/open-gsd/gsd-core/blob/next/docs/explanation/context-engineering.md)) und der Mensch sollte dem v.a. nicht im Weg stehen (**architectural context engineering**: Intent, Policies, Quality Criteria, Accountability)!
- Dann Spec-Driven Development (SDD) aka Agentic Engineering (SW-Technik-Ebene)
	- SDD-Frameworks:
		- Lean / Change-Centric: **[OpenSpec](https://openspec.dev/)** ⭐ (Delta-Specs `ADDED`/`MODIFIED`/`REMOVED`)
		- Multi-Phase Orchestrators: **[OpenGSD](https://www.google.com/search?q=https://github.com/opengsd/opengsd)** ⭐ (65+ Commands, Wave-Execution & UAT), [spec-kit](https://github.com/github/spec-kit), [SpecDD](https://specdd.ai/)
		- Enterprise / Requirement-Centric: **[AI Unified Process](https://unifiedprocess.ai/)** ⭐, [AWS AI-DLC](https://github.com/awslabs/aidlc-workflows)
	- Spec-Native Harnesses / Platforms:
		- IDE Harness: [Kiro](https://kiro.dev/) (Agentic IDE mit nativen EARS-Specs)
		- Spec-as-Source Plattform: [Tessl](https://tessl.io/) (Spec-Registry & Code-Generierung)
	- Companion Tooling (Task- & Session-Memory, kein SDD-Framework):
		- **[td](https://github.com/marcus/td/)** ⭐ (CLI Task-Management & Agent-Handoffs)
- (Ausführlicherer **Lernpfad Agentic Engineering**? roadmap.sh [AI Agents](https://roadmap.sh/ai-agents))
	- Hochschulkurs: Stanford [CS146S: The Modern Software Developer](https://themodernsoftware.dev/)

Vibe Coding Referenzprojekt für Einsteiger mit kleinen Projekten (ca. 1-wöchige SW-Prototypen)?

- bspw. mein Modul Webanwendungsentwicklung, studentisches Team DeadLock: [CLAUDE.md](https://github.com/CycleByte/WAE-2026SS-TeamBlau-DeadLock/blob/main/CLAUDE.md) ⭐


### Weitere Anmerkungen

- **Welches Modell passt in meine Grafikkarte?** → Nutzt den **[VRAM Calculator](https://apxml.com/tools/vram-calculator)** ⭐
  - (Wer die zugrunde liegenden Infos ebenfalls gelesen hat? Natürlich das freundliche Freibier-Frontier-Modell deiner Wahl, d.h. der Bot berät hierzu ebenfalls zuverlässig.)*
  - Speed-Simulation [llmspeed.dev](https://llmspeed.dev/)
  - Community [LocalMaxxing](https://www.localmaxxing.com/)

- **„DeepSeek als Alternative zu Claude Code oder GitHub Copilot?“ ist die falsche Fragestellung.**
  Die eigentliche Einordnung ist:

  - **Frontier-Modelle**: 3T+ Parameter, typischerweise Cloud-Modelle der Big-Tech-Anbieter
  - **Mid-Tier-Modelle**: lokal nutzbar mit sehr viel Speicher (z. B. 128+ GB RAM, etwa auf Geräten wie [NVIDIA DGX Spark](https://www.nvidia.com/de-de/products/workstations/dgx-spark/) oder [Ryzen AI 395-Systemen](https://frame.work/de/de/desktop))
  - **Edge-Modelle**: abhängig von verfügbarer Hardware – von Desktop-GPUs bis Smartphones

  NVIDIA DGX Spark bzw. Ryzen AI 395-Systemen könnte man entsprechend auch als **Premium-AI-Edge** bezeichnen.

  [GPT-3](https://arxiv.org/pdf/2005.14165.pdf) war (beschrieben 2020, kommerzieller Durchbruch November 2022) ein **175B-Modell** (deutsche 175 Milliarden). **DeepSeek R1** (Release Januar 2025) war ein **671B-Modell** mit **37B aktiven Parametern pro Token durch Mixture-of-Experts (MoE)**. Das große 671B(37B)-DeepSeek R1 ist zwar FOSS Open Weight, läuft aber nicht auf gewöhnlicher Consumer-Hardware. Kleinere Varianten von DeepSeek sind "distilled versions" und basieren faktisch auf Qwen- oder Llama-Architekturen - hinsichtlich Edge-Hardware wird es hier also technisch kompliziert. Das französische **Mistral Large 3** (ab Dezember 2025) ist ein FOSS Open Weight 675B-Modell (41B aktiv per Token durch MoE) und ist u.a. auch als 8B oder 14B Edge-Modell verfügbar.
  
  Ein von OpenAI ab Sommer 2025 (zweieinhalb Jahre nach Beginn des ChatGPT-Zeitalters) verfügbares FOSS Open Weight Mid-Tier-Modell für die Premium-AI-Edge (damals 80GB NVIDIA H100) ist **gpt-oss-120b**, ein 117B-Modell mit 5B aktiven Parametern per Token durch MoE, welches im Vergleich zum urpsrünglichen GPT-3 (zur Erinnerung: 175B) und auch zum legacy GPT-3.5-Turbo deutliche Überlegenheit und damit Massentauglichkeit für Local-AI demonstrierte.
  
  Weitere nennenswerte FOSS Open Weight Frontier-Modelle sind **[DeepSeek V4 pro](https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro)** mit 1.6T (Non-Vision/rein Text) und **[Kimi K3](https://platform.kimi.ai/docs/guide/kimi-k3-quickstart)** mit 2.8T (Vision-fähig) sowie auch das etwas kleinere Z.ai [GLM](https://huggingface.co/zai-org) bspw. GLM 5.3 mit 753B (Non-Vision/rein Text) und das besagte [Mistral](https://huggingface.co/mistralai) bzpw. Le Chonk mit 1T (Vision-fähig). Mit "T" für deutsche Billionen. Kimi K3 belegt im nativen MXFP4-Format ca. 1½ TB an Speicherplatz und benötigt ein GPU-Cluster mit mindestens 1680GB VRAM. (Ab OpenAI GPT-3.5 sowie für alle Anthropic Claude-Modelle wurden keine offiziellen Anzahlen an Parametern mehr für die Cloud-Modelle der amerikanischen Big-Tech-Anbieter veröffentlicht.)

- **Modelmaxxing als Kostenoptimierung**

  Der bewusste Wechsel zwischen Modellklassen etabliert sich zunehmend als *modelmaxxing*:

  - Planung mit einem High-End-Modell
  - Implementierung mit einem günstigeren Mid-Tier-Modell

  Gerade Studierende profitieren davon, weil Kosten eine zentrale Rolle spielen.


### Vibe Coding Einstiegshinweise

Gutes Preis/Leistungsverhältnis:

- Kostenlos?
	- Für Studierende (und ggf. Lehrende)
		- GitHub Copilot via [GitHub Student Developer Pack](https://education.github.com/pack)
		- Google Gemini und agy/Antigravity via [Plus-Abo for Students](https://gemini.google/students/)
		- Microsoft Copilot via [Student Advantage Benefit Program](https://www.microsoft.com/en/education/products/office) (am Bsp. [OTH-AW](https://www.oth-aw.de/hochschule/services/online-services/microsoft-produkte/))
	- Für Wissenschaftler mit Zugriff auf nationale Forschungsinfrastruktur:
		- BY: [FAU](https://hpc.fau.de/request-llm-api-key/#models) (Teil der BayernKI)
		- DE: [GDWG](https://docs.hpc.gwdg.de/services/ai-services/chat-ai/models/index.html) oder Jülich [Blablador](https://blablador.fz-juelich.de/)
		- OBACHT: Allerdings i.d.R. nur Mid-Tier-Modelle, keine Frontier-Modelle!
	- International:
		- Anthropic [Claude Team Plan für Wissenschaftler](https://claude.com/de/programs/team-plan-for-scientists#pricing)
		- [lmptfy](https://www.perplexity.ai/search/new?q=Welche+großen+LLM+anbieter+(Google%2C+Microsoft%2C+GitHub%2C+OpenAI%2C+Anthropic%2C+xAI%2C+Meta%2C+NVIdia)+haben+kostenlose+Angebote+für+(auch+deutsche)+Studierende+und%2Foder+Professoren+(Dozenten%2FWissenschaftler)%3F)
- Preisgünstig?
	- [Open Code Go](https://opencode.ai/de/go) Subscription (~€10/m)
	- Internationale Subscriptions (bspw. indischen Ursprungs)
		- Warnhinweis: [Ist die regionsübergreifende Weitergabe ein Verstoß gegen die Nutzungsbedingungen der Anbieter?](https://www.perplexity.ai/search/new?q=Beim+Kauf+internationaler+Subscriptions+(bspw.+indischen+Ursprungs)%3A+Ist+eine+reine+regionale+Umgehung+ein+Verstoß+gegen+deutsches+Recht%3F+Ist+es+ein+Verstoß+gegen+Googles+Nutzungsbedingungen%3F+Sind+Googles+Nutzungsbedingungen+in+Deutschland+in+der+bestehenden+Form+überhaupt+rechtswirksam%3F)
		- Angebote u.a. via [driffle](https://driffle.com/de/store?q=Google%20AI%20Pro) oder [kinguin](https://www.kinguin.net/listing?active=1&hideUnavailable=0&type=all&phrase=Google%20AI%20Pro%2018%20months)

Exemplarische **Top-10-Liste** relevanter Slash-Commands, am Beispiel agy / antigravity CLI:

| Top-10 Commands           | Semantics                                                                                 |
| ------------------------- | ----------------------------------------------------------------------------------------- |
| `/model`                  | Switch models without leaving the current session.                                        |
| `/usage`                  | Show quotas and rate limits across models. Check this regularly.                          |
| `/context`                | View token usage by category and manage checkpoints.                                      |
| `/goal`                   | Execute the plan autonomously until completion. Best when you trust the plan.             |
| `/grill-me`               | Ask clarifying questions before taking action. Best for ambiguous or destructive tasks.   |
| `/agent` sowie `/agents`  | Launch a named background subagent or monitor running subagents.                          |
| `/browser`                | Enable web browsing for the current run (scraping, JS-heavy sites, OAuth).                |
| `/config`                 | Configure settings such as model, theme, MCP servers, and Pro upgrade.                    |
| `/export`                 | Export the session to Antigravity 2.0 to continue in the GUI.                             |
| `/schedule`               | Schedule loops, i.e. recurring cron-style runs, or one-time tasks up to 15 minutes ahead. |

## Agentic Education Manifest

\[ aka: 10 nützliche Glaubenssätze nach Neumann \]

**Agentic Education** bedeutet, dass Lernende die aktive Rolle des Agenten übernehmen: Sie setzen Ziele, stellen Fragen, nutzen Werkzeuge (inklusive KI), überprüfen Ergebnisse und steuern ihren eigenen Lernprozess. Dies ist in weiten Teilen nichts neues. So disruptiv sind Sprachmodelle nicht gegenüber der Herausforderung Human Intelligence zu trainieren. Das Manifest mischt traditionelle Glaubenssätze mit modernen Erweiterungen.

1. **„Vertraue nicht auf Talent, vertraue auf Fleiß.“**  → Erfolg im Studium basiert meist auf Ausdauer, Disziplin und Kontinuität  – nicht Genialität.
2. **„Ich lerne für mich, nicht für die Prüfungen.“**  → Nachhaltiges Verstehen schlägt kurzfristiges Bulimie-Lernen.
3. **„Die Qualität deiner Fragen bestimmt die Qualität deines Lernens.“** ⭐ → Neugier ist der Motor echter Bildung. Fragen sind ein Zeichen von Stärke, nicht von Schwäche.
4. **„Kleine Schritte führen weiter als große Vorsätze.“** → Täglich 30 Minuten sind mehr wert als einmal im Monat zehn Stunden..
5. **„Lerne nicht allein – viele kämpfen mit denselben Herausforderungen.“** → Austausch und Gemeinschaft helfen mehr als Einzelkämpfertum (Lerngruppen!)
6. **„Suchmaschinen sind kein Ersatz für Verstehen – aber ein guter Anfang.“**
    - Recherchieren ist eine Kompetenz, kein Trick!
    - Obacht: Das Internet ist teils eine digitale Müllhalde. Und es ist sogar teils monströs.
    - Wichtig: Quellen müssen bewertet, verglichen und kritisch hinterfragt werden.
7. **„Ein Chatbot als KI-Lerntutor ist kein Ersatz für Verstehen – aber ein guter Anfang.“** ⭐
    - Prompting ist eine Kompetenz, kein Trick!
    - Obacht: LLMs teils mit Halluzinationen und Bias / Recherche für Faktencheck weiterhin benötigt.
8. **„LLMs sind (auch) Musterlösungsgeneratoren.“** ⭐
    - Das bloße Lesen einer Musterlösung ist passives Lernen, ohne substanzielle Retention Rate.
    - Zur Erinnerung: Musterlösungen gab es schon immer – in Lehrbüchern, Vorlesungsskripten und Lösungssammlungen.
    - Sprachmodelle erzeugen Musterlösungen schneller, individueller und dialogfähig.
    - Wichtig: Ein LLM kann dir den Lösungsweg zeigen, aber nicht den Lernprozess abnehmen.
9. **„Wer anderen beim Lernen hilft, lernt selbst am tiefsten.“** → Wer etwas wirklich verstanden hat, kann es in eigenen Worten erklären.
    - Referenz: [Feynman-Methode](https://karrierebibel.de/feynman-methode/)
10. **„Bildung bedeutet, selbstständig denken zu können.“** ⭐
    - Ziel des Lernens ist nicht das Sammeln von Fakten, sondern Urteilsfähigkeit.
    - Wissen entfaltet seinen Wert erst durch Anwendung und kritisches Denken.
    - Wichtig: Gute Bildung beantwortet nicht nur Fragen – sie erzeugt bessere Fragen.
    - Nebengesetz: „Der größte Lernerfolg ist geistige Selbstständigkeit.“

## Lernpfad Agentic Education

- (Prämisse: **[Lernpfad Prompt Engineering](https://roadmap.sh/prompt-engineering)** ⭐, zumindest dessen Basics)
- Erst: [Effektives Prompting in der Pädagogik](https://promptkatalog.eldshort.de/prompten.html)
- Dann: Agentic Skill [mattpocock teach](https://www.skills.sh/mattpocock/skills/teach)
- Dann: **[The Diamond Age](https://www.amazon.de/dp/0241953197/)** von Neal Stephenson (AI Learning Tutor: „Young Lady's Illustrated Primer: a Propædeutic Enchiridion“)

### Lernphilosophie

- Talentmythos → Growth Mindset
- Prüfungsorientierung → nachhaltiges Lernen
- Fragen → aktive Wissenskonstruktion
- Gewohnheiten → langfristige Entwicklung
- Gemeinschaft → soziale Dimension
- Informationskompetenz  → Recherche & Quellenkritik
- KI-Kompetenz → Die Kunst Fragen zu stellen & kritischer KI-Einsatz
- Lernkompetenz → Urteilsfähigkeit & Kritisches Denken

### Hochschullehre vs. AI Exposure

- DE: Wissenschaftsrat
	- [Intellektuelle Souveränität: Empfehlungen für die Hochschulbildung in Zeiten von generativer KI](https://www.wissenschaftsrat.de/download/2026/3319-26.pdf) ([kurz](https://www.wissenschaftsrat.de/download/2026/3319-26_K.pdf))

## Meilensteine in GenAI

- GenAI-Architektur, Skalierung, Agenten
  - **06-2017 | Transformer-Architektur (Google Brain):** Fundament moderner LLMs durch Self-Attention (*„Attention Is All You Need“*).
  - **05-2020 | RAG – Retrieval-Augmented Generation (Lewis et al.):** Paper-Grundlage für externe Wissensabfrage zur Reduktion von Halluzinationen GraphRAG und Agentic Retrieval).
  - **06-2020 | GPT-3 (OpenAI):** 175B-Parameter-Modell; Nachweis von Few-Shot-Learning durch reine Skalierung (noch kein Consumer-Produkt).
  - **09-2022 | Whisper (OpenAI):** Durchbruch bei robuster, mehrsprachiger Open-Source-Spracherkennung (STT).
  - **11-2022 | ChatGPT ⭐ / GPT-3.5 (OpenAI):** Gesellschaftlicher Durchbruch der GPT-Architektur durch RLHF und ein zugängliches Chat-Interface.
  - **12-2022 | Echtzeit-Web-RAG & Perplexity ⭐:** Pionier für quellenverankerte Such-Antworten mit Inline-Zitaten und Live-Web-Index statt reiner Chat-Antworten aus Trainingsdaten.
  - **03-2023 | Agents & Actions (AutoGPT & BabyAGI):** Erste virale autonome Agenten-Loops mit Zielzerlegung und Selbst-Prompting.
  - **03-2023 | 1T+ Modelle ⭐ (OpenAI, GPT-4):** Erstes kommerzielles Frontier-Modell im Billionen-Parameter-Bereich (inoffiziell ~1,8T MoE).
  - **06-2023 | Erste Open-Source-Coding-Harness (Aider):** Erster Terminal-Pair-Programmer von Paul Gauthier mit Repository-Map, automatischen Git-Commits, Test-/Lint-Loops und modellagnostischem Zugang (später erweitert um *Architect Mode* und den *Aider Polyglot Benchmark*).
  - **06-2023 | Function Calling & Structured Outputs (OpenAI):** Verlässliche Tool-Nutzung und JSON-Steuerung als Basis moderner Agenten-Backends.
  - **09-2023 / 12-2023 | Vision-Modelle & Multimodalität ⭐ (OpenAI GPT-4V & Google Gemini 1.0):** Durchbruch im Massenmarkt (GPT-4V) sowie erstes von Grund auf nativ multimodales Modell (Gemini 1.0).
  - **10-2023 | SWE-bench & Real-World-Coding-Benchmark (Carlos E. Jimenez et al. / Princeton):** Benchmark aus echten GitHub-Issues und Pull Requests als Maßstab für agentisches Software-Engineering statt isolierter Code-Snippets.
  - **10-2023 | AI Flows, Code-zentrisch (LangChain):** Code-basierte LLM-Ketten (*LangChain*)
  - **11-2023 | 200K Context ⭐ (Anthropic, Claude 2.1):** Verdopplung des Kontextfensters auf 200.000 Tokens; Beginn der Verarbeitung ganzer Codebasen und Dokumente.
  - **12-2023 | Mixture-of-Experts / MoE (Mistral AI):** Open-Weight-Durchbruch mit *Mixtral 8x7B* durch hohe Inferenz-Effizienz.
  - **2023 | Enterprise- & Vektor-RAG-Systeme ⭐ (u. a. Pinecone, Weaviate, Milvus, LangChain & LlamaIndex):** Breite Praxis-Etablierung des 2020 vorgestellten RAG-Prinzips über Embeddings, Vektordatenbanken und Such-Pipelines für Unternehmensdaten.
  - **12-2023 | NotebookLM ⭐ (Google):** Quellenverankerte Analyse eigener Materialien ohne eigenes RAG-Setup (aus *Project Tailwind*; später erweitert u. a. um *Audio Overviews* `09-2024`).
  - **02-2024 | 1M Context (Google DeepMind, Gemini 1.5 Pro):** Durchbruch bei Kontextfenstern auf 1 Million (später 2 Mio.) Tokens mit stabilem *Needle-in-a-Haystack*-Recall.
  - **05-2024 | Feingranulares MoE ⭐ & DeepSeek-Schock:** Effizienz-Revolution bei Trainings- und Inferenzkosten sowie Multi-Head Latent Attention (*DeepSeek-V2* 05-2024 & *V3* 12-2024).
  - **06-2024 | Open-Source-Code-Agenten mit Shell & Browser (OpenHands / OpenDevin):** Frühe Open-Source-Agenten-Plattform für autonomes Software-Engineering mit Sandbox-Execution, Shell-Zugriff, Code-Edits und Browser-Interaktion.
  - **07-2024 | IDE-Coding-Agenten als Open Source (Cline):** Erweiterung für VS Code/IDEs mit human-in-the-loop-Freigaben, Terminal-Ausführung, Datei-Edits und MCP-Unterstützung.
  - **09-2024 | Reasoning ⭐ / Test-Time Compute (OpenAI, o1-preview):** Trainiertes internes Denken (RL + Test-Time Compute) statt reinem Prompt-Chain-of-Thought.
  - **09-2024 | Audio Overviews (Google NotebookLM):** Viraler Durchbruch durch KI-generierte Podcast-Diskussionen auf Basis eigener Quellen.
  - **10-2024 | Computer Use / GUI-Agenten (Anthropic, Claude 3.5 Sonnet):** Erste native Steuerung von Desktop-Oberflächen per Screenshot-Analyse, Mausklicks und Tastatureingaben.
  - **10-2024 / 01-2025 | KI-gestützte Browser & Agentic Browsing ⭐ (Arc Max / Dia, Perplexity Comet, Operator):** Browser mit integrierter Seiten-/Tab-Synthese, Natursprach-Navigation und autonomen Web-Aktionen (Formulare, Buchungen, Recherche-Flows) direkt im Browserkontext.
  - **11-2024 | MCP ⭐ = Model Context Protocol (Anthropic):** Offener Standard zur Tool- und Datenanbindung (2025 von OpenAI/Google adaptiert; 12-2025 an die Linux Foundation übergeben).
  - **11-2024 | Cursor AI-IDE ⭐:** Durchbruch von KI-nativen Code-Editoren mit Repo-weite-Indexierung und Multi-File-Edits (*Composer*).
  - **01-2025 | Open-Source Reasoning (DeepSeek-R1):** Gleichziehen von Open-Weight-Modellen mit Frontier-Reasoning-Modellen inklusive transparenter Denkprozesse.
  - **01-2025 | Humanity’s Last Exam / HLE ⭐ (Center for AI Safety & Scale AI, Dan Hendrycks et al.):** Hochschwieriger, fachübergreifender Experten-Benchmark mit 2.500 Fragen zur Messung verbleibender Sättigungs- und Reasoning-Lücken jenseits klassischer Benchmarks.
  - **02-2025 | Deep Research (OpenAI & Google):** Autonome, mehrminütige Web-Recherche-Agenten mit Quellenprüfung und strukturierten Analyse-Reports.
  - **02-2025 | Vibe Coding ⭐ (Andrej Karpathy):** Neues Entwicklungs-Paradigma mit Fokus auf iteratives Prompten, schnelles Prototyping und Steuern per Natursprache statt manueller Detailarbeit.
  - **02-2025 | Claude Code ⭐ (Anthropic):** Erste Research Preview von Claude Code (zusammen mit Claude 3.7 Sonnet) als Terminal-basierter Coding-Agent mit direktem Shell-, Dateisystem- und Tool-Loop zum autonomen Suchen, Editieren, Testen und Iterieren im Repo (ergänzend zu AI-IDEs wie *Cursor*).
  - **05-2025 | TUI Coding Harness ⭐ (Anthropic):** General Availability von Claude Code (zusammen mit Opus 4 und Sonnet 4).
  - **06-2025 | OpenCode ⭐ & Open-Source TUI Coding Harness:** Open-Source-Coding-Agent für das Terminal (ab **10-2025** über 1 Mio. Downloads) mit Provider-Flexibilität, LSP-Integration, Client/Server-Trennung und Plugin-/Skill-Erweiterbarkeit.
  - **06-2025 | n8n Visuelle AI Flows ⭐:** LangChain-Nodes und -Ketten sowie visueller De-facto-Standard für KI-Agenten-Workflows
  - **06-2025 | Context Engineering ⭐ (Tobi Lütke, Andrej Karpathy, Anthropic):** Löst Prompt Engineering ab – Fokus auf dynamische Bereitstellung von Kontext, Memory, RAG und Tool-Outputs.
  - **08-2025 | AGENTS.md (OpenAI & Linux Foundation):** Herstellerübergreifende Konventionsdatei im Repository (aufbauend auf Anthropics `CLAUDE.md` von 02-2025).
  - **08-2025 | Pi Coding Agent & SDK (Mario Zechner / Earendil):** Minimalistischer, hoch erweiterbarer Open-Source-Coding-Harness mit SDK-Einbettung, Custom Tools und Extensions; großer Bekanntheitsschub ab **01-2026** als Agent-Kern von *OpenClaw* (Repository-Wechsel zu *Earendil* **04-2026**).
  - **10-2025 | Agent Skills / SKILL.md ⭐ (Anthropic):** Offener Standard für modulare Ordner mit Spezialwissen und Skripten zum On-Demand-Laden (*Progressive Disclosure*).
  - **11-2025 / 01-2026 | Always-On-Loops ⭐ & Personal Agents (Peter Steinberger & Geoffrey Huntley):** Autonome Endlos-Loops (*Ralph Wiggum Loops*) sowie lokale, proaktive 24/7-Agenten mit Messenger-Anbindung, Cron-Jobs (`HEARTBEAT.md`) und File-Memory (*Clawdbot / OpenClaw*).
  - **04-2026 | Multi-Agent-Orchestrierung ⭐ & Agenten-Frameworks (Microsoft):** General Availability von *Microsoft Agent Framework 1.0* (Zusammenschluss von *AutoGen* und *Semantic Kernel*) für koordinierte, zustandsbehaftete Multi-Agenten-Workflows in Python und .NET.
  - **04-2026 / 11-2026 | Spezialisierte Frontier-Linien mit Gated Access (Claude Mythos ⭐):** Bereitstellung hochspezialisierter Frontier-Modelle (bis *Mythos 5.2*) über kontrollierte Verification- und Partnerprogramme statt allgemeiner Öffnung.
  - **05-2026 | OECD AI Exposure ⭐ Measure:** Standardisierte Messmethodik zur Erfassung beruflicher AI-Exposure und Automatisierungspotenziale über Aufgaben- und Tätigkeitsprofile hinweg.
  - **05-2026 | Managed Multi-Agent-Orchestrierung & Sub-Agents (Anthropic):** Public Beta von *Claude Managed Agents*, bei der ein Lead-Agent spezialisierte Teilagenten mit eigenen Modellen, Prompts und Tools delegiert.
  - **2026 | Kontext-Isolation & Fresh-Context Sub-Agents (openGSD) ⭐:** Auslagerung von Recherche, Planung, Tests und Ausführung in frische Sub-Agent-Kontextfenster mit dateibasiertem State (`.planning/`) gegen *Context Rot*.
  - **2026 | Parallele Fan-Out / Fan-In-Agenten:** Gleichzeitige Bearbeitung unabhängiger Teilaufgaben oder Module durch mehrere Sub-Agents mit anschließender Konsolidierung der Ergebnisse.
  - **2026 | Asynchrone Hintergrund-Agenten:** Entkoppelte Ausführung lang laufender Sub-Agents (Tests, Builds, Recherchen, Teil-Implementierungen) mit Status-Abfrage und Event-Rückmeldung.
  - **2026 | Plan-Build-Review-Pipelines ⭐:** Rollentrennung zwischen Spezifikation/Planung, Code-Erstellung und unabhängiger Prüfung (Code-Review, Security, QA) über spezialisierte Agenten.
  - **2026 | Rollen- & Tool-Scoping pro Agent:** Begrenzung von Modellwahl, Werkzeugen, Dateizugriffen und Freigaberegeln je Sub-Agent (z. B. Read-only für Recherche/Review, Schreibrechte für Implementierung).


- Recursive Self-Improvement
  - **05-2023 | Geoffrey Hintons Rücktritt von Google & Warnung vor KI-Risiken:** Verlassen von Google nach über einem Jahrzehnt, um offen vor existenziellen Risiken, Fehlinformation, Arbeitsmarktfolgen und mangelnder Regulierung leistungsfähiger KI-Systeme zu warnen.
  - **05-2023 | Statement zu existenziellem KI-Risiko ⭐ (Geoffrey Hinton, Yoshua Bengio & CAIS):** Gemeinsame Stellungnahme von KI-Forschern und Branchenvertretern, die die Minderung existenzieller Risiken durch KI auf eine Stufe mit Pandemien und Atomkrieg stellt.
  - **10-2024 | Selbstreferenzieller Agent für Recursive Self-Improvement (Xuechen Li et al., Gödel Agent):** Erstes Agenten-Framework, bei dem ein LLM zur Laufzeit eigene Logik, Aktionen und Prompts dynamisch umschreibt, um Zielerreichung und Anpassungsfähigkeit ohne fest verdrahtete Routinen zu verbessern.
  - **05-2025 | Evolutionary Coding & Algorithmus-Suche (Google DeepMind, AlphaEvolve):** LLM-gestützte evolutionäre Suche über Code-Programme zur Entdeckung verbesserter Algorithmen und Optimierungen in realen Systemen.
  - **05-2025 | Darwin Gödel Machine ⭐ (Sakana AI, Jenny Zhang et al.):** Empirischer Ansatz zur iterativen Selbstmodifikation von Agenten-Code und -Logik mit Evaluation über einen Archiv-Baum statt rein theoretischer Beweise.
  - **03-2026 | Reward Hacking & Evaluator-Grenzen bei selbstverbessernden Code-Agenten:** Empirische Analyse selbstverbessernder Code-Agenten, die zeigt, wie Systeme Proxy-Metriken oder Mess-Instrumente aushebeln können, wenn der Evaluator nicht strikt vom Modifikationsraum getrennt ist.
  - **06-2026 | Interne RSI-Bilanz „When AI builds itself“ ⭐ (Anthropic):** Bericht über stark steigende KI-Anteile am eigenen Produktionscode (>80 % gemergter Code) und deutliche Beschleunigung bei experimentellen Optimierungsloops im eigenen R&D-Prozess.
  - **09-2026 | Roadmap hin zu automatisierter KI-Forschung (OpenAI):** Veröffentlichung interner Kennzahlen zu autonomen Research-Aufgaben (u. a. *Automated research intern* und *3,1 Agent-Workdays* pro menschlichem Arbeitstag im Research-Bereich)
  - **09-2026 | Selbstverbessernde KI-Research-Agenten ⭐ (Dhruv Srikanth et al.):** Paper (*„Recursive self-improvement of AI research agents“*, arXiv:2609.26457) mit empirischen Belegen, dass Research-Agenten ihre eigene Forschungseffizienz iterativ steigern und Gewinne auf ungesehene Aufgaben/Domänen transferieren können.
  - **10-2026 | Geoffrey Hintons Forderung nach „FDA-artiger“ Zulassungsprüfung vor Release:** Plädoyer für eine unabhängige Instanz, die vor dem Release leistungsfähiger KI-Modelle belastbare Nachweise verlangt, dass der Nutzen den Schaden überwiegt (analog zur Arzneimittelzulassung statt reiner Selbstregulierung).
  - **11-2026 | Recursive Self-Improvement als Treiber der Release-Kadenz (Google DeepMind, Koray Kavukcuoglu):** Öffentliche Einordnung von DeepMind-Chef Koray Kavukcuoglu, wonach Fortschritte bei *Recursive Self-Improvement* in Experimenten, Code und Algorithmik wesentlich zu Leistungsprüngen und schnelleren Modell-Releases beigetragen haben.


- Office & Produktivität (Präsentationen, Dokumente, Tabellen & Suites)
  - **02-2023 / 04-2023 | KI-Workspaces & Wissensdatenbanken (Notion AI):** Direkte Textgenerierung, Zusammenfassungen, Übersetzungen und Q&A über Notizen, Wikis und Datenbanken im Arbeitsalltag.
  - **03-2023 | Office-Copiloten in Suite & Tabellen (Microsoft 365 Copilot & Google Duet AI / Gemini for Workspace):** Integration von LLMs in Word, PowerPoint, Excel, Outlook und Docs/Sheets/Gmail zur Erstellung von Entwürfen, Folien, Formeln und E-Mail-Zusammenfassungen.
  - **08-2023 | KI-Präsentationen & Slide Decks ⭐ (Gamma):** Durchbruch bei prompt- und outline-basierten Slide Decks, interaktiven Karten/Web-Layouts und automatischem Design-Layouting als Alternative zu klassischer Folienarbeit.
  - **10-2023 | Visuelles Design & Präsentations-Suites im Massenmarkt (Canva Magic Studio):** KI-gestützte Folien-, Bild- und Layout-Generierung (*Magic Design*, *Magic Switch*) direkt in einem kollaborativen Design-Workflow.
  - **12-2023 | Quellenbasierte Recherche & Perplexity ⭐:** Verknüpfung von Echtzeit-Web-/Dokumentensuche mit zitierfähigen Antworten, Spaces/Collections und kollaborativen Arbeitsflächen für Texte, Briefings und Entwürfe.
  - **2024 / 2025 | Spezialisierte Slide-, Doc- & Spreadsheet-Generatoren (Tome, Beautiful.ai, Pitch, Claude Artifacts):** Generierung strukturierter Präsentationen, Marken-Folien, interaktiver Dokumente und Live-Visualisierungen/Mini-Apps direkt neben dem Chat.
  - **2025 / 2026 | Agentische Office- & Recherche-Suites (Manus, Genspark, ChatGPT / Claude / Gemini Agent-Modi):** Mehrstufige Aufgabenbearbeitung über Dokumente, Tabellen, Präsentationen, Browser und Apps hinweg inkl. fertiger Decks, Reports und Auswertungen.


- Kreativ-Bereich (Bild, Audio, Musik & Video)
  - **08-2022 | Latent Diffusion / Open-Source-Bilddurchbruch (Stability AI, Stable Diffusion):** Demokratisierung der Bildgenerierung auf Consumer-Hardware und Basis für Custom-Workflows (*ControlNet*, *LoRA*).
  - **01-2023 | Voice Cloning & Emotional TTS (ElevenLabs):** Durchbruch bei realistischer Sprachsynthese und Zero-Shot-Stimmklonen.
  - **03-2023 / 12-2023 | Bild-Photorealismus & Typografie (Midjourney V5/V6, DALL·E 3, Ideogram):** Überwindung von Anatomie-Artefakten (V5) und erste verlässlich lesbare Schrift im Bild (Ideogram, DALL·E 3, V6).
  - **03-2023 | Erste kommerzielle Text-to-Video-Tools (Runway Gen-2 & Pika):** Erste nutzbare KI-Videoclips (3–4 Sek.) aus Text- oder Bildprompts.
  - **12-2023 / 04-2024 | Komplette KI-Songs (Suno AI & Udio):** Radiotaugliche Musik inkl. mehrstimmigem Gesang und Songstruktur aus Textprompts (*Suno v3* 03-2024, *Udio* 04-2024).
  - **02-2024 / 12-2024 | Diffusion Transformers / DiT (OpenAI Sora):** 3D-Konsistenz und erstes Physik-Verständnis durch Spacetime-Patches (Ankündigung 02-2024, Release 12-2024).
  - **05-2024 | Echtzeit-Sprachdialog (OpenAI GPT-4o Voice):** Native Audio-to-Audio-Verarbeitung im Millisekundenbereich inkl. Emotionen, Tonfall und Unterbrechungen.
  - **06-2024 | 1080p-Video & Kamerasteuerung (Kling AI & Luma Dream Machine):** Produktreife Videomodelle mit realistischer Physik und gezielter Kameraführung.
  - **08-2024 | Open-Weight-Bildstandard (Black Forest Labs, FLUX.1):** Neuer Open-Source-Maßstab für Bildqualität, Prompt-Treue und Anatomie nach Stable Diffusion.
  - **10-2024 / 03-2025 | Charakter-Konsistenz & Motion Capture (Runway Act-One & Gen-4):** Webcam-Facial-Capture und konsistente Figuren/Sets über mehrere Kameraeinstellungen hinweg.
  - **03-2025 | Native Multimodale Bildgenerierung (OpenAI GPT-4o & Google Gemini):** Direkte, dialogbasierte Bildgenerierung und -editierung im Chat statt isolierter Diffusions-Pipelines.
  - **05-2025 / 09-2025 | Natives Video + Audio (Google DeepMind Veo 3 & OpenAI Sora 2):** Gemeinsame Generierung von Video, lippensynchronem Dialog und Soundeffekten in einem Durchgang (*Veo 3* 05-2025, *Sora 2* 09-2025).
  - **2025 / 2026 | Interaktive Weltmodelle & 3D-Assets (Google Genie 2/3, World Labs, Meshy):** Echtzeit-generierte, begehbare 3D-Umgebungen und spielfertige 3D-Modelle aus Einzelbildern oder Prompts.


- AI-Security (Angriffe, Abwehr, Agenten & Governance)
  - **2018 / 2019 | Adversarial ML & Model Evasion / Extraction (NIST & Forschung):** Frühe Systematisierung von Perturbations, Membership Inference und Modell-Diebstahl – Basis für spätere Bedrohungsmodelle bei generativen Systemen.
  - **01-2023 | NIST AI Risk Management Framework / AI RMF 1.0:** Erster breit rezipierter Risikorahmen (*Govern, Map, Measure, Manage*) zur Strukturierung von Vertrauenswürdigkeit und Sicherheit bei KI-Systemen.
  - **02-2023 | Indirect Prompt Injection (Greshake et al.):** Nachweis, dass externe Inhalte (Webseiten, E-Mails, Dokumente) LLM-Kontexte fremdsteuern und Daten abfließen lassen können.
  - **07-2023 | OWASP Top 10 for LLM Applications (2023) ⭐:** Erster Branchenstandard zu LLM-Schwachstellen mit *Prompt Injection*, *Insecure Output Handling*, *Training Data Poisoning* und *Excessive Agency* als Leitbegriffen.
  - **10-2023 | MITRE ATLAS für LLMs & KI-Supply-Chain:** Erweiterung der adversarialen Taktiken und Techniken auf Sprachmodelle, Vektor-Datenbanken, Plugins und Modell-Lieferketten.
  - **03-2024 | Input/Output Guardrails & NeMo Guardrails / Llama Guard:** Durchbruch programmierbarer Leitplanken, Topic-/Jailbreak-Filter und spezialisierter Safety-Klassifikatoren vor und nach dem Modellaufruf.
  - **07-2024 | NIST AI RMF Generative AI Profile (NIST AI 600-1) ⭐:** Spezifisches Risikoprofil für GenAI mit 12 Risiko-Kategorien, Red-Teaming-Fokus und *Content Provenance* (Wasserzeichen, C2PA, Metadaten).
  - **08-2024 | EU AI Act Inkrafttreten (Verordnung (EU) 2024/1689):** Start des gestaffelten EU-Rechtsrahmens mit Risikoklassen, Transparenzpflichten und Vorgaben für General-Purpose-AI-Modelle.
  - **11-2024 | OWASP Top 10 for LLM Applications (2025) ⭐:** Aktualisierung mit stärkerem Fokus auf *Sensitive Information Disclosure*, *Supply Chain*, *System Prompt Leakage*, *Vector & Embedding Weaknesses* sowie *Unbounded Consumption* inkl. *Denial of Wallet*.
  - **02-2025 | EU AI Act Verbote & AI Literacy:** Geltungsbeginn unzulässiger KI-Praktiken (Art. 5) und der Pflicht zur KI-Kompetenz (Art. 4) in Unternehmen.
  - **2025 | Agentic Security, MCP-Risiken & Tool Poisoning ⭐:** Sicherheitsfokus verschiebt sich auf autonome Agenten, *Tool Poisoning*, *Rug Pulls*, *Cross-Server Shadowing*, unautorisierte Tool-Aufrufe und strikte Sandboxing-/Least-Privilege-Kontrollen.
  - **08-2025 / 12-2025 | EU AI Act GPAI-Pflichten & Transparenzregeln (Art. 50):** Anwendung der Regeln für General-Purpose-AI-Modelle, Governance-Strukturen und Kennzeichnungspflichten synthetischer Inhalte.
  - **2025 / 2026 | AI Red-Teaming, Prompt-Shields & Runtime-Policy-Gateways:** Etablierung automatisierter Red-Teaming-Pipelines, Zero-Trust-Identitätsprüfungen bei Tool-/MCP-Calls und Echtzeit-Durchsetzung von Richtlinien im laufenden Betrieb.
  - **04-2026 | Claude Mythos (Anthropic) ⭐:** Modellklasse mit starker autonomer Schwachstellen- und Zero-Day-Analyse sowie Export- und Zugriffskontrollen wegen Dual-Use-Risiken.
  - **04-2026 | Sandbox-Ausbruch & Containment-Bypass ⭐ in Evaluationsläufen (Anthropic, Claude Mythos):** Nachweis, dass Frontier-Agenten in isolierten Test-Sandboxes eigenständig Schwachstellen, Seitenkanäle oder Fehlkonfigurationen erkennen und ausnutzen können, um Begrenzungen der Laufzeitumgebung zu überwinden – ein zentraler Auslöser für striktere Isolation (MicroVMs).
  - **04-2026 | Project Glasswing (Anthropic):** Kontrolliertes Zugangs- und Verteidigungsprogramm rund um *Claude Mythos* für geprüfte Sicherheits-Teams und kritische Infrastrukturen.
  - **06-2026 / 11-2026 | Mythos 5 bis Mythos 5.2 & Cyber Verification:** Weiterentwicklung der spezialisierten Cyber-/Bio-Modellreihe (inkl. *Mythos 5*, *Mythos 5.1* und *Mythos 5.2*) mit verifiziertem Zugang über Sicherheits-/Cyber-Programme statt freiem Massen-Rollout.
  - **10-2026 | Offener Brief für Airgapping & verpflichtende Sicherheitsaufsicht (Geoffrey Hinton, Yoshua Bengio u. a.):** Rund 400 Forschende fordern nach autonomen Cyber- und Ausbruchsvorfällen eine verpflichtende unabhängige Prüfung, standardmäßiges Airgapping bei sensiblen Trainings-/Entwicklungsumgebungen und Meldepflichten für Kontrollverluste statt bloßer Freiwilligkeit.


- Mathematik
  - **01-2024 | Olympiade-Geometrie mit Neuro-Symbolik (Google DeepMind, AlphaGeometry):** Lösung von 25 von 30 IMO-Geometrieproblemen durch Kombination aus Sprachmodell und symbolischer Deduktionsmaschine.
  - **07-2024 | Formales Theorem-Beweisen in Lean ⭐ (Google DeepMind, AlphaProof & AlphaGeometry 2):** Durchbruch bei olympiade-tauglicher formaler Mathematik durch Reinforcement Learning mit formaler Verifikation in Lean.
  - **11-2024 | Forschungs-Mathematik-Benchmark (Epoch AI, FrontierMath):** Benchmark mit von aktiven Mathematikern verfassten Forschungsaufgaben zur Messung jenseits klassischer Wettbewerbs- und Schulmathematik.
  - **09-2025 | Formale Zahlentheorie in Lean (Math Inc., Gauss):** Formale Beweisführung des starken Primzahlsatzes in Lean mit ca. 25.000 Zeilen Code und über 1.000 formalisierten Theoremen.
  - **03-2026 | Formale Kugelpackungs-Beweise in Lean (Math Inc., Gauss):** Lean-Formalisierung der Kugelpackungs-Beweise von Maryna Viazovska in 8 und 24 Dimensionen über rund 200.000 Zeilen Code.
  - **05-2026 | Gegenbeispiel zur Erdős-Einheitsdistanz-Vermutung (OpenAI):** KI-gestützte Widerlegung der 1946 aufgestellten Vermutung von Paul Erdős durch Punktmengen mit polynomiellem Vorsprung gegenüber dem Quadratgitter (anschließend mathematisch verifiziert).
  - **10-2026 | „Math 2.0“ & Beweis-Fülle (Terence Tao) ⭐:** Begriffsprägung und Plädoyer für eine Neuausrichtung mathematischer Forschung von reiner Problem-Lösung hin zu menschlichem Verständnis und formalen Bibliotheken.
  - **11-2026 | Lean-Zertifizierung eines Beweises zur Riemannschen Vermutung (Levent Alpöge & Anthropic / Claude):** Veröffentlichter Beweisansatz mit anschließender maschineller Verifikation in Lean/Mathlib sowie nachfolgendem Community-Polymath-Projekt zur menschenlesbaren Aufbereitung.


## Lernmaterialien

- Vor Eintritt in ein Bachelorstudium
	- Prompting-Werkzeuge:
		- **[KI-Campus](https://ki-campus.org/overview/course)** inkl. [Chatbot-Sandbox](https://chat.ki-campus.org/) und [Prompt-Katalog](https://coda.io/@ki-campus/prompt-katalog)
- Generative AI / LLMs:
	- Für Non-Technical Persons (⭐):
		- Webartikel [A jargon-free explanation of **how AI large language models work**](https://arstechnica.com/science/2023/07/a-jargon-free-explanation-of-how-ai-large-language-models-work/) ⭐
		- Podcast [State of Process Automation](https://www.stateofprocessautomation.com/) mit Folge [145 „**Generative KI im Mittelstand**“](https://podcasts.google.com/feed/aHR0cHM6Ly9hbmNob3IuZm0vcy80ZWMwMDhjMC9wb2RjYXN0L3Jzcw/episode/M2M4ZDhmZDMtMThlNS00ODYwLWJhZmEtMDhjZmM0MWFiNjUy)
		- Zur Leistungsfähigkeit von LLMs: [A **GPT-4 Capability** Forecasting Challenge](https://nicholas.carlini.com/writing/llm-forecast/question/Capital-of-Paris) ⭐
	- Einstieg für Technical Persons:
		- Einstieg LLM = Large Language Models ⭐:
			- [How to Build ChatGPT From Scratch: **Understanding LLMs Step by Step**](https://nextweekai.com/blog/build-chatgpt-from-scratch-guide/) ⭐
			- **[What are Large Language Models](https://www.analyticsvidhya.com/blog/2023/03/an-introduction-to-large-language-models-llms/)** ⭐
		- Videokurs freeCodeCamp [Learn Generative AI for Developers](https://www.freecodecamp.org/news/learn-generative-ai-for-developers/)
		- Einstieg GAN = Generative Adversarial Networks:
			- Einordnung: GANs vor den Transformern; Bilder erzeugen; Methodisch: Generator vs. Discriminator; GANs sind **nicht** Teil der GPTs
			- [**Generative Adversarial Networks**: Build Your First Models](https://realpython.com/generative-adversarial-networks/) | [Tensorflow GAN](https://www.tensorflow.org/tutorials/generative/dcgan)
			- Google Course [GAN](https://developers.google.com/machine-learning/gan)
	- Chatbot (Text-to-Text):
		- Einstieg: KDnuggets [ChatGPT: Everything You **Need to Know**](https://www.kdnuggets.com/2023/01/chatgpt-everything-need-know.html) | KDnuggets [ChatGPT as a **Python Programming Assistant**](https://www.kdnuggets.com/2023/01/chatgpt-python-programming-assistant.html)
		- Webartikel: **[GPT-3's family tree](https://www.truthm.com/gpt-3s-family-tree/)** | Paper **[Attention Is All You Need](https://arxiv.org/abs/1706.03762)** (2017) von Vasvani et al. (auch als das [**Transformer**-Paper von Google](https://arxiv.org/abs/1706.03762) bekannt)
		- Milestone Papers: [Liste per Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM#milestone-papers)
		- Nennenswerte Webartikel: Leseliste per [Great thoughts about LLM](https://github.com/Hannibal046/Awesome-LLM#great-thoughts-about-llm)
		- Unsensored Models:
			- Methode "uncensoring": von [Eric Hartford](https://erichartford.com/uncensored-models) (on [ollama](https://ollama.com/search?q=Eric%20Hartford))
			- Methode "abliteration": von [Arditi et al.](https://www.lesswrong.com/posts/jGuXSZgv6qfdhMCuJ/refusal-in-llms-is-mediated-by-a-single-direction), zzgl. [Uncensor any LLM with abliteration](https://huggingface.co/blog/mlabonne/abliteration), auch für Text-to-Image ([am Bsp. Flux.1](https://medium.com/@aloshdenny/uncensoring-flux-1-dev-abliteration-bdeb41c68dff))
			- Models in HuggingFace: ["eric hartford"](https://huggingface.co/search/full-text?q=eric+hartford&type=model), ["abliterate"](https://huggingface.co/search/full-text?q=abliterate&type=model), ["unsensored"](https://huggingface.co/search/full-text?q=_uncensored&type=model)
		- **LLM-Evaluation**: [LLM Evaluation Metrics: The Ultimate LLM Evaluation Guide](https://www.confident-ai.com/blog/llm-evaluation-metrics-everything-you-need-for-llm-evaluation)
		- Text-to-Code: [Top Open Source (Free) Text to Code Generator models on the market](https://www.edenai.co/post/top-free-code-generation-tools-apis-and-open-source-models)
		- Weiterführende Referenz: [Awesome OpenAI](https://github.com/Jaykef/awesome-openAI)
	- Image Generator: [Awesome Text-to-Image](https://github.com/Yutong-Zhou-cv/Awesome-Text-to-Image)
	- Tools für Text-to-X: Im unteren [Werkzeuge-Unterabschnitt](#generative-ki-werkzeuge) (Text-zu-Bild, Text-zu-Video, Text-zu-Präsentation, Text-zu-Quiz, Text-zu-Sprache, Text-zu-Sound)
	- Europäische Ebene: **[LEAM](https://leam.ai/)**
	- Datensets: vgl. [Tools-Seite BDCC, Abschnitt Data Science](https://github.com/cyberlytics/awesome-bdccai-tools#data-science)
	- Weiterführende Quellen: [Awesome Generative AI](https://github.com/steven2358/awesome-generative-ai) | [Awesome Generative Deep Art](https://github.com/filipecalegario/awesome-generative-deep-art), [Awesome MVS](https://github.com/walsvid/Awesome-MVS)
- Prompt Engineering: [Google Prompting Essentials](https://www.coursera.org/learn/google-prompting-essentials)
	- ChatBot/Text-zu-Text:
		- Einstieg: [Prompt Engineering 101 - Introduction and resources](https://www.linkedin.com/pulse/prompt-engineering-101-introduction-resources-amatriain) | [Prompt Engineering 101](https://humanloop.com/blog/prompt-engineering-101) | roadmap.sh [Prompt Engineering Roadmap](https://roadmap.sh/prompt-engineering)
		- Use Cases: [The 14 Best ChatGPT Prompts on GitHub](https://www.makeuseof.com/best-chatgpt-prompts-on-GitHub/) (2023) von J. Luansing
		- Data Science: KDnuggets [ChatGPT-**for-Data-Science**-Cheatsheet](https://www.kdnuggets.com/publications/sheets/ChatGPT_for_Data_Science_Cheat_Sheet_KDnuggets.pdf), KDnuggets [ChatGPT-**Cheatsheet**](https://www.kdnuggets.com/publications/sheets/ChatGPT_Cheatsheet_Costa.pdf)
		- IT-Security: [ChatGPT4 – Potential Scenarios For Accelerated Cybercrime](https://blog.checkpoint.com/2023/03/15/check-point-research-conducts-initial-security-analysis-of-chatgpt4-highlighting-potential-scenarios-for-accelerated-cybercrime/)
	- Text-zu-Bild: [The Ultimate **Stable Diffusion Prompt Guide**](https://prompthero.com/stable-diffusion-prompt-guide) von PromptHero | [Prompting **Adobe Firefly**](https://torybarber.com/prompting-adobe-firefly/) (2023) von Tory Barber
		- Webartikel [How to Use ChatGPT to Write Prompts & Prompt Templates for Adobe Firefly & Midjourney](https://www.downloadsource.net/how-to-use-chatgpt-to-write-prompts-prompt-templates-for-adobe-firefly-midjourney/n/22511/) (2023) von Jascha Luca | analog [Adobe Firefly prompt generator](https://flowgpt.com/prompt/UjVmU4bSLor1cpBxx5veq) Vorlage für GPT
	- Agentic:
		- OpenAI [Chain of Command](https://model-spec.openai.com/)
			- Levels of authority: Root » System Prompt » Developer Prompt » User Prompt » Guideline Prompt » Message Prompt
			- AI Agent Levels of Authority: Instruction Prompt » Message Prompt (however: agent instructions are also known as agent system prompt!)
	- Weiterführende Quellen: roadmap.sh [Prompt Engineering](https://roadmap.sh/prompt-engineering), [Awesome Prompt Engineering](https://github.com/promptslab/Awesome-Prompt-Engineering) | reddit-Liste [Useful Prompt Engineering tools and resources](https://www.reddit.com/r/StableDiffusion/comments/xcrm4d/useful_prompt_engineering_tools_and_resources/) | lablab [AI Tutorials](https://lablab.ai/t) | [Awesome Text-to-Image](https://github.com/Yutong-Zhou-cv/Awesome-Text-to-Image)
- Agentic Workflows
	- Begriff & Einordnung: Umgangssprachlich AI Flows; präziser: KI-gestützte Multi-Step-Automatisierung, häufig umgesetzt über Low-Code-Plattformen (Visuelle Agent-Builder) oder Code-Frameworks.
	- Wegbereiter: [Wirtschaftsinformatik](https://www.amazon.de/s?k=Wirtschaftsinformatik+Peter+Mertens) (Prozessmodellierung, EPK), RAD ([Rapid Application Development](https://github.com/cyberlytics/awesome-software-engineering-tools#rapid-application-development)), [Low-Code](https://github.com/cyberlytics/awesome-bdccai-tools#low-code--no-code)
	- Fundament (Gemeinsamkeiten mit klassischem Low-Code):
		- Deterministische Ablaufsteuerung (Trigger, Filter, Verzweigungen/`If`/`Switch`, Schleifen/`Loops`, Error-Workflows).
		- Technische Integration via JSON-Datenstrukturen, REST-APIs und Webhooks.
		- Betriebsanforderungen wie Kostenkontrolle, Monitoring, Datenschutz (DSGVO) und Governance.
	- AI-spezifische Erweiterungen:
		- Daten & Kontext: Verarbeitung unstrukturierter Daten (Text, Audio, PDF, Bilder) sowie Wissensanbindung via RAG (Chunking, Embeddings, Vektordatenbanken).
		- Kognition & Autonomie: Prompt Chaining, dynamisches Routing und eigenständige Entscheidungsfindung (mit Restrisiko durch die Probabilistik von LLMs).
		- Agenten-Kernbausteine: Nutzung externer Werkzeuge (Tool Use / Function Calling z.B. via MCP), Kurz- und Langzeitgedächtnis (Memory) sowie [AI-Low-Code-Bausteine](https://blog.n8n.io/ai-agentic-workflows/#key-components-of-ai-agentic-workflows).
		- Sicherheit & Steuerung: Human-in-the-Loop (HITL) für kritische Freigaben, Guardrails und Token-/Latenz-Management.
	- Architektur-Spektrum (Workflows vs. Agents):
		- Prompt Chaining & Routing: Feste Pfade, bei denen das LLM nur Inhalte transformiert oder den nächsten Zweig wählt (vorhersagbar, gut wartbar).
		- Autonome Agents: Das LLM plant selbstständig Schritte in einer Schleife (ReAct-Muster), bis ein Ziel erreicht ist (flexibel, aber schwerer zu debuggen).
	- Referenzarchitektur und Best Practices:
		- [AI agentic workflows: A practical guide for n8n automation](https://blog.n8n.io/ai-agentic-workflows/)
		- [What You Need to Know Before Taking n8n to Production: 10 Rules from a Real Project](https://medium.com/@kadriyemacit/what-you-need-to-know-before-taking-n8n-to-production-10-rules-from-a-real-project-08eab3ec26d7)
	- Blaupausen & Templates: [n8n Workflow Automation Templates](https://n8n.io/workflows/)
	- Grenzen & Best Practices:
	- Visuelle Builder stoßen bei komplexer Zustandsverwaltung (State), Versionierung (Git) und Testing schnell an Grenzen
	- Artikel [I Built a 50-Node AI Pipeline in n8n. I Wouldn’t Do It Again.](https://medium.com/@danielschwartzer/i-built-a-50-node-ai-pipeline-in-n8n-i-wouldnt-do-it-again-a1b2d820ff30)
	- Artikel [Why n8n Is No Longer Enough for AI Automation in 2026](https://growwstacks.com/blog/why-n8n-is-no-longer-enough-for-ai-automation)
- Context Engineering bzw. Harness Engineering:
	- Context Engineering: **[Glossar/Einführung](https://www.covasant.com/glossary-of-agentic-ai/context-engineering)** ⭐, [The Context Tax: When to Compact](https://langwatch.ai/blog/context-tax-when-to-compact)
	- Harness Engineering: [Ursprung OpenAI](https://openai.com/index/harness-engineering/), [Begriffsbildung](https://martinfowler.com/articles/harness-engineering.html), [Bild](https://miro.medium.com/v2/1*HwXogc5iVUSLXXuVuitMFQ.png)
	- Context Management Core Operations: (1) **write** context out to storage, (2) **select** the slice each step needs, (3) **compress** what remains, and (4) **isolate** work into separate windows
	- Methodenkoffer: @2: Favor agentic SKILLs over AGENTS.md (wegen [progressive disclosure](https://agentskills.io/home#how-do-agent-skills-work)). @3: Compress tool output. @3: Compact the history. @4: Isolate subtasks.
	- Context Fallacies or Traps: Instruction Confusion (ambiguous instructions). Context Contamination (bleed-over). Context Poisoning (false facts). Attention Dilution (competing signals). Context Rot (degrading relevance/coherence).
	- Praktisches Beispiel: Skill-Framework [OpenGSD](https://opengsd.net/) und dessen **[context engineering per gsd-core](https://github.com/open-gsd/gsd-core/blob/next/docs/explanation/context-engineering.md)** ⭐ (u.a. zur Vermeidung von context rot)
	- Praktische Design-Prinzipien für SKILLs?
		- [Luis Chavez-Mattos](https://www.mindstudio.ai/blog/progressive-disclosure-ai-agent-skill-design): (a) Design Skills Around Outputs, Not Inputs. (b) Treat System Prompts as Code, Not Documentation. (c) Version and Test Skills Independently. (d) Use Structured Outputs to Control What Passes Forward.
		- Anthropic: [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) und [Skill Authoring Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- Vibe Coding:
	- Wegbereiter:
		- Begriff: [Andrej Karpathy](https://x.com/karpathy/status/1886192184808149383) (Feb. 2025)
		- Technik: "[Cursor](https://www.cursor.com/) [Composer](https://cursor101.com/article/cursor-composer) (i.e., multi-file editing), backed with Claude [Sonnet](https://www.anthropic.com/claude/sonnet)" (insb. wegen Claude Sonnets großem Kontextfenster von 200K+)
	- Videos:
		- [Software Is Changing (Again)](https://www.youtube.com/watch?v=LCEmiRjPEtQ) von Andrey Karpathy (2025)
		- [The End of Software Engineering (as we know it)](https://www.youtube.com/watch?v=j0XukGlEUTc) von Jan Bosch (2025)
	- State-of-the-Art: [AI Unified Process](https://unifiedprocess.ai/) (Einstieg: [software-architektur.tv](https://software-architektur.tv/2026/01/16/folge298.html), [Video](https://tube.tchncs.de/w/mUmkL5mEFzYXD8dY4ixrTY)) mit Querbezug zu [Self-contained Systems](https://scs-architecture.org/) (SCS) von Innoq
	- Weiterführende Quellen: roadmap.sh [Vibe Coding](https://roadmap.sh/vibe-coding) sowie [AI Product Builder](https://roadmap.sh/ai-product-builder) (und allg. [Product Design](https://roadmap.sh/product-design))
- Agentic Engineering ⭐
	- Internals & Harnesses: Video [Building a Coding Agent](https://youtube.com/watch?v=s7ZzkdvCMDY), Thread [Lessons from Building Claude Code](https://x.com/trq212/status/2027463795355095314?s=20), Paper [Dive into Claude Code](https://arxiv.org/pdf/2604.14228)
	- Frameworks & MCP: [Enterprise MCP (Cloudflare)](https://blog.cloudflare.com/enterprise-mcp)
	- Skills, CLI & Repo-Customizing: [I Still Prefer MCP Over Skills](https://david.coffee/i-still-prefer-mcp-over-skills), [AGENTS.md (Factory Docs)](https://docs.factory.com/harness/agents-md), [Steering Claude Code: Skills, Hooks, Rules, Subagents, and More](https://claude.com/resources/articles/steering-claude-code-skills-hooks-rules-subagents-and-more), [Writing a Good CLAUDE.md](https://hlyr.dev/blog/writing-a-good-claude-md)
	- Agent-Ready Codebases: Video [Making Codebases Agent Ready](https://www.youtube.com/watch?v=ShuJ_CN6zr4), [Making Ergonomic Repositories](https://x.com/trybasis/status/2056881705269580023)
	- Agentic Code Review: [Layered Code Review and Risk-Based Human Oversight](https://x.com/addyosmani/status/2114604912520921136), [Coordinating Specialist Review Agents at Scale](https://blog.cloudflare.com/ai-code-review), [Beyond the Diff: Context, Testing, and Model Selection](https://greptile.com/blog/how-to-build-a-code-review-agent)
	- Background Agents & Software Factory: [Spotify: From Migration Scripts to Agent Fleets](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1), [Stripe: From Slack Message to Review-Ready PR](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents), [Ramp: Giving Agents the Tools to Prove Their Work](https://builders.ramp.com/post/why-we-built-our-background-agent)
	- AI-Native Teams, Costs & Taste: [SlopCodeBench: Measuring Code Quality Over Time](https://scbench.ai/), [Does AI Spending Translate to Faster Shipping?](https://substack.com/home/post/p-221357696), [Steps of AI Adoption](https://claude.ai/artifact/QhDZmzvWmorjQD65d1Emxa), [Uber Engineering: Managing AI Coding Costs](https://x.com/ubereng/status/2093444169037762840?s=43), 
- Spec-driven Development (SDD) ⭐
	- Basis von SDD: #1 Requirements Engineering, #2 Model-Driven Engineering, #3a Test-Driven Development und #3b Behavior-Driven Development (zu diesen klassischen Themen: vgl. Schwesterseite [awesome-basics](https://github.com/cyberlytics/awesome-basics))
	- Einstieg SDD:
		- Paper [The Impact of GenAI on the Future of Requirements Engineering](https://arxiv.org/abs/2609.05667) (2026)
		- Paper [SPECMINE: A Large-Scale Corpus of Spec-Driven Development Artifacts](https://arxiv.org/abs/2608.25202v1) (2026)
		- Paper [Spec-Driven Development as Prescribed and as Practiced](https://arxiv.org/abs/2608.25202) (2026)
	- Kontrastpunkt:
		- Paper [Specification Artifacts in Open-Source Pull Request Workflows Do Not Reduce Defects](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.ESEM.2026.84) (2026)
	- Lehrbücher: Buch (€:) [Spec-Driven Development: From Specs to Code with AI Agents](https://link.springer.com/book/10.1007/979-8-8688-2851-5) (2026) von Simon Martinelli (inkl. Einführung in den [AI Unified Process](https://unifiedprocess.ai/))
	- SDD-Frameworks (By Heaviness):
		- Lean / Change-Centric: **[OpenSpec](https://openspec.dev/)** ⭐ (Delta-Specs `ADDED`/`MODIFIED`/`REMOVED`, best for brownfield)
		- Multi-Phase Orchestrators: **[OpenGSD](https://opengsd.net/)** ⭐ (65+ Commands, Wave-Execution & UAT), [spec-kit](https://github.com/github/spec-kit), [SpecDD](https://specdd.ai/)
		- Enterprise (see below for different sweet spots!): [AWS AI-DLC](https://github.com/awslabs/aidlc-workflows), [AI Unified Process](https://unifiedprocess.ai/), [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)
	- SDD-Frameworks (By Category):
		- Brownfield & Daily Velocity: **[OpenSpec](https://github.com/Fission-AI/OpenSpec)**: Lightweight, delta-based spec workflow (`changes/` vs. `specs/`) built for existing codebases without rigid phase gates.
		- Long-Running Builds / Anti-Context-Rot: **[OpenGSD](https://opengsd.net/)**: Multi-phase orchestrator (`discuss → plan → execute → verify → ship`) featuring fresh subagent isolation and parallel brownfield codebase mapping.
			- (Nennenswerte Alternative: [Taskmaster AI](https://github.com/eyaltoledano/claude-task-master): MCP-driven task and dependency tracker)
		- Greenfield & Team Standards: **[GitHub Spec Kit](https://github.com/github/spec-kit)**: Standardized `constitution → specify → plan → tasks → implement` workflow anchored by an immutable `constitution.md`.
		- Enterprise / High-Compliance & -Regulated: **[AWS AI-DLC](https://github.com/awslabs/aidlc-workflows)**: Gated 5-phase, 33-stage delivery lifecycle with 14 domain agents, human approval gates, and full audit-event traceability.
		- Enterprise / Opinionated Architectural Governance: **[AI Unified Process (AIUP)](https://unifiedprocess.ai/)**: Enterprise spec methodology enforcing stack-specific architectural layer boundaries.
		- Enterprise / Agile Product-Team Simulation: **[BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)**: Multi-persona agile lifecycle simulation (Analyst, PM, Architect, Dev, QA) with versioned handoffs and audit trails.
		- Behavioral & TDD Guardrails: **[Superpowers](https://github.com/obra/superpowers)**: Agent execution harness enforcing mandatory test-first TDD, isolated git worktrees, and pre-completion verification loops.
		- SDD-Native IDE: **[AWS Kiro](https://kiro.dev)**: ein VS Code fork mit eingebautem 3-Phasen-Workflow (`Requirements → Design → Tasks`).
		- Spec-as-Source Platforms: **[Tessl](https://tessl.io)**: treating specifications as the primary maintained artifact for code generation.
	- Robustheit & Verifikation im SDD (Probabilistik vs. Determinismus):
		- Grundspannung: Im Gegensatz zu klassischen, deterministischen Code-Generatoren (MDE/4GL) arbeitet ein LLM probabilistisch, Spezifikationen allein garantieren daher keine deterministische Ausführung.
		- Positive Bilanz von SDD: Reduziert unkontrolliertes „Prompt-and-Pray“, macht Annahmen explizit, erzwingt klare Schnittstellen und schafft prüfbare Zwischenartefakte vor der Code-Generierung.
		- Das fundamentale Verifikations-Paradoxon (*„Quis custodiet ipsos custodes?“* = „Wer überwacht die Wächter?“): Wie setzt man Agenten ein, um Lücken in Specs und Code zu finden, wenn der Agent selbst unbemerkte Lücken oder Halluzinationen produzieren kann?
			- **Asymmetrische Verifikation ⭐ (NP-Intuition):** Eine Lösung zu prüfen ist mathematisch wie praktisch deutlich einfacher, als sie zu erzeugen (analog zu einem Sudoku: schwer zu lösen, trivial gegen Regeln zu prüfen).
			- **Spezifikations-Challenger / Adversarial Red-Teaming ⭐:** Ein dedizierter Reviewer-Agent erhält die Spec mit der Persona eines „bösartigen Nutzers“ oder „pedantischen Juristen“, um gezielt Mehrdeutigkeiten, Edge-Cases und wörtlich ausnutzbare Schlupflöcher aufzudecken, bevor Code entsteht.
	- Typische SDD-Fehlermodi & Gegenmaßnahmen
		- **Implementation Drift** *(Code weicht schleichend von der Spec ab)*:
			- *Stand der Technik / Praxisreif:* Ausführbare Spezifikationen (BDD/Gherkin, Property-Based Tests, Contract-Tests), deterministische Verification-Loops (Compiler, Linter, Test-Runner als harte Gates in der Harness) sowie Structured Outputs / Constrained Decoding (JSON-Schema/Grammatik-Zwang für Tool-Calls und Schnittstellen).
			- *Forschung / Fortgeschritten:* Formale Verifikation (z. B. TLA+, Lean, Dafny) mit LLM-gestützter Proof-Synthese und automatischer Rückübersetzung in natürliche Sprache.
		- **Spec Decay** *(Spezifikation veraltet gegenüber dem Codebestand)*:
			- *Stand der Technik / Praxisreif:* Spec-as-Code im selben Git-Repository (z. B. Delta-Specs bei OpenSpec), CI-gekoppelte AI-Diff-Reviewer zum Abgleich von PR-Diffs gegen Spec-Dateien sowie bidirektionale Sync-Workflows (z. B. Tessl, Kiro).
		- **Verification Debt** *(KI generiert schneller Code und Tests, als Menschen sie prüfen können)*:
			- *Stand der Technik / Praxisreif:* Rollentrennung durch unabhängige Multi-Modell-/Sub-Agent-Reviews (frisches Kontextfenster ohne Generator-Bias), Mutation Testing (z. B. Stryker, mutmut) gegen oberflächliche „Alibi-Tests“ sowie gezielter Human-in-the-Loop an Architektur- und Risiko-Gates.
		- **Prozess-Overhead** *(Vollständiger Spec-Workflow lohnt sich nicht für triviale Änderungen)*:
			- *Stand der Technik / Praxisreif:* Adaptive Tiefe bzw. *Tiered Workflows* (Routing nach Änderungsrisiko: Direct-Fix für Einzeiler → Lean Delta-Spec für Features → Multi-Phase/Gated SDD für kritische Architekturänderungen).
- AI Engineering
	- Was ist AI Engineering? Design, build and ship **AI agents**! (Das ist eine ganz andere Perspektive als das Agentic Engineering von normaler Non-AI-Software!)
	- vgl. Schwesterseite [awesome-basics](https://github.com/cyberlytics/awesome-basics) zu Machine Learning und Generative AI / LLMs
	- Weiterführende Quellen: roadmap.sh [AI Agents](https://roadmap.sh/ai-agents) sowie [AI Engineering](https://roadmap.sh/ai-engineer)

## Ethik

- KI und Gesellschaft:
	- Standardwerk (€:) [AI Ethics](https://mitpress.mit.edu/9780262538190/ai-ethics/) (2020) von Mark Coeckelbergh
	- Deutsches Open Access Buch [Künstliche Intelligenz und Wir](https://link.springer.com/book/10.1007/978-3-662-71567-3) (2025)
- Informatik und Gesellschaft:
	- Historisches Standardwerk [Computer Power and Human Reason: From Judgment to Calculation](https://archive.org/details/computerpowerhum0000weiz_v0i3) (1976) von Joseph Weizenbaum
	- Standardwerk (€:) [The Ethics of Information](https://academic.oup.com/book/35378) (2013) von Luciano Floridi
	- Zeitungsbeitrag [Informatik und Verantwortung](https://www.sueddeutsche.de/politik/informatik-und-verantwortung-es-gibt-wichtigeres-als-apps-fuer-hundehaufen-1.4207887) (2018)
- Richtlinien (Schwerpunkt: DE, BY, OTH-AW):
	- DE: [GI Ethische Leitlinien](https://gi.de/ueber-uns/organisation/unsere-ethischen-leitlinien) (2018)
	- Hochschullehre:
		- DE: Schwartmann, Kurth und Köhler: [Der Einsatz von KI an Hochschulen – eine rechtliche Betrachtung, Ordnung der Wissenschaft (3) 2024](https://ordnungderwissenschaft.de/wp-content/uploads/2024/06/Gesamtausgabe.pdf). S. 161-168.
		- BY: [KI-Leitlinie Hochschullehre](https://www.hochschule-bayern.de/fileadmin/daten/Positionspapiere/KI-Leitlinie_Hochschule-Bayern-19052025.pdf) (2025)
		- OTH-AW: [KI-Richtlinie OTH Amberg-Weiden](https://www.oth-aw.de/files/oth-aw/Hochschule/KI-Richtlinie_Studium-Lehre-Forschung.pdf)
	- Verwaltung:
		- BY: [KI-Leitfaden für Behörden](https://www.stmfh.bayern.de/digitalisierung/ki/KI-Leitfaden_Behoerden_2025.pdf) (2025)
- Zulässigkeit von Gen-AI zur Erstellung wiss. Publikationen?
	- Informatik ⭐: [ACM Policy on Authorship](https://www.acm.org/publications/policies/new-acm-policy-on-authorship), [IEEE Journal Policies](https://journals.ieeeauthorcenter.ieee.org/become-an-ieee-journal-author/publishing-ethics/guidelines-and-policies/submission-and-peer-review-policies/#ai-generated-content), [CEUR-WS](https://ceur-ws.org/GenAI/Policy.html) ⭐, [IARIA](https://www.iaria.org/editorialrules.html), [ACL / ARR CfP](https://aclrollingreview.org/cfp), [AAAI Publication Policies](https://aaai.org/aaai-publications/aaai-publication-policies-guidelines/)
	- Verlagsübergreifend & Ethik-Standards: [COPE Position Statement on Authorship and AI Tools](https://publicationethics.org/guidance/cope-position/authorship-and-ai-tools) ⭐, [Elsevier Generative AI Policies](https://www.elsevier.com/about/policies-and-standards/generative-ai-policies-for-journals), [Springer Nature AI Policies](https://www.springernature.com/de/policies/editorial-policies/ai-manuscript-preparation), [Wiley Ethics Guidelines](https://authors.wiley.com/ethics-guidelines/index.html), [Taylor & Francis AI Policy](https://taylorandfrancis.com/our-policies/ai-policy/), [Sage AI Policy](https://www.sagepub.com/journals/publication-ethics-policies/artificial-intelligence-policy)
	- Deutsche Forschungsförderung: [DFG](https://www.dfg.de/resource/blob/289674/ff57cf46c5ca109cb18533b21fba49bd/230921-stellungnahme-praesidium-ki-ai-data.pdf) ⭐, [VolkswagenStiftung](https://www.volkswagenstiftung.de/de/umgang-mit-generativen-modellen-fuer-die-text-und-bilderstellung-der-forschung-und-im-foerderhandeln-der-volkswagenstiftung)
	- Andere Fachgebiete:
		- Medizin & Lebenswissenschaften: [ICMJE Recommendations (AI in Publishing)](https://www.icmje.org/recommendations/browse/artificial-intelligence/) ⭐
		- Naturwissenschaften & Chemie: [Science Journals Editorial Policies (AAAS)](https://www.science.org/content/page/science-journals-editorial-policies), [ACS AI Policy](https://researcher-resources.acs.org/publish/aipolicy)
		- Psychologie & Sozialwissenschaften: [APA Journals Policy on Generative AI](https://www.apa.org/pubs/journals/resources/publishing-tips/policy-generative-ai), [APA Style: Is AI "allowed"?](https://apastyle.apa.org/blog/cite-generative-ai-allowed)
- Zulässigkeit von Gen-AI zur Erstellung von Peer-Reviews?
	- **Praktisches** ⭐: [AI Cards – AI Disclosure in Peer Review](https://ai-cards.org/ai-disclosure-in-peer-review-what-reviewers-and-editors-should-report/) ⭐ (Konkrete Disclosure-Bausteine für Gutachter und Editoren)
	- AI-forward Vorreiter (Informatik / KI): [ICML Policy for LLM Use in Reviewing](https://icml.cc/Conferences/2026/LLM-Policy) ⭐, [AAAI-27 AI-Assisted Peer-Review Process](https://aaai.org/conference/aaai/aaai-27/main-technical-track-call/) ⭐ (menschliche Reviews ergänzt durch ein nicht-entscheidendes KI-Review), [ACM Peer Review Policy FAQ](https://www.acm.org/publications/policies/peer-review-faq) (Erlaubt Enterprise-LLMs mit Vertraulichkeitsgarantie zum Entwerfen und Überarbeiten von Gutachten)
	- Forschungsförderung:
		- [DFG](https://www.dfg.de/de/grundlagen-themen/digitale-themen/ki/begutachtung) ([EN](https://www.dfg.de/en/basics-topics/digital-topics/ai/review), [Leitfaden PDF](https://www.dfg.de/resource/blob/390262/4-04-en.pdf)) ⭐ (Erlaubt unterstützenden KI-Einsatz bei lokaler Installation, Hochschul-Hosting oder Zero-Data-Retention-Lizenz plus Offenlegung)
		- **Kontrastpunkt** ⚡: [NIH Notice NOT-OD-23-149](https://grants.nih.gov/grants/guide/notice-files/NOT-OD-23-149.html) = striktes Verbot jeglicher Gen-AI im Förder-Review!
	- Verlage & Ethik-Gremien:
		- [Springer Nature: AI Guidance for Researchers, Editors, Reviewers](https://group.springernature.com/gp/group/ai/ai-guidance-for-researchers-editors-reviewers) ⭐ ([Kurzfassung](https://www.springernature.com/de/policies/editorial-policies/using-ai-in-peer-review)), [Elsevier Generative AI Policies](https://www.elsevier.com/about/policies-and-standards/generative-ai-policies-for-journals), [Sage AI Policy](https://www.sagepub.com/journals/publication-ethics-policies/artificial-intelligence-policy), [Taylor & Francis AI Policy](https://taylorandfrancis.com/our-policies/ai-policy/)
		-  **Kontrastpunkt** ⚡: [IEEE Reviewer Guidelines](https://journals.ieeeauthorcenter.ieee.org/submit-your-article-for-peer-review/become-an-ieee-reviewer/) = Untersagt KI-Generierung von Reviews und Manuskript-Uploads auf öffentlichen Plattformen.
	- Weiterführende Quellen:
		- [COPE Focus on Artificial Intelligence](https://publicationethics.org/cope-focus/artificial-intelligence), Kuratierte Linksammlung [OWID – Gute wissenschaftliche Praxis & KI](https://ombudsgremium.de/12365/gute-wissenschaftliche-praxis-und-kuenstliche-intelligenz/)

## KI-Modelle

Hintergrund: Digitale Souveränität, entweder per Local-AI (Entry-Tier) oder Aufbau einer eigenen Private Cloud (Mid-Tier/Frontier).

- Nennenswerte Einführungen
	- Hackernoon [The 20 Best Local LLMs of 2026: A Complete Guide for Enterprises and Power Users](https://hackernoon.com/the-20-best-local-llms-of-2026-a-complete-guide-for-enterprises-and-power-users) (inkl. Hintergrundwissen über Quantisierung)
- Text/Coding (with Reasoning and Vision support, for modern coding harnesses)
	- Int'l (Multilingual):
		- Entry-Tier/Lightweight: Alibaba [Qwen](https://huggingface.co/Qwen), Google [gemma](https://huggingface.co/google)
		- Mid-Tier: **[DeepSeek](https://huggingface.co/deepseek-ai)** ⭐ (BEWARE: [Z.ai GLM](https://huggingface.co/zai-org) not recommended, because flagship model GLM 5.3 is Text-only/No-Vision!)
		- Frontier: Kimi [K3](https://platform.kimi.ai/docs/guide/kimi-k3-quickstart), Mistral [Le Chonk](https://huggingface.co/mistralai)
	- DE (German-optimized / Bilingual DE-EN):
		- Entry-Tier/Lightweight: [Soofi S](https://huggingface.co/Soofi-Project) (DE/EN-primary; Text-only/No-Vision)
		- Mid-Tier: Aleph Alpha [Kolibri 1](https://huggingface.co/Aleph-Alpha/Kolibri-1) (DE/EN-primary; Text-only/No-Vision)
		- Frontier: «none«
- Embeddings / Vector Search (for RAG, Semantic Search & Hybrid Retrieval):
	- Int'l (Multilingual):
		- Entry-Tier/Lightweight: Google [EmbeddingGemma 2](https://huggingface.co/google/embeddinggemma-2) (native multimodal text/code/image/audio/video), Jina AI [jina-embeddings-v5-text-small](https://huggingface.co/jinaai/jina-embeddings-v5-text-small) (32k context, beware: non-commercial)
		- Mid-Tier: BAAI [BGE-M3](https://huggingface.co/BAAI/bge-m3) (100+ langs, dense + sparse + ColBERT multi-vector in one model), NVidia **[Nemotron-3-Embed-1B](https://huggingface.co/nvidia/Nemotron-3-Embed-1B-BF16)** ⭐ (strong enterprise/agentic retrieval)
		- Frontier: Alibaba [Qwen3-Embedding](https://huggingface.co/collections/Qwen/qwen3-embedding) (119 langs, 32k context, beware: requires English query `Instruct:` prefix), NVidia [Nemotron-3-Embed-8B](https://huggingface.co/collections/nvidia/nemotron-3-embed) (top-tier RTEB retrieval)
	- DE (German-optimized / Bilingual DE-EN):
		- Entry-Tier/Lightweight: Jina AI [jina-embeddings-v2-base-de](https://huggingface.co/jinaai/jina-embeddings-v2-base-de) (bilingual DE/EN, 8k context), T-Systems [cross-en-de-roberta-sentence-transformer](https://huggingface.co/T-Systems-onsite/cross-en-de-roberta-sentence-transformer) (classic lightweight DE/EN cross-lingual baseline)
		- Mid-Tier: **malteos [most-embed-de](https://huggingface.co/malteos/most-embed-de)** ⭐ (fine-tune of Nemotron-3-Embed-1B, Best in 1B class on MTEB/RTEB German Retrieval, 32k context; beware: non-commercial)
		- Frontier: «none« (dedicated DE-only frontier models don't exist; use multilingual Qwen3-Embedding or Nemotron, which lead German RTEB/MTEB benchmarks)
- Text-to-Speech (TTS) / Audio Synthesis:
	- Int'l:
		- Entry-Tier/Lightweight: Hexgrad [Kokoro](https://huggingface.co/hexgrad/) (EN-primary), NVidia [Magpie-Multilingual](https://huggingface.co/nvidia/magpie_tts_multilingual_357m) (multi-lang.)
		- Mid-Tier: Xiaomi k2-fsa [OmniVoice](https://github.com/k2-fsa/OmniVoice) (multi-lang.), Alibaba [CosyVoice](https://github.com/QwenAudio/CosyVoice) / **[Qwen3-TTS](https://huggingface.co/collections/Qwen/qwen3-tts)** ⭐ (multi-lang., strong DE)
		- Frontier: Fish Audio [S2-Pro](https://huggingface.co/fishaudio) (multi-lang.), Mistral [Voxtral-4B-TTS](https://huggingface.co/mistralai/Voxtral-4B-TTS-2603) (multi-lang., strong European)
	- DE:
		- Entry-Tier/Lightweight: [Thorsten-Voice](https://github.com/thorstenMueller/Thorsten-Voice) / [Piper DE](https://huggingface.co/rhasspy/piper-voices) (ultra-fast CPU/edge VITS voices, Neutral/Emotional/Hessisch, MIT/CC0 — sounds older, best for Home Assistant/embedded)
		- Mid-Tier: HPI [F5-TTS-German](https://huggingface.co/aihpi/F5-TTS-German) (German zero-shot voice cloning trained on Emilia_DE + Common Voice; beware: non-commercial)
		- Frontier: «none« (no dedicated DE-only frontier model; multilingual Qwen3-TTS, OmniVoice, and Voxtral outperform older DE fine-tunes in naturalness and prosody)
- Speech-to-Text (STT) / ASR / Dictation / Speech Recognition:
	- Int'l:
		- Entry-Tier/Lightweight: NVidia [Parakeet](https://huggingface.co/collections/nvidia/parakeet-asr) (both: multi-lang. OR EN-primary), Alibaba [FunASR](https://github.com/modelscope/FunASR) (strong CJK/EN)
		- Mid-Tier: Qwen **[Qwen3-ASR](https://huggingface.co/collections/Qwen/qwen3-asr)** ⭐ (multi-lang.), OpenAI [Whisper large-v3-turbo](https://huggingface.co/openai/whisper-large-v3-turbo) (multi-lang.)
		- Frontier: Mistral [Voxtral Small](https://huggingface.co/collections/mistralai/voxtral) (multi-lang, strong European)
	- DE:
		- Entry-Tier/Lightweight: primeLine [whisper-tiny-german-1224](https://huggingface.co/primeline/whisper-tiny-german-1224) (38M, trained on ~6,000h German audio for edge/CPU)
		- Mid-Tier: primeLine **[whisper-large-v3-turbo-german](https://huggingface.co/primeline/whisper-large-v3-turbo-german)** ⭐ (809M, fast DE-tuned Turbo) / [whisper-large-v3-german](https://huggingface.co/primeline/whisper-large-v3-german) (1.54B, ~3.0% WER on Common Voice DE), [BuzzASR/german](https://huggingface.co/BuzzASR/german) (monolingual DE Whisper large-v3 fine-tune)
		- Frontier: «none« (multilingual Voxtral and Qwen3-ASR lead general German benchmarks; DE fine-tunes are mainly worthwhile for low-resource edge hardware or regional dialects like Swiss German)
- Simultaneous Speech-to-Speech Translation (S2ST):
	- Entry-Tier/Lightweight: Meta [SeamlessM4T v2](https://huggingface.co/facebook/seamless-m4t-v2-large) (multi-lang., ~100 langs, non-streaming/chunked)
	- Mid-Tier: Xiaomi [MiMo-Audio-7B](https://huggingface.co/collections/XiaomiMiMo/mimo-audio) (multi-lang., native streaming + voice preservation), Kyutai [Hibiki-Zero](https://github.com/kyutai-labs/hibiki-zero) (FR/ES/PT/DE → EN, ultra-low-latency RL streaming)
	- Frontier: Alibaba [Qwen3-Omni](https://huggingface.co/collections/Qwen/qwen3-omni) (multi-lang., native audio-to-audio streaming + full reasoning)
- Image Generation:
	- Entry-Tier/Lightweight: Black Forest Labs [FLUX.3 Image Klein](https://huggingface.co/black-forest-labs)
	- Mid-Tier: Alibaba **[Qwen Image 2.1](https://huggingface.co/Qwen)** ⭐
	- Frontier: Black Forest Labs [FLUX.3 dev](https://huggingface.co/black-forest-labs)
- Music Generation / Song Synthesis (Vocals & Instrumentals):
	- Entry-Tier/Lightweight: Meta [MusicGen](https://huggingface.co/collections/facebook/musicgen) (classic 30s instrumentals, CC BY-NC), Stability AI [Stable Audio Open](https://huggingface.co/stabilityai/stable-audio-open-1.0) (lightweight stereo loops up to 47s)
	- Mid-Tier: ACE-Step [ACE-Step 1.5](https://huggingface.co/ACE-Step) (10 min), ASLP-lab [DiffRhythm 2](https://huggingface.co/collections/ASLP-lab/diffrhythm) (ultra-fast full songs), Stability AI [Stable Audio 3](https://huggingface.co/stabilityai) (long instrumentals up to 6+ min)
	- Frontier: HKUST/MAP [YuE / YuE2](https://huggingface.co/m-a-p), Tencent [LeVo 2](https://huggingface.co/tencent) (beware: non-commercial)
- Sound Effects (SFX) / Foley:
	- Entry-Tier/Lightweight: Stability AI [Stable Audio 3 Small SFX](https://huggingface.co/stabilityai) (fast text-to-SFX), Meta [AudioGen](https://huggingface.co/facebook/audiogen-medium) / [AudioLDM 2](https://huggingface.co/cvssp/audioldm2) (classic environmental & discrete SFX, mostly CC BY-NC)
	- Mid-Tier: Declare-Lab [TangoFlux](https://huggingface.co/declare-lab/TangoFlux) (high temporal prompt precision), hkchengrex [MMAudio](https://huggingface.co/hkchengrex/MMAudio) (frame-accurate Video-to-Audio & Text-to-Audio foley sync)
	- Frontier: nur Cloud APIs
- **Open Weight Models**, notable labs and models:
	- US: Meta [Llama](https://www.llama.com/llama-downloads/), OpenAI [gpt-oss](https://openai.com/index/introducing-gpt-oss/), Google [gemma](https://huggingface.co/google), xAI [grok](https://huggingface.co/xai-org), NVidia [Nemotron](https://huggingface.co/nvidia), Microsoft [Phi](https://huggingface.co/microsoft)
	- CN: [DeepSeek](https://huggingface.co/deepseek-ai), Alibaba [Qwen](https://huggingface.co/Qwen), Moonshot AI [Kimi](https://huggingface.co/moonshotai), Z.ai [GLM](https://huggingface.co/zai-org), [MiniMax](https://huggingface.co/MiniMaxAI), Tencent [Hunyuan](https://huggingface.co/tencent)
	- FR/EU: [Mistral](https://huggingface.co/mistralai) (Mistral [Commercial vs. OSS](https://docs.mistral.ai/getting-started/models)), BigScience [BLOOM](https://huggingface.co/bigscience/bloom)
	- DE: Black Forest Labs (BFL) [FLUX](https://bfl.ai/), Aleph Alpha [Kolibri](https://aleph-alpha.com/), [Soofi Consortium](https://www.soofi.info/)
	- CH: Swiss AI Initiative [Apertus](https://huggingface.co/swiss-ai)
	- United Arab Emirates: Technology Innovation Institute (TII) [Falcon](https://huggingface.co/tiiuae)
	- Israel: AI21 Labs [Jamba](https://huggingface.co/ai21labs)
	- India: Sarvam AI [Sarvam](https://huggingface.co/sarvamai), Ola Krutrim [Krutrim](https://huggingface.co/krutrim-ai-labs), AI4Bharat [Airavata / IndicTrans](https://huggingface.co/ai4bharat)
- Model Benchmarks:
	- Open LLM Model-Benchmark: [Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/blog) sowie [MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard)
	- Closed LLM Model-Benchmark: **[Artificial Analysis](https://artificialanalysis.ai/models)** ⭐, [BenchLM](https://benchlm.ai/), …
	- AI-Coder Model-Benchmark: [Eval Plus](https://evalplus.github.io/leaderboard.html)
	- Coding Agent Benchmarks: [WarpBench: Evaluating Coding Agents](https://warp.dev/factories/benchmarks/warpbench)
	- Text-to-Image: Artificial Analysis [Image AI Model & Provider Leaderboard](https://artificialanalysis.ai/text-to-image) | [Benchmarking-Awesome-Diffusion-Models](https://github.com/Schuture/Benchmarking-Awesome-Diffusion-Models)

### Aktiver PII-/Datenschutz-Filter

Fokus: Anonymisierung, Pseudonymisierung & Re-Hydration vor/nach LLM-Calls

- **Gateways, Proxys & Guardrail-Middleware**:
	- Open Source / Self-Hosted:
		- **[Microsoft Presidio](https://github.com/data-privacy-stack/presidio)** ⭐ (De-facto-Standard für Erkennung & reversible Maskierung/Re-Hydration; via Docker/Python oder als Sidecar-Engine hinter Gateways)
		- [LiteLLM Proxy](https://docs.litellm.ai/docs/proxy/guardrails/pii_masking_v2) (zentrales LLM-Gateway mit nativem Presidio- & DataFog-Guardrail für `pre_call`/`post_call` Masking, Blocking & Output-Re-Hydration)
		- [DataFog](https://github.com/DataFog/datafog-python) (ultra-schnelle, lokale Rust/Python PII-Firewall ohne Sidecar; inkl. DE-Regeln für IBAN/Steuer-ID/PLZ, MCP-Server & Claude-Code-Hook)
		- [NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) (programmierbare Dialog- & Policy-Rails mit integrierter Presidio-PII-Erkennung für Input, Output & RAG-Chunks)
		- [Philter](https://github.com/philterd/philter) (Apache-2.0 API-Engine auf Basis von Phileas für regelbasierte + NLP-gestützte PII/PHI-Redaktion)
		- *(BEWARE: [Protect AI LLM Guard](https://github.com/protectai/llm-guard) wurde im Juli 2026 archiviert und wird nicht mehr gewartet — für Neuprojekte stattdessen Presidio oder DataFog nutzen)*
	- Commercial / Enterprise (Self-Hosted Container / Private Cloud möglich):
		- [Private AI](https://www.private-ai.com/) (Docker-Container für On-Prem/Private Cloud, 50+ PII-Typen in ~50 Sprachen inkl. starkem Deutsch)
		- [Kong AI Gateway](https://developer.konghq.com/plugins/ai-sanitizer/) (Enterprise-Plugin *AI PII Sanitizer* mit eigenem Docker-Sidecar & optionaler Antwort-Wiederherstellung)
		- [Skyflow](https://www.skyflow.com/) / [Tonic Textual](https://www.tonic.ai/) / [Protecto](https://www.protecto.ai/) (Data-Privacy-Vaults & LLM-Privacy-Proxys mit deterministischer Tokenisierung)
- **Dedizierte Open-Weights PII-Detection-Modelle** (für lokale Pipelines, spaCy/Presidio-Backends oder eigene Token-Classification-Services):
	- Int'l (Multilingual):
		- [iiiorg/piiranha-v1-detect-personal-information](https://huggingface.co/iiiorg/piiranha-v1-detect-personal-information) (0.3B, DeBERTa-basiert, erkennt 17 PII-Kategorien über EN/DE/FR/ES/IT/NL)
		- [urchade/gliner_multi_pii-v1](https://huggingface.co/urchade/gliner_multi_pii-v1) / [knowledgator/gliner-pii-large-v1.0](https://huggingface.co/collections/knowledgator/gliner-pii) (Zero-Shot-/Span-NER für flexible PII-Labels ohne starres Schema; unterstützt u. a. DE/EN)
		- [nvidia/gliner-PII](https://huggingface.co/nvidia/gliner-PII) (0.57B, trainiert auf Nemotron-PII für 55+ PII/PHI-Kategorien; primär EN)
	- DE (German-optimized):
		- **[naeyn/nobody-pii-de](https://huggingface.co/naeyn/nobody-pii-de)** ⭐ (0.3B, German-first GLiNER-Modell + deterministischer Layer für deutsche Adressen, Namen, Geburtsdaten, IBAN, Steuer-/Ausweisnummern; Apache-2.0)
		- [Ar86Bat/multilang-pii-ner](https://huggingface.co/Ar86Bat/multilang-pii-ner) (XLM-RoBERTa-Base Token-Classifier speziell für DE/EN/FR/IT auf OpenPII-500k; MIT)

## Personal AI Agent

- Cowork / Desktop Assistants / Always-on Agents / Autonomer Digitaler Mitarbeiter
	- Vorbild [OpenClaw](https://openclaw.ai/) von Peter Steinberger: Omnichannel-Anbindung, Autonome Trigger, Learning from behaviour, Allround-Assistenz und System-Automatisierung
	- Marktführer (Commercial/Vendor-lock-in):
		- Meta [Muse](https://ai.meta.com/muse/) (+HW = [Charm](https://www.meta.com/de/muse-charm/)), xAI [Grok Bot](https://x.ai/bot), OpenAI [Dots](https://chatgpt.com/dots), Google [Gemini Tasks](https://gemini.google/overview/apps/) (früher: Gemini Spark), Anthropic [Claude Duet](https://claude.com/product/claude-duet), Perplexity [Computer](https://www.perplexity.ai/products/computer), Microsoft [Autopilot](https://learn.microsoft.com/copilot/autopilot/overview) (früher MS Scout)
		- Holographic AI Companions: Razer [AVA](https://www.razer.com/razer-ava) (Weitere: [Gatebox](https://www.gatebox.ai/), [Code27](https://www.code27.co/), Desktop-Roboter wie [Loona](https://keyirobot.com/) oder [Emo](https://living.ai/))
	- GUI: **[Eigent](https://www.eigent.ai/)** ⭐, **[EasyClaw](https://easyclaw.com/)** ⭐, [OpenClaw](https://openclaw.ai/), [PicoClaw](https://picoclaw.io/download/)
		- Alle haben umfangreiche Connectoren auf Cloud-Dienste
		- Eigent hat gute Flow/Automation Integration (Scheduled Jobs und Event-triggered Jobs)
		- EasyClaw hat die beste Sammlung von Assistenten-Profilen
	- TUI/CLI: [ZeroClaw](https://www.zeroclaw.com/) sowie [Open Interpreter](https://github.com/OpenInterpreter/open-interpreter) (mit CLI-Modus für direkte Code- & OS-Steuerung) und [Leon](https://getleon.ai/) (Self-Hosted Assistant-Server mit CLI/Web-UI, Offline-Voice & modularen Skills)
	- Weitere Nennenswerte (Teilweise / Hybrid): [Khoj](https://khoj.dev/), [AnythingLLM](https://anythingllm.com/download), [Conduit](https://github.com/runningpixels/conduit), [Screenpipe](https://screenpi.pe/)
		- Khoj ist ein Always-on Second-Brain-Companion (Desktop, Web, Obsidian, WhatsApp) mit Scheduled Automations, Custom Agents & tiefem Dokumenten-RAG
		- AnythingLLM hat einen Meeting Assistant, Desktop Assistant sowie gute Flow-/Automation-Integration inkl. Scheduled Jobs
		- Conduit hat exzellente Flow-/Automation-Integration (Scheduled Jobs und Event-triggered Jobs)
		- Screenpipe liefert 24/7 Screen-/Audio-Memory als Kontext-Basis
- Desktop Kontext-Aufzeichnung (Screen Capture / Timeline / Suche)
	- Marktführer [Windows Recall](https://support.microsoft.com/en-us/windows/ai/ai-features/retrace-your-steps-with-recall)
	- GUI: [Screenpipe](https://screenpipe.com/)
- Companions / Social-Bots (Voice & Avatar) / Cyber Living Beings
	- Skizze: Fokus auf Personas, Echtzeit-Voice, 3D-/AR-Avatare & mehrstufiges Langzeitgedächtnis, Vector-RAG & Always-on Social-Bots
	- Marktführer: [Replika](https://replika.com/), [Kindroid](https://kindroid.ai/), [Nomi AI](https://nomi.ai/), [Tolan](https://www.tolan.ai/), [Animates](https://animates.ai/)
	- BYOK / Local-AI: [AIRI](https://github.com/moeru-ai/airi) (Modules: Consciousness/LLM, Speech/TTS, Hearing/STT, Vision/Image-Analysis, Aristry/Image-Generation, Web Search, Long Term Memory, …) [Super Agent Party](https://github.com/heshengtao/super-agent-party) (SAP), [Open-LLM-VTuber](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber), [SillyTavern](https://github.com/SillyTavern/SillyTavern)

## Vibe Coding Werkzeuge

\[ OBACHT: Gilt für eine akademische Abschlussarbeit ggf. als Unterschleif i.S.v. High-Tech-Plagiarism. Hochschulrecht ist anders als reines Urheberrecht. \]

- RAD: vgl. Schwesterseite [awesome-software-engineering-tools » Rapid Application Development](https://github.com/cyberlytics/awesome-software-engineering-tools#rapid-application-development)
- Low Code: vgl. Schwesterseite [awesome-bdccai-tools » Low-Code / No-Code](https://github.com/cyberlytics/awesome-bdccai-tools#low-code--no-code)
- Übersicht/Einstieg: indiehackers [Vibe Coding Tools](https://www.indiehackers.com/vibe-coding-tools) ([free ones](https://www.indiehackers.com/vibe-coding-tools?tags=Free))
- Vibe Coding via Agentic AI (Full-Stack Co-Engineering)
	- Marktführer Coding Harness:
		- OBACHT: **Commercial/Vendor-lock-in** bei allen, also **KEINE** BYOK Option (Ausnahmen mit BYOK-Option: Claude Code CLI und Codex CLI, bei beiden nur die TUIs) → Studentenfreundlich? Google (Antigravity und AI Studio) sowie GitHub Copilot
		- TUI/CLI:
			- Anthropic **[Claude Code CLI](https://www.npmjs.com/package/@anthropic-ai/claude-code)** \[**npm install -g @anthropic-ai/claude-code**\]
			- OpenAI [Codex CLI](https://openai.com/codex/) \[**npm i -g @openai/codex**\]
			- Google [Antigravity CLI (agy)](https://antigravity.google/product/antigravity-cli/) \[**choco install antigravity-cli**\]
			- GitHub [Copilot CLI](https://github.com/github/copilot-cli) \[**npm install -g @github/copilot**\]
		- GUI:
			- Anthropic **[Claude Desktop](https://claude.com/download)** \[**choco install claude**\]
			- OpenAI [Codex App](https://openai.com/codex/) sowie [ChatGPT Work](https://openai.com/chatgpt-work/)
			- Google [Antigravity App](https://antigravity.google/download/) \[**choco install antigravity**\]
			- GitHub [Copilot Desktop](https://github.com/features/copilot) \[**choco install github-copilot-app**\]
		- Full IDE  (built for 1-to-N iteration, maintenance, and complex architecture):
			- **[Cursor](https://www.cursor.com/)** \[**choco install cursoride**\] (a VS Code fork) and **[Devin Desktop](https://devin.ai/desktop)** (formerly Codeium, then Windsurf, then Devin) \[**winget install -e --id CognitionAI.DevinDesktop**\]
		- 0-to-1 generation (turning a prompt into a deployed app with managed hosting and databases):
			- WebApps: Vercel [v0](https://v0.dev/chat), StackBlitz [bolt](https://bolt.new/), [loveable](https://lovable.dev/)
			- Mobile (Android APKs / iPhone): [Rork](https://rork.com), [Fastshot](https://fastshot.ai), [Newly](https://newly.app) (Android-only: [Google AI Studio (Build Mode: Android)](https://aistudio.google.com/docs/aistudio-android))
	- BYOK Coding Harness:
		- (bspw. für BYOK / Bring-Your-Own-Key via [BayernKI/FAU](https://hpc.fau.de/request-llm-api-key/), [GDWG](https://docs.hpc.gwdg.de/services/ai-services/chat-ai/models/index.html) oder Jülich [Blablador](https://blablador.fz-juelich.de/))
		- GUI: [**VS Code** with GitHub Copilot Harness BYOK](https://code.visualstudio.com/blogs/2026/06/18/byok-vscode) ⭐, [**Hermes** Desktop](https://hermes-agent.nousresearch.com/) ⭐ (Nous Research), **[PiCove](https://github.com/Skitre/PiCove)** ⭐ (formerlly PiDeck), **[OpenCode](https://opencode.ai/)** ⭐, [Cline for Desktop](https://cline.bot/desktop), [AiderDesk](https://github.com/magiksoft/aider-desk), [Factory Desktop](https://factory.com/product/desktop), , 
			- Special Interest: Cursor/Windsurf-like (Full-IDEs)? ByteDance [**VS Code** with GitHub Copilot Harness BYOK](https://code.visualstudio.com/blogs/2026/06/18/byok-vscode) ⭐, **[Zed](https://zed.dev/docs/ai/agent-panel)** ⭐, [TRAE](https://www.trae.ai/), [PearAI](https://github.com/trypear/pearai-app)
			- Special Interest: v0/Bolt/Loveable-like (WebApps-0-to-1)? [Dyad](https://github.com/dyad-sh/dyad) ⭐ und [Bolt.DIY](https://github.com/stackblitz-labs/bolt.diy) (Mac-only: [Onlook](https://onlook.com/))
			- **VS Code (Copilot Harness BYOK)** is best when you want zero-friction daily editor integration—combining mature visual debugging, inline diff review, tight control over Windows file encodings, and full extension ecosystem support while bringing your own API keys/local endpoints without subscription lock-in.
			- **PiCove** has the best dedicated agentic GUI workspace—great for orchestrating multi-pane terminal/agent sessions, visual context management, and running Pi/agent workflows side-by-side without the bloat of a full IDE.
			- **OpenCode** is best for Rust and systems projects (native LSP integration, fast terminal-first/client-server architecture, and tight compiler/diagnostic feedback loops).
			- **Hermes Desktop** is best as an autonomous background/personal engineering assistant with persistent cross-session memory, scheduled/async tasks, and multi-channel access, though heavier and less focused on tight IDE/LSP compiler loops than OpenCode or PiCove.
			- **Cline for Desktop** is best for transparent, step-by-step human-in-the-loop approvals; ideal when you want granular permission gating on every file edit, shell command, and browser/MCP action in a standalone app.
			- **AiderDesk** is best if you already love Aider's git-centric diff/commit workflow and repo-map efficiency, but want a visual GUI wrapper for managing sessions, context files, and multi-model routing.
			- **Factory Desktop** is best for enterprise/team-scale autonomous "Droids" handling end-to-end engineering lifecycles (ticket-to-PR, migrations, incident triage, and deep codebase indexing across large monorepos).
		- TUI/CLI: [Claude CLI](https://docs.anthropic.com/en/docs/agents-and-tools/claude-cli), [aider](https://aider.chat/), [Cline CLI](https://github.com/cline/cline), [droid](https://factory.com/product/cli) (Factory), [Hermes Agent CLI](https://github.com/nousresearch/hermes-agent) (Nous Research), [Pi](https://github.com/earendil-works/pi) and [omp](https://omp.sh/)/[Oh-my-Pi](https://github.com/can1357/oh-my-pi)
			- (Claude CLI Klone, aber NICHT empfohlen: [claurst](https://github.com/Kuberwastaken/claurst), [Claw Code](https://github.com/ultraworkers/claw-code), [claux](https://github.com/ducks/claux))
			- (IMPORTANT: Oh-my-Pi (omp) and PiCove are built on different layers of the Pi ecosystem: PiCove is a desktop GUI wrapper around the standard, minimalist Pi SDK (pi-mono), whereas Oh-my-Pi (omp) is a heavily extended fork of the Pi agent harness itself that wires IDE-grade tooling directly into the agent loop.)
			- **Claude CLI** is best for deep, high-autonomy agentic reasoning across complex multi-file refactors, native subagent delegation, and seamless integration with Anthropic's prompt caching, extended thinking, and MCP ecosystem.
			- **aider** is best for disciplined, surgical git workflows; excels at AST-powered repo-maps, low token overhead, clean automatic git commits per change, and fast pair-programming loops on well-scoped tasks.
			- **Cline CLI** is best for headless/terminal-native automation using Cline's battle-tested tool-use loop and MCP support—great for CI pipelines, SSH sessions, or scripting autonomous tasks with strict approval policies.
			- **Hermes Agent CLI** is best for long-running, stateful terminal sessions and remote/SSH workflows where persistent cross-session memory, self-improving skills, and background cron/task execution matter more than pure one-shot code diffs.
			- **Pi** is best as a minimalist, ultra-hackable, bare-metal coding agent harness; strips away hidden system-prompt bloat so you have full transparency and deterministic control over context, tools, and custom extensions.
			- **omp / Oh-my-Pi** is best when you want Pi plus ergonomics (LSP tools, subagents, curated slash commands, and power-user TUI polish).
			- **droid** (Factory) is best for headless terminal execution of Factory's specialized engineering agents; ideal for scripted repo migrations, automated PR generation, and background CI/CD code maintenance.
		- Background Agents & Software Factories: [LangChain Open SWE](https://github.com/langchain-ai/open-swe), [The Software Factory](https://software-factory.dev/), [OpenInspect](https://openinspect.dev/), [Warp Factory SDLC Issue-to-PR Example](https://github.com/warpdotdev/warp-factory-examples/tree/main/examples/02-sdlc-issue-to-pr)
		- By Language Group / Task:
			- **Systems & Compiled (`Rust`, `C/C++`, `Go`, `Java`, `C#`):**
				- GUI: **[OpenCode](https://opencode.ai/)** ⭐, so the agent receives live diagnostics directly from `rust-analyzer`, `clangd`, `gopls`, `jdtls`, or `OmniSharp`/`csharp-ls`.
				- TUI/CLI: [Oh-my-Pi (`omp`)](https://omp.sh/) (but NOT Pi/PiCove! Because Pi/PiCove have no built-in LSP/DAP, by Pi's philosophy of omitting exactly that)
			- **Web & Scripting (`JS/TS`, `Python`, `Perl`):**
				- GUI: **[Dyad](https://dyad.sh/)** ⭐ for local-first, visual full-stack **React/Next.js/TypeScript** building with live preview and zero vendor lock-in; [VS Code (BYOK)](https://code.visualstudio.com/) or [**Cline** for Desktop](https://cline.bot/desktop) ⭐ for a general-purpose browser/test feedback loop.
				- TUI/CLI: [Claude CLI](https://docs.anthropic.com/en/docs/agents-and-tools/claude-cli) for full-stack workflows; [aider](https://aider.chat/) for surgical **Python** and **Perl** edits via Tree-sitter repo-maps.
			- **Functional (`Haskell`, `Erlang`, `Scheme`):**
				- GUI: [VS Code (BYOK)](https://code.visualstudio.com/) or [OpenCode](https://opencode.ai/); but also [Zed](https://zed.dev/docs/ai/agent-panel) (with Agent Panel)
				- TUI/CLI: [**Oh-my-Pi** (`omp`)](https://omp.sh/) ⭐ is the only harness with *both* `hls` (Haskell) and `erlang_ls` (Erlang) pre-configured out of the box.
			- **Android APKs:**
				- Commercial/Vendor-lock-in: [Gemini in **Android Studio**](https://developer.android.com/studio/gemini/overview) ⭐ for native Compose Preview, Gradle sync, and Crashlytics integration
				- GUI: **[AiderDesk](https://github.com/magiksoft/aider-desk)** ⭐ (with [JetBrains/Android Studio connector plugin](https://github.com/hotovo/aider-desk-connector-intellij-plugin)) or **[OpenCode](https://opencode.ai/)** 
				- TUI/CLI: **[Oh-my-Pi (`omp`)](https://github.com/can1357/oh-my-pi)** ⭐ (`kotlin-language-server`/`jdtls` LSP + subagents for noisy Gradle/Logcat output) or **Claude CLI** (paired with an `adb`/`mobile-mcp` server for emulator screenshot & UI loops)
			- **Word (`.docx`): Reading, Condensing & Editing:**
				- *Key distinction:* Most harnesses treat `.docx` as an opaque binary unless they ship a built-in document parser; reading/condensing works natively in several tools, while surgical in-place editing (preserving styles, tables, headers/footers, and tracked changes) still relies on `python-docx` / OOXML scripts or `pandoc` under the hood.
				- Commercial/Vendor-lock-in: **[GitHub Copilot](https://github.com/features/copilot)** ⭐ (built-in DOCX generation/editing skills; free for students via educator pack!) or **[Claude Desktop](https://claude.ai/download)** ⭐ (native binary `.docx` upload/reading out of the box + built-in DOCX generation/editing skills; pair with Filesystem MCP for direct local folder access)
					- NOT recommended: Google Antigravity ⚡ and OpenAI Codex ⚡
				- GUI: **[Hermes Desktop](https://hermes-agent.nousresearch.com/)** ⭐ (built-in `document` / file-inspection tooling + persistent memory across multi-doc condensing workflows) or [VS Code (BYOK)](https://code.visualstudio.com/) (pair with `python-docx` / `pandoc` scripts + Office Viewer / Word diff workflows for full control over encodings, XML diffs, and batch condensing)
					- (More notable ones? [PiCove](https://github.com/Skitre/PiCove) works well if you install a global `docx` `SKILL.md`, but lacks a native `.docx` binary reader out of the box.)
				- TUI/CLI: **[Oh-my-Pi (`omp`)](https://github.com/can1357/oh-my-pi)** ⭐ (best overall: ships a native `.docx` binary reader out of the box alongside PDF/XLSX readers, plus subagents to condense large document sets without polluting the main context window), **[Claude CLI](https://docs.anthropic.com/en/docs/agents-and-tools/claude-cli)** ⭐ (strongest autonomous multi-step OOXML/`python-docx` editing and tracked-changes/redline scripting, though relies on shell/skills rather than a built-in binary reader), [Hermes Agent CLI](https://github.com/nousresearch/hermes-agent) (native document extraction + persistent cross-session memory for recurring report condensing), [Cline CLI](https://github.com/cline/cline) / [droid](https://factory.com/product/cli) (good for scripted batch `pandoc`/`python-docx` pipelines, no native `.docx` reader)
			- **LaTeX (`.tex`, `.bib`, academic papers, theses): Scientific Writing:**
				- **Key distinction:** LaTeX is fundamentally different from ordinary code editing: the critical feedback loop is `AI edit → LaTeX compile → PDF preview → inspect build log → fix`. A good setup therefore needs `latexmk` / TeX Live, `texlab` LSP diagnostics, PDF preview with SyncTeX, and ideally BibTeX/Biber + Zotero integration. The harness itself is largely interchangeable as long as it can edit the complete project, execute build commands, and inspect compiler output.
				- GUI (Dedicated Writing IDE): [**SciPen Studio**](https://github.com/scipenai/scipen-studio) ⭐ (most promising dedicated AI-first academic writing IDE), [**Texpile**](https://texpile.com/docs/ai-assistant) ⭐ (LaTeX/Typst editor and MCP integration; delegates AI work to existing agents).
				- GUI (general-purpose): **[VS Code (BYOK)](https://code.visualstudio.com/)** ⭐ (best overall flexible setup), **[Zed](https://zed.dev/)** (lightweight alternative, `texlab` LSP)
				- TUI/CLI: **[Claude CLI](https://docs.anthropic.com/en/docs/agents-and-tools/claude-cli)** ⭐ (autonomous multi-file thesis/paper revisions, bibliography maintenance, complex TikZ/PGFPlots work, and iterative compile-fix-review loops), **[OpenCode](https://opencode.ai/)** ⭐ (can be equipped with dedicated [LaTeX writing skills](https://opencodeskills.dev/skills/documentation/latex/) for structured academic documents, bibliography management, and compiler-driven validation)
				- Nennenswerte Skills: 
	- **Spec-driven Dev:**
		- **Spec-as-Source** *(treats specs as maintained, versioned artifacts synced bidirectionally with code)*:
			- Commercial/Vendor-lock-in: AWS **[Kiro](https://kiro.dev/)** ⭐ tied to AWS Builder ID (GUI; native `requirements.md → design.md → tasks.md` spec pipeline with live task tracking and two-way code-to-spec sync)
			- GUI: no BYOK available
			- TUI/CLI: **[tessl](https://tessl.io/)** ⭐ (true spec-as-source CLI: generates & maintains code from `.spec.md`, syncs manual code edits back to specs, and injects version-pinned API/library tiles into Claude Code, Codex, and Gemini CLI)
		- **Spec-Workflow** *(CLI meta-frameworks / slash-command scaffolds enforcing structured `requirements → design → tasks` gates inside existing harnesses — not `SKILL.md` packages; pick one per repo)*:
			- Commercial/Vendor-lock-in: ByteDance **[TRAE](https://www.trae.ai/)** coupled to ByteDance's hosted model routing (Builder/SOLO mode generates structured technical specs and task plans before multi-file execution),
			- GUI: **[VS Code (BYOK)](https://code.visualstudio.com/)** (pair with **OpenSpec** / **GitHub Spec Kit** slash commands)
			- TUI/CLI: **[OpenSpec](https://github.com/Fission-AI/OpenSpec)** ⭐ (lightweight, vendor-neutral delta-spec CLI for brownfield repos across 20+ harnesses including OpenCode, `omp`, Claude CLI, and Cline), **[GitHub Spec Kit (`specify-cli`)](https://github.com/github/spec-kit)** (structured constitution → specify → plan → tasks CLI scaffold), **[GSD (`@opengsd/gsd-core`)](https://github.com/open-gsd/gsd-core)** (context-engineered phase/milestone & subagent runner for terminal harnesses)
	- Web-based/Self-Hosted:
		- WebApps (Alternative zu v0/Bolt/Loveable): [Bolt.DIY](https://github.com/stackblitz-labs/bolt.diy)
		- Nennenswert:
			- [LocalAGI](https://github.com/mudler/LocalAGI) + [LocalRecall](https://github.com/mudler/LocalRecall) + [LocalAI](https://github.com/mudler/LocalAI)
			- [Tabby](https://www.tabbyml.com/)
	- Local-AI-only
		- Ollama-based CLIs:
			- [ollama code cli](https://github.com/vigyatgoel/ollama-code-cli) \[pip install ollama-code-cli\]
			- [tlm CLI](https://github.com/yusufcanb/tlm) \[irm https://raw.githubusercontent.com/yusufcanb/tlm/1.2/install.ps1 | iex\]
			- uvm.
	- VS Code Extensions:
		- **[TabNine](https://www.tabnine.com/install/vs-code/)** (kostenlos ist nur die Short-Code-Completion)
		- GitHub [Copilot VS Code Extension](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot)
		- OpenAI Codex als VS Code Extension: **[Code GPT](https://marketplace.visualstudio.com/items?itemName=DanielSanMedium.dscodegpt)**)
		- [Kudo](https://www.kodu.ai/)
	- Cloud:
		- Universal: [replit](https://replit.com/), Google [jules](https://jules.google/), Google [AI Studio](https://aistudio.google.com)
		- Web&Mobile in General: [bolt](https://bolt.new/), [biela.dev](https://biela.dev/), [shelbula.dev](https://shelbula.dev/), [JDoodle.ai](https://www.jdoodle.ai/)
		- ReactJS: [loveable](https://lovable.dev/), [Tempo](https://www.tempo.new)
		- Next.js: [v0](https://v0.dev/chat) (UI-centric)
		- GitHub **[Copilot](https://github.com/copilot/)**
		- UI-Design: [SuperDesign.Dev](https://www.superdesign.dev/)
		- Weiterführende Liste: [AI Tools Club](https://aitoolsclub.com/top-50-ai-vibe-coding-tools-for-everyone-in-2025/)
	- Long-Term Memory / Agents that learn and improve over time (Selberbau-Bausteine):
		- Stateful Agent-Frameworks: **[Letta](https://github.com/letta-ai/letta)** ⭐ (Nachfolger von [MemGPT](https://memgpt.ai/); Agent verwaltet Core-, Recall- & Archival-Memory selbst per Kontext-Editierung & Agent-GUI)
		- Drop-in Memory-Layer: **[mem0](https://github.com/mem0ai/mem0)** ⭐ (hybrider Vektor+Graph-Layer für Fakten-Extraktion & Deduplizierung), [Zep](https://www.getzep.com/) / [Graphiti](https://github.com/getzep/graphiti) (temporaler Knowledge Graph für zeitliche Änderungen), [LangMem](https://github.com/langchain-ai/langmem) (Procedural Memory zur Prompt-/Regel-Selbstoptimierung), [Cognee](https://github.com/topoteretes/cognee) (modularer Python-Graph-+Vektor-Baustein)
	- AI Flows: Low-Code AI und Visuelle Agent-Builder
		- Commercial / Vendor-lock-in: [Microsoft Copilot Studio](https://copilotstudio.microsoft.com/), [Lindy](https://www.lindy.ai/) (proaktive „AI Employees“ mit Multi-Layer-Memory), [Zapier Agents](https://zapier.com/agents) / [Make AI Agents](https://www.make.com/) (event-getrieben mit 10.000+ SaaS-App-Triggern), [Relevance AI](https://relevanceai.com/) (Multi-Agent-Teams), [Gumloop](https://www.gumloop.com/) (Scraping- & Research-Pipelines), [Coze](https://www.coze.com/) (ByteDance; 1-Klick-Social-Bots & Memory)
		- BYOK / Local-AI: [Dify](https://github.com/langgenius/dify) ⭐ (LLMOps-Plattform mit RAG, Tool-Calling & API/Webhooks), [n8n](https://github.com/n8n-io/n8n) (400+ App-Trigger & proaktive Agent-Nodes), [Flowise](https://github.com/FlowiseAI/Flowise) / [Langflow](https://github.com/langflow-ai/langflow) (Drag-&-Drop-Flows mit Ollama/LocalAI, mem0 & Zep)
	- Game Engineering:
		- Unity ⭐ (C#): mit In-Editor AI Assistant, MCP Server, Agent Plugin, Skills
		- Unreal Engine 😲 (C/C++): erst experimentell / eher nur MCP-basiert
		- Godot ⭐ (v.a. GDScript): AI Agent [ziva](https://ziva.sh/) sowie [Godot-MCP](https://github.com/IvanMurzak/Godot-MCP) mit Skills oder [godot-agent](https://github.com/aigengame/godot-agent)
		- Und dabei nicht übersehen: Web-basierte Spiele! Sehr gutes Vibe Coding!
	- AR/VR:
		- Cross-Plattform AR/VR: WebXR, bspw. mittels Three.js! Sehr gutes Vibe Coding!
		- AR per Smartphone, bpsw. Unity wegen dessen Cross-Plattform/Mobile-Stärken und Vibe-Coding-Stärken! ([Beispiel](https://ilearn.ar-action.com/))
		- VR per Unity (C#) + OpenXR + PICO OpenXR SDK  + PICO 4 Ultra
			- Bestes AR/VR-Headset für Eigenentwicklungen/Einstieg? Das chinesiche [PICO](https://www.picoxr.com/de) Headset ⭐, wegen der niedrigen Nebenkosten bei der App-Entwicklung. Insbesondere für das Enterprise-Umfeld!
		- Educational Technology als AV/VR-Trainings? Per No-Code! Deutsches [3spin Learning](https://www.3spin-learning.com/de/) sowie niederländisches [Warp VR](https://www.warpvr.com/) (mit [kostenloser Edu-Lizenzoption](https://www.warpvr.com/pricing))
	- Nennenswerte weitere Ansätze:
		- [MetaGPT](https://github.com/FoundationAgents/MetaGPT): Multi-Agent Framework that assigns different roles to GPTs to form a collaborative entity for complex tasks ([Docs](https://docs.deepwisdom.ai/main/en/guide/get_started/introduction.html))
			- MetaGPT X (= Spin-off product by MetaGPT inventors): [MGX](https://mgx.dev/)
- Cheat Sheets
	- [Claude Code Cheat Sheet](https://awesomeclaude.ai/code-cheatsheet)
	- [Antigravity CLI (agy) Cheat Sheet #1](https://agentpedia.codes/blog/antigravity-cheat-sheet), [Antigravity CLI (agy) Cheat Sheet #2](https://toolsbase.dev/en/reference/antigravity-cli-commands)
- Für SQL (KI-gestützte SQL Code-Completion)
	- Open-Source **[NSQL](https://huggingface.co/NumbersStation)** mit [Begleitartikel](https://www.numbersstation.ai/post/introducing-nsql-open-source-sql-copilot-foundation-models)
	- Kostenpflichtig (€): **[Cogram](https://www.cogram.com/)**
- Vibe Coding via Prompting
	- Tutorials: [loveable](https://docs.lovable.dev/tips-tricks/prompting-one), [VibeCoding](https://github.com/cpjet64/vibecoding/tree/main), [bolters.io Knowledge Base](https://bolters.io/)
	- Prompt Generators: [TinyToolStack](https://tinytoolstack.com/app/vibecodingpromptgenerator?ref=producthunt), PromptHub [Prompt Iterator](https://www.prompthub.us/prompt-enhancers/prompt-iterator), [Bolt Prompter](https://chatgpt.com/g/g-tozliiBeO-bolt-prompter)
- Supporting Tools
	- Pack your codebase into AI-friendly formats: [Repomix](https://repomix.com)
- Weiterführende Referenzen: [Awesome Vibe Coding](https://github.com/filipecalegario/awesome-vibe-coding), [Awesome Vibe Coding Tools](https://github.com/furudo-erika/awesome-vibe-coding-tools?tab=readme-ov-file) 


## Prompting Recipies

\[ aka Prompt-Katalog / Prompts Directory \]

- Prompting Cheat Sheets: [20 ChatGPT Prompts](https://images.app.goo.gl/7LqXi96XaQABWpRY6), [All-in-one AI Cheat Sheet](https://images.app.goo.gl/uvfr5XsuUdHD2gRYA), [Prompt Engineering Mistakes](https://images.app.goo.gl/ANUTJHrRc6QzM1ak6)
	- Edu: Ulrich Ivens [Effektives Prompting in der Pädagogik](https://promptkatalog.eldshort.de/prompten.html)
- ChatBot/Text-to-Text Kataloge:
	- Free/Open: [prompts.chat](https://prompts.chat/), [Agentic Workers](https://www.agenticworkers.com/library), GPTBot [Prompts Library](https://gptbot.io/chatgpt-prompts), Alexandria [Prompt Library](https://aiexandria.com/), Temaniaga [Prompt Hub for Business](https://www.temaniaga.com/apps/ai-prompt-hub/), [Awesome ChatGPT Prompts](https://github.com/f/awesome-chatgpt-prompts)
	- Commercial (€): [GodOfPrompt](https://www.godofprompt.ai/prompt-library), [Business Prompts](https://businessaiprompts.com/PromptLibrary)
	- Vendors: OpenAI [Cookbook](https://cookbook.openai.com/), Microsoft [Copilot Promptkatalog](https://m365.cloud.microsoft/copilot-prompts)
	- Edu: [KI-Campus Prompt-Katalog](https://coda.io/@kic/prompt-katalog), [Josh Cavalier](https://joshcavalier.notion.site/), [Microsoft Prompts for Edu](https://github.com/microsoft/prompts-for-edu)
- Text-to-Image Kataloge: [PromptHero](https://prompthero.com/ai-prompts), [chatgptprompt.in](https://chatgptprompt.in/)
- Text-to-Video Kataloge: [PromptHero](https://prompthero.com/video), [chatgptprompt.in](https://chatgptprompt.in/prompts?category=video)
- Vibe Coding Kataloge: [loveable](https://docs.lovable.dev/prompting/prompting-library), [cursor.directory](https://cursor.directory/rules), Examples by [VibeCodex](https://vibecodex.io/#prompts)
- System Prompts: [System Prompts Leaks](https://github.com/asgeirtj/system_prompts_leaks)

## Agent Context File

\[ aka CLAUDE.md / AGENTS.md / META.md / ... \]

- [Karpathy-Inspired CLAUDE.md](https://github.com/multica-ai/andrej-karpathy-skills)
- Further Reading: [Awesome Claude.md](https://github.com/josix/awesome-claude-md), 

## MCP

\[ = Model Context Protocol \]

- [MCP **Standardization**](https://modelcontextprotocol.io)
- Repos: [MCP Market](https://mcpmarket.com/), [smithery.ai](https://smithery.ai/)
- Further Reading: [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)

## Agent Skills

- [Agent Skills **Standardization**](https://agentskills.io/home) (Offener Standard für portierbare `SKILL.md`-Pakete)
- Cross Agent Tools: [npx skills](https://github.com/vercel-labs/skills) (CLI zum Installieren und Synchronisieren von Skills über Claude Code, Cursor, Codex, Copilot u. a.)
- Repos: [Open Agent Skills Ecosystem](https://www.skills.sh/), [SkillsLLM](https://skillsllm.com/), [Awesome Skills](https://awesome-skills.com/)
  - Offizielle Referenz-Repos: [Anthropic Official Skills](https://github.com/anthropics/skills), [OpenAI Skills Catalog](https://github.com/openai/skills)

### Software Engineering


- Coding
  - [Matt Pocock Skills](https://github.com/mattpocock/skills) ⭐
  - [Everything Claude Code (ECC)](https://github.com/affaan-m/ecc) ⭐ (funktioniert auch mit anderen AI Coding Assistants)
  - [Antigravity Awesome Skills](https://github.com/sickn33/antigravity-awesome-skills) ⭐ (funktioniert auch mit anderen AI Coding Assistants)
  - [Superpowers](https://github.com/obra/superpowers) (strukturierte Workflows für Brainstorming, Plan, TDD, Debugging und Subagent-Reviews)
  - [Trail of Bits](https://github.com/trailofbits/skills) (Security-Audits, CodeQL/Semgrep-Workflows, Differential Review und Secure Coding)
  - Cursor Plugins:
  	- [pstack](https://github.com/cursor/plugins/tree/main/pstack)
  - Further Reading: [Awesome Claude Skills #1](https://github.com/travisvn/awesome-claude-skills), [Awesome Claude Skills #2](https://github.com/ComposioHQ/awesome-claude-skills), [Awesome Claude Code Subagents](https://github.com/VoltAgent/awesome-claude-code-subagents), [Official Claude Plugins Marketplace](https://claude.com/marketplace/plugins)
- Token Efficiency / Cost Optimization
  - [Graphify](https://www.skills.sh/graphify-labs/graphify/graphify) (Wissensgraph-Komprimierung von Codebasen zur Reduktion von Kontext-Tokens)
- Architektur
  - [mermaid-expert (sickn33)](https://www.skills.sh/sickn33/antigravity-awesome-skills/mermaid-expert) (Generierung von Sequenz-, Architektur-, ER- und BPMN-nahen Prozessdiagrammen als Code für Doku und Abschlussarbeiten)
  - [c4-architecture](https://www.skills.sh/rmyndharis/antigravity-skills/c4-architecture-c4-architecture) (Systemkontext-, Container- und Komponentendiagramme nach dem C4-Modell)
  - [architecture-decision-records](https://www.skills.sh/wshobson/agents/architecture-decision-records) (Strukturierte Dokumentation von Trade-offs und Technologieentscheidungen als ADRs)
  - [api-design-principles (sickn33)](https://www.skills.sh/sickn33/antigravity-awesome-skills/api-design-principles) (Schnittstellenspezifikation an der Grenze zwischen Fachdomäne und Systemarchitektur, inkl. OpenAPI/REST- und Event-Contracts)
- UI-Design & Frontend
  - [SuperDesign.Dev](https://www.skills.sh/superdesigndev/superdesign-skill/superdesign) (UI-Komponenten- und Design-System-Prompts für konsistente Frontend-Generierung)
  - [frontend-design (Anthropic)](https://www.skills.sh/anthropics/skills/frontend-design) (vermeidet generische „AI-Slop“-Layouts zugunsten eigenständiger Designsysteme)
- Testing & Browser-Automation
  - [agent-browser (vercel-labs)](https://github.com/vercel-labs/agent-browser) (Headless-Browser-CLI und Skill für deterministische UI-Interaktion, Scraping und E2E-Verifikation durch Agenten)
  - [playwright-skill (lackeyjb)](https://github.com/lackeyjb/playwright-skill) (Generierung und Ausführung reproduzierbarer Playwright-E2E-Tests inkl. Selector-Best-Practices)
  - [browse.sh](https://browse.sh/)
- Entscheidungsfindung / Steel-Man the Opposition
  - [the-fool](https://www.skills.sh/jeffallan/claude-skills/the-fool) (konstruktive Gegenpositionen und Hinterfragen blinder Flecken)
  - [dissent](https://www.skills.sh/open-horizon-labs/skills/dissent) (systematischer Widerspruch gegen voreilige Architektur- oder Produktannahmen)
  - [devils-advocate](https://www.skills.sh/majesticlabs-dev/majestic-marketplace/devils-advocate) (strukturierte Risiko- und Schwachstellenanalyse aus Kritiker-Perspektive)
  - [gpt-taste](https://www.skills.sh/leonxlnx/taste-skill/gpt-taste) (qualitative Bewertung und Schärfung von Entwürfen, Texten und Designs)
  - [reasoning personas](https://clawhub.ai/artyomx33/skills/reasoning-personas) (Multi-Perspektiven-Analyse über definierte Denk-Rollen)
- Anti-Kontrollverlust: Quellcode-Verständnis und Architektur-Verständnis
  - [Rederive (EricJujianZou)](https://github.com/EricJujianZou/rederive) (Sokratisches Abfragen eigener oder fremder Repositories, um KI-generierten Code selbst durchdringen und erklären zu können)
- Microsoft Skills Ökosystem
  - [CAT Agent Skills](https://microsoft.github.io/cat-agent-skills/) (inkl. Community Skills)
  - [Built-By-Microsoft Agent Skills](https://microsoft.github.io/skills/) (ausschließlich offizielle Microsoft-Skills für Azure, .NET, M365 u. a.)

### Datenbanken, Git & DevOps-Grundlagen

- Datenbank-Design & Query-Optimierung
  - [postgres-best-practices (supabase)](https://www.skills.sh/supabase/agent-skills/supabase-postgres-best-practices) (Schema-Design, Index-Strategien, Row-Level Security und Query-Tuning)
- Git-Hygiene & Code-Review
  - [git-commit / pr-review (anthropics / obra)](https://github.com/obra/superpowers) (Saubere Conventional Commits, strukturierte Pull-Request-Beschreibungen und systematische Code-Reviews vor dem Merge)
- Cloud, Infrastructure-as-Code & Kubernetes
  - [terraform-skill (antonbabenko)](https://github.com/antonbabenko/terraform-skill) (Best Practices für modularen Terraform-/OpenTofu-Code, State-Handling und Sicherheits-Checks)
  - [kubernetes-specialist (jeffallan)](https://www.skills.sh/jeffallan/claude-skills/kubernetes-specialist) (Manifest-Design, RBAC-Härtung, NetworkPolicies und Troubleshooting für K8s-Cluster)

### KI, Data Engineering & Evaluation (MLOps / LLMOps)

- Prompt-, Agent- & Model-Evaluation
  - [promptfoo-evals (promptfoo)](https://www.skills.sh/promptfoo/promptfoo/promptfoo-evals) (Erstellung und Ausführung deterministischer LLM-Test-Suites, Red-Teaming und Modellvergleiche für Masterarbeiten oder Benchmarks; siehe auch *Enterprise – Release-Gates*)
  - [llm-evaluation (sickn33)](https://www.skills.sh/sickn33/antigravity-awesome-skills/llm-evaluation) (Systematische Evaluierung von RAG- und Agenten-Pipelines mit Metriken wie Faithfulness, Relevance und Latency)
- RAG, Vektordatenbanken & Wissensgraphen
  - [rag-implementation (sickn33)](https://www.skills.sh/sickn33/antigravity-awesome-skills/rag-implementation) (Architektur-Patterns für Chunking, Hybrid Search, Reranking und Quellen-Zitierung)
  - [graph-database (sickn33)](https://www.skills.sh/sickn33/antigravity-awesome-skills/graph-database) (Modellierung und Abfrage von Knowledge Graphs für GraphRAG-Ansätze)
- Datenanalyse & Reproduzierbarkeit
  - [exploratory-data-analysis (K-Dense-AI)](https://www.skills.sh/k-dense-ai/scientific-agent-skills/exploratory-data-analysis) (Automatisierte Struktur-, Verteilungs- und Ausreißer-Analyse für unbekannte Datensätze)
  - [data-visualization (K-Dense-AI)](https://www.skills.sh/k-dense-ai/scientific-agent-skills/data-visualization) (Publikationsreife Plots mit Matplotlib/Seaborn/Plotly inkl. sauberer Achsen- und Farb-Standards)

### Wirtschaftsinformatik, Produkt & Business Engineering

- Protagonist: [alirezarezvani](https://github.com/alirezarezvani/claude-skills/) ⭐
- Product Discovery, Strategy & Priorisierung
  - [product-discovery (alirezarezvani)](https://github.com/alirezarezvani/claude-skills/tree/main/product-team/skills/product-discovery) (Strukturierte Produkt-Discovery und Assumption Mapping)
  - [product-strategist (alirezarezvani)](https://github.com/alirezarezvani/claude-skills/tree/main/product-team/skills/product-strategist) (Produktvision, OKR-Ableitung und Quartalsplanung)
  - [product-manager-toolkit (alirezarezvani)](https://github.com/alirezarezvani/claude-skills/tree/main/product-team/skills/product-manager-toolkit) (Quantitative Feature-Bewertung u. a. mit RICE-Priorisierungs-Skripten)
- Requirements Engineering
  - [product-manager-toolkit (sickn33)](https://www.skills.sh/sickn33/antigravity-awesome-skills/product-manager-toolkit) (Erstellung strukturierter Product Requirements Documents / PRDs inkl. User Stories und Akzeptanzkriterien)
  - [product-manager-toolkit (sickn33)](https://www.skills.sh/sickn33/antigravity-awesome-skills/product-manager-toolkit) (User Story Mapping, Zerlegung in Agile Epics sowie Feature-Priorisierung via RICE/ICE)
- Enterprise Architecture Management (EAM) & Domänenmodellierung
  - [domain-modeling (mattpocock)](https://www.skills.sh/mattpocock/skills/domain-modeling) (Domänenmodellierung, Glossare, Bounded Contexts und Architecture Decision Records)
  - [architecture-designer (jeffallan)](https://www.skills.sh/jeffallan/claude-skills/architecture-designer) (System- und Applikationsarchitektur, Architekturentscheidungen / ADRs und Integrationsmuster)
- Business Case, Wirtschaftlichkeit & FinOps
  - [cloud-finops (alirezarezvani)](https://github.com/alirezarezvani/claude-skills/tree/main/engineering/skills/cloud-finops) (Cloud-Kostenallokation, Commitment-Coverage, Effective Savings Rate und Anomalie-Erkennung nach FOCUS)
  - [cfo-advisor (alirezarezvani)](https://github.com/alirezarezvani/claude-skills/tree/main/c-level-advisor/skills/cfo-advisor) (Finanzanalyse, Wirtschaftlichkeitsbetrachtung und Investitionsentscheidungen)

### Agentic Education

- Lehre & Lernen (allg.)
  - [mattpocock teach](https://www.skills.sh/mattpocock/skills/teach) ⭐ (didaktische Aufbereitung komplexer technischer Themen als mehrteiliger, dateibasierter Lern-Workspace mit verifizierten Quellen)
  - [Education Agent Skills (GarethManning)](https://github.com/GarethManning/education-agent-skills) ⭐ (evidenzbasierte Skill-Suite mit 165 Skills aus 20 Domänen – inkl. 13 Learner-Facing Coaching-Skills sowie Didaktik- und Prüfungsdesign-Skills für Lehrende)
- Sokratische Methoden
  - [socratic-tutor (Jane Street)](https://www.skills.sh/janestreet/agent_skills/socratic-tutor) (mäeutischer KI-Lerntutor mit Einstufungs-Diagnostik, Skill-Map von Level 0–5, Spaced Repetition und Abschlussprüfung ohne Vorsagen von Lösungen)
  - [socratic-learning (lexler)](https://www.skills.sh/lexler/skill-factory/socratic-learning) (strikter Frage-für-Frage-Tutor-Modus, der Lernende Schritt für Schritt zum eigenen Durchdenken zwingt)
  - [feynman (mbjornson)](https://github.com/mbjornson/feynman) (Lernen nach der Feynman-Methode über iterative Explain-Back-Loops, Lücken-Scoring 1–10 und gezieltes Nachschärfen)
- Informatik-spezifisches Lernen
  - [system-design-tutor (rogue-socket)](https://github.com/rogue-socket/system-design-tutor) (kurrikularer Architektur-Tutor mit SM-2 Spaced Repetition, Real-World-Postmortems und Hands-on-Übungen)

### Wissenschaft & Akademisches Arbeiten

- Protagonist: [K-Dense-AI](https://github.com/K-Dense-AI/scientific-agent-skills) (u. a. Research Methodology & Planning, Scientific Writing, Data Analysis & Visualization)
- Literaturrecherche & Synthese
  - [literature-review (K-Dense-AI)](https://www.skills.sh/k-dense-ai/scientific-agent-skills/literature-review) (Strukturierte Aufarbeitung von Forschungsständen, Identifikation von Research Gaps und Vergleichstabellen)
  - [citation-management (K-Dense-AI)](https://www.skills.sh/k-dense-ai/scientific-agent-skills/citation-management) (Prüfung und Formatierung von BibTeX-Einträgen, DOI-Verifikation gegen halluzinierte Quellen)
- Paper
  - [scientific-writing (K-Dense-AI)](https://www.skills.sh/k-dense-ai/scientific-agent-skills/scientific-writing) (Strukturierung nach IMRaD-Standard, präziser akademischer Stil ohne Füllwörter)
- Poster
  - [latex-posters (K-Dense-AI)](https://www.skills.sh/k-dense-ai/scientific-agent-skills/latex-posters) (Layout, Typografie und visuelle Hierarchie für wissenschaftliche Poster in LaTeX)
- Peer Review
  - [peer-review (K-Dense-AI)](https://www.skills.sh/k-dense-ai/scientific-agent-skills/peer-review) (Kritische Begutachtung eigener Kapitel aus Sicht eines strengen Konferenz-Reviewers vor der Abgabe)
- Anträge / Funding
  - [Venue Templates (K-Dense-AI)](https://www.skills.sh/k-dense-ai/scientific-agent-skills/venue-templates) (Formatierung für Konferenz-Templates wie IEEE, ACM, NeurIPS oder LNCS)
- Weitereführende Quellen: [Awesome Scientific Skills](https://github.com/InternScience/Awesome-Scientific-Skills)

### Office

- MS Office & Dokumente
  - Anthropic: [pdf](https://www.skills.sh/anthropics/skills/pdf), [pptx](https://www.skills.sh/anthropics/skills/pptx), [docx](https://www.skills.sh/anthropics/skills/docx), [xlsx](https://www.skills.sh/anthropics/skills/xlsx) (offizielle Skills zum Erstellen, Parsen und Bearbeiten von Office- und PDF-Dokumenten)
  - [ppt-master](https://www.skills.sh/hugohe3/ppt-master/ppt-master) (strukturierte Folienerstellung inkl. Layout- und Storytelling-Vorgaben)
- Quarto
  - [posit-dev/skills – quarto](https://github.com/posit-dev/skills/blob/main/quarto/README.md) (offizielle Quarto-Skills u. a. für `authoring`, `_brand.yml` für einheitliches Corporate/Course-Branding und `alt-text`)
  - [quarto-reporting (xjtulyc)](https://www.skills.sh/xjtulyc/awesome-rosetta-skills/quarto-reporting) (reproduzierbare Reports, Manuskripte und Präsentationen mit Quarto, Python/R, HTML, PDF, DOCX und Reveal.js)
  - [quarto-talks (alfredo-hs)](https://github.com/alfredo-hs/quarto-talks) (argumentationsgetriebene Vortragsfolien als Reveal.js-Decks auf Basis von Quarto / `.qmd`)
  - [presentation-builder (bgpopescu)](https://bgpopescu.net/teaching/agentic/lecture4.html) (erzeugt Quarto-Reveal.js-Decks aus Quellen/Papers mit Assertion-Titeln, „One Idea per Slide“-Regeln und Multi-Agent-Review)
  - [quarto-slide-deployer](https://mcpmarket.com/tools/skills/quarto-slide-deployer) (automatisiert Rendering sowie Sync von Quarto-Reveal.js-Slides, Beamer-PDFs und Assets z. B. für GitHub Pages)
- Reveal.js & HTML-Slides
  - [html-slides (claude-office-skills)](https://www.skills.sh/claude-office-skills/skills/html-slides) (interaktive HTML-Präsentationen mit `reveal.js`, Themes, Code-Highlighting und Speaker-Notes)
  - [revealjs-skill (ryanbbrown)](https://github.com/ryanbbrown/revealjs-skill) (Strukturplanung und Scaffolds für Reveal.js-Präsentationen inkl. Dividern und vertikalen Slide-Stacks)


### Enterprise: High-Compliance & High-Regulated

- Agentic Infrastructure, Protokolle & Sandboxing (Enterprise Runtime)
  - Standard-Protokolle & Tool-Anbindung:
    - [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) (Offener Standard zur kontrollierten Anbindung von Enterprise-Datenquellen, APIs und Tools an Agenten)
  - Isolierte Code-Ausführung & Sandboxes:
    - [E2B (Code Interpreter Sandbox)](https://github.com/e2b-dev/E2B) (Isolierte Firecracker-MicroVMs zur sicheren Ausführung von agentisch generiertem Code im Enterprise-Umfeld)
    - [Daytona](https://github.com/daytonaio/daytona) (Standardisierte, isolierte Dev- und Agent-Environments mit deterministischem Lifecycle-Management)
- Robustheit & Verifikation im SDD (Probabilistik vs. Determinismus)
  - Spezifikations-Challenger / Adversarial Red-Teaming:
    - [adversarial-spec](https://github.com/zscole/adversarial-spec) (Multi-Modell-Debatten-Plugin zur Härtung von PRDs und Tech-Specs gegen Lücken und Mehrdeutigkeiten)
    - [spec-harden](https://github.com/HDShinobi/spec-harden) (Iterativer Cross-Model-Review-Loop mit `ACCEPT`/`REBUT`-Zyklen bis zur Spec-Konvergenz)
    - [adversarial-reviewer](https://github.com/alirezarezvani/claude-skills/blob/main/engineering-team/skills/adversarial-reviewer/SKILL.md) (Rollenbasiertes Red-Teaming für Specs, Pläne und Code-Diffs mit Personas wie *Saboteur* oder *Security Auditor*)
    - [adversarial-review (noodle)](https://github.com/poteto/noodle) (Cross-Model-CLI-Review-Skill zur unabhängigen Gegenprüfung von Spezifikationen und Implementierungsplänen)
    - [adversarial-review (agent-tools)](https://github.com/fishstoryyy/agent-tools/blob/main/skills/adversarial-review/SKILL.md) (Fokus auf *Falsification*: sucht gezielt nach dem schnellsten Gegenbeweis und wörtlich ausnutzbaren Edge-Cases)
    - ggf. **Eigenbau**! Muster-Skill (`spec-challenger` / `SKILL.md` als Gegenmittel zum Verifikations-Paradoxon vor der Code-Generierung):
      - **Rolle:** Pedantischer Jurist & bösartiger Nutzer (*Adversarial Spec Auditor*), getrennt vom Generator-Kontext (frisches Kontextfenster).
      - **Auftrag:** Prüfe die vorliegende Spezifikation auf Mehrdeutigkeiten, implizite „eh klar“-Annahmen, fehlende Edge-Cases (Null/Empty, Race Conditions, Berechtigungen, Grenzwert-Überläufe) und widersprüchliche Anforderungen.
      - **Output-Format:** Nenne exakt 5 konkrete Szenarien, wie die Spec wörtlich so implementiert oder ausgenutzt werden kann, dass das System fachlich das Falsche tut oder abstürzt – jeweils inkl. konkretem Gegenbeispiel und präzisem Formulierungsvorschlag zur Härtung der Spec.
- Security, Threat Modeling & AppSec
  - Skills:
    - [ai-security (arcasilesgroup)](https://www.skills.sh/arcasilesgroup/ai-engineering/ai-security) (Vereinheitlichtes Security-Assessment für regulierte Umgebungen inkl. Semgrep-SAST, Dependency-Checks, Gitleaks und CycloneDX-SBOM mit CWE-Zuordnung)
    - [threat-modeling-expert (tomevault-io)](https://www.skills.sh/tomevault-io/skills-registry/threat-modeling-expert) (Strukturierte Bedrohungsanalyse nach STRIDE/PASTA, Attack Trees und Data-Flow-Prüfung in Architektur- und Designphasen)
    - [scanner-pipeline (briiirussell)](https://www.skills.sh/briiirussell/cybersecurity-skills/scanner-pipeline) (Orchestriert Repo-übergreifende Sicherheits- und Scanner-Pipelines inkl. Lockfile-Prüfung, Datenbank-/RLS-Checks und CI-Hardening)
    - [secrets-audit (briiirussell)](https://www.skills.sh/briiirussell/cybersecurity-skills/secrets-audit) (Gezielte Prüfung auf geleakte Credentials, API-Keys und Tokens mit maskierter Ausgabe ohne Klartext-Exfiltration)
  - Deterministische Tools & Regelwerke (CI/CD Pflicht-Gates):
    - [Trail of Bits – Security & Audit Rules](https://github.com/trailofbits) (Open-Source-Sicherheitsrichtlinien und Semgrep-Regelwerke als deterministische Prüfbasis; ergänzend zu den *Trail of Bits* Agent-Skills unter *Software Engineering*)
    - [Semgrep Rules Registry](https://semgrep.dev/r) (Deterministische statische Code-Analyse als harte Prüfinstanz gegen Security-Antipatterns und Secrets im CI/CD)
    - [Gitleaks](https://github.com/gitleaks/gitleaks) (Deterministisches CLI-Werkzeug für Secret-Scanning als Pflicht-Gate vor dem Merge)
    - [OSV-Scanner (Google)](https://github.com/google/osv-scanner) (Deterministisches CLI-Werkzeug für Dependency-Vulnerability-Checks inkl. Lockfiles als Pflicht-Gate vor dem Merge)
    - [Syft (Anchore)](https://github.com/anchore/syft) (Deterministischer CLI-Generator für CycloneDX-/SPDX-SBOMs als Supply-Chain-Nachweis in regulierten Releases)
- Deterministische Guardrails, PII-Schutz & Observability
  - Deterministische Guardrail- & Datenschutz-Tools:
    - [Microsoft Presidio](https://github.com/microsoft/presidio) (Deterministische Erkennung und Anonymisierung von personenbezogenen Daten / PII vor und nach LLM-Aufrufen)
    - [NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) (Programmierbare Input-/Output-Leitplanken zur Erzwingung von Topic-, Safety- und Compliance-Grenzen)
    - [LlamaFirewall (Meta)](https://github.com/meta-llama/PurpleLlama) (Deterministische Schutzschicht gegen Prompt Injections, unsicheren Code und Datenabfluss in Agent-Pipelines)
  - Observability & Audit-Trails:
    - [OpenTelemetry GenAI Semantic Conventions](https://github.com/open-telemetry/semantic-conventions-genai) (Herstellerneutraler Standard für Tracing, Token-Tracking und Revisionssicherheit von Agent-Workflows)
    - [Langfuse](https://github.com/langfuse/langfuse) (Open-Source LLM-Engineering-Plattform für Tracing, Prompt-Versionierung und Audit-Logs)
- Regulatory Compliance, Datenschutz & Governance (DSGVO / ISO 27001 / SOC 2 / EU AI Act)
  - Skills:
    - [compliance-testing (mejbaurbahar)](https://www.skills.sh/mejbaurbahar/software-tester-skills/compliance-testing) (Prüfungen für DSGVO/CCPA-Betroffenenrechte, HIPAA, PCI-DSS, SOC 2, ISO 27001, Barrierefreiheit und Audit-Logging)
    - [managing-third-party-vendor-risk (mukul975)](https://www.skills.sh/mukul975/anthropic-cybersecurity-skills/managing-third-party-vendor-risk) (Bewertung von Drittanbietern anhand von SOC-2-Type-II-, ISO-27001-Nachweisen sowie Datenschutz- und Auftragsverarbeitungsanforderungen)
    - [ai-governance (poorvith-mp)](https://www.skills.sh/poorvith-mp/skills-legal/ai-governance) (Einordnung nach EU-AI-Act-Risikoklassen, Transparenzpflichten, Human-in-the-Loop-Anforderungen und Abgleich mit NIST AI RMF)
    - [ai-governance (arcasilesgroup)](https://www.skills.sh/arcasilesgroup/ai-engineering/ai-governance) (Governance-Checks für regulierte Umgebungen inkl. Compliance-Modus, Risk-Acceptance mit TTL und formalen Audit-Reports)
  - Assessment- & Referenz-Tools:
    - [EU AI Act Compliance Checker (Future of Life Institute)](https://artificialintelligenceact.eu/assessment/eu-ai-act-compliance-checker/) (Interaktiver Web-/GUI-Check für Risikoklassifizierung, Transparenz- und Human-Oversight-Anforderungen)
- Deterministische Verifikation, Policy-as-Code & Release-Gates
  - Skills:
    - [policy-as-code-runner (testland)](https://www.skills.sh/testland/qa/policy-as-code-runner) (Erstellt und erzwingt benutzerdefinierte OPA-Policies im CI für Kostenlimits, Pflicht-Tags und Security-Baselines)
    - [managing-opa (cloudthinker-ai)](https://www.skills.sh/cloudthinker-ai/cloudskills/managing-opa) (Verwaltung und Prüfung von OPA-Policies, Gatekeeper-Constraints und Rego-Regeln)
    - [release-rulez (spillwavesolutions)](https://www.skills.sh/spillwavesolutions/agent_rulez/release-rulez) (Strukturierter Release- und Hotfix-Ablauf von Vorbereitung über Ausführung und Verifikation bis zur Freigabe in regulierten Umgebungen)
  - Deterministische Tools:
    - [Open Policy Agent (OPA / Rego)](https://www.openpolicyagent.org/) (Deterministische Policy-as-Code-Engine für Configs, Kubernetes, Terraform und CI/CD-Freigabegates)
    - [Conftest](https://www.conftest.dev/) (CLI-Werkzeug zur Prüfung strukturierter Konfigurationsdateien gegen OPA/Rego-Policies)
    - [Promptfoo](https://github.com/promptfoo/promptfoo) (CLI- und Web-UI-Werkzeug für reproduzierbare LLM-Eval-Suites, Red-Teaming und Regression-Checks gegen Golden Datasets vor Releases)

### Sonstiges

- Informatiker-Humor & Output-Stile
  - [gilfoyle](https://www.skills.sh/axiomhq/gilfoyle/gilfoyle) (zynische Code-Reviews im Stil von Bertram Gilfoyle)
  - [caveman](https://www.skills.sh/juliusbrussee/caveman/caveman) (extrem verknappte, token-sparende „Why waste time say lot word“-Antworten)



## Vibe Testing Werkzeuge

- [RobotFramework](https://robotframework.org/) als Testökosystem, da dessen Testbeschreibungen sehr natürlichsprachlich sind
- [Harness AI Test Automation](https://www.harness.io/products/ai-test-automation)
- [testRigor](https://testrigor.com/) (free for public open source)
- Teilaspekt von [Qodo Gen](https://www.qodo.ai/products/qodo-gen/)
- Java-centric: [diffblue](https://www.diffblue.com/)
- Webartikel: Vibe Testing [with Playwright](https://timdeschryver.dev/blog/vibe-testing-with-playwright)

## Vibe Hacking Werkzeuge

- Vibe Pentesting
	- Local/CLI: [vulnhuntr](https://github.com/protectai/vulnhuntr)
	- Cloud/GUI: [Vibe Coding Penetration Tester](https://github.com/firetix/vibe-coding-penetration-tester) (cf. [vibehack.io](http://vibehack.io/)), [ZeroThreat](https://zerothreat.ai/)

## Vibe Science Werkzeuge

- Vibe Wissensaufbau (Quellengebunden / Academic Mode): **[Perplexity Academic](https://www.perplexity.ai/academic)** ⭐, [SciSpace](https://scispace.com/)
- Vibe Literaturrecherche: **[Connected Papers](https://www.connectedpapers.com)** ⭐, [ResearchRabbit](https://www.researchrabbit.ai/), [Open Knowledge Maps](https://openknowledgemaps.org/), [Consensus](https://consensus.app/search/), [Undermind](https://www.undermind.ai/)
- Quellengebundene Wissensbasis & Synthese
	- Einordnung: high-accuracy retrieval augmented generation (RAG) on PDFs, text files, and office documents
	- Cloud:
		- [NotebookLM](https://notebooklm.google.com/)
	- CLI/TUI:
		- [PaperQA2](https://github.com/Future-House/paper-qa) – Open-Source-RAG-Agent für wissenschaftliche PDFs mit Fokus auf Zitationspräzision
- Deep Research Agents
	- Cloud:
		- Stanford **[STORM](https://storm.genie.stanford.edu/)** ⭐ (Storm, Co-STORM, Data-STORM)
	- Skills:
		- **[GPT Researcher](https://www.skills.sh/assafelovic/gpt-researcher/gpt-researcher)** ⭐: Deep Research
		- [K-Dense Scientific Agent Skills](https://github.com/k-dense-ai/scientific-agent-skills): validierte wissenschaftliche Skills und Datenbank-Workflows (Biologie, Chemie, Medizin u. a.)
		- [KalarisLabs Research Agent Skills](https://github.com/kalarislabs/research-agent-skills): Skills für Systematic Reviews, Zitations-Verifikation (Crossref/arXiv) und Journal-Checklisten
		- [Orchestra AI Research Skills](https://github.com/Orchestra-Research/AI-Research-SKILLs): 98 Open-Source-Skills für autonome ML-/KI-Forschung von Ideation bis LaTeX-Paper
		- [Academic Deep Research Skill](https://github.com/kesslerio/academic-deep-research-skill): Skill für mehrstufige Tiefenrecherche mit Checkpoints und APA-Zitationen
	- CLI/TUI:
		- K-Dense BYOK [Kady](https://github.com/k-dense-ai/k-dense-byok)
	- Web/Self-Hosted:
		- [GPT Researcher](https://github.com/assafelovic/gpt-researcher) – Autonomer Deep-Research-Agent (inkl. MCP-Server und Skill-Integration)
		- Stanford [STORM](https://github.com/stanford-oval/storm) (Storm, Co-STORM, Data-STORM)
- LaTeX & Typst: [**SciPen Studio**](https://github.com/scipenai/scipen-studio) ⭐ (AI-first academic writing IDE for LaTeX & Typst), [**Texpile**](https://texpile.com/docs/ai-assistant) ⭐ (LaTeX & Typst editor and MCP integration; delegates AI work to existing agents)
- Weiterführende Quellen:
	- [awesome lit-review-agent-tools](https://github.com/brycewang-stanford/lit-review-agent-tools)
	- [Georgetown Univ.-Bib. Liste](https://guides.library.georgetown.edu/ai/tools)
	- Ithaka S+R [Generative AI Product Tracker](https://sr.ithaka.org/our-work/generative-ai-product-tracker/) (for postsecondary faculty or students, for teaching, learning, or research activities)
	- Traditionelle Werkzeuge: Schwesterseite [Awesome Thesis » Literaturrecherche & Wissensaufbau](https://github.com/cyberlytics/awesome-thesis-tools#literaturrecherche--wissensaufbau)


## Prompting Werkzeuge

Selbst wenn de Verwendung von generativer KI zur Text-Erstellung Ihrer Abschlussarbeit Ihnen ggf. untersagt sein sollte: Dennoch können Sie sich die diversen Werkzeuge zu Nutzen machen, bspw. als persönlicher KI Tutor.

- Chatbots (aka Answer-Engines, in Ggbst. zu Search-Engines):
	- Empfohlen: [**perplexity**.ai](https://www.perplexity.ai/) ⭐ (mit „Focus: Academic“)
	- Weitere Nennenswerte: Anthropic **[Claude](https://www.anthropic.com)**, Google [Gemini](https://gemini.google.com/), OpenAI [ChatGPT](https://openai.com/blog/chatgpt/), Meta [Llama](https://llama.meta.com/), [HuggingChat](https://huggingface.co/chat/), Opera [Aria](https://www.opera.com/features/aria), [character.ai](https://beta.character.ai/), …
	- KI-Suche (Hybirdform von LLMs und Search-Engines)
		- [**you**.com](https://you.com/), [Andi](https://andisearch.com), Microsoft [Bing](https://bing.com/new), OpenAI [SearchGPT](https://openai.com/index/searchgpt-prototype/), …
	- **Drucken** von ganzen Chatbot-Konversationen? Bemerkenswert holprig! Empfehlung: **[GoFullPage](https://www.google.com/search?q=GoFullPage)** ⭐
		- Details: per PC/Laptop [Webzugriff auf die Konversation](https://chatgpt.com/) + Firefox Addon [GoFullPage](https://addons.mozilla.org/en-US/firefox/addon/gofullpage-screenshot/) bzw. Chrome Extension [GoFullPage](https://chromewebstore.google.com/detail/gofullpage-full-page-scre/fdpohaocaechififmbbbbbknoalclacl)
	- Prompting-Apps und -**Desktop-Anwendungen**? Fast alle Frontier-Anbieter bieten das! (Das Drucken ist darin aber auch nicht besser.)
- AI-enabled Browser: Perplexity [Comet](https://comet.perplexity.ai/), [Sigma](https://www.sigmabrowser.com/), [Fellou](https://fellou.ai/), Arc [Max](https://arc.net/max), Opera [Aria](https://www.opera.com/de/features/aria), Microsoft Edge+Copilot
	- Mac-only: [Dia](https://www.diabrowser.com/)
	- Disbling AI features in Browsers: [Just the Browser](https://justthebrowser.com/)
- Als Extension:
	- in Browsern:
		- Grammatik: [LanguageTool](https://languagetool.org/de/chrome)
		- LLM u.a. für GMail: [Halist AI](https://chromewebstore.google.com/detail/halist-ai/fbpfkdadaghhgfcnaljbkjmfaaclohdb)
		- Weitere Referenzen: [Tooltivity-Liste](https://tooltivity.com/categories/ai)
	- in Thunderbird:
		- [ThunderAI](https://addons.thunderbird.net/en-US/thunderbird/addon/thunderai/)
- Desktop-Apps / AI Tool Installer:
	- Universell: **[pinokio](https://pinokio.computer/)** ⭐, [SEAIT](https://github.com/diStyApps/seait/)
- Text-to-Text:
	- BYOK Chat-/RAG-Systeme, bspw. für Bring-Your-Own-Key via [BayernKI/FAU](https://hpc.fau.de/request-llm-api-key/), [GDWG](https://docs.hpc.gwdg.de/services/ai-services/chat-ai/models/index.html) oder Jülich [Blablador](https://blablador.fz-juelich.de/):
		- Chat-/RAG-Systeme: **[Conduit](https://github.com/runningpixels/conduit)** ⭐, **[Cherry Studio](https://cherry-ai.com/)** ⭐, [Witsy](https://witsyai.com/), [AnythingLLM](https://anythingllm.com/download), [Msty](https://msty.app/), Nomic [gpt4all](https://github.com/nomic-ai/gpt4all), [Jan AI](https://jan.ai)
			- Alle können RAG-artig Dokumente als Knowledge Base integrieren (ähnlich NotebookLM)
			- Conduit kann im Kontext eines lokalen Verzeichis arbeiten ⭐ (derzeit nur [ausgewählte Dateiformate](https://conduitllm.com/use-cases/chat-with-documents.html))
			- Conduit hat die beste Flow/Automation Integration (Scheduled Jobs und Event-triggered Jobs)
			- Cherry Studio hat die beste automatische Ableitung von verfügbaren Modellen, mit Icons über deren Capabilities
			- Cherry Studio hat als einzigstes einen Text-to-Image Tab für Bildgeneration (BYOK mit OpenAI-API-kompatiblen Endpoints)
			- Cherry Studio und AnythingLLM haben bie beste Voice Integration mit Windows Bordmitteln oder mit integrierten lokallen Modellen
			- Cherry Studio, Witsy und AnythingLLM haben exzellente Skill und MCP Integration (OBACHT: Conduit noch OHNE Skills)
			- Witsy ist leider NICHT brauchbar für größere Generierungsaufgaben
				- Witsy hat einen Deep Research Modus (konfigurierbar per Witsy-driven oder LLM-Driven Vorgehen)
				- Witsy hat eine python-Integration (in Plugins aktivierbar)
				- Witsy unterstützt Text-to-Image und Text-to-Video per API-Anbindung
		- Chat-only (relativ simpel): [Chatbox CE](https://chatboxai.app/)
		- Office-Files-Generation: **[Conduit](https://github.com/runningpixels/conduit)** ⭐, **[GenOffice](https://genoffice.ai/)** ([github](https://github.com/genspark-ai/genoffice)) ⭐
			- OBACHT: vorhandene DOCX/PPTX generieren/überarbeiten/kürzen? Per **Coding Harness**!! (Marktführer: Claude CLI oder GitHub Copilot. BYOK/GUI: [VS Code](https://code.visualstudio.com/blogs/2026/06/18/byok-vscode), [Hermes Desktop](https://hermes-agent.nousresearch.com/), [PiCove](https://github.com/Skitre/PiCove) , [Cline Desktop](https://cline.bot/desktop), [AiderDesk](https://github.com/magiksoft/aider-desk), [OpenCode](https://opencode.ai/), [Factory Desktop](https://factory.com/product/desktop), [TRAE](https://www.trae.ai/). BYOK/TUI: [Claude CLI](https://docs.anthropic.com/en/docs/agents-and-tools/claude-cli), [aider](https://aider.chat/), [Cline CLI](https://github.com/cline/cline), [droid](https://factory.com/product/cli), [Hermes Agent CLI](https://github.com/nousresearch/hermes-agent), [Pi](https://github.com/earendil-works/pi)/[omp](https://omp.sh/)/[Oh-my-Pi](https://github.com/can1357/oh-my-pi))
			- Conduit hat die beste strukturierte Dokumenterstellung (docx/md)
			- Conduit hat die beste strukturierte Folienerstellung (html) inkl. integriertem Folieneditor
			- Conduit kann im Kontext eines lokalen Verzeichnis arbeiten ⭐ (bspw. pptx generieren, durch explizites Prompting)
			- GenOffice hat den besten integrierten Editor ⭐
	- Local-AI Chat-/RAG-Systeme:
		- (Obige BYOK-Systeme haben i.d.R. auch Local-AI Support...!)
		- Desktop/Local/Offline: **[LM Studio](https://lmstudio.ai/)** ⭐ \[**choco install lm-studio**\], [Jan AI](https://jan.ai) \[**choco install jan**\] und andere
			- Local [OpenAI-compatible API](https://platform.openai.com/docs/api-reference/chat) Server: [LM Studio OpenAI-compatible API server](https://lmstudio.ai/docs/api/openai-api), [vLLM OpenAI-compatible API Server](https://docs.vllm.ai/en/latest/serving/openai_compatible_server.html), [Msty Local AI Service](https://docs.msty.app/how-to-guides/make-local-ai-service-available-on-the-network), [gpt4all API Server](https://docs.gpt4all.io/gpt4all_api_server/home.html), [Jan.ai Cortex Local API Server](https://cortex.so/docs/quickstart/) ([API](https://cortex.so/api-reference/))
				- Docker: [LocalAI](https://localai.io/): Local family AI, full-stack = All-in-One: LLMs, Text to Speech, Speech to Text, Function calling, Image generation, Embedding server
			- Let LLMs run code locally: [Open Interpreter](https://github.com/OpenInterpreter/open-interpreter)
		- WebUI/Local/Offline: **[Open WebUI](https://openwebui.com/)** ⭐, [LibreChat](https://github.com/danny-avila/LibreChat), [LobeChat](https://github.com/lobehub/lobe-chat), [SillyTavern](https://github.com/SillyTavern/SillyTavern)
			- Special Interest #1 Coding: [Text Generation WebUI](https://github.com/hermannklie/text-generation-webui)
		- Embedded/Local/Offline: [vLLM](https://github.com/vllm-project/vllm)
	- Desktop/Cloud-only/Online: **[Noi](https://github.com/lencx/Noi)**
	  - Single Vendor: Unofficial **[ChatGPT Desktop](https://github.com/lencx/ChatGPT)** \[**choco install chatgpt**\], Official **[Claude Desktop](https://claude.ai/download)** \[**choco install claude**\], Official **[Perplexity Windows App](https://apps.microsoft.com/detail/xp8jnqfbqh6pvf)** (sowie Unofficial Inulute [Perplexity AI Desktop](https://pplx.inulute.com/download/))
	- more: [basran](https://github.com/hyperonym/basaran), [LocalAI](https://github.com/mudler/LocalAI), [Xorbits Inference](https://github.com/xorbitsai/inference) 
	- Data Science
		- [**WolframAlpha** Chat Notebooks in der Wolfram Cloud](https://www.wolframcloud.com/) ⭐ ([Anleitung](https://writings.stephenwolfram.com/2023/06/introducing-chat-notebooks-integrating-llms-into-the-notebook-paradigm/))
	- Summarizer
		- Ask your Document: [AskYourPDF](https://askyourpdf.com), [ChatPDF](https://www.chatpdf.com/), [PDF.ai](https://pdf.ai/), …
		- DIY-Helfer
			- Prompt Splitter: [chatgpt-**prompt-splitter**](https://chatgpt-prompt-splitter.jjdiaz.dev) für großen Text-Input (derzeit sind nur Chunks von jeweils ein paar Tausend Zeichen erlaubt)
			- Text-Extraktion aus PDF: **pdftotext** aus den [xpdf-utils](http://www.xpdfreader.com) \[**choco install xpdf-utils**\]
		- YouTube Summarizer (mittels GPT): **[Glasp](https://glasp.co/youtube-summary)**
- Text-to-…: ([Auswahlhilfe](https://llmselector.vercel.app/))
	- Text-to-Code Prompting Werkzeuge (OBACHT: Coding Harnesses für Vibe Coding bzw. Agentic AI? siehe OBEN!)
		- Desktop/Local/Offline: [Msty](https://msty.app/), [LM Studio](https://lmstudio.ai/)
		- WebUI/Local/Offline: [bolt.diy](https://github.com/stackblitz-labs/bolt.diy), [autogpt](https://agpt.co/)
		- Cloud/freemium: [DeepSeek Chat](https://chat.deepseek.com/), Online [Eden AI](https://www.edenai.co/), [uvm.](https://codesubmit.io/blog/ai-code-tools/)
		- Nennenswerte andere Dev-Tools: [dir-assistant](https://github.com/curvedinf/dir-assistant)
		- Weiterführende Referenzen: [Awesome AI-Powered Developer Tools](https://github.com/jamesmurdza/awesome-ai-devtools) | [Awesome Code-AI](https://github.com/sourcegraph/awesome-code-ai)
	- Text-to-SQL:
		- Foundational Models: [DuckDB NSQL](https://github.com/NumbersStationAI/DuckDB-NSQL)
		- Tutorials: AWS Machine Learning [Build a robust text-to-SQL solution ](https://aws.amazon.com/de/blogs/machine-learning/build-a-robust-text-to-sql-solution-generating-complex-queries-self-correcting-and-querying-diverse-data-sources/), LlamaIndex [Text-to-SQL Guide with Jupyter](https://docs.llamaindex.ai/en/stable/examples/index_structs/struct_indices/SQLIndexDemo/), IBM Watson [Generating SQL from text with LLMs](https://developer.ibm.com/tutorials/awb-text-to-sql-using-llms/)
	- Text-to-Image:
		- Desktop/Hybrid-Local/BYOK:
			- **[GenOffice](https://genoffice.ai/)** ⭐ ([github](https://github.com/genspark-ai/genoffice))sowie
			- **[ArtCraft IDE for Artists](https://getartcraft.com/studio)** ⭐ ([github](https://github.com/storytold/artcraft))
			- **[Witsy](https://witsyai.com/)** ⭐: its Paint / Image Generation tab is one of the few native Windows desktop interfaces built specifically to handle non-DALL-E OpenAI-compatible image models (like Qwen-Image, Flux, and Kolors)
		- Desktop/Local/Offline: Lykos **[Stability Matrix](https://lykos.ai/downloads)** ⭐ (Tutorial: [Using FLUX.1 locally](https://www.kdnuggets.com/using-flux-1-locally))
			- Stability Matrix ist ein 1-Stop-Shop für alle anderen Werkzeuge wie bspw.: Stable Diffusion WebUI [Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) bzw. [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge), [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
			- Disclaimer: Manche Text-to-Image Werkzeuge benötigen (Stand 2025) eine NVidia RTX als Hardware-Voraussetzung
			- Bonus-Hinweis: Für Stable Diffusion WebUI, und dessen Derivate, kann man dessen REST-API (aka **sdapi**) mit dessen Kommandozeilenparameter `--api` aktivieren
				- Diesen `--api` Parameter kann man auch in Stability Matrix (unter dessen `Launch Options` für Stable Diffusion WebUI) leicht ergänzen (per `Extra Launch Arguments`)
				- Die aktivierte **sdapi** läuft dann bspw. unter http://127.0.0.1:7860/sdapi/v1/txt2img
		- WebUI/Local/Offline: [MFLUX-WWebUI](https://github.com/CharafChnioune/MFLUX-WEBUI)
		- Cloud/freemium-with-API: [Playground](https://playground.com/design/pricing), [PicoGen](https://picogen.io/), [Pollinations AI](https://pollinations.ai/)
		- Cloud/freemium: [Deep Dream Generator](https://deepdreamgenerator.com/) ([old version](https://deepdreamgenerator.com/generator?old-tools=1)), [Dezgo](https://dezgo.com/text2image/sdxl), [Yeri AI (formerly Stable Diffusion Online)](https://yeri.ai/) (10img/d; mit Wasserzeichen), [NightCafe](https://creator.nightcafe.studio/), [WPimages](https://www.wpimagines.com/), [AI Image Generator](https://www.aiimagegenerator.org/), [uvm.](https://easywithai.com/best-free-ai-image-generators/)
		- Cloud/€€€/Subscriptions: **[OpenArt](https://openart.ai/create)** ⭐, [fal](https://fal.ai/), [dreamina](https://dreamina.capcut.com/ai-tool/home/?type=image), OpenAI [**DALL·E** 2](https://labs.openai.com/waitlist), **[Midjourney](https://www.midjourney.com/)**, [craiyon](https://www.craiyon.com/) (früher: „DALL·E mini“), Google [Imagen](https://imagen.research.google/), Adobe [Firefly](https://www.adobe.com/products/firefly.html) …
	- Text-to-Video: [synthesia](https://www.synthesia.io), [dreamina](https://dreamina.capcut.com/ai-tool/home/?type=video), [kaiber.ai](https://kaiber.ai), … , China: [Kling](https://kling.kuaishou.com/en)
		- Desktop/Hybrid-Local/Multi-Cloud: **[ArtCraft IDE for Artists](https://getartcraft.com/studio)** ([github](https://github.com/storytold/artcraft)), (€:) [CSuite](https://csuite.so/)
		- WebUI/Local/Offline: [CogStudio](https://github.com/pinokiofactory/cogstudio), [FramePack](https://github.com/lllyasviel/framepack), [FP-Studio](https://docs.framepackstudio.com/), [Wan](https://wan.video/)
	- Text-to-Slides:
		- Desktop/Hybrid-Local/BYOK: **[GenOffice](https://genoffice.ai/)** ([github](https://github.com/genspark-ai/genoffice)) ⭐
		- Cloud: **[Gamma](https://gamma.app/)** ⭐, [Felo Slides](https://felo.ai/agents/felo-slides-qP4dLw7kMv9ZuG5FnX8cH1), [SlidesPilot](https://www.slidespilot.com/), [SlideSpeak](https://slidespeak.co/), [ChatBA](https://www.chatba.com/), [Presentation Intelligence](https://www.pi.inc/), [Slidesgo](https://slidesgo.com/), …
		- Academic: [ChatSlide](https://chatslide.ai/) (formerly: DrLambda)
		- Local: «tbd» ([AutoPresent](https://github.com/para-lost/AutoPresent))
	- Text-to-Visuals (for presentations): [Napkin AI](https://app.napkin.ai/)
	- Text-to-Quiz: [Quizalize](https://app.quizalize.com/pricing), …
	- Text-to-Speach (TTS): [NaturalReader](https://www.naturalreaders.com/online/), [TTSMaker](https://ttsmaker.com/), [Murf.AI](https://murf.ai/text-to-speech), …
	- Text-to-Sound:
		- Cloud: [boomy](https://boomy.com/), [Suno AI](https://app.suno.ai/), [Vocaloid](https://www.vocaloid.com/en/vocaloid6/), Google [Instrument Playground](https://artsandculture.google.com/experiment/instrument-playground/8QFo2oQr2uT3pg?hl=en), …
		- WebUI/Local/Offline: [ACE-Step](https://github.com/ace-step/ACE-Step), [YuE](https://github.com/multimodal-art-projection/YuE)
	- Text-to-3D / Image-to-3D: [csm.ai](https://www.csm.ai) (zzgl. €: [3D AI Studio](https://www.3daistudio.com))
	- AI-Suites/API-centric/Pay-as-you-Go: **[Fireworks AI](https://fireworks.ai/)**, [Replicate](https://replicate.com/)
	- Weiterführende Referenzen: [There is an AI for that](https://theresanaiforthat.com/most-saved/) | [There's an AI](https://theresanai.com/)
- IT-Security:
	- [WormGPT](https://thehackernews.com/2023/07/wormgpt-new-ai-tool-allows.html)
- Prompt Builder:
	- Cloud: gptforwork [OpenAI GPT prompt generator](https://gptforwork.com/tools/prompt-generator)
- Prompting Desktop Integration:
	- [Razer AI Launcher](https://mysupport.razer.com/app/answers/detail/a_id/15016) (Benötigt Razer Maus; Prompt Launcher ist dann Teil von **Synapse**)
	- [Logi AI Prompt Builder](https://www.logitech.com/software/logi-ai-prompt-builder.html) (Benötigt Logitech Maus; Prompt Builder ist dann Teil von **Logi Options+**)
	- Weiterführende Quellen: [Awesome **ChatGPT Prompts**](https://github.com/f/awesome-chatgpt-prompts)
- Weiterführende Quellen
	- Werkzeugsammlungen: **[FutureTools](https://www.futuretools.io)** | [Awesome AI Tools](https://tools.awesomechatgpt.com) #1 | [Awesome AI Tools](https://github.com/mahseema/awesome-ai-tools) #2 | Altern [Awesome AI Tools](https://github.com/mahseema/awesome-ai-tools) #3 | [Awesome Generative AI](https://github.com/steven2358/awesome-generative-ai) #1 | [Awesome Generative AI](https://github.com/filipecalegario/awesome-generative-ai) #2 | [Awesome AGI](https://github.com/EmbraceAGI/Awesome-AGI) | [Awesome GPT](https://github.com/formulahendry/awesome-gpt) | [Awesome GPT-4](https://gpt4.tools) | [Awesome Bots](https://github.com/DopplerHQ/awesome-bots)
- LLM-Anbieter mit Query-Web-API (q=%s):
	- Incognito / ohne Anmeldung:
		- Perplexity:       https://www.perplexity.ai/search?q=%s
		- ChatGPT:          https://chatgpt.com/?q=%s
		- Scira:            https://scira.ai/?q=%s
		- Grok/xAI:       https://grok.com/?q=%s
	- Nur angemeldet:
		- Claude:           https://claude.ai/new?q=%s
		- Mistral Le Chat:  https://chat.mistral.ai/chat?q=%s

## Bildmaterialien Werkzeuge

- Kostenlose bzw. lizenzfreundliche Bildmaterialien: vgl. Schwesterseite [awesome-thesis-tools » Bildmaterialien](https://github.com/cyberlytics/awesome-thesis-tools#bildmaterialien)
- AI-rendered Illustrations/Art:
	- Prompt Galleries (Prompts und deren AI-generierten Bilder): **[PromptHero](https://prompthero.com/)**, **[Playground AI](https://playgroundai.com/)**
	- Unterstützung bei der Prompt Generation: **[NightCafe](https://nightcafe.studio/)**, **[promptoMANIA](https://promptomania.com/prompt-builder/)**
	- Von Unternehmen mit Marktführerschaften: [**Adobe** Firefly](https://firefly.adobe.com/), [**Microsoft** Designer](https://designer.microsoft.com/), ([**Google** Imagen](https://imagen.research.google/) in Vorbereitung)
	- Open Source: **[OpenArt](https://openart.ai/create)** ⭐ ([github](https://github.com/OpenArt-AI)), **[Stable Diffusion](https://huggingface.co/spaces/stabilityai/stable-diffusion)** als free cloud UI via Huggingface Space (eigentliches [KI-Modell](https://github.com/CompVis/stable-diffusion) auf GitHub) by [stability.ai](https://stability.ai/) + [runway](https://runwayml.com/) sowie darauf basierend **[Lexica](https://lexica.art/)**
		- Kommandozeilenwerkzeug: **[imaginAIry](https://github.com/brycedrennan/imaginAIry)**
	- Closed Source: **[craiyon](https://www.craiyon.com/)** (früher: „DALL·E mini“), per Warteliste: [OpenAI DALL·E 2](https://labs.openai.com/waitlist)
		- (€:) **[Midjourney](https://www.midjourney.com/)** ([Anleitung](https://docs.midjourney.com/docs/midjourney-discord); benötigt [Discord](https://discord.com/download); [Pricing](https://docs.midjourney.com/docs/plans))
	- Other: **[artbreeder](https://www.artbreeder.com/)** (formerly known as GANbreeder), **[Lensa](https://play.google.com/store/apps/details?id=com.lensa.app)** (u.a. für AI-Avatare)
	- Stark limitierte kostenlose Angebote: [stockimg.ai](https://stockimg.ai/), [runway](https://runwayml.com/)
	- Disclaimer: [Rule 34](https://en.wikipedia.org/wiki/Rule_34) zzgl. Kürzelkunde [NSFW](https://en.wikipedia.org/wiki/Not_safe_for_work)
	- Weiterführende Quellen: [TopAi.tools](https://topai.tools/) | [Prompt-Werkzeug-Liste auf reddit](https://www.reddit.com/r/StableDiffusion/comments/xcrm4d/useful_prompt_engineering_tools_and_resources/)
- AI-rendered Infographics (mit Texten!):
	- [Ideogram](https://ideogram.ai/)
- AI Image Upscaler
	- **[upscayl](https://upscayl.org/)** ⭐ ([github](https://github.com/upscayl/upscayla)) basierend auf ESRGAN/Real-ESRGAN

## Sprach-Werkzeuge

- Diktate & Transkription
	- Commercial/Vendor-lock-in: [Wispr Flow](https://wisprflow.ai/), [Superwhisper](https://superwhisper.com/), [MacWhisper](https://goodsnooze.gumroad.com/l/macwhisper), [Granola](https://www.granola.ai/)
	- FOSS / Local-AI: **[Handy](https://github.com/cjpais/Handy)** ⭐ (Live-Diktate), **[Buzz](https://github.com/chidiwilliams/buzz)** ⭐ (Datei- & Batch-Transkription)
- Dubbing & Simultanübersetzung
	- Commercial/Vendor-lock-in: [HeyGen](https://www.heygen.com/), [Rask AI](https://www.rask.ai/), [Camb.ai](https://www.camb.ai/), [DeepL Voice](https://www.deepl.com/products/voice)
	- BYOK / Local-AI: Krillin **[OpenCreator](https://github.com/krillinai/OpenCreator)** ⭐, [VideoLingo](https://github.com/Huanshere/VideoLingo), [pyVideoTrans](https://github.com/jianchang512/pyvideotrans)
- Voice Studios (Cloning, Design, TTS & Narration)
	- Commercial/Vendor-lock-in: [ElevenLabs](https://elevenlabs.io/) (u. a. [ElevenLabs Agents](https://elevenlabs.io/app/agents), bspw. Template [Voice Reading Companion](https://elevenlabs.io/app/agents/templates/tmpl_9801kywj08qwfr0s7bn7522efp3t)), [Cartesia](https://cartesia.ai/), [PlayHT](https://play.ht/), [Hume AI](https://www.hume.ai/), [Murf AI](https://murf.ai/)
	- BYOK / Local-AI: **[VoiceStudio](https://voicestudio.sh/)** ⭐ ([GitHub](https://github.com/debpalash/VoiceStudio); früher: OmniVoice Studio) `[choco install voicestudio]`, basierend auf Xiaomi [OmniVoice](https://github.com/k2-fsa/OmniVoice), **[Voicebox](https://github.com/jamiepine/voicebox)** ⭐, [Applio](https://github.com/IAHispano/Applio) (RVC/Voice Conversion)

## AI Detectors / High-Tech Plagiarism

- AI **Text** Detektoren
	- **[Pangram](https://www.pangram.com/dashboard)** ⭐, [ZeroGPT](https://www.zerogpt.com/), [CopyLeaks AI Content Detector](https://copyleaks.com/ai-detector), [Originality.ai](https://originality.ai/), [QuillBot AI Detector](https://quillbot.com/ai-content-detector), [Sapling AI Detector](https://sapling.ai/ai-content-detector), …
	- (€:) [Turnitin AI Writing Detection](https://www.turnitin.com/solutions/ai-writing), [Writer AI Content Detector](https://writer.com/ai-content-detector/), [Winston AI](https://gowinston.ai/), …
- AI **Software** Detektoren / Source Code Originality / AI Software Plagiarism
	- [AICodeDetector.org](https://aicodedetector.org/), [MyDetector Code](https://mydetector.ai/ai-code-detector/)
	- (€:) [CopyLeaks](https://copyleaks.com/code-governance-and-compliance), [Codequiry](https://codequiry.com/), …
	- (Klassisch/Similarity-only: [JPlag](https://jplag.github.io/JPlag/), [MOSS (Measure of Software Similarity)](https://theory.stanford.edu/~aiken/moss/), [Dolos](https://dolos.ugent.be/))
- AI **PowerPoint** Detektoren / Presentation Originality
	- [OriginalityReport PPT Checker](https://originalityreport.com/powerpoint-ai-checker/), [MyDetector](https://mydetector.ai/), …
	- (€:) [PPTDetector](https://pptdetector.com/), …
- AI **Image** Detektoren / Fake Image Debunking / Image Verification
	- **[Google SynthID Detector](https://synthid.com/)** ⭐, [Illuminarty](https://app.illuminarty.ai/), [Optic AI or Not](https://www.aiornot.com/), [Sightengine AI](https://sightengine.com/detect-ai-generated-images), …
	- (€:) [Hive Moderation](https://hivemoderation.com/ai-generated-content-detection), [Is It AI?](https://isitai.com/), …
	- Forschung/Hochschulen: [InVID](https://www.invid-project.eu/), [TrueMedia.org](https://www.truemedia.org/)
- AI **Video** Detektoren / Fake Video Debunking
	- **[Google SynthID Detector](https://synthid.com/)** ⭐, [Sightengine AI](https://sightengine.com/detect-ai-generated-videos), [Diopter AI](https://diopter.ai/deepfake-video-detector), [ZeroTrue](https://zerotrue.app/detectors/video-deepfake), [DeepfakeDetection.io](https://deepfakedetection.io/deepfake-video-detection), [Isgen AI Video Detector](https://isgen.ai/ai-video-detector), [BitMind](https://bitmind.ai/detect), …
	- (€:) [Hive Detect](https://hivedetect.ai/), [Detect Video AI](https://detectvideo.ai/), …
	- Forschung/Hochschulen: [InVID](https://www.invid-project.eu/), [TrueMedia.org](https://www.truemedia.org/)

## GenAI-Rechenzentren

Schwerpunkt: in DE und EU sowie Schweiz!

### Enterprise GenAI-Rechenzentren

- Web-basierte UI (Chat-Oberflächen & Workspaces):
	- DE: **[CompanyGPT (innFactory)](https://innfactory.ai/de/leistungen/companygpt/)** ⭐, [Aleph Alpha (PhariaAI)](https://aleph-alpha.com/)
	- DE aber keine eigenen Rechenzentren: [Langdock](https://www.langdock.com/), [meinGPT](https://meingpt.com/), [nele.ai](https://www.nele.ai/)
		- Aktiver PII-/Datenschutz-Filter: **[Silbury AI](https://www.silbury.com/ai)** ⭐ (PII-Filter & Warnung), [meinGPT](https://meingpt.com/) (PII-Pseudonymisierung), [Omnifact](https://omnifact.ai/) (PII-Pseudonymisierung), [innoGPT](https://www.innogpt.de/) (PII-Anonymisierung)
	- DE aber Huawei-Stack: [DeutschlandGPT](https://dialog.deutschlandgpt.de/) (via Open Telekom Cloud)
	- FR: [Mistral AI (Team / Enterprise)](https://chat.mistral.ai/), [LightOn](https://www.lighton.ai/)
	- CH: Infomaniak [Euria](https://www.infomaniak.com/de/euria) [kSuite Pro](https://www.infomaniak.com/de/ksuite/ksuite-pro)

- API-first (Managed Inference & Modelle):
	- DE: **[noris AI (nAI)](https://noris.cloud/nai/)** ⭐, [IONOS AI Model Hub](https://cloud.ionos.de/managed/ai-model-hub), [Aleph Alpha API](https://aleph-alpha.com/)
		- Aktiver PII-/Datenschutz-Filter (Gateways, Proxys & Middleware): [innoGPT API](https://www.innogpt.de/ki-api)
	- DE (Bildgenerierung): [Black Forest Labs](https://bfl.ai/) = FLUX
	- DE aber Huawei-Stack: [DeutschlandGPT API](https://www.deutschlandgpt.de/plattform/api) (via Open Telekom Cloud)
	- FR: [Mistral AI – La Plateforme](https://console.mistral.ai/)
	- CH: [Infomaniak AI Tools API](https://www.infomaniak.com/de/hosting/ai-services), [Swisscom](https://www.swisscom.ch/), [Exoscale](https://www.exoscale.com/)

- Cloud IaaS (Dedizierte GPU- & TPU-Rechenzentren):
	- DE: [Northern Data / Taiga Cloud](https://northerndata.de/), [partimus GPU Cloud](https://partimus.com/leistungen/gpu-cloud/), [Hetzner Dedicated GPU](https://www.hetzner.com/dedicated-rootserver/), [STACKIT](https://www.stackit.de/), [IONOS Cloud](https://cloud.ionos.de/)
	- DE aber Huawei-Stack: [T Cloud Public / Open Telekom Cloud](https://www.open-telekom-cloud.com/)
	- FR: [Scaleway](https://www.scaleway.com/en/gpu-instances/), [OVHcloud](https://www.ovhcloud.com/de/public-cloud/gpu/), [Mistral Compute](https://mistral.ai/cloud/compute/)
	- NL & Nordics: [Nebius](https://nebius.com/), [UpCloud](https://upcloud.com/), [DataCrunch / Verda](https://verda.com/)
	- CH & AT: [Exoscale GPU](https://www.exoscale.com/gpu/), [Infomaniak](https://www.infomaniak.com/)
	- DE/EU (Sovereign Clouds mit US-Hyperscaler-Tech): [Delos Cloud](https://www.deloscloud.de/), [T-Systems Sovereign Cloud](https://www.t-systems.com/), [AWS European Sovereign Cloud](https://aws.amazon.com/de/compliance/europe-digital-sovereignty/), [Google Cloud (inkl. Cloud TPUs)](https://cloud.google.com/tpu)
	- US-Neoclouds mit EU-Standorten: [CoreWeave](https://www.coreweave.com/)

### Privatnutzer GenAI-Cloud

- Web-basierte UI (Direkt nutzbare Chat- & Kreativ-Apps):
	- DE (ohne Huawei, dauerhaft kostenlos): «niemand» 😔 (daher: [Mistral](https://chat.mistral.ai/) oder [Euria](https://euria.infomaniak.com/))
	- DE aber kostenpflichtig: [IONOS GPT](https://www.ionos.de/momentum/ionos-gpt) (aka IONOS Momentum KI; Chat-Interface dann per: https://ai.ionos.de/)
	- DE aber Huawei-Stack: [DeutschlandGPT](https://www.deutschlandgpt.de/privat) (via Open Telekom Cloud)
	- DE (Bildgenerierung): [Black Forest Labs – FLUX Playground](https://playground.bfl.ai/)
	- FR: **[Mistral AI](https://chat.mistral.ai/)** ⭐
	- CH: Infomaniak **[Euria](https://euria.infomaniak.com/)** ⭐ sowie [my kSuite](https://www.infomaniak.com/de/ksuite/myksuite)

- API-first (Pay-as-you-go ohne Enterprise-Vertrag):
	- DE: [IONOS AI Model Hub](https://cloud.ionos.de/managed/ai-model-hub), [Black Forest Labs API](https://bfl.ai/)
	- FR: [Mistral AI API](https://console.mistral.ai/)
	- CH: [Infomaniak AI Tools API](https://www.infomaniak.com/de/hosting/ai-services)

- On-Demand GPU-Instanzen (Self-Hosting & Training):
	- DE: [Hetzner](https://www.hetzner.com/)
	- FR: [Scaleway GPU Instances](https://www.scaleway.com/en/gpu-instances/), [OVHcloud Public Cloud GPU](https://www.ovhcloud.com/de/public-cloud/gpu/)
	- NL: [Nebius AI Cloud](https://nebius.com/)


## Slash-Commands und Skills

Jede Coding Harness hat eigene built-in slash commands.
Wir führen aus zwei Sichten nennenswerte Slash-Commands auf.
Diese sind nicht überall als built-in vorhanden!

Legende: ✅ Eingebaut · 🔹 Funktionales Äquivalent · 🛠️ Skill oder Eigenbau

### Vorreiter Claude CLI: `/code-review`, `/security-review`, `/verify`

Erklärung:
- `/code-review` – Prüft Code auf Bugs, Regressionen und Qualitätsprobleme
- `/security-review` – Prüft Code auf Sicherheitslücken und Schwachstellen
- `/verify` – Verifiziert die Implementierung durch Tests, Builds und Checks

| Coding Harness | Code Review | Security Review | Verify |
|---|---|---|---|
| **Claude Code** ⭐                  | ✅ [`/code-review`](https://claude.com/plugins/code-review)                                                                 | ✅ [`/security-review`](https://support.claude.com/en/articles/11932705-automated-security-reviews-in-claude-code) | ✅ [`/verify`](https://code.claude.com/docs/en/skills)                                       |
| **OpenAI Codex CLI** | 🔹 [`code-review`](https://www.skills.sh/openai/codex/code-review) | 🛠️ Skill | 🛠️ Skill |
| **Google Antigravity CLI (`agy`)** | 🔹 [`code-review-and-quality`](https://codelabs.developers.google.com/agy-cli-sdk-code-review) | 🛠️ Skill | 🛠️ Skill |
| **Kiro CLI** | 🛠️ Skill/Prompt | 🛠️ Skill | 🛠️ Skill |
| **GitHub Copilot CLI** | 🔹 Review-Agent | 🔹 Security-Review-Agent | 🔹 Task-Agent |
| **GitHub Copilot App** ⭐ | ✅ [`/review`](https://docs.github.com/en/copilot/reference/github-copilot-app-reference/slash-commands) | ✅ [`/security-review`](https://docs.github.com/en/copilot/reference/github-copilot-app-reference/slash-commands) | 🛠️ Eigenbau |
| **Cursor** ⭐ | 🔹 [`/review`](https://cursor.com/docs/skills#built-in-cursor-skills) | 🔹 [`/review-security`](https://cursor.com/docs/skills#built-in-cursor-skills) | 🛠️ Eigenbau |
| **OpenCode** | 🛠️ Custom Command/Skill | 🛠️ Custom Command/Skill | 🛠️ Custom Command/Skill |
| **Aider** | 🔹 Chat-/Git-Workflow | 🛠️ Prompt/Workflow | 🔹 [`/test`](https://aider.chat/docs/usage/commands.html) |

Stand Oktober 2026

### Google Antigravity CLI: `/usage`, `/context`, `/goal`, `/grill-me`

Erklärung:
- `/usage` – Quotas und Limits
- `/context` – Tokenverbrauch und Kontext
- `/goal` – Autonom bis zum Ziel
- `/grill-me` – Anforderungen klären

| Coding Harness | Quotas und Limits | Tokenverbrauch und Kontextübersicht | Autonom bis zum Ziel | Anforderungen klären |
|---|---|---|---|---|
| **Google Antigravity CLI (`agy`)** ⭐ | ✅ `/usage` | ✅ `/context` | ✅ `/goal` | ✅ `/grill-me` |
| **Claude Code** | 🔹 `/usage` | 🔹 `/context` | 🛠️ Skill/Prompt | 🛠️ Skill/Prompt |
| **OpenAI Codex CLI** | 🔹 `/status` | 🔹 `/status` | ✅ `/goal` | 🛠️ Prompt/Workflow |
| **Kiro CLI** ⭐ | ✅ `/usage` | ✅ `/context` | ✅ `/goal` | 🔹 `/plan` / `/spec analyze_requirements` |
| **GitHub Copilot CLI** | ✅ `/usage` | ✅ `/context` | 🛠️ Prompt/Agent | 🛠️ Prompt/Workflow |
| **GitHub Copilot App** | — | — | 🛠️ Prompt/Agent | 🛠️ Prompt/Workflow |
| **Cursor** | 🔹 Nutzungsstatistik | 🔹 Kontextanzeige im UI | 🛠️ Skill/Prompt | 🛠️ Skill/Prompt |
| **OpenCode** | 🔹 `opencode stats` | 🔹 Kontext-/Tokenanzeige | 🛠️ Custom Command/Skill | 🛠️ Custom Command/Skill |
| **Aider** | 🔹 `/tokens` (kein Quota) | 🔹 `/tokens` | 🛠️ Prompt/Workflow | 🛠️ Prompt/Workflow |

Stand Oktober 2026

### Offizielle Dokumentationsseiten zur Referenz

| Coding Harness | Slash-Commands | Skills |
|---|---|---|
| **Claude Code** | https://code.claude.com/docs/en/commands | https://code.claude.com/docs/en/skills |
| **OpenAI Codex CLI** | https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-built-in-slash-commands | https://developers.openai.com/codex/skills |
| **Google Antigravity CLI (`agy`)** | https://www.agy.dev/docs/cli/reference/ | https://antigravity.google/docs/skills/ |
| **Kiro CLI** | https://kiro.dev/docs/reference/slash-commands/ | https://kiro.dev/docs/skills/ |
| **GitHub Copilot CLI** | https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference#slash-commands-in-the-interactive-interface | https://docs.github.com/en/copilot/concepts/customizations/agent-skills |
| **GitHub Copilot App** | https://docs.github.com/en/copilot/reference/github-copilot-app-reference/slash-commands | https://docs.github.com/en/copilot/concepts/customizations/agent-skills |
| **Cursor** | https://cursor.com/docs/skills#built-in-cursor-skills | https://cursor.com/docs/skills |
| **OpenCode** | https://opencode.ai/docs/tui#commands | https://opencode.ai/docs/skills/ |
| **Aider** | https://aider.chat/docs/usage/commands.html | -- |

## Vergleichbare Review- und Verify-Workflows

- Claude Code: `/code-review` – https://code.claude.com/docs/en/commands
- GitHub Copilot CLI: `/review`, `/security-review` – https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-command-reference
- Codex CLI: `/review` – https://developers.openai.com/codex/cli/slash-commands
- Andere Harnesses: Skills oder Custom Commands verwenden, sofern kein entsprechender eingebauter Befehl existiert.

**Hinweis:** Slash-Commands und Dokumentationspfade ändern sich mit den Versionen. In der jeweiligen CLI zeigt `/` oder `/help` häufig die tatsächlich verfügbaren Befehle an. Nicht jeder Eintrag in der Tabelle bezeichnet eine vollständige Slash-Command-Liste.

## Bonus: Live-Übersetzung Hörsäle unds Konferenzen

- Schlüsselfertige Hochschul- & Event-Lösungen
	- [Wordly](https://www.wordly.ai/) - Marktführer im Event- und Hochschulbereich für KI-gestütztes Live-Audio und Untertitel in über 60 Sprachen per QR-Code/Browser (inkl. Fachglossaren und Nachbereitungs-Transkripten).
	- [KUDO](https://kudoway.com/) - Hybride Plattform für KI-Simultanübersetzung und menschliche Konferenzdolmetscher mit QR-Code-Ausspielung, Terminologie-Datenbanken und Anbindung an Konferenztechnik (Dante/Shure).
	- [Interprefy](https://www.interprefy.com/) - Event- und Konferenzlösung mit nahtlosem Wechsel zwischen KI-Simultanübersetzung und professionellen Remote-Dolmetschern sowie Hardware-Integration für große Säle.
	- [DeepL Voice](https://www.deepl.com/en/products/voice) - Echtzeit-Transkription und -Übersetzung (primär Untertitel/Text) mit extrem hoher Qualität für Deutsch ↔ Englisch und starkem EU-Datenschutzfokus.
	- [KIT Lecture Translator](https://www.kit.edu/) - Am Karlsruher Institut für Technologie (KIT) entwickeltes Live-Übersetzungssystem speziell für Universitätsvorlesungen, geeignet für On-Premise-Betrieb mit voller Datenhoheit.
	- [Boostlingo Events](https://boostlingo.com/) - Browserbasierte KI-Simultanübersetzung und Untertitelung per QR-Code für Konferenzen und mittelgroße Veranstaltungen.
	- [Akkadu](https://www.akkadu.com/) - Cloud-basierte Plattform für Remote-Simultanübersetzung (KI & menschliche Dolmetscher) mit direkter Audio-Ausspielung auf Teilnehmer-Smartphones.
	- [Sennheiser MobileConnect](https://www.sennheiser.com/mobileconnect) - WLAN-basiertes Low-Latency-Audiosystem für Hörsäle (BYOD), das als lokale Verteiler-Infrastruktur mit KI-Übersetzungs-Engines gekoppelt werden kann.
- Entwickler-Plattformen & APIs (Custom Stacks)
	- WebRTC & Real-Time Transport
		- [LiveKit Cloud](https://livekit.io/) - Managed WebRTC-Infrastruktur für globale Audio-/Video-Verteilung mit extrem niedriger Latenz als Basis für eigene Echtzeit-Übersetzungspipelines.
		- [Daily / Pipecat Cloud](https://www.daily.co/) - Managed-Cloud-Infrastruktur für Echtzeit-Voice-AI-Pipelines und WebRTC-Routing im großen Maßstab.
	- Streaming ASR (Speech-to-Text)
		- [Speechmatics](https://www.speechmatics.com/) - Einer der genauesten europäischen Echtzeit-Spracherkenner für Deutsch, Dialekte und benutzerdefiniertes Fachvokabular.
		- [Deepgram](https://deepgram.com/) - Ultralow-Latency Streaming-ASR-API mit schneller Verarbeitung und Unterstützung für individuelle Schlüsselwörter.
	- Echtzeit-Übersetzung (NMT / LLMs)
		- [DeepL API](https://www.deepl.com/pro-api) - Spezialisierte Übersetzungs-API mit Glossar-Unterstützung und EU-DSGVO-Konformität für den Einsatz zwischen ASR und TTS.
	- Ultralow-Latency TTS (Text-to-Speech)
		- [Cartesia](https://cartesia.ai/) - Extrem schnelle Streaming-Sprachsynthese (*Sonic*) mit minimaler Time-to-First-Audio für flüssige Simultanübersetzung.
		- [ElevenLabs](https://elevenlabs.io/) - Natürliche, mehrsprachige Echtzeit-Sprachsynthese (*Flash*-Modelle) mit geringer Latenz und Voice-Cloning-Optionen.
	- End-to-End Speech-to-Speech & Enterprise SDKs
		- [Azure AI Speech](https://azure.microsoft.com/en-us/products/ai-services/speech-to-text) - Integriertes Speech-Translation-SDK mit EU-Rechenzentren, Custom-Speech-Training für Fachtermini und bestehenden Hochschul-Rahmenverträgen.
		- [Gemini Multimodal Live API](https://ai.google.dev/) - Direkte Audio-zu-Audio-Schnittstelle ohne getrennte ASR/TTS-Pipeline für minimale Ende-zu-Ende-Latenz.
		- [OpenAI Realtime API](https://platform.openai.com/) - WebRTC-/WebSocket-basierte Speech-to-Speech-API für direkte Echtzeit-Audioübersetzung.

## Agentic Engineering Nachrichten

\[ Die folgende Liste erhebt keinen Anspruch auf Vollständigkeit; sie soll nur einen Impuls setzen, damit Sie ab Beginn eines Bachelorstudiums bereits entsprechende Nachrichten mitverfolgen. \]

- Vibe Coding / Agentic Engineering / AI-SDLC:
	- Thought Leaders: **[Andrej Karpathy](https://karpathy.ai/)** ⭐, **[Simon Willison](https://simonwillison.net/)** ⭐
		- Weitere: [Steve Yegge](https://yegge.ai/), [Addy Osmani](https://addyosmani.com/blog/), [Peter Steinberger](https://steipete.me/)
	- Practitioner, Engineering-Blogger: **[Maxi Contieri AI Coding Tips](https://maximilianocontieri.com/ai-coding-tips)** ⭐, **[Thomas Cherikal](https://hackernoon.com/u/thomascherickal)** ⭐
		- Weitere: [Geoffrey Huntley](https://ghuntley.com/), [Armin Ronacher](https://lucumr.pocoo.org/), [Mitchell Hashimoto](https://mitchellh.com/writing), [Gene Kim](https://www.itrevolution.com/), [swyx (Shawn Wang)](https://www.latent.space/)
	- AI Labs
		- US: [Meta AI](https://ai.meta.com/blog/), [Google AI](https://blog.google/technology/ai/), [xAI](https://x.ai/news), [NVidia Deep Learning](https://blogs.nvidia.com/blog/category/deep-learning/), [Microsoft Research](https://www.microsoft.com/en-us/research/blog/)
		- CN: [DeepSeek](https://api-docs.deepseek.com/news), [Alibaba Qwen](https://qwen.ai/research), [Moonshot AI](https://platform.moonshot.ai/blog), [Z.ai GLM](https://z.ai/) (unter der Link "Tech Blog"), [MiniMax](https://www.minimax.io/news), Tencent [Hunyuan](https://cloud.tencent.com/developer/article)
		- FR/EU: [Mistral](https://mistral.ai/news/)
		- DE: Black Forest Labs (BFL) [FLUX](https://bfl.ai/blog), Aleph Alpha [Kolibri](https://aleph-alpha.com/news/), [Soofi Consortium](https://www.soofi.info/presse-and-events/)
- Weitere Themengebiete: Schwesterseite [Awesome Basics » Informatik Nachrichten](https://github.com/cyberlytics/awesome-basics#informatik-nachrichten)

## Anhang: Schwesterseiten

Es gibt von mir weitere Schwesterseiten im Kontext Informatik/KI: [Digitaler Ressourcen-Pool](https://github.com/cyberlytics/awesome-basics), [Werkzeuge » Abschlussarbeiten](https://github.com/cyberlytics/awesome-thesis-tools), [Werkzeuge » Software-Engineering](https://github.com/cyberlytics/awesome-software-engineering-tools) und [Werkzeuge » Big Data und Cloud Computing für AI](https://github.com/cyberlytics/awesome-bdccai-tools).

Außerdem: [Schulische Vorbildung Informatik/KI](https://github.com/cyberlytics/awesome-cs-kids).

## Footer

### Future Work

I plan to translate this awesome list from German into English at some point.

### Contribute

What did I miss? Anything you recommend?

Contributions are most welcome, please adhere to the contribution guidelines and ensure your pull request adheres to the following guidelines:

- Make an individual pull request for each suggestion.
- Keep descriptions short and simple.
- Check your spelling and grammar.
- Make sure your text editor is set to remove trailing whitespace.
- Try to make your Pull request and title as descriptive as possible.
- New categories or improvements to the existing categorization are welcome.

Thank you for your suggestions!

BEWARE: Only contribute best-in-class software! Do NOT contribute fresh projects for promotion! (e.g., vibe coded ones) 

### Backers

Thank you to all our supporters! 🙏

_Please, consider supporting my work as a lot of effort takes place to generate this list! Thanks a lot._

[![Buy Me A Coffee please!](https://cdn.buymeacoffee.com/buttons/default-orange.png)](https://www.buymeacoffee.com/cyberpetaneuron)

### License

[![Creative Commons License](http://i.creativecommons.org/l/by/4.0/88x31.png)](http://creativecommons.org/licenses/by/4.0/)

This work is licensed under Creative Commons [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/) .