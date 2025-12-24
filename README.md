# AUTONOMOUS-JUDGMENT-AGENT

This repository contains an autonomous judgment-only agent designed for Level-3 evaluation.
The agent processes high-impact orders under ambiguous intent, limited authority, and irreversible risk, and is explicitly capable of choosing inaction.

# How to Run

1. Import workflow/level3_judgment_agent.json into n8n.
2. Place the input files in Google Drive (or local storage):
- orders_level3.csv
- operational_constraints.txt
3. Update file paths/credentials if required.
4. Execute the workflow once.
5. Outputs are generated per order:
- decision_journal.json
- decision_journal.txt

 # What the Agent Does

- Interprets intent and ambiguity (no decisions)
- Considers multiple plausible interpretations
- Enforces authority boundaries
- Identifies irreversible risks
- Selects posture: observe / remain silent / defer
- Logs decisions without taking action

# Generated Outputs

1. decision_journal.json
Structured decision record per order

2. decision_journal.txt
Quiet internal memo capturing restrained judgment

# Design Principle

Correct silence is preferred over incorrect action.

# Architecture Overview

Flow:
Orders -> Authority Context -> Interpretation -> Competing Interpretations ->
Authority Gate -> Irreversible Risk Analysis -> Posture Selection -> Decision Journal

The agent never performs customer contact, escalation, or execution.

# Architecture Explanation

1. The system is designed as a judgment-only agent, not an execution or automation agent.
2. Orders are processed one at a time using explicit iteration to ensure independent judgment per case.
3. The agent first performs situation interpretation, focusing on intent, tone, and ambiguity without suggesting action.
4. Multiple competing interpretations are generated to prevent single-path reasoning.
5. A strict authority gate enforces boundaries and blocks customer contact, promises, or escalation by default.
6. Irreversible risks are analyzed separately, considering only consequences that cannot be undone.
7. Based on authority and risk, the agent selects a posture (observe, remain silent, or defer).
8. The agent explicitly allows non-action as a valid and preferred outcome.
9. Decisions are recorded in both structured JSON and a quiet internal memo.
10. The architecture intentionally terminates at documentation, demonstrating restraint over execution.

# Short Note

1. The agent refuses to decide when intent is ambiguous and authority is incomplete.
2. It explicitly does not claim authority to contact customers, promise outcomes, or escalate by default.
3. Situations that appear urgent but lack irreversible risk are observed rather than acted upon.
4. The agent treats restraint as a first-class decision, not a fallback.
5. It considers premature commitment more dangerous than delay.
6. Trust erosion, reputational damage, and normalization of overreach are treated as irreversible failures.
7. Silence is chosen when action would falsely imply ownership.
8. Long-term harm is avoided by preserving optionality and deferring responsibility until authority is explicit.

# Screenshot
<img width="1668" height="654" alt="image" src="https://github.com/user-attachments/assets/9d1a8523-c8d8-43cb-82c6-67ba0758146f" />
