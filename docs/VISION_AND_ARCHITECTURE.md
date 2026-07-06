# AIM-Boardroom: Architectural Vision

## The Concept
`aim-boardroom` is a brand new project that forks the pristine, single-user remote terminal infrastructure of `aim-connect` and evolves it into a **multi-agent orchestration room**. 

By separating the "infrastructure UI" (`aim-connect`) from the "multi-agent collaboration layer" (`aim-boardroom`), we can optimize the Boardroom specifically for managing, observing, and moderating interactions between multiple autonomous AI agents (e.g., AGY, Grok, Codex, OpenCode).

## Core Architecture

### 1. The UI: A "Command Center" View
Instead of a single terminal with a dropdown, the Boardroom frontend is designed as a live, side-by-side grid of agents, all interacting simultaneously.
*   **Pane 1 (Top Left):** The Primary Agent (e.g., Python Developer via AGY)
*   **Pane 2 (Top Right):** The Adversarial Critic (e.g., Security Auditor via Grok)
*   **Pane 3 (Bottom Left):** The Operator Terminal (The Human Moderator)
*   **Pane 4 (Bottom Right):** The Shared Chalkboard (A live-reloading UI rendering the central artifact, like `draft.py`).

### 2. The Permission Layer (The Moderator Intercept)
Agents in the Boardroom are strictly bound by the `aim-communicate` skill. They are forbidden from unilaterally chatting with each other. 
When an agent wants to send a message or hand off a task, the Boardroom backend intercepts this request and surfaces it to the Operator via a UI modal:
> 🚨 **Agent 'Python-Dev' is requesting to send a message to 'Auditor'.**
> **Constraint:** "Review this code for flaws."
> **[Approve]** | **[Deny]** | **[Edit Constraint]**

This eliminates infinite conversational loops and ensures the Operator retains absolute control over the cognitive flow.

### 3. Model Agnosticism (The WSL Overlay)
`aim-boardroom` leverages a Tmux overlay running in WSL. Because it orchestrates agents via raw CLI interfaces (Tmux panes), it is fundamentally model-agnostic. 
The Boardroom treats OpenAI, Google, Anthropic, and local models identically—as headless terminal processes. They can all sit in the same virtual room, arguing over code, while the Operator acts as the ultimate judge.

## Future Expansion: The `aim-a2a` Skill
While `aim-boardroom` excels as a sovereign, closed-circuit local environment, future iterations may require interacting with corporate or external AI systems. We will eventually develop an `aim-a2a` skill based on Google's Agent2Agent (A2A) protocol. 
This skill will act as a secure gateway, allowing the localized Tmux swarm to occasionally authenticate (via OAuth/OIDC) and ping public A2A internet agents (e.g., a corporate calendar agent or search agent) when the Boardroom requires internet-scale assistance beyond its local knowledge base.
