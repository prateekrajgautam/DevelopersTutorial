# DevelopersTutorial

DevelopersTutorial is an AI agent skill that generates a beginner-friendly `DEVELOPERS_TUTORIAL.md` in the application root. It explains the project use case, architecture, required skills, individual technologies and their integration.

Repository: https://github.com/prateekrajgautam/DevelopersTutorial

## Generated tutorial

1. Project overview: purpose, use cases, architecture and prerequisites.
2. Technology fundamentals: tools and concepts taught through small examples.
3. Application integration: implementation, testing, debugging and deployment.

## Repository structure

```text
DevelopersTutorial/
├── SKILL.md
├── README.md
├── LICENSE
├── references/
│   ├── project-analysis.md
│   ├── teaching-guidelines.md
│   └── quality-checklist.md
└── templates/
    └── DEVELOPERS_TUTORIAL.template.md
```

## Installation

The repository root is the skill directory. The installed path must end in `DevelopersTutorial/SKILL.md`.

Commands below are for Linux/macOS and require Git.

### Shared project installation

Run from the root of the application to be documented:

```bash
mkdir -p .agents/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    .agents/skills/DevelopersTutorial
```

Many agents, including Pi, OpenCode, Codex and Gemini CLI, support this common location. If the skill is not discovered, use the agent-specific directory below. Restart the agent after installation. Commit the skill files to share them with your team.

### 1. Pi Coding Agent

Global installation:

```bash
mkdir -p ~/.pi/agent/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    ~/.pi/agent/skills/DevelopersTutorial
```

Project installation (from the application root):

```bash
mkdir -p .pi/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    .pi/skills/DevelopersTutorial
```

Restart the agent. Invocation:

```text
/skill:DevelopersTutorial
```

[Agent documentation](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent)

### 2. OpenCode

Global installation:

```bash
mkdir -p ~/.config/opencode/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    ~/.config/opencode/skills/DevelopersTutorial
```

Project installation (from the application root):

```bash
mkdir -p .opencode/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    .opencode/skills/DevelopersTutorial
```

Restart the agent. Invocation:

```text
Ask OpenCode to load and use DevelopersTutorial.
```

[Agent documentation](https://opencode.ai/docs/skills/)

### 3. Claude Code

Global installation:

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    ~/.claude/skills/DevelopersTutorial
```

Project installation (from the application root):

```bash
mkdir -p .claude/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    .claude/skills/DevelopersTutorial
```

Restart the agent. Invocation:

```text
/DevelopersTutorial
```

[Agent documentation](https://code.claude.com/docs/en/skills)

### 4. OpenAI Codex CLI

Global installation:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    ~/.agents/skills/DevelopersTutorial
```

Project installation (from the application root):

```bash
mkdir -p .agents/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    .agents/skills/DevelopersTutorial
```

Restart the agent. Invocation:

```text
Ask Codex to use DevelopersTutorial.
```

[Agent documentation](https://developers.openai.com/codex/skills/)

### 5. Gemini CLI

Global installation:

```bash
mkdir -p ~/.gemini/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    ~/.gemini/skills/DevelopersTutorial
```

Project installation (from the application root):

```bash
mkdir -p .gemini/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    .gemini/skills/DevelopersTutorial
```

Restart the agent. Invocation:

```text
Ask Gemini to use DevelopersTutorial.
```

[Agent documentation](https://geminicli.com/docs/cli/skills/)

### 6. GitHub Copilot

Global installation:

```bash
mkdir -p ~/.copilot/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    ~/.copilot/skills/DevelopersTutorial
```

Project installation (from the application root):

```bash
mkdir -p .github/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    .github/skills/DevelopersTutorial
```

Restart the agent. Invocation:

```text
Ask Copilot to use DevelopersTutorial.
```

[Agent documentation](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills)

### 7. Cursor

Global installation:

```bash
mkdir -p ~/.cursor/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    ~/.cursor/skills/DevelopersTutorial
```

Project installation (from the application root):

```bash
mkdir -p .cursor/skills
git clone https://github.com/prateekrajgautam/DevelopersTutorial.git \
    .cursor/skills/DevelopersTutorial
```

Restart the agent. Invocation:

```text
Ask Cursor to use DevelopersTutorial.
```

[Agent documentation](https://cursor.com/docs/context/skills)

## Usage

Open the application repository in the agent and submit:

```text
Use the DevelopersTutorial skill.

Analyze the complete project and create DEVELOPERS_TUTORIAL.md
in the project root.

Assume that I am a beginner who wants to independently build
a similar application from scratch.

Explain the project use case, architecture, prerequisites,
individual technologies, implementation sequence, component
integration, testing, debugging and deployment.

Use practical examples, diagrams and commented code.
Do not document technologies that are not used in this project.
```

Expected output:

```text
your-application/
├── src/
├── tests/
├── ...
└── DEVELOPERS_TUTORIAL.md
```

## Update the skill

For a Git-cloned installation, run:

```bash
git -C ~/.pi/agent/skills/DevelopersTutorial pull --ff-only
```

Replace the path with the actual installation directory and restart the agent.

## Troubleshooting

- Check that `SKILL.md` is directly inside the installed skill directory.
- Confirm the agent supports the selected discovery path.
- Trust the project if the agent requests it.
- Restart the agent after installation or updates.
- Avoid installing duplicate copies in directories scanned by the same agent.
- Inspect existing directories before removing or replacing them.

## Security

Review skill instructions before installation. DevelopersTutorial is instruction-based and requires no API keys or additional MCP servers.

## License

MIT. See [LICENSE](LICENSE).
