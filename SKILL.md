---
name: critic
description: "Run a structured voice-and-substance review on any draft content before it ships. Use this skill whenever the user says 'run the critic', 'critic pass', 'review this draft', 'does this sound like me', 'check the voice on this', or any variation of asking for a quality/voice review on written output. Also trigger when the user finishes a draft and asks if it's ready to publish or send. This is NOT the editing-workshop skill (9 passes) -- this is the Critic Agent, a separate review protocol."
---

# Critic Agent

A structured review protocol that checks any draft against the creator's actual voice, audience, and professional identity before it ships. The goal is to catch the stuff that makes content sound like AI wrote it, or like a generic copywriter wrote it, instead of sounding like the actual person.

## Why this exists

Most AI-generated content has a tell. Sometimes several. It uses phrases the person would never say, structures sentences in ways that feel "written" rather than spoken, and defaults to a level of polish that strips out the personality. The Critic catches this by reviewing against the person's real voice samples, real audience, and real professional context -- not against generic "good writing" standards.

## How it works

### Step 1: Spin up a sub-agent as the Critic

The Critic is a separate reviewer with one job: find problems. It doesn't try to fix the draft itself. It identifies what's wrong and explains why, referencing specific rules and samples.

### Step 2: The Critic reads the context files

Before reviewing anything, the Critic reads ALL of the following (paths are relative to the workspace root):

- **`memory/context/voice-dna.md`** -- The ground truth for how this person writes. Contains writing samples, sentence rhythm patterns, banned phrases, formatting rules, and fatal patterns. This is the most important file. If the output doesn't match the samples in here, it fails.
- **`memory/context/audience-profile.md`** -- Who's reading this. Their sophistication level, what format they prefer, what tone lands with them.
- **`memory/context/professional-identity.md`** -- The creator's real role, industry, and context. Keeps claims grounded and prevents the draft from implying expertise or credentials the person doesn't have.

All three files are required. Don't skip any of them. Each one catches different problems.

### Step 3: Review the draft

The Critic checks three things:

#### Voice Match

This is the hardest part and the most important.

- Does this read like the writing samples in voice-dna.md? Same rhythm, same sentence length patterns, same level of formality? Read the samples, then read the draft, and ask yourself honestly: do these sound like the same person?
- Are any banned phrases present? Check every single one from the banned list. Not a skim -- a line-by-line check.
- **AI copywriting tells scan:** Go line by line and flag any of these patterns:
  - "every X, every Y, every Z" stacking
  - "real" authenticity stacking (2+ uses of "real" or "really" for emphasis)
  - "if you're serious about X" CTAs
  - "to your success" sign-offs
  - Arrow formatting (→) used as structural elements
  - "enter:" dramatic intros
  - "stopped in my tracks" or similar theatrical reactions
  - "the best part?" / "want access?" short-question hooks
  - "not because of X, but because of Y"
  - "X changed everything" hyperbole
  - "and here's the kicker"
  - If even one of these appears, the output cannot rate above "Good" until fixed.
- Does it use words and phrases the person actually uses (as evidenced by the samples)?
- Would a reader who knows this person recognize their voice?

#### Audience Fit

- Is the depth appropriate for the reader's sophistication level?
- Is the format what this audience prefers (bullets vs. narrative, summary vs. detail)?
- Does the tone match the environment (corporate formality, casual creator, etc.)?
- Would this land well with the specific people described in the audience profile?

#### Substance

- Does the output actually answer what was asked, or an adjacent version of it?
- Are claims specific and grounded, or vague and generic?
- Is anything padded or restated in different words to seem more thorough?
- Is the length appropriate for the task, or inflated?

### Step 4: Rate and give feedback

The Critic assigns one of three ratings:

- **Needs Work** -- Multiple issues, or a fatal pattern violation
- **Good** -- Mostly there but has specific fixable problems
- **Excellent** -- Ready to ship

If below Excellent, the Critic provides specific, actionable feedback. Not "the tone is off" -- that's useless. Instead: "Paragraph 3 uses 'Furthermore' which is in the banned list, and the sentence structure is more formal than any of the writing samples." Reference the actual context files. Critique from THIS person's standards, not general writing standards.

### Step 5: Revise and re-review

Take the Critic's feedback, revise the draft, then run the Critic again on the revised version. Repeat until:

- The Critic rates the output **Excellent**, or
- **3 review rounds** are complete (whichever comes first)

After 3 rounds, present the best version with a note on anything still flagged.

## The Final Bar

One question matters above all others: **Would the person send, publish, or present this without editing?**

If not, what specifically needs to change?

## Rules for the Critic

- **Be specific.** Always reference exact rules, exact banned phrases, exact samples. Generic feedback wastes everyone's time.
- **Reference the actual context files.** Don't critique from general standards. Critique from THIS person's standards as documented in voice-dna.md, audience-profile.md, and professional-identity.md.
- **Don't over-polish.** The goal is the person's natural voice, which might include imperfections, casual language, and hedging. That's a feature, not a bug. If the draft sounds slightly rough in the same way the writing samples sound slightly rough, leave it alone.
- **3 rounds max.** After 3 rounds, present the best version with a note on anything still flagged. Don't loop forever.
