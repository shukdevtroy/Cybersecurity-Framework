<div align="center">

# 🛡️ Cybersecurity Framework
### A beginner-friendly guide to Cybersecurity AI (CAI)

**Explore how AI agents can support cybersecurity research, learning, and authorized security testing.**

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Framework](https://img.shields.io/badge/Framework-CAI-167d91)
![Status](https://img.shields.io/badge/Upstream-Archived-orange)
![License](https://img.shields.io/badge/License-MIT%20%2B%20Research--Only-blueviolet)

[Getting started](#-getting-started) · [Features](#-what-can-it-do) · [Project folders](#-project-structure) · [Safety](#-important-security-notes) · [Credits](#-original-project-and-credits)

</div>

---

> [!IMPORTANT]
> **About this repository:** This is a copy of the **Cybersecurity AI (CAI)** framework originally developed by **[Alias Robotics](https://aliasrobotics.com/)**. CAI is an archived project, not a newly developed framework by this repository owner. This README makes the available code easier to understand. The original authors, citation and licensing terms remain in place.
>
> The upstream project is **not actively maintained**, so installation and external AI integrations may need adjustment. Do not treat this code as a production-ready security product.

## 👋 What is this project?

Cybersecurity means protecting computers, networks, applications, and information from unauthorized access or harm.

**Cybersecurity AI (CAI)** explores how **AI agents** can assist people with security-related tasks. An AI agent is a program that can use a language model, follow instructions, and work with tools to complete a task.

Think of CAI as a **workspace for cybersecurity experiments**: instead of manually switching between several tools, a researcher can work with a configurable AI agent that helps organize and carry out tasks in a controlled environment.

This repository is useful for:

- **Students** learning about AI and cybersecurity.
- **Researchers** studying AI agents, model behavior, and security evaluation.
- **Developers** exploring Python-based agent architecture and integrations.
- **Security professionals** experimenting in labs or on systems they have permission to test.

> **In short:** CAI brings AI models, agents, tools and security test environments into one research-oriented framework.

## ✨ What can it do?

| Feature | In simple words |
| --- | --- |
| 🤖 **AI agents** | Uses specialized AI assistants to work on different tasks. |
| 🧠 **Multiple AI models** | Can connect to different language-model providers through integrations such as LiteLLM. Actual availability depends on provider access and configuration. |
| 🧰 **Security tools** | Includes integrations and utilities intended for security research and testing. |
| 🧪 **Cybersecurity labs** | Contains example environments and benchmarks for evaluating security workflows. |
| 🔁 **Multi-agent workflows** | Supports coordinating more than one agent for larger tasks. |
| 🛡️ **Guardrails** | Includes mechanisms intended to reduce certain unsafe agent actions and prompt-injection risks. These are not guarantees of safety. |
| 📊 **Evaluation and tracing** | Provides ways to study what an agent does and how it performs. |
| 💻 **Command-line interface** | Can be used from a terminal with the `cai` command after installation and configuration. |

## 🧩 How the framework works

A simplified view of the architecture:

```text
                  Person / Researcher
                          |
                          v
                 CAI Command-Line App
                          |
                          v
                  AI Agent / Router
                          |
            +-------------+-------------+
            |             |             |
            v             v             v
        AI Models     Agent Tools    Other Agents
            |             |             |
            +-------------+-------------+
                          |
                          v
                 Authorized Test Lab
                          |
                          v
              Results, Logs & Evaluation
```

The person describes a task, CAI selects or runs an agent, and the agent may use a configured language model or available tools. Researchers then inspect the results. **Any security testing must stay within an approved, isolated environment.**

## 🛠️ Technologies

The repository's `pyproject.toml` lists **Python 3.10+** along with dependencies including OpenAI SDK, LiteLLM, Pydantic, FastAPI, Rich, Textual, Docker integrations and Paramiko. It also includes optional packages for data analysis, visualization, tests and documentation.

Not every optional dependency is required for a basic installation.

## 🚀 Getting started

### Before you begin

You will need **Git**, **Python 3.10 or newer**, and a terminal. A Python virtual environment is strongly recommended. Some features require Docker, external services, or your own model-provider credentials.

**For Windows users:** A Linux environment such as **WSL** is a practical option. See the [original installation instructions](docs/cai_installation.md).

### 1. Download the repository

```bash
git clone https://github.com/shukdevtroy/Cybersecurity-Framework.git
cd Cybersecurity-Framework
```

### 2. Create a virtual environment

On Linux, macOS or Windows WSL:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install the project

```bash
python -m pip install --upgrade pip
python -m pip install -e .
```

The `-e` option installs the project in *editable mode*: changes to local Python source files can be used without reinstalling the whole package.

> [!NOTE]
> This is an archived upstream codebase. The commands above are based on its package configuration, not a verified fresh-install test. Dependencies, platform requirements and licensing checks may prevent startup.

### 4. Configure your environment

Copy the provided template and open the new `.env` file in a text editor.

Linux, macOS or WSL:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Choose an available model provider and set the corresponding configuration in `.env`. For example, with an OpenAI-compatible setup:

```dotenv
OPENAI_API_KEY=YOUR_OWN_API_KEY
CAI_MODEL=YOUR_SUPPORTED_MODEL_NAME
```

The template also includes Alias-specific settings. Some original configurations require an **Alias Robotics API key or license**; neither this repository nor its owner provides those credentials. Read [environment-variable documentation](docs/environment_variables.md) and check the original license terms before use.

**Never upload your real `.env`, API keys or passwords to GitHub.**

### 5. Start CAI

```bash
cai
```

Once CAI starts, consult its help commands and begin with a harmless, non-invasive task in your own lab. If the application reports an authentication, license or missing-dependency error, review your setup before continuing.

For more details, visit the [CAI quickstart guide](docs/cai_quickstart.md).

## 📁 Project structure

Here are the main folders and files you will see:

```text
Cybersecurity-Framework/
├── src/                 # Main Python source code (including CAI)
├── docs/                # Documentation and guides
├── examples/            # Example code and workflows
├── benchmarks/          # Evaluation and benchmarking resources
├── tests/               # Automated tests
├── tools/               # Supporting utilities
├── fluency/             # Cybersecurity AI educational resources
├── media/               # Images and other media
├── pyproject.toml       # Python package setup and dependencies
├── .env.example         # Example environment configuration
├── LICENSE              # Combined licensing terms
├── LICENSE-MIT          # MIT license text
├── DISCLAIMER           # Usage and legal warnings
└── README.md            # This guide
```

You can begin by reading the `docs/` folder and exploring `examples/`. If you are interested in how the program starts, look at [`src/cai/cli.py`](src/cai/cli.py).

## 📚 Useful documentation

| Topic | Read more |
| --- | --- |
| Installation | [Installation guide](docs/cai_installation.md) |
| First steps | [Quickstart](docs/cai_quickstart.md) |
| Architecture | [How CAI is structured](docs/cai_architecture.md) |
| AI models | [Model configuration](docs/models.md) |
| Environment settings | [Environment variables](docs/environment_variables.md) |
| Security protections | [Guardrails](docs/guardrails.md) |
| Evaluation | [Benchmarks](docs/cai_benchmark.md) |
| Examples | [Example directory](examples/) |

## 🔐 Important security notes

CAI is a cybersecurity research framework and contains components used for offensive as well as defensive security exercises. Use it carefully:

1. **Get permission first.** Only test machines, networks or applications you own or have explicit written permission to assess.
2. **Use an isolated lab.** Avoid connecting experimental agents to production environments or sensitive networks.
3. **Protect credentials.** Keep API keys, passwords and tokens out of source control. Use environment variables or a proper secrets manager.
4. **Review agent actions.** AI-generated steps and commands can be inaccurate, unsafe or unexpected.
5. **Expect outdated components.** The original CAI framework is archived and does not receive ongoing security fixes.
6. **Follow applicable laws and policies.** Read the [disclaimer](DISCLAIMER) before using the project.

> [!WARNING]
> Some bundled cyber-range files are designed as **intentionally vulnerable training material**. Do not expose these services to the public internet. Any credentials in examples must be non-sensitive demonstration values. If real credentials were ever committed, revoke or rotate them and remove them from Git history.

## 🧪 Learning ideas

New to the project? Start with the documentation, identify the main Python modules, and trace how an instruction moves through the agent system. Next, explore an example in a local test environment and review how the framework records results. Researchers can also study the benchmark design and agent guardrails.

The best first experiments are ones that **explain how the framework works**, without targeting real services.

## 📦 Project status and limitations

This repository preserves an upstream CAI source snapshot. The original project states that it is **archived**, with no further bug fixes, official support or security updates. Some third-party services, models and package versions may have changed since the archive.

The newer commercial successor described by the original creators is [Cybersecurity Superintelligence (CSI)](https://aliasrobotics.com/cybersecuritysuperintelligence.php). This repository **does not include a CSI license or access**.

## 🙏 Original project and credits

**CAI was originally created by [Alias Robotics](https://aliasrobotics.com/)** and its contributors. This repository is maintained under the GitHub account [shukdevtroy](https://github.com/shukdevtroy) as an accessible copy for study and exploration. Rehosting and simplifying its documentation **do not transfer authorship or ownership** of the original work.

- **Original source:** [aliasrobotics/cai](https://github.com/aliasrobotics/cai)
- **Original documentation:** [aliasrobotics.github.io/cai](https://aliasrobotics.github.io/cai/)
- **Framework paper:** [CAI: An Open, Bug Bounty-Ready Cybersecurity AI](https://arxiv.org/abs/2504.06017)
- **Citation metadata:** [CITATION.cff](CITATION.cff)

If this framework supports your research, please cite the original authors and paper.

## ⚖️ License

**This is not an entirely MIT-licensed repository.** According to the included [LICENSE](LICENSE), some components derived from OpenAI's agent framework are MIT-licensed (see [LICENSE-MIT](LICENSE-MIT)), while additions by Alias Robotics have **research-use-only restrictions**.

Commercial, professional or production use of the proprietary components requires appropriate authorization or a commercial license from the original rights holder. Read the actual license files before copying, adapting, redistributing or deploying any part of the project.

This software is provided **as is**, without warranty. See the [DISCLAIMER](DISCLAIMER).

---

<div align="center">

**Learn responsibly · Experiment safely · Credit the original creators**

[↑ Back to top](#️-cybersecurity-framework)

</div>
