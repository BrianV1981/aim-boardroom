# AIM-Boardroom: Industry Audit & Synthesis

An analysis of the leading open-source multi-agent orchestration frameworks (as of mid-2026), and the core concepts `aim-boardroom` can integrate to build the ultimate Tmux-based AI collaboration engine.

---

## 1. AutoGen by Microsoft (The "Group Chat" Model)
*   **How it works:** AutoGen drops multiple agents into a simulated "Group Chat." They pass messages back and forth until the problem is solved. To manage this, AutoGen uses a **Group Chat Manager** that looks at the context and decides *which agent should speak next*. 
*   **What we glean (Dynamic Turn-Taking):** In the Tmux overlay, the Moderator shouldn't use a strict round-robin schedule. The Moderator (or the Operator) should actively decide who gets the floor based on the last message (e.g., if Codex writes code, the Moderator passes the baton to Grok for a security audit).
*   **What we glean (Strict Termination Conditions):** AutoGen requires a hard stop word (like `TERMINATE`). The Boardroom's `[APPROVED]` constraint does exactly this, preventing endless chatter and infinite agreement loops.

## 2. CrewAI (The "Role-Playing" Model)
*   **How it works:** CrewAI requires extensive backstories for agents. You don't just say "Write code." You say: *"You are a grumpy Senior Staff Engineer at a Fortune 500 company who hates memory leaks. Your goal is to ruthlessly optimize code."*
*   **What we glean (Opinionated Personas on Boot):** If we boot Gemini, Grok, and Codex in three Tmux panes with default system prompts, they will be too polite and constantly agree with each other. When `aim-boardroom` spawns a pane, we must aggressively inject specialized, highly opinionated system prompts (like the "Devil's Advocate") to manufacture healthy, adversarial conflict.

## 3. ChatDev (The "Virtual Software Company")
*   **How it works:** ChatDev simulates a literal company (CEO, CTO, Programmer, Tester). They don't all sit in one room yelling. They follow a strict "Waterfall" pipeline: The CEO talks to the CTO to define the architecture. *Then*, the CTO hands it to the Programmer. *Then*, the Programmer hands it to the Tester.
*   **What we glean (Phased Workflows):** `aim-boardroom` shouldn't be an open free-for-all debate. The UI/Moderator should enforce "Phases." 
    *   *Phase 1: Architecture Debate* (Only the Planner agents speak). 
    *   *Phase 2: Execution* (Only the Coding agents speak). 
    *   *Phase 3: QA* (Only the Auditing agents speak). 

## 4. MetaGPT (The "Standard Operating Procedure")
*   **How it works:** MetaGPT forces agents to produce specific, structured documents before moving to the next step. The Product Manager agent *must* output a Product Requirements Document (PRD). The Developer reads those documents, not just raw chat messages.
*   **What we glean (Artifact-Driven Collaboration):** This validates the Chalkboard concept. Agents in `aim-boardroom` shouldn't be sending massive blocks of code over Tmux messages. They should propose diffs to a central file (e.g., `/tmp/architecture.md` or `/tmp/main.py`), and the Tmux messages should act solely as pointers: *"I have updated `main.py`. Please review the diff."*

---

## Synthesis: The Perfect AIM-Boardroom Workflow
By combining these industry lessons, the ideal `aim-boardroom` session operates as follows:

1.  **Boot:** The Tmux overlay spawns 3 CLI agents, injecting aggressive, adversarial personas (CrewAI).
2.  **Phase 1:** The Moderator locks the coders out and forces the Architects to debate the plan and write an artifact to the Chalkboard (MetaGPT & ChatDev).
3.  **Phase 2:** The Moderator passes the baton to the Coders to execute the plan (AutoGen).
4.  **Phase 3:** The Coder passes the artifact to the Auditor with a strict termination constraint: "Find one flaw or output [APPROVED]" (AutoGen).

This creates a hyper-organized, loop-free, artifact-driven collaboration engine natively inside the terminal multiplexer.
