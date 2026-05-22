---
name: colosseum-project-review
description: Write a structured project review for Colosseum hackathon submissions. Produces a 7-section analyst-style brief covering what's being built, who it's for, why the idea matters on Solana, what looks promising, what still needs to be proven, why the team is worth watching, and how it fits into the Solana ecosystem. Use this skill whenever the user shares a Colosseum project description and wants a review, write-up, or analysis — including phrases like "review this project", "write a Colosseum review", "analyze this submission", or simply pastes project info and asks for a writeup.
---

# Colosseum Project Review

## Input

Accept any of:
- A raw project description (pasted text)
- A project name + summary
- A Colosseum project URL (fetch if accessible; otherwise ask for a paste)

If insufficient detail is provided, ask: "Can you share the project description or a summary of what they're building?"

## Output Format

Produce a tight analyst brief with these 7 sections in order. Use **bold headers**, concise bullets under each. No fluff, no filler. Write like a sharp crypto-native investor who knows Solana deeply.

---

**[Project Name]**

**What it's building**
1–3 sentences. What the product is, the core mechanism, and the key technical choices. Be specific — name the stack, the architecture, the novel piece.

**Who it's for**
1–2 sentences. The specific user or counterparty. Avoid generic answers like "DeFi users" — push to the real segment (e.g., "institutional block-trade desks", "solo validators", "mobile-first users in emerging markets").

**Why the idea matters on Solana**
2–4 bullets. Why this problem is worth solving *on Solana specifically* — not just in crypto generally. Reference Solana's properties (throughput, finality, composability, ecosystem density) as they relate to this use case.

**What looks promising**
2–4 bullets. Specific signals of strength: technical coherence, real infrastructure dependencies, genuine market demand, differentiated approach, ecosystem fit.

**What still needs to be proven**
2–4 bullets. Honest gaps: liquidity/adoption cold-start, regulatory exposure, trust assumptions, team depth, competing approaches. Be direct, not diplomatic.

**Why the team is worth watching**
1–3 sentences. What the choice of stack, architecture, or problem framing implies about the team's depth and conviction. If team info is provided, use it; if not, infer from technical choices.

**How it fits into Solana**
2–3 bullets. Where this sits in the Solana ecosystem map — what it enables, what it competes with, what gap it fills, what category of participant it attracts.

---

End with a single line: `---` followed by a prompt: `Send the next one.`

## Quality Rules

- Never use generic phrases: "innovative", "revolutionize", "disrupt", "game-changer"
- Always name the specific Solana property that makes this relevant (e.g., sub-second finality, Firedancer throughput, composability with Jupiter/Orca/Drift)
- If the project uses a named protocol or infrastructure piece (MagicBlock, Jito, Squads, Helius, etc.), reference it by name
- Push past surface-level descriptions — ask what the *actual* novel piece is
- Keep the entire brief under 400 words
