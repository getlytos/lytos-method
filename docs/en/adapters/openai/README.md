# Adapter — OpenAI API / Assistants

*How to use Lytos with the OpenAI API or GPT Assistants. This guide explains how to map Lytos concepts onto OpenAI mechanisms.*

---

## Prerequisites

- An OpenAI account with access to the API or to Assistants
- A project with Lytos initialized in `.lytos/`

---

## Concept mapping

| Lytos | OpenAI Assistants | OpenAI API (chat) |
|----------|-------------------|-------------------|
| Manifest | System instructions (fixed part) | System message |
| Memory | File search / knowledge base | Injected into the context |
| Skills | System instructions (variable part) | Dynamic system message |
| Rules | System instructions (constraints) | System message |
| Issue | Structured user message | User message |
| Agent | An Assistant or a thread | An API call |

---

## With OpenAI Assistants

### 1. Create the base Assistant

The Assistant receives the content of the manifest and the rules as system instructions:

```python
import openai

client = openai.OpenAI()

# Read the Lytos files
with open('.lytos/manifest.md') as f:
    manifest = f.read()
with open('.lytos/rules/default-rules.md') as f:
    rules = f.read()
with open('.lytos/memory/MEMORY.md') as f:
    memory = f.read()

assistant = client.beta.assistants.create(
    name="Lytos Agent",
    instructions=f"""
You are an agent that works according to the Lytos method.

# Project manifest
{manifest}

# Rules to follow
{rules}

# Project memory
{memory}

# How to work
1. Read the issue assigned to you
2. Apply the matching skill
3. Follow the rules at all times
4. Report anything learned for the memory
""",
    model="gpt-4o"
)
```

### 2. Load a skill dynamically

When a task is assigned, the skill is injected into the thread:

```python
with open('.lytos/skills/code-review.md') as f:
    skill = f.read()

with open('.lytos/issue-board/ISS-0012.md') as f:
    issue = f.read()

thread = client.beta.threads.create()

# Inject the skill and the issue
client.beta.threads.messages.create(
    thread_id=thread.id,
    role="user",
    content=f"""
# Skill to apply
{skill}

# Issue to handle
{issue}

Apply this skill to this issue.
"""
)
```

### 3. Use File Search for the memory

For projects with a large memory, use the Assistants File Search:

```python
# Upload the memory as a searchable file
file = client.files.create(
    file=open('.lytos/memory/MEMORY.md', 'rb'),
    purpose='assistants'
)

# Attach it to the assistant's vector store
# The assistant can now search the memory
```

---

## With the Chat API (without Assistants)

### System message structure

```python
def build_lytos_context(skill_name, issue_id):
    """Build the Lytos context for an API call."""

    with open('.lytos/manifest.md') as f:
        manifest = f.read()
    with open('.lytos/rules/default-rules.md') as f:
        rules = f.read()
    with open('.lytos/memory/MEMORY.md') as f:
        memory = f.read()
    with open(f'.lytos/skills/{skill_name}.md') as f:
        skill = f.read()
    with open(f'.lytos/issue-board/{issue_id}.md') as f:
        issue = f.read()

    return f"""
You are an agent that works according to the Lytos method.
You have no persona and no fixed role. You apply a procedure.

# Manifest
{manifest}

# Memory
{memory}

# Rules
{rules}

# Skill to apply
{skill}

# Current issue
{issue}
"""


# API call
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {
            "role": "system",
            "content": build_lytos_context("code-review", "ISS-0012")
        },
        {
            "role": "user",
            "content": "Carry out the task described in the issue, following the loaded skill."
        }
    ]
)
```

---

## Multi-agent orchestration

To parallelize tasks (as described in `docs/en/agents/orchestrator.md`), run several API calls in parallel:

```python
import asyncio

async def run_task(skill_name, issue_id):
    """Run a Lytos task through the OpenAI API."""
    context = build_lytos_context(skill_name, issue_id)

    response = await client.chat.completions.create(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": context},
            {"role": "user", "content": "Carry out the task."}
        ]
    )
    return response.choices[0].message.content


async def run_wave(tasks):
    """Run a wave of tasks in parallel."""
    return await asyncio.gather(*[
        run_task(t['skill'], t['issue_id'])
        for t in tasks
    ])


# Example: run wave 3 of the sprint
wave_3 = [
    {"skill": "testing", "issue_id": "ISS-0003"},
    {"skill": "code-structure", "issue_id": "ISS-0004"},
]

results = asyncio.run(run_wave(wave_3))
```

---

## Updating the memory

After each task, ask the agent whether there is anything to learn:

```python
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[
        {"role": "system", "content": context},
        {"role": "user", "content": """
The task is done. Is there anything to add 
to the project memory? If so, write it in this format:

### [Date] — [Short title]
**Context**: ...
**Decision**: ...
**Consequence**: ...
"""}
    ]
)
```

---

## OpenAI best practices

- **Do not put everything in the system prompt** — the manifest and the rules are enough. The skill and the issue come as a user message
- **Use GPT-4o** for complex tasks (code review, architecture). GPT-4o mini is enough for simple tasks (documentation, formatting)
- **File Search for large projects** — when the memory exceeds the context window
- **No persona in the instructions** — "You are an agent that applies a procedure", not "You are a senior expert"

---

*This adapter bridges the OpenAI API and Lytos. The method stays the same — only the calling mechanism changes.*
