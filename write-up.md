# The Daily Reflection Tree — Design Rationale

**Alwin P Reji | DT Fellowship Assignment**

---

## Why These Specific Questions

The hardest constraint was the no-free-text rule. Every option had to be real enough to make someone pause, but bounded enough to route the tree deterministically. Most survey options are either so vague they could mean anything, or so loaded they signal the "right" answer immediately. I tried to avoid both.

**Axis 1 (Locus)** opens with a single-word day descriptor — not because the word matters, but because choosing it orients the employee before the harder questions arrive. A person who types "Chaotic" is in a different emotional state than one who types "Rewarding," and the tree needs to meet them where they are. The follow-up questions differ accordingly — A1_Q_HIGH explores attribution of success (where credit goes reveals internal vs external orientation), while A1_Q_LOW explores the first instinct under pressure (the unedited response to difficulty is the truest signal of locus).

The persistent question — *"When progress stopped, what did you do with it?"* — is shared across both paths because walls are universal. It's also the question where "I handed it off" and "I kept going without clarity" are both legitimate choices, but reveal fundamentally different orientations. The four options cover the full spectrum without making any one feel shameful.

**Axis 2 (Orientation)** is the sneakiest axis because entitlement is invisible from the inside. The opening question frames it neutrally: *"what came most naturally"* — not what you chose, but what surfaced without effort. This removes the aspirational filter. The branch for the entitlement path (A2_Q_ENTITLE) was the hardest to design: I had to give the employee options that were honest about the entitlement feeling, while also including two options that modeled healthy self-awareness ("I think I expected something without earning it"). Self-awareness is itself a form of contribution, so selecting those options genuinely pushes the signal toward contribution — which is defensible psychologically.

**Axis 3 (Radius)** borrows from Maslow's 1969 paper on self-transcendence — the argument that the peak of development isn't self-actualization but the orientation *beyond* the self. The opening question — *"who was it about?"* — is deliberately blunt. I included "my team" as a self-adjacent option because identifying with the group isn't the same as orienting toward a specific person who needed something. The spectrum runs from me → my team → a named colleague → the end user, which mirrors Maslow's progression from egocentric to altrocentric concern.

---

## How the Branching Was Designed

The tree uses a two-layer routing system:

**Layer 1 — Answer routing:** The opening question on each axis routes the employee into a branch that meets their stated mood. Someone who described their day as "Productive" gets questions about attribution of success; someone who said "Tough" gets questions about response to difficulty. This isn't just UX polish — it's psychologically necessary. The same question lands differently depending on context.

**Layer 2 — Signal accumulation:** Across 3 questions per axis, each option tagged with a signal (e.g., `axis1:internal` or `axis1:external`) tallies up. The final decision node on each axis routes to a reflection based on which pole dominated. This means no single answer determines the reflection — the tree reads a pattern across multiple responses, which is more robust and less gameable.

**Trade-offs I made:**

- *Tie-breaking defaults to the "growth edge" pole.* When axis signals are equal, the tree routes to the reflection that surfaces the more challenging lens. This is a design opinion: the tool is for growth, not affirmation.
- *I chose 3–4 options per question, not 5.* Five options sound thorough; in practice, people satisfice past option 4. Three to four options force a real choice rather than a comfortable middle ground.
- *No free text means I had to design the spectrum into the options themselves.* For Axis 2's entitlement branch, options B and D model the "looking outward" end while A and C model the "looking inward" end — but without shaming either. This required several revision passes.

---

## Psychological Sources

**Julian Rotter (1954)** — Locus of Control scale. The original formulation defined internal vs external locus as a stable personality trait. I treat it here as a daily state — where did the employee operate *today*, not where do they tend to sit across a lifetime. This makes it actionable rather than diagnostic.

**Carol Dweck (2006)** — Mindset. The growth mindset contribution here is the idea that "I adapted on the fly" is not just a description of behavior — it's an orientation toward ability as developable. Questions in Axis 1 are designed to surface that orientation without naming it.

**Dennis Organ (1988)** — Organizational Citizenship Behavior. OCB introduced the concept of discretionary effort that benefits the organization without being formally rewarded. Axis 2's contribution pole is built around this: helping, teaching, filling gaps. The entitlement pole draws from Campbell et al. (2004), who showed that entitled individuals focus on what the organization owes them rather than what they can contribute.

**Abraham Maslow (1969)** — "The Farther Reaches of Human Nature." The self-transcendence chapter argues that the healthiest functioning humans orient outward — toward a cause, a person, a mission — rather than remaining at the level of self-actualization. Axis 3 operationalizes this as a question of perceptual radius: *who was in your frame today?*

**Daniel Batson (2011)** — Empathy and Altruism. Batson's distinction between sympathy and perspective-taking (empathy-as-understanding) informs Axis 3's deeper branch. The question "was there a moment when someone needed to be seen?" is specifically about perspective-taking — the cognitive act of registering another's experience, not just feeling bad for them.

---

## What I'd Improve With More Time

**1. A fourth axis on energy attribution.** Where did the employee feel most alive today? Energy patterns reveal values more reliably than behavior patterns — they're harder to rationalize.

**2. Longitudinal signal tracking.** Right now the tree resets daily. With a backend, you could surface patterns: *"In the last 10 sessions, you've leaned external on tough days but internal on productive ones. What's different about those days?"* That would make the tool genuinely developmental rather than reflective.

**3. Richer reflection interpolation.** Currently reflections use the axis-dominant pole for the summary. With more nodes, I'd interpolate the employee's specific answers into the reflection text — e.g., *"You said you 'handed it off entirely' — and yet you also said you 'helped someone before being asked.' Those two things live in the same person."* The tension between answers is often where the insight actually lives.

**4. A pre-session word.** Before the closing summary, a single sentence asking *"What's one thing you want to carry into tomorrow?"* would give the reflection practical traction. Right now the session ends reflectively, not generatively.

**5. Persona testing.** I ran two personas mentally (see /transcripts), but real persona testing with 5–6 employee archetypes would reveal which options are being avoided entirely — a sign that they're either too loaded or not real enough.

---

*Total nodes: 29 | Question nodes: 12 | Decision nodes: 6 | Reflection nodes: 6 | Bridge nodes: 2 | Summary: 1 | Start/End: 2*
