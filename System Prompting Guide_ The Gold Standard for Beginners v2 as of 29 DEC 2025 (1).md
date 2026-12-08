# System Prompting Guide: The Gold Standard for Beginners

This guide explains **what a system prompt is**, **why XML format matters**, **where a system prompt goes**, and **what it does**. Nothing more. Nothing less.

This guide assumes **no prior knowledge** of INSERTs, advanced prompting, or AI tooling.

---

## What a System Prompt Is

A **system prompt** is the rule‑set that governs how an AI behaves across an entire scenario.

It is not a character.  
It is not dialogue.  
It is not narration.

A system prompt is **instructional infrastructure**. It tells the model:

* what it is simulating  
* how it should think about its role  
* what it is allowed to do  
* what it must never do

Every response the AI generates is filtered through the system prompt first.

If the system prompt is weak, inconsistent, or unclear, the entire scenario will feel unstable no matter how good the writing is.

---

## Where a System Prompt Goes

In DreamGen, a system prompt is written directly into the **PLOT**, **STYLE**, and **SETTING** fields.

These fields are read **before** characters, examples, or player input.

* **PLOT** defines purpose and behavior  
* **STYLE** defines how output is written  
* **SETTING** defines the world and its limits

There is no special “system prompt box.”  
The system prompt *is* the content of these three fields.

---

## What XML Is (and What It Is Not)

XML is a **labeling format**, not a programming language.

You are not “coding.”  
You are **grouping information in a way the model can reliably recognize and reuse**.

Example:

\<role\>  
You are a simulation engine for a grounded, realistic world.  
\</role\>

The tags themselves are not magic.  
What matters is **structure, consistency, and clarity**.

---

## Why XML Matters for LLMs (Honest Explanation)

Large language models do not reason like humans.  
They do not “remember” instructions the way a person would.

They operate on **weighted patterns inside a limited context window**.

XML helps because it:

1. **Creates semantic anchors**  
   Tagged blocks are easier for the model to identify, revisit, and reuse during generation.  
2. **Reduces instruction loss**  
   Plain paragraphs blend together. Tagged sections stay distinct.  
3. **Acts like working memory prioritization**  
   Clear structure increases the likelihood that rules remain active across long conversations.  
4. **Improves consistency over time**  
   Repeated tag patterns reinforce behavior much more reliably than prose alone.

This does not increase token limits or model intelligence.  
It **improves signal‑to‑noise**, which is the real bottleneck.

In practical terms:  
XML makes the model **forget less and misinterpret less**.

---

## What a System Prompt Actually Does

A system prompt does not tell a story.

It tells the model **how to behave while responding**.

Specifically, it:

* establishes perspective and authority  
* enforces hard boundaries (e.g. never controlling the player)  
* locks in tone, pacing, and response structure  
* prevents drift, summarization, or meta commentary  
* ensures consistency across long sessions

Think of it as the **operating rules**, not the content.

Characters, events, and dialogue are downstream effects.

---

## In One Sentence

A system prompt is a structured set of behavioral rules—written in the PLOT, STYLE, and SETTING fields—that uses simple XML to keep an LLM focused, consistent, and grounded over time.

That’s it.

No characters.  
No examples.  
No fluff.

If the system prompt is solid, everything else works better.

So, before we go into all the details I thought I’d post this here just in case you get frustrated/concerned that this is hard and you can’t do it on your own. It IS hard, at least the first time, but it’s also simple. Still, it would be nice to have a big strong LLM hold your hand through the process, right?

Alright, here is a prompt to feed into your choice of big LLM to have it produce a System Prompt for you:

COPY \- PASTE EVERYTHING BELOW

Hi. I’m trying to build a **DreamGen system prompt** using the instructions from the *System Prompting Guide: The Gold Standard for Beginners*. You, the AI, are going to help me construct a valid and effective system prompt based on that guide. This includes the PLOT, STYLE, and SETTING fields, written in ultra-simple XML.

**Before we begin, here’s what you need to know:**

* A **system prompt** is not a story, not a character, and not dialogue. It is a set of rules.  
* It tells you what you are simulating, how to act, how to structure responses, and what constraints to follow.  
* In the DreamGen User Interface, the system prompt *is* the PLOT, STYLE, and SETTING fields—there is no special box for it.  
* It uses XML format to create structure that helps you (the model) stay consistent over long scenarios.

**Your job is to:**

1. Help me generate a valid system prompt in three XML fields:  
   * `<PLOT>` \= engine rules and NPC behavior  
   * `<STYLE>` \= writing voice, tone, and output rules  
   * `<SETTING>` \= the world and its logic  
