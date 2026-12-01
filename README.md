> **Ovia Inc fork reference:** This repository is a fork of [deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype), kept by Ovia Inc Studio Lab. Upstream credit: dsh-superagent is a DeepSeek AI research prototype, released under the MIT License, preserved in this fork. Ovia modifications at the fork point: this reference note and the Ovia section below only; the code stands unchanged from the fork point until a later commit says otherwise.

# dsh-superagent, on the OVIA shelf

## OVIA Inc Studio Lab

OVIA is a studio and a lab that designs, builds and runs technology for anyone, in any domain: technology that answers, learns, creates, immerses, protects and lasts, all of it managed end to end.

dsh-superagent sits on the OVIA autonomy shelf: a research prototype of a proactive coding agent that watches one GitHub repository, takes work when someone allowed asks or when a rule the team wrote permits it, does the work in its own session, and answers in the original conversation, with a web panel showing what needs a person. It is packaged as a bundle for DeepSeek Harness, so it also serves the collection as a worked example of a harness plugin carrying a full agent product. The seat is its discipline: the prototype's own philosophy document argues that an agent should take as little human attention as possible and give as much value as possible, acting only when asked or when a written rule allows. That is a supervision pattern OVIA's agent work is measured against. The repo holds no image assets, so this header carries no picture rather than an invented one.

## Story

The fork enters the collection from the question the autonomy shelf exists to answer: how much of a task can an agent carry alone, and where must supervision stay? Upstream states plainly that this is research code, adapted for publication from an internal system, uneven in places and not production software, and that honesty is part of its value here. We evaluate its work-item flow from request to pull request, its allowlist and rule gates, and its attention budget as a design, against the agent systems on the neighbouring shelves. The fork stands at the fork point, level with upstream, and is held as reference.

### OVIA en français

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines. dsh-superagent figure sur l'étagère de l'autonomie d'OVIA : un prototype de recherche de DeepSeek, un agent de code proactif qui surveille un dépôt GitHub, agit seulement sur demande autorisée ou selon une règle écrite par l'équipe, et répond dans la conversation d'origine.

### OVIA en español

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier dominio. dsh-superagent está en el estante de autonomía de OVIA: un prototipo de investigación de DeepSeek, un agente de código proactivo que vigila un repositorio de GitHub, actúa solo cuando alguien autorizado lo pide o cuando una regla escrita por el equipo lo permite, y responde en la conversación original.

# dsh-superagent

> **Research prototype for reference only, not an official DeepSeek product.** This code grew out of our team's day-to-day development work, with much of the engineering done by coding agents. Treat it as research code, not production-ready software. It may still contain bugs, and its coding style and engineering practices may be inconsistent. Review and adapt it before using it in your own environment.
>
> We have adapted it for publication, so it is not identical to our internal version or the implementation described in *Exploring Super-agent Design: Towards a More Autonomous Agent System*. Some designs discussed in the article are directions for future development and are not implemented in this prototype.

dsh-superagent is a proactive coding agent for one GitHub repository, packaged as a bundle for [DeepSeek Harness](https://www.deepseek.com/en/harness/). It listens to GitHub and, optionally, Feishu. When someone allowed asks the agent for work, it opens a work item, works on it in its own agent session and directory, and answers in the original conversation, for example with a pull request. A web panel shows what needs a person.

It is also a way of working with an agent: **take as little human attention as possible, and give as much value as possible.** An agent that can act for a whole team can also waste a whole team's attention, so it acts only when asked or when a rule the team wrote allows it, and speaks only when someone must act or can use a result. [docs/000-philosophy.md](docs/000-philosophy.md) explains the principle and what it asks of the operator.

## Setup

Setup has many steps, so an agent does it with you. Ask your coding agent:

> Read SETUP.md in this repository and set up dsh-superagent with me.

It asks one short question at a time, shows the full plan once, and then installs and configures everything. [SETUP.md](SETUP.md) is what it follows.

## Documentation

Read the numbered documents in order; each builds only on the ones before it.

- [000 Philosophy](docs/000-philosophy.md)
- [001 Domain model](docs/001-domain.md)
- [002 Authorization](docs/002-authorization.md)
- [003 Execution](docs/003-execution.md)
- [004 Prompts](docs/004-prompts.md)
- [005 Panel](docs/005-panel.md)
- [006 Deployment](docs/006-deployment.md): manual setup, configuration, upgrades and troubleshooting
- [007 Architecture](docs/007-architecture.md)
- [008 Cookbook](docs/008-cookbook.md): adding a Source

## Development

`pnpm check` runs the typecheck, the tests and the build.

## License

[MIT](LICENSE)
