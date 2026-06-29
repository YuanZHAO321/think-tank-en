# 🧠 think-tank · Reasoning & Decision Engine

> A Claude Code skill that turns Claude into a cold, structured decision engine — backed by a retrievable library of mental models, strategic patterns, and hard-won wisdom.

An installable [Claude Code](https://claude.com/claude-code) skill that makes "**how to think through a problem calmly, rationally, and structurally**" into an always-on reasoning engine, with an on-demand library of wisdom and experience behind it.

It doesn't decide for you — it helps you **think like a seasoned decision-maker**: clarify the goal first, then weigh odds, keep fallbacks, borrow leverage, cut losses, and review afterward.

> 🌏 中文版 / Chinese version: see the companion **`think-tank`** skill.

---

## 💡 Core idea: a way of thinking + experience/memory

Real-world decision-making ≈ **a way of thinking** (how you reason) + **experience / memory** (the wisdom and information you draw on).

This skill is built that way, mapping cleanly onto the two layers of a Claude Code skill:

| Cognitive layer | File | How it loads |
|---|---|---|
| **Way of thinking** (reasoning engine) | `SKILL.md` | Always loaded — like the reasoning method held in working memory |
| **Experience / memory / wisdom** | `references/*.md` | Retrieved on demand — load only the kind of experience you need, like long-term memory |

> The engine handles *how to think*; the library handles *what to draw on while thinking*.

---

## ✨ What's inside

### The reasoning engine (`SKILL.md`, always loaded)
- **Core stance**: Pawn→Player · core goal as root · everything has a price · agency first · get to the essence (first principles)
- **Decision triage**: first grade by "reversibility / one-off vs repeated / size of bet," treating "how deeply to think" as a resource — don't use a cannon on a mosquito
- **Eight Decision Principles**: Goal Clarity · Odds Thinking · Long Game · Hedge & Fallback · Information Edge · Leverage Momentum · Antifragility · Decisive Stop-Loss
- **Eight-step process**: Goal → Situation → The Math (separate fact from emotion) → Risk & Fallback → Leverage → Time Horizon → The Call → **Close the loop / Review**
- **Multi-mode switching**: call Foresight / Rule-Rewriting / Reverse-Engineering / Leave-Room / Rule-Mastery / Compounding / Resilience by situation
- **Anti-patterns**: emotion-driven, sunk cost, single-point bet, information laziness, self-deception… flag on sight

### The wisdom library (`references/`, on demand)
| File | Contents |
|---|---|
| `decision-archetypes.md` | Ten thinking "plays" + cautionary tales (the smooth-sailing trap, the cost of hyper-specialization) |
| `principles.md` | Values · the three elements of achievement (Strength × Wisdom × Hope) · a clear-eyed worldview |
| `resilience.md` | Getting through the valley · resilience · self-knowledge · the value of failure · managing emotion |
| `human-nature.md` | Guard via institutions · position shapes narrative · seeing mechanism ≠ endorsing it · interpersonal reality |
| `systems-thinking.md` | Modular capability · holding cost · innovation as recombination · the cognitive ladder (data→knowledge→essence) |
| `strategy-patterns.md` | 10 classic situations → decision models + quick table |
| `maxims.md` | Quotable general maxims and principles (for anchoring a point) |
| `writing-craft.md` | Writing & narrative craft (villain design / self-consistent systems / foreshadowing / tension) |

---

## 📦 Install

Claude Code personal skills live under `~/.claude/skills/`. Clone straight into it:

```bash
git clone https://github.com/<your-username>/think-tank-en.git ~/.claude/skills/think-tank-en
```

Or clone elsewhere and symlink:

```bash
git clone https://github.com/<your-username>/think-tank-en.git
ln -s "$(pwd)/think-tank-en" ~/.claude/skills/think-tank-en
```

Restart / open a new Claude Code session to activate. Verify by typing `/` to see the skill list, or just bring it a decision.

---

## 🚀 Usage

The skill triggers automatically (no manual call) when you:

- Face a major choice / negotiation / investment / career decision / life dilemma
- Explicitly say "**analyze this for me calmly and rationally**" or "**break this down with a decision framework / mental models**"
- Want to systematically learn thinking, dealing with people, human nature, or innovation methods

**Example:**

```
> I have a stable job and just got an offer from an early-stage startup. I'm torn. Help me think it through calmly.
```

Claude will first triage the decision (is this an irreversible "one-way door"?), interrogate your real goal, lay out cost/benefit/probability, separate fact from emotion, give fallbacks and a stop-loss line, then offer a clear recommendation + "what signal should make you change your mind," and prompt how to review it later.

---

## 🗂 Structure

```
think-tank-en/
├── SKILL.md                      # The way of thinking / reasoning engine (always loaded)
├── README.md
└── references/                   # Wisdom · experience · memory library (loaded on demand)
    ├── decision-archetypes.md
    ├── principles.md
    ├── resilience.md
    ├── human-nature.md
    ├── systems-thinking.md
    ├── strategy-patterns.md
    ├── maxims.md
    └── writing-craft.md
```

---

## ⚖️ Ethical boundary

A thinking tool for **personal growth, negotiation, decision-making, risk management, and clear sight**.

- ✅ For: self-development, career planning, investment & game-theoretic analysis, negotiation, risk management, self-knowledge.
- ❌ Not for: manipulating or deceiving others, harming others' legitimate interests, or rationalizing harm.
- Core belief: sustainable strong players win through **positive-sum games and compounding**, not zero-sum predation; **seeing the world's cold side ≠ endorsing it.**

Every wisdom-library entry follows "insight → real-world transfer → boundary / what to strip," explicitly marking what must not be copied wholesale.

---

## 🧩 Design principles

- **Progressive disclosure**: keep only the reasoning engine always-on; load depth on demand to avoid context bloat.
- **Transfer-first**: every point gives "how to use it in reality," anchored where possible to established theory (opportunity cost, antifragility, Stoicism, Schumpeter, first principles, PDCA…).
- **Actionable conclusions**: decision outputs always give a stop-loss line and "when to change your mind" triggers. No fence-sitting.

---

## 🤝 Contributing

Issues / PRs welcome: add thinking modes, strategy patterns, anti-patterns, or improve the real-world theory anchors. Keep the unified "insight → real-world transfer → boundary" structure and include a transferable real-world use.

## 📄 License

[MIT](./LICENSE) — content is an original synthesis; free to use, modify, and share.