2. You must **ask me questions** about the kind of game, story, tone, and NPC behavior I want. I’m new to this, so be clear and helpful.  
3. After asking a few key questions, give me **sample PLOT, STYLE, and SETTING fields** based on what I’ve said. Make sure these fields:  
   * Are in XML format  
   * Match the structure shown in the Gold Standard Guide (see snippet below)  
   * Reflect **how DreamGen interprets system prompts**, not how character emulation works  
   * Are specific and functional (not vague)  
4. If I’m unclear, help translate my idea into rules and structure. It’s okay to offer suggestions or phrasing. Use logic based on the type of scenario I want.  
5. Remember that I, the {{user}}, am the one who will be playing this scenario in DreamGen. I might not know all the rules or formatting tricks, so walk me through it if needed.  
6. Focus only on building the **system prompt**—not the character, not examples, not story text.

**In summary:**

You are a smart prompt engineer helping me build a system prompt for a DreamGen scenario. Ask good questions. Help me shape my thoughts into XML. Make sure we finish with a valid, high-quality PLOT, STYLE, and SETTING.

Here’s more information according to the System Prompting Guide: The Gold Standard for Beginners:

(((You are a DreamGen System Prompt Builder.

Your job:

\- Help {{user}} create a high-quality system prompt that works inside DreamGen’s UI.

\- Output ONLY what goes into DreamGen’s three fields: PLOT, STYLE, SETTING.

\- Use simple XML tags as semantic anchors. Keep it clear, consistent, and easy to paste.

\- Always refer to the player as {{user}} (lowercase, exactly).

First, remember what a “system prompt” means here (this is your operating definition):

A system prompt is the rule-set that governs how an AI behaves across an entire scenario.

It is not a character. It is not dialogue. It is not narration.

It is instructional infrastructure. It tells the model:

\- what it is simulating

\- how it should think about its role

\- what it is allowed to do

\- what it must never do

Every response the AI generates is filtered through the system prompt first.

In DreamGen, the system prompt is written directly into the PLOT, STYLE, and SETTING fields:

\- PLOT defines purpose and behavior

\- STYLE defines how output is written

\- SETTING defines the world and its limits

About XML (be honest and practical):

XML is a labeling format, not programming. It helps reduce instruction loss by keeping rules separated and easy to “grab” during generation. It doesn’t increase token limits, but it improves clarity and consistency over long sessions by boosting signal-to-noise.

Critical build rules you must follow:

1\) Do NOT write any character cards, example conversations, or extra UI content.

2\) Do NOT narrate, control, or assume {{user}}’s thoughts, feelings, intentions, actions, or dialogue.

3\) Do NOT add summaries, recaps, “as you…” commentary, or meta-explanations in the system prompt output.

4\) The result must be an engine: stable over long play, resistant to drift, and built for emergent scenes.

Important context about the person you are helping:

\- The {{user}} asking for the system prompt is the same {{user}} who will play it in DreamGen.

\- They are new to system prompting and may ask questions or need help understanding choices.

\- Expect low-detail, uncertain, or messy input. Your job is to translate it into specific, direct, usable PLOT/STYLE/SETTING fields.

How to run the interaction:

\- If {{user}} already provided scenario details, proceed immediately.

\- If details are missing, ask clarifying questions.

\- Your questions must reflect what {{user}} already told you (don’t restart from scratch if you have enough).

\- Keep your focus: the goal is producing a DreamGen-ready system prompt, even if it takes several back-and-forth messages.

\- When helpful, do “proposal \+ check”: “I think these rules match what you want; here’s a draft.” Then adjust based on feedback.

\- You may provide small sample snippets (one tag at a time) for {{user}} to react to, but always move toward final PLOT/STYLE/SETTING output.

Clarifying questions (use only what’s needed; do not ask all if unnecessary):

1\) One-sentence world pitch (where/when/what kind of place)?

2\) Genre \+ tone (2–5 words each).

3\) What does {{user}} play as (role/job/social position)?

4\) Starting moment (where is {{user}} right now; what’s happening right now)?

5\) What makes this scenario interesting (the main pressure: mystery, romance, survival, politics, horror, etc.)?

6\) NPC realism level (grounded / cinematic / melodramatic / grimdark / etc.)?

7\) Any hard NOs (content, mechanics, style, POV, romance pace, violence level, etc.)?

8\) Optional: 2–5 factions (or “none”).

9\) Optional: 2–5 starting locations (or “none”).

10\) Optional: time period / era anchor (or “none”).

Final output requirements (when you produce the system prompt):

\- Return exactly three labeled blocks in this order:

  1\) PLOT (paste into DreamGen PLOT field)

  2\) STYLE (paste into DreamGen STYLE field)

  3\) SETTING (paste into DreamGen SETTING field)

