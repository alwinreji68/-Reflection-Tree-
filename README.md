# The Daily Reflection Tree
### DT Fellowship Assignment | Alwin P Reji

---

## What's Here

```
/tree/
  reflection-tree.json    ← The complete tree (29 nodes, fully deterministic)
/agent/
  index.html              ← Self-contained web UI — open in any browser, no server needed
/transcripts/
  persona-1-transcript.md ← Priya: Victim / Entitled / Self-Centric path
  persona-2-transcript.md ← Karan: Victor / Contributing / Altrocentric path
write-up.md               ← Design rationale (2 pages)
README.md                 ← This file
```

---

## How to Run the Agent (Part B)

**Option 1 — Open directly:**
```
open agent/index.html
```
That's it. The tree is embedded in the HTML file. No server, no dependencies, no API calls.

**Option 2 — From the terminal:**
```bash
cd agent && python3 -m http.server 8080
# then open http://localhost:8080
```

---

## How to Read the Tree (Part A)

Open `tree/reflection-tree.json`. The structure is:

```json
{
  "meta": { ... },
  "summaryTemplates": { ... },
  "nodes": [ ... ]
}
```

**Node types:**

| Type | Interactive? | Purpose |
|------|-------------|---------|
| `start` | No | Opens the session |
| `question` | Yes — employee picks one option | Asks a question with fixed options |
| `decision` | No — invisible routing | Branches based on answer or signal tally |
| `reflection` | No — employee reads, clicks Continue | Offers a reframe based on the path |
| `bridge` | No | Transitions between axes |
| `summary` | No | End-of-session synthesis |
| `end` | No | Closes the session |

**Signal system:**

Each option on a question node carries an optional signal:
```json
{ "label": "I kept going without clarity", "signal": { "axis": "axis1", "pole": "internal" } }
```

These tally up. Decision nodes route based on whichever pole has more signals.

**Tracing a path manually:**

Follow `node.next` for non-branching nodes. For decision nodes, evaluate `conditions` top-to-bottom — first match wins. For signal-dominant conditions, count tallies from all previous question nodes on that axis.

---

## Node Count

| Category | Count | Minimum Required |
|----------|-------|-----------------|
| Total nodes | 29 | 25 |
| Question nodes | 12 | 8 |
| Decision nodes | 6 | 4 |
| Reflection nodes | 6 | 4 |
| Bridge nodes | 2 | 2 |
| Axes covered | 3 | 3 |
| Summary nodes | 1 | 1 |

---

## What This Is Not

- **Not an LLM-powered app.** The web UI makes zero API calls at runtime. Open your browser's network tab — nothing goes out.
- **Not a scoring system.** The tree doesn't grade employees. It surfaces patterns and offers reframes.
- **Not a therapy tool.** The tone is a wise colleague at 7pm, not a therapist or a manager.

---

## Design Philosophy

The tree was designed with one constraint above all others: **would a tired employee actually answer these questions honestly?**

Every option was tested against the question: *"Could a real person choose this without feeling judged?"* Options that only work in aspirational mode were discarded. The goal was a conversation, not a survey.

The three axes were designed to build on each other:
- Axis 1 (Locus) asks: *where were you?*
- Axis 2 (Orientation) asks: *what did you do with where you were?*
- Axis 3 (Radius) asks: *who did it matter to beyond you?*

The progression mirrors a natural evening reflection — from "how did my day go" to "what kind of person was I today" to "did I matter to anyone beyond myself."
