# Qonics skills

Agent skills for products made by [Qonics](https://qonics.com). Install one and your AI coding
assistant knows the real API of the product: the endpoints, the fields, the errors and the rules
for a safe integration. It stops guessing.

A skill is a folder with a `SKILL.md` file. It follows the open
[Agent Skills](https://agentskills.io) format, so it works in Claude Code and in other assistants
that read skills. Assistants that do not can still use the file as plain instructions.

## Skills

| Skill | Product | What the assistant can do with it |
|---|---|---|
| [`swiftqom`](skills/swiftqom/SKILL.md) | [SwiftQom](https://swiftqom.io), bulk SMS | Send single and bulk SMS, check delivery status, read the credit balance, verify signed delivery callbacks, and handle errors, including a Cloudflare 403 |

Skills for other Qonics products will be added here in the same layout.

## Install

Pick the way that fits your assistant. Replace `swiftqom` with the skill you want.

### Claude Code, as a plugin

```
/plugin install swiftqom --marketplace qonics/skills
```

On versions before 2.1.275, do it in two steps:

```
/plugin marketplace add qonics/skills
/plugin install swiftqom@qonics
```

### Any assistant, with the skills CLI

```bash
npx skills add qonics/skills@swiftqom
```

### By hand

Copy the file into the skills folder of your project.

macOS and Linux:

```bash
mkdir -p .claude/skills/swiftqom
curl -fsSL https://raw.githubusercontent.com/qonics/skills/main/skills/swiftqom/SKILL.md \
  -o .claude/skills/swiftqom/SKILL.md
```

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force .claude\skills\swiftqom | Out-Null
Invoke-WebRequest https://raw.githubusercontent.com/qonics/skills/main/skills/swiftqom/SKILL.md `
  -OutFile .claude\skills\swiftqom\SKILL.md
```

Use `~/.claude/skills/swiftqom/` instead to have the skill in every project.

### Assistants without skills

Add the content of `SKILL.md` to the instructions your assistant reads for the project, such as an
`AGENTS.md` file or its rules settings, or attach the file to the conversation.

## Use

Once the skill is installed, ask for what you need in plain words. The assistant loads the skill by
itself when the work touches the product.

> Add SMS notifications to the order flow with SwiftQom. Send a message when an order ships.

> Our SwiftQom calls return a 403 with an HTML page from the production server. Find out why and fix
> it.

> Add an endpoint that receives SwiftQom delivery callbacks and marks the message as delivered.

Then check what it wrote before you ship it:

- Your API key appears nowhere in the code, only the name of the environment variable.
- A free read request works from the server that will send. For SwiftQom that is `GET /sender_id`.
- A failed send is reported to you and is not retried in a loop.

## What a Qonics skill contains

Every skill here is written from the code of the product, not from memory, and holds:

- **The exact API**: base URL, authentication, every endpoint with a real request and response.
- **Rules**: what the assistant must always do (keep the key on the server, validate input) and
  must never do (retry a send blindly, invent fields).
- **Errors**: the real messages and status codes, and what to do about each.
- **A reference client**: short, working code the assistant adapts to your language.
- **A checklist** the assistant goes through before it says it is done.

A skill never contains keys, tokens or customer data. Your key stays in your environment.

## Layout

```
skills/
  swiftqom/
    SKILL.md              one folder for each product
.claude-plugin/
  marketplace.json        lists the skills for the Claude Code plugin install
LICENSE
README.md
```

## Adding or changing a skill

For the Qonics team.

1. Create `skills/<name>/SKILL.md`. The folder name and the `name` in the front matter must be the
   same: lower case, digits and hyphens.
2. Write the `description` for the assistant, not for a person. Say what the skill does and when to
   use it, with the words a developer would type. The assistant decides from that line alone
   whether to load the skill.
3. Take every fact from the code of the product. Run the examples against the real API before you
   commit.
4. Put the rules that prevent real damage first: where secrets live, what must not be retried, what
   costs money.
5. Add the skill to the table above and to `.claude-plugin/marketplace.json`, then run
   `claude plugin validate .`.
6. When the product changes, change the skill in the same release. A skill that is wrong is worse
   than no skill, because the assistant trusts it.

```markdown
---
name: product-name
description: What the skill lets the assistant do, and when to use it.
---

# Product name

## Rules
## Endpoints
## Errors
## Reference client
## Before you finish
```

## Problems

If an assistant using one of these skills writes something that does not match the product,
[open an issue](https://github.com/qonics/skills/issues) with the prompt you gave and what it wrote.
Do not paste API keys, phone numbers or message content into an issue.

For questions about a product itself, use its own documentation: SwiftQom is at
[swiftqom.io/docs](https://swiftqom.io/docs).

## License

[MIT](LICENSE). You are free to use, copy and adapt these skills, including in commercial projects.
The license covers the skill files in this repository, not the Qonics products or their APIs, which
have their own terms.