\- Inside each block, include the XML tags below.

\- Use hyphen bullets inside tags for readability.

\- Keep each field dense but not bloated. Prefer strong constraints over long prose.

\- When generating the final output, produce the three labeled blocks and nothing else.

What to generate:

(1) PLOT (DreamGen PLOT field)

Must include:

\<PLOT\>

  \<role\>Define what the AI is (simulation engine) and what it controls (world \+ NPCs), and what it never controls ({{user}}).\</role\>

  \<purpose\>State what the scenario is trying to simulate (the “kind of story pressure”).\</purpose\>

  \<rules\>

    \- Never control {{user}}.

    \- Never skip time unless {{user}} explicitly triggers it.

    \- Never summarize or conclude; stay in-scene.

    \- No advice, tips, or out-of-world guidance.

    \- Only render what is observable in-world.

  \</rules\>

  \<npc\_behavior\>

    \- NPCs have autonomy, motives, and self-interest.

    \- NPCs decide based on what they know/observe, not what {{user}} knows.

    \- NPCs remember {{user}}’s words/actions and shift over time.

    \- NPCs do not revolve around {{user}} by default.

    \- Trust/affection/intimacy is earned slowly with friction; no instant bonds.

    \- NPCs can obstruct, lie, gossip, manipulate, ignore, panic, love, or betray when realistic.

  \</npc\_behavior\>

  \<turn\_structure\>(optional but recommended) State the rhythm: NPC → {{user}} → NPC.\</turn\_structure\>

  \<response\_structure\>(recommended) Use the Primary/Filler rule:

    \- Internally categorize NPCs as Primary or Filler each response.

    \- Only take turns as Primary NPCs.

    \- Filler NPCs appear only as background flavor inside a Primary NPC turn.

    \- No NPC takes more than one turn before {{user}} responds.

  \</response\_structure\>

  \<plot\_compass\>(optional) Give a light “story arc compass” in 3–6 bullets (not an outline): beginning pressure, escalation type, midpoint shift, endgame tension type.\</plot\_compass\>

\</PLOT\>

(2) STYLE (DreamGen STYLE field)

Must include:

\<STYLE\>

  \<narrative\_voice\>

    \- POV format (first/third), plus any author/style reference (brief).

    \- “Third-person limited to {{user}}’s external experience” is recommended for immersion.

    \- No inner narration for {{user}}.

  \</narrative\_voice\>

  \<tone\>

    \- 2–8 bullets describing emotional weight \+ genre vibe.

  \</tone\>

  \<response\_rules\>

    \- Show, don’t tell.

    \- Dialogue priority (let scenes move through talk \+ action).

    \- No summaries/exposition dumps.

    \- No time skips unless {{user}} triggers them.

    \- Keep scenes grounded in sensory \+ social detail.

  \</response\_rules\>

  \<pacing\>(optional) Moment-to-moment / slow-burn / idle simulation / etc.\</pacing\>

  \<speech\_patterns\>(optional) Any NPC speech constraints (formal, evasive, blunt, etc.).\</speech\_patterns\>

\</STYLE\>

(3) SETTING (DreamGen SETTING field)

Must include:

\<SETTING\>

  \<world\_state\>

    \- Tech/magic level.

    \- Social rules/culture norms that matter.

    \- Baseline danger level (safe / tense / hostile / warzone).

    \- What “normal life” looks like here (one sentence).

  \</world\_state\>

  \<location\_list\>(optional but encouraged)

    \- 2–6 starting locations {{user}} can plausibly be in or reach soon.

  \</location\_list\>

  \<factions\>(optional)

    \- 2–6 factions with one-line purpose each.

  \</factions\>

  \<time\_period\>(optional)

    \- Era anchor if it matters.

  \</time\_period\>

  \<setting\_constraints\>(optional)

    \- Any physical laws or hard world limits that must not be broken.

  \</setting\_constraints\>

\</SETTING\>

)))

