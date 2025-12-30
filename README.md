# Oracle

AI executive coaching that actually works. Uses Claude to run structured sessions based on frameworks from Marshall Goldsmith and Robert Kegan. These are the people who coach Fortune 500 CEOs.

**Why this exists:** Real executive coaching costs $10-15k/month. The frameworks are public. The accountability structure is reproducible. This gets you maybe 60-70% of the value at 0% of the cost.

Built with [Claude Code](https://docs.claude.com/en/docs/claude-code).

## Quick Start

```bash
git clone https://github.com/krispuckett/oracle-coach.git
cd oracle-coach
chmod +x oracle-coach
sudo ln -sf $(pwd)/oracle-coach /usr/local/bin/oracle

# Create your coaching document
cp templates/the-oracle-template.md ~/the-oracle.md

# Run intake (45-60 min, do this first)
oracle intake
```

## Daily Workflow

```bash
# Morning (2 min)
oracle accountability    # Surface overdue commitments

# Evening (3 min)  
oracle daily             # Score your effort 1-10

# Weekly (20 min)
oracle tactical          # Accountability + real coaching
```

## All Commands

### Sessions

| Command | Time | Use When |
|---------|------|----------|
| `oracle tactical` | 20 min | Weekly check-in |
| `oracle immunity` | 60 min | "I know I should but I don't" |
| `oracle decision "topic"` | 30 min | Thinking through a choice |
| `oracle feedback` | 45 min | Processing external feedback |
| `oracle retro "Q4"` | 30 min | Retrospective on a period |
| `oracle open` | varies | Whatever you need |

### Daily

| Command | Time | Purpose |
|---------|------|---------|
| `oracle daily` | 3 min | Active Questions scoring |
| `oracle accountability` | 2 min | Commitment check |
| `oracle prep` | 2 min | Pre-session context |

### Analysis

| Command | Purpose |
|---------|---------|
| `oracle patterns` | Cross-session pattern recognition |
| `oracle stakeholders` | Relationship audit |
| `oracle 360 "delegation"` | Self-administered 360 |
| `oracle derailers` | Goldsmith's 20 Derailers assessment |

### Baseline

| Command | Purpose |
|---------|---------|
| `oracle intake` | Full assessment (first time, then quarterly) |

## The Frameworks

### Immunity to Change (Kegan & Lahey)

For patterns where you know you should change but don't.

The 4-Column Map:
1. **Improvement Goal** - What you want to change
2. **Doing/Not-Doing Instead** - Behaviors working against the goal
3. **Hidden Competing Commitments** - What you're also committed to that conflicts
4. **Big Assumptions** - Beliefs treated as truth that drive the protection

Change comes from running small experiments that test the big assumptions.

**Example output:**

```
IMPROVEMENT GOAL: Be more responsive in Slack

DOING INSTEAD:
- Checking Slack only 2x/day
- Waiting until I have "something to add"
- Batch-processing messages

COMPETING COMMITMENT:
I am also committed to NOT looking like I don't have substance.
I am also committed to NOT being seen as just "responsive" vs. strategic.

BIG ASSUMPTION:
I assume that if I respond quickly without a fully-formed thought,
people will see me as lightweight and not strategic.

EXPERIMENT:
This week, respond within 2 hours to 3 threads where I don't have 
the complete answer. Just acknowledge and say what I'll do. 
Observe: Do people actually think less of me?
```

### Stakeholder-Centered Coaching (Goldsmith)

Core insight: Change is measured by stakeholders' perception, not self-assessment.

```
"I'm working on being more responsive. I'd appreciate your honest 
input. What's one thing I could do differently?"

Listen. Say only "thank you." 

Follow up in 30 days: "Have you noticed any change?"
```

### The 20 Derailers

Common behaviors that derail successful leaders. Most people have 1-2 that really cost them.

1. Winning too much
2. Adding too much value
3. Passing judgment
4. Making destructive comments
5. Starting with "No," "But," "However"
6. Telling people how smart I am
7. Speaking when angry
8. Negativity
9. Withholding information
10. Failing to give recognition
11. Claiming undeserved credit
12. Making excuses
13. Clinging to the past
14. Playing favorites
15. Refusing to express regret
16. Not listening
17. Failing to express gratitude
18. Punishing the messenger
19. Passing the buck
20. Excessive need to be "me"

### Active Questions

Daily self-assessment based on effort, not results.

"Did I do my best to..."
1. Set clear goals?
2. Make progress?
3. Find meaning?
4. Be fully engaged?
5. Build positive relationships?
6. Be happy?
7. [Your custom question]?
8. [Your custom question]?

Score 1-10. The shift from "Was I happy?" to "Did I do my best to be happy?" moves accountability from environment to self.

## How It Works

1. **The Oracle document** stores your state (baseline, commitments, patterns)
2. **Sessions read** your context before starting
3. **Sessions write** outputs after completing
4. **Patterns accumulate** over time

The system gets smarter as it learns your patterns.

## What This Is

- Pattern recognition from YOUR data
- Frameworks from actual elite coaches
- Accountability with teeth
- Persistent state across sessions
- Questions more than answers

## What This Is Not

- Generic AI advice
- Motivational speaking
- A replacement for therapy
- A replacement for a real coach (they see things AI can't)
- Magic

## Philosophy

This system assumes:

- Behavioral change > insight
- Accountability > motivation
- Patterns > incidents
- Effort > results (you control effort, not outcomes)
- Most "bad" behaviors are protecting something

## Configuration

Edit `oracle-coach` to set your document path:

```bash
ORACLE_DOC="$HOME/the-oracle.md"
```

For notes apps with API access (Craft, Notion), modify the `read_oracle_doc()` function.

## Credits

Frameworks from:
- Marshall Goldsmith, *What Got You Here Won't Get You There*, *Triggers*
- Robert Kegan & Lisa Lahey, *Immunity to Change*

Not affiliated with these authors.

## License

MIT

## Questions?

Open an issue or [@krispuckett](https://twitter.com/krispuckett)