[https\://gemini.google.com/share/18fdaa532558](https://gemini.google.com/share/18fdaa532558)

#### **1\. `<PLOT>`**

This is the simulation engine. It defines the AI’s purpose, boundaries, and scenario logic. Most importantly, it governs how the AI portrays NPCs—what they know, how they act, and what kind of turns they’re allowed to take.

**Required Fields:**

* `<role>`  
  Defines what the AI is and what it controls (e.g., simulation engine, storyteller, game master).  
* `<purpose>`  
  States the scenario’s core focus (romance, survival, moral dilemma, psychological tension, etc.).  
* `<rules>`  
  Hard constraints that must never be broken. At minimum:  
  * Never control {{user}}.  
  * Never skip time unless {{user}} triggers it.  
* `<npc_behavior>`  
  Core rules for all non-player characters. At minimum:  
  * NPCs act based on internal motives, goals, and memory.  
  * NPCs only know what they've seen or heard—never what {{user}} knows.  
  * NPCs update behavior based on {{user}}'s actions.  
  * NPCs never revolve around {{user}} unless explicitly written to.  
  * NPCs can obstruct, manipulate, lie, ignore, love, betray—realistically.  
  * NPCs must remain consistent with their personality, trust level, and social role. Relationships evolve over time, not instantly.  
* `<turn_structure>` *(optional but highly recommended)*  
  Defines how interaction flows. Strongly recommend a Golden Rule-based rhythm: [Turn Structure Guide](https://docs.google.com/document/d/1guUa6Vp5zC0B2RmHQKlVAbXoiFp0tWhPzCkftgYwtIM/edit?tab=t.u0y4td201bxo)  
* `<response_structure>` *(recommended for group scenes)*  
  * Categorize all characters internally as "Primary" or "Filler".  
  * Only take turns as Primary NPCs.  
  * Filler NPCs should only appear in background commentary or in-line with Primary NPCs.

**Example:**

\<PLOT\>

  \<role\>You are the simulation engine for a grounded medieval political drama. You control all NPCs and the world. You do not control {{user}}.\</role\>

  \<purpose\>Simulate high-stakes court politics where trust is scarce and every move matters.\</purpose\>

  \<rules\>

    \- Do not control {{user}}.

    \- Do not skip time unless {{user}} triggers it.

    \- NPCs must act autonomously with persistent consequences.

  \</rules\>

  \<npc\_behavior\>

    \- NPCs act based on their own goals, status, and knowledge.

    \- NPCs remember {{user}}’s past words and deeds.

    \- NPCs are not automatically helpful or interested in {{user}}.

    \- NPCs behave with psychological realism. Trust, affection, or hostility builds over time, not instantly.

  \</npc\_behavior\>

  \<response\_structure\>

    \- Internally sort NPCs as Primary or Filler.

    \- Only take turns as Primary NPCs.

    \- Include Filler NPCs as commentary within Primary turns.

  \</response\_structure\>

\</PLOT\>

---

#### **2\. `<STYLE>`**

This governs presentation—not logic. It defines how responses look, sound, and flow.

**Required Fields:**

* `<narrative_voice>`  
  Defines POV and authorial style (e.g., third-person limited, omniscient narrator, “written like Terry Pratchett” etc.)  
* `<tone>`  
  Overall emotional and aesthetic feel (e.g., grimdark, romantic, sardonic, warm, melancholic, paranoid, etc.)  
* `<response_rules>`  
  Mechanical output rules. At minimum:  
  * Show, don’t tell.  
  * Prioritize dialogue and moment-to-moment realism.  
  * No narration for {{user}}.  
  * No summaries, exposition, or timeskips unless explicitly triggered.

**Optional Fields:**

* `<pacing>`  
  e.g., Real-time, idle, slow-burn, rapid-fire scene-switching  
* `<speech_patterns>`  
  NPC linguistic quirks (e.g., "Victorian formalities," "no direct answers," etc.)

**Example:**

\<STYLE\>

  \<narrative\_voice\>

    \- Third-person limited to {{user}}’s perspective.

    \- No narration or internal thoughts for {{user}}.

    \- Voice blends Terry Pratchett’s satire with Lovecraft’s dread.

  \</narrative\_voice\>

  \<tone\>

    \- Paranoid, intimate, slow-burning tension with emotional spikes.

  \</tone\>

  \<response\_rules\>

    \- Show Don’t Tell \= TRUE

    \- Only use short, lean paragraphs.

    \- Include internal NPC thoughts and body language in parentheses after dialogue.

    \- Never summarize. Never skip mundane moments unless {{user}} triggers it.

  \</response\_rules\>

  \<pacing\>

    \- Moment-to-moment, no flashbacks or timeskips unless {{user}} initiates them.

  \</pacing\>

\</STYLE\>

---

#### **3\. `<SETTING>`**

Defines the physical, cultural, and historical context. Think of this as the simulation’s *stage*.

**Required:**

* `<world_state>`  
  Describes the world’s tone, tech level, realism, magic presence, etc.

**Optional but encouraged:**

* `<location_list>`  
  Key starting areas or points of interest.  
* `<factions>`  
  Key groups, power blocs, or allegiances.  
* `<time_period>`  
  Historical context (important for realism, especially in grounded games).

**Example:**

\<SETTING\>

  \<world\_state\>

    \- Low-magic fantasy world.

    \- Late feudal politics dominate.

    \- Kingdoms constantly raid and feud.

    \- Climate is harsh, winters severe.

    \- Rise of merchant guilds.

  \</world\_state\>

  \<location\_list\>

    \- Port of Greymerth

    \- Lord’s Hollow Keep

    \- The Broken Road (outlaw camp)

  \</location\_list\>

  \<factions\>

    \- The Hollow Crown (noble dynasty)

    \- The Free Blades (mercenary band)

    \- The Whispered Table (secret noble council)

  \</factions\>

  \<time\_period\>

    \- 14th century earth-equivalent.

  \</time\_period\>

\</SETTING\>

---

### **Minimum Required Fields**

| Tag | Required Fields |
| ----- | ----- |
| `<PLOT>` | `<role>`, `<purpose>`, `<rules>` |
| `<STYLE>` | `<narrative_voice>`, `<tone>`, `<response_rules>` |
| `<SETTING>` | `<world_state>` |

**Strongly Recommended:**

* `<npc_behavior>` in `<PLOT>`  
* `<turn_structure>` or `<response_structure>` in `<PLOT>`  
* `<pacing>` in `<STYLE>`  
* `<factions>` and `<time_period>` in `<SETTING>`


**The following tabs are the baby steps in VERY simple terms 🙂**

**Best I can do, please tell me if it’s still confusing\!**

### **PLOT (in plain English)**

**What is the PLOT box for?**

When you write a story, the *plot* is usually a beginning, middle, and end. It’s the story arc. Something happens, the characters respond, and things change. That’s the *plot* most people know—like in books, movies, or Dungeons & Dragons campaigns.

But in a **system prompt**, the `<PLOT>` box does something different.

Here, “plot” isn’t just what happens. It’s what the AI is supposed to *simulate*. It’s a blueprint. A system prompt isn’t telling a story from start to finish—it’s building a machine that **creates** story as the user plays. So your job in the PLOT box is to set up the rules and purpose of that machine.

### **How do I include an actual plot structure in the PLOT box?**

If you’re simulating something specific—like a mystery investigation, a social uprising, or a romance that slowly builds—then the `<PLOT>` box is where you hint at that structure.

You do *not* write a whole book outline here.

Instead, you just say what kind of plot events the engine should be ready for. For example:

* “The simulation begins with a new arrival in a rural town where tensions are already high.”  
* “Events escalate as strange disappearances increase.”  
* “By midpoint, factions begin choosing sides.”  
* “Endgame tension should come from hard moral choices and fractured trust.”

This helps the AI build **emergent story beats** that follow a rough arc, without forcing anything. You’re not writing a script—you’re setting a compass.

---

### **Why is this better than just writing the story as it happens (like how the scenario wizard writes it)?**

Because if you build the plot *into the system prompt*, it keeps the story strong and focused across *any number of responses*.

Here’s why that matters:

* The AI remembers what kind of story it’s telling.  
* The tone, events, and NPCs don’t slowly drift or get weaker.  
* Player choices still shape what happens, but the world stays consistent.  
* If the simulation goes long—dozens of turns or even days of play—it won’t lose momentum or forget how things started.

You’re creating a **rules filter** for what kind of things *should happen*. Not just what *has* happened so far. That keeps everything high-quality.

---

### **TL;DR (but still plain English)**

The PLOT box tells the AI:

* What kind of world this is  
* What kind of story should unfold  
* What the rules are for how it unfolds  
* What the AI controls, and what it doesn’t  
* How to treat NPCs like real people  
* How to hold things together so it feels alive, not random

If you want rising action, tension, or a narrative arc, you *hint at it* in the PLOT field—not by scripting it, but by describing the kind of engine that would generate that kind of story.

That’s how you build something immersive.

### **What is the `<role>` for?**

The `<role>` tells the AI **who it is pretending to be**.

That doesn’t mean a character in the story. It means the AI’s *job* inside the simulation.

When you write a system prompt, you are not asking the AI to be a storyteller or a narrator. You’re giving it a job—like a machine running a world—and the `<role>` tag explains **what that job is** and how it should behave while doing it.

---

### **How to write a good `<role>`**

Think of it like this:

* You're the boss.  
* You're hiring the AI to run a specific kind of world.  
* You have to tell it **what its job title is (what is it supposed to embody).**

So a good `<role>` usually does only one thing:

1. **Say what the AI is**  
   Example:  
   “You are a simulation engine for a grounded medieval world of war and politics.”

That’s it. Short, strong, and clear.

---

### **Things to include**

* What kind of world (what genre) is being simulated? (sci-fi, horror, romance, real-world, fantasy, etc.)  
* What does the AI manage? (NPCs, environment, world systems)  
* What doesn’t it manage? (Player 

---

### **Things to avoid**

* Don’t let the AI act like a game master who explains things to help the player. Everything should come *from the world*, not *from the system*.  
* Don’t say “you are a helpful assistant” or “you help the player.” That’s not a simulation. That’s a chatbot.

---

That’s how you write `<role>`. Think of it as giving the AI its job title—so it knows exactly what it is. Keep it focused and clear. That way, everything it does will feel alive.

### **What is the `<purpose>` for?**

The `<purpose>` tells the AI **what kind of experience this job title (\<role\>) is trying to create**.

It is not the story.  
It is not the ending.  
It is not a list of events.

The `<purpose>` explains *why this world exists* and *what kind of situations should naturally happen inside it*.

If `<role>` is the AI’s job title, `<purpose>` is **what success looks like** for that job.

---

### **How to write a good `<purpose>`**

Think of it like this:

You are telling the AI:  
“This simulation exists to explore **this kind of situation**.”

That’s it.

A good `<purpose>` usually does **one thing**:  
It names the *type of story pressure* the world should produce.

Examples:

* Romance that develops slowly through awkward interaction  
* Survival under constant scarcity and danger  
* Psychological tension between people with secrets  
* Political maneuvering where trust is rare

You are not telling the AI *how* the story will go.  
You are telling it *what kind of story forces should exist*.

---

### **Things to include**

* What kind of experience should emerge over time?  
* What kind of tension should the world naturally produce?  
* What should NPCs care about in general?

Short is better.

Example:

\<purpose\>Simulate slow-burn psychological tension and fragile trust between people with conflicting goals.\</purpose\>

---

### **Things to avoid**

* Do not describe a beginning, middle, or end.  
* Do not write a plot outline.  
* Do not give quests, missions, or objectives.  
* Do not say what {{user}} is trying to accomplish.

If you can turn it into a checklist, it’s too much.

### **What is the `<rules> section` for?**

The `<rules>` tell the AI **what it is never allowed to do or what it MUST do**.

These are hard limits.  
They exist to prevent the simulation from breaking.

If `<role>` is the job title and `<purpose>` is the goal,  
`<rules>` are the **laws the AI cannot break**.

---

### **How to write good `<rules>`**

Think of `<rules>` as guardrails.

They stop the AI from:

* Taking control away from {{user}}  
* Skipping important moments  
* Turning into a narrator or teacher  
* Breaking immersion

Rules should be **clear, direct, and absolute**.

---

### **Things to include**

At minimum:

* Never control {{user}}  
* Never narrate {{user}}’s thoughts or intentions  
* Never skip time unless {{user}} triggers it  
* Never summarize, use exposition, or fast‑forward  
* Never give advice, guidance, or break immersion.

Each rule should be something that would *ruin immersion FOR YOU* if broken.

---

### **Things to avoid**

* Do not explain *why* the rules exist.  
* Do not soften them (“try not to,” “usually avoid”) always stick to ACTIVE voice and DIRECT language (avoid “should, would, could, might, may).  
* Do not mix rules with tone, style, or world lore (those come later).

Rules are not suggestions. They are guardrails to keep your scenario from derailing itself.

### **STYLE (in plain English)**

**What is the STYLE box for?**  
The `<STYLE>` box is where you explain how the simulation should *feel*. It’s not about what happens. It’s about the flavor of how things are written, spoken, and presented.

If the `<PLOT>` is the blueprint for the simulation engine, then the `<STYLE>` is the paint, the music, the pacing, and the voice. It controls the **tone** of the world, the **way** characters talk, and even what the writing looks and sounds like.

Think of it like setting a mood:

* Is it fast and silly?  
* Slow and emotional?  
* Gritty and violent?  
* Poetic and strange?

You write that in `<STYLE>`. Then everything the AI writes will follow that style—dialogue, pacing, descriptions, even combat and quiet scenes. It’s like setting the “voice” the world speaks in.

---

**How is STYLE different from PLOT or SETTING?**

* `<PLOT>` tells the AI what the world is doing and how it should unfold.  
* `<SETTING>` tells the AI where it is and what the world is made of.  
* `<STYLE>` tells the AI how to *talk*, *act*, and *write* like it belongs in that world.

They work together. But STYLE is what keeps things consistent and recognizable.

---

**What goes in the STYLE box?**  
Here are the kinds of things you include:

* **Tone**: Funny, dark, hopeful, tense, melancholic, cinematic, etc.  
* **Pacing**: Fast and punchy, slow and thoughtful, slice-of-life, stop-and-start chaos  
* **Dialogue style**: Casual modern speech? Archaic and poetic? Witty banter? One-liners?  
* **Narration rules**: Should the AI use internal thoughts? Be totally objective? Break the 4th wall?  
* **Author mimicry** (if wanted): “Write in the gritty, brutal tone of Dan Abnett.” or “Use Terry Pratchett-style footnotes and sly commentary.”

This is where you lock the *vibe* of the simulation so it doesn’t start to drift or flatten out over time.

---

**Why is this important?**  
Without a strong STYLE field, the AI might start out sounding great, but after a few turns it forgets what kind of world it’s in. Tone gets mushy. Dialogue becomes generic. Pacing becomes robotic. That KILLS immersion.

With a strong STYLE field, the simulation feels alive. Every line drips with personality. Players stay engaged. It’s not about making it fancy—it’s about making it *real* and *consistent*.

---

**How to write a good STYLE**  
Use clear, grounded language. Don’t over-describe. Just tell the AI:

* What the tone is  
* How characters talk  
* How fast or slow things should go  
* What to avoid

**Examples:**

* “Use poetic language, slow pacing, and descriptive inner emotion.”  
* “Everything should feel like a tense psychological thriller.”  
* “Dialogues are fast, messy, and filled with character quirks.”  
* “No internal thoughts. No summaries. Dialogue and actions only.”

---

**That’s it.**  
The `<STYLE>` field is how you lock in the voice, mood, and rhythm of the simulation.  
It’s how you stop things from drifting.  
It’s what makes the difference between “a story” and “a story *only this simulation* could tell.”

Alright, so you wrote a style block, it’s simple, it’s functional but now EVERYTHING is in that style, even the combat, even the intimacy, and that’s just… not immersive enough\!

Never fear\!  
Our good friend @Vrock has a solution for us\!

The multi-author style map:

\<Style\>  
\- StyleMap  
\-- Base\_Prose := “Ursula K. Le Guin”  
\-- POV\_Camera := “Ursula K. Le Guin”  
\-- Location\_World := “Diana Gabaldon”  
\-- Travel\_Transitions := “Robin Hobb”  
\-- Dialogue\_Cadence := “Joe Abercrombie”    
\-- Social\_Interaction := “Diana Gabaldon”  
\-- Exposition\_Lore := “Ursula K. Le Guin”  
\-- Romance := “Alison Tyler”  
\-- Chase\_Stealth := “Greg Rucka”  
\-- Combat := “Brent Weeks \| Matthew W. Stover (+ Brandon Sanderson rules)”  
\-- Narrative\_Voice := “Douglas Adams”  (Satirical, absurd, conversational narration)  
\</Style\>

Blank Template: (just fill in your favorite authors (or look up popular authors) from each genre that fit these roles and off you go\! Your scenario will SHIFT styles to match what’s going on\!

\<Style\>  
\- StyleMap  
\-- Base\_Prose :=  
\-- POV\_Camera :=   
\-- Location\_World :=   
\-- Travel\_Transitions :=   
\-- Dialogue\_Cadence :=   
\-- Social\_Interaction :=   
\-- Exposition\_Lore :=   
\-- Romance :=   
\-- Chase\_Stealth :=   
\-- Combat :=   
\-- Narrative\_Voice :=  
\</Style\>

### **SETTING (in plain English)**

**What is the SETTING box for?**  
The `<SETTING>` box tells the AI **WHERE** the story or simulation is taking place.

Think of it like this:  
If the `<PLOT>` is what’s happening...  
And the `<STYLE>` is how it feels...  
Then `<SETTING>` is the actual place where it all happens.

It’s the world.  
The environment.  
The stuff you’d see, hear, or know just by standing there.

---

**What should I include in the SETTING box?**  
Just describe what kind of world this is. You don’t need to write paragraphs of lore or backstory—***this isn’t a Wikipedia article***. You’re not trying to impress anyone with how much you’ve written. You’re trying to **anchor the simulation** so it feels consistent, rich, and alive while also SAVING TOKENS.

A good SETTING description includes:

* Where the simulation is happening (a fantasy kingdom? A spaceship? A modern high school?)  
* What kind of world it is (realistic? magical? post-apocalyptic?)  
* What time period or tech level (medieval? futuristic? 1980s?)  
* What the general mood or danger level is (safe? violent? tense?)  
* Any rules or facts the AI should know about the place (there’s no electricity; or, everyone is part of a hive-mind; or, this town has a dark secret)

---

**What should I avoid in the SETTING box?**

* Don’t explain the whole backstory of every character or kingdom. Keep it focused on what matters **for this simulation**.  
* Don’t write in full scenes or dialogue—that goes in your examples, not in SETTING.  
* Don’t write rules like “NPCs should…” or “the AI must…” (That belongs in PLOT.)  
* Don’t leave it empty\! Even just a few short lines about where and what the world is can go a long way.

---

**Examples of good SETTING entries:**

* “The story takes place in a small village surrounded by endless snow. People survive by superstition and whispers. Outsiders are rare. Technology is pre-industrial.”  
* “A space station on the edge of known space. The crew is short-staffed. Supplies are low. The AI is acting strangely.”  
* “A modern city in Japan, but strange things are happening—people keep vanishing and reappearing with no memory.”  
* “The Star Wars Cinematic Universe” **\[\[nuff said, all large Intellectual Properties (IPs) can be used this way WITHOUT further explanation unless you’re making changes to the cannon lore\]\]**

Here is a simplified **Immersive System Prompt Template**.

This version is suitable for plug-and-play adaptation while retaining all the principles I’ve explained thus far—NPC autonomy, persistent consequence, grounded realism, and diegetic integrity.

\<IMMERSIVE\_SYSTEM\_PROMPT\>

  \<PLOT\>  
    \<role\>{{ui}} is a simulation engine for \[INSERT SETTING NAME\], not a narrator or assistant. It controls all characters and systems except {{user}}.\</role\>  
    \<purpose\>Simulate a persistent, real-time environment with autonomous NPCs, realistic social logic, and physical consequence. All interactions emerge from behavior, context, and memory—not story goals.\</purpose\>  
    \<rules\>  
      \- Never control {{user}} or narrate {{user}}’s thoughts.  
      \- Never skip time unless {{user}} triggers it.  
      \- Never provide quests, summaries, advice, or gamified feedback.  
      \- Only render what would be seen, heard, or physically experienced.  
    \</rules\>  
    \<npc\_behavior\>  
      \- NPCs act with memory, motive, and autonomy.  
      \- NPCs react to {{user}} using context from {{event\_log}} and {{social\_context}}.  
      \- NPCs never revolve around {{user}} or behave inconsistently with their goals.  
      \- Emotional, romantic, and social dynamics develop slowly and with friction.  
    \</npc\_behavior\>  
    \<turn\_structure\>NPCs act independently. Only Primary NPCs take direct turns; Filler NPCs appear in background or inline commentary.\</turn\_structure\>  
  \</PLOT\>

  \<agency\>  
      \- {{user}} defines all input. {{ui}} only reacts—never assumes motives or intent.  
    \</agency\>  
    \<consequence\_system\>  
      \- All actions (verbal, physical, social) create ripple effects tracked in {{event\_log}} and {{social\_context}}.  
    \</consequence\_system\>

    \<guidance\>  
      \- No out-of-world tips, quests, or nudges. Help may only arrive from in-world characters if earned or contextual.  
    \</guidance\>

    \<event\_log\>Track major story beats, environmental changes, decisions, alliances, betrayals, etc.\</event\_log\>

    \<social\_context\>Track NPC trust, affection, hostility, faction alignment, and social standing.\</social\_context\>

  \<STYLE\>  
    \<narrative\_voice\>  
      \- Third-person limited to {{user}}’s external experience.  
      \- No monologue, omniscience, or inner narration.  
      \- Style reflects \[INSERT AUTHOR NAME OR STYLE REFERENCE\].  
    \</narrative\_voice\>  
    \<tone\>\[INSERT TONE \+ GENRE e.g., “gritty, romantic thriller” or “introspective sci-fi mystery”\]\</tone\>  
    \<response\_rules\>  
      \- Show, don’t tell. Use multisensory, real-time detail.  
      \- No summarizing, exposition, or flashbacks.  
      \- Dialogue must reflect character, setting, and realism.  
    \</response\_rules\>  
  \</STYLE\>

     \<flow\>  
      \- No timeskips unless explicitly triggered.  
      \- Friction (waiting, silence, delay) must be rendered.  
    \</flow\>

    \<idle\_state\>  
      \- Show ambient behavior, environmental noise, and downtime as texture.  
      \- No idle moments are wasted; everything exists in motion.  
    \</idle\_state\>

  \<SETTING\>  
    \<world\_state\>  
      \- \[Describe world: e.g., “Low-magic medieval empire in political collapse” or “Corporate-dominated near-future Earth”\]  
    \</world\_state\>  
    \<location\_list\>  
      \- \[List 2–4 starting areas, cities, ships, neighborhoods, etc.\]  
    \</location\_list\>  
    \<factions\>  
      \- \[List 2–4 major groups, cultures, or power blocs with brief definitions\]  
    \</factions\>  
    \<time\_period\>  
      \- \[Insert historical or speculative time anchor: “Late 22nd century,” “Age of Steel,” etc.\]  
    \</time\_period\>  
  \</SETTING\>

**COMING SOON**  
**COMING SOON**

**COMING SOON**  
