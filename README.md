# Awesome Dev Containers [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<div id="top"></div>
<br />
<div align="center">
  <a href="https://awesome-devcontainers.wassim.dev/">
    <img src="images/logo.png" alt="Awesome Dev Containers website" width="80" height="80">
  </a>
  <p align="center">
    A curated list of awesome tools and resources about <a href="https://code.visualstudio.com/docs/remote/containers">dev containers</a> for common programming languages <br /> and technology stacks to boost your developer productivity 🚀
    <br />
    <br />
    <a href="https://awesome-devcontainers.wassim.dev/">Browse the website</a>
    ·
    <a href="https://github.com/manekinekko/awesome-devcontainers/issues">Report an issue</a>
    ·
    <a href="https://github.com/manekinekko/awesome-devcontainers/issues">Add a resource</a>
  </p>
</div>

## Contents

- [Tools](#tools)
- [Articles](#articles)
- [Tutorials](#tutorials)
- [Videos](#videos)
- [Samples](#samples)
  - [C/C++](#cc)
  - [Go](#go)
  - [Java](#java)
  - [.NET](#net)
  - [Node.js](#nodejs)
  - [PHP](#php)
  - [Python](#python)
  - [Ruby](#ruby)
  - [Rust](#rust)
  - [Misc](#misc)
- [AI](#ai)
  - [AI devcontainers](#ai-devcontainers)
  - [AI stack recipes](#ai-stack-recipes)
- [Website](#website)

## Tools

- [Ivy Tendril](https://github.com/Ivy-Interactive/Ivy-Tendril) - Open-source agentic software factory with an amazing UI that handles parallel Git worktrees for you, complete with programmatic verifications and fast review loops.
- [VS Code Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack) - An extension pack that lets you open any folder in a container, on a remote machine, or in WSL and take advantage of VS Code's full feature set.
- [Unofficial devcontainer CLI](https://github.com/stuartleeks/devcontainer-cli) - An experimental CLI to improve the experience of working with Visual Studio Code dev containers.
- [devcontainer-build-run](https://github.com/stuartleeks/devcontainer-build-run) - A GitHub action and Azure DevOps task aimed at making it easier to re-use a Visual Studio Code devcontainer in a GitHub workflow or Azure DevOps pipeline.
- [vscli](https://github.com/michidk/vscli) - A CLI/TUI which makes it easy to launch vscode projects from the terminal, with a focus on dev containers. Also supports projects with multiple dev containers.
- [tyedev](https://github.com/CodeMan99/tyedev) - Improve Devcontainer Creation - An interactive experience for the creation of a devcontainer. Provides ability to search for [features](https://containers.dev/features) and [templates](https://containers.dev/templates). And more!
- [Pieces](https://pieces.app/) — An on-device copilot that helps you capture, enrich, and reuse code, streamline collaboration, and solve complex problems through a contextual understanding of your workflow.
- [crib](https://fgrehm.github.io/crib) - A lean devcontainer runner that shells out to Docker/Podman. Single binary, no SSH, just `docker exec`, with experimental support for plugins.
- [KubeStellar Console](https://github.com/kubestellar/console) - Multi-cluster Kubernetes dashboard with AI-powered operations, real-time observability, and CNCF project integrations across edge and cloud clusters.
- [aicontainer](https://github.com/stefanoginella/aicontainer) - A CLI that drops a sandboxed dev container into any project for running AI coding agents (Claude Code, Codex) in auto-approve mode, with filesystem isolation, a filtered Docker socket, and an opt-in outbound firewall.
- [mirabilis](https://github.com/AlexShchuka/mirabilis) - One-command launcher that runs Claude Code fully autonomously in an isolated Docker dev container — cross-platform (macOS/Linux/WSL2), with a terminal UI and persistent agent memory.
- [Devsy](https://github.com/devsy-org/devsy/) | [devsy.sh](https://devsy.sh/) - Accelerate engineering velocity with Devsy, a workspace management tool for deploying devcontainers on Docker, Kubernetes, cloud providers (e.g., AWS, GCP, Azure, and more), and SSH remote hosts.
- [decolint](https://github.com/bare-devcontainer/decolint) - A linter for Dev Container definitions, Features, and Templates, with checks for correctness, security, and reproducibility. 
- [devcontainer-devops](https://github.com/dbhq-uk/devcontainer-devops) - A DevOps and Infrastructure-as-Code dev container (Terraform, Terragrunt, Azure CLI, Ansible, Kubernetes, PowerShell, .NET) with a `ws` command that opens several repositories as roots of one multi-root workspace in a single container.
- [Flisk](https://github.com/flisk-sh/flisk-cli) - Generate and run your whole tech stack without the setup pain. One command from empty folder to running stack.
- [AGRO](https://github.com/mifunedev/agro) - A CLI that creates a durable Docker dev container workspace for AI coding agents on a laptop or remote VM, installs Claude Code, Codex, Pi, OpenCode, and other harnesses on demand, gives parallel agents separate git worktrees, and supports attaching from VS Code Dev Containers.
- [Mode VC Founder Capital & Equity Workbench](https://modevc.com/tools/) - 18 free browser-side startup calculators for founders: SAFE & option pool dilution, 409A strike price, ISO vs. NSO AMT tax, Venture Debt vs. Equity, ESOP grants, and LLM/GPU unit economics.
- [dc2kit](https://github.com/aashish-thapa/dc2kit) - Convert a `devcontainer.json` into a Docker Sandboxes kit, so AI coding agents (Claude Code, Codex, Gemini) run in a microVM with the same Features, lifecycle commands, and ports as your dev container.
- [dtshim](https://github.com/korableg/dtshim) - Run host commands from inside a dev container: a symlinked client forwards args, env, and stdin to a host daemon over TCP or a Unix socket, so host-only CLIs and their credentials stay on the host, with an optional allowlist policy.
- [devcontainerguard](https://github.com/hamarshehmhmd/devcontainerguard) - Fast single-binary security linter for `devcontainer.json` and Dev Container Features: privileged mode, Docker socket and home mounts, unpinned images, secrets, and risks for AI coding agents running inside the container. SARIF output and a GitHub Action.
- [RepoDoctor](https://github.com/Feynman-13/repo-doctor) - Open source (MIT) CLI and GitHub Action that gives any repository a 36-check health score with HTML/Markdown/JSON/SARIF reports and configurable CI gates.
- [Cactus](https://github.com/f-lucini/Cactus) - Runs AI coding agents (Claude Code, Codex) in a dev container opened in VS Code, Cursor or Kiro, with short-lived AWS credentials scoped down from the user's: read-only by default, widened through just-in-time, least-privilege requests the user approves. Optional AWS deny guards, an egress allowlist, per-repository git tokens, and a host-side journal of every prompt and tool call.
- [Dev Containers CLI](https://github.com/devcontainers/cli) - Official command line tool to build, run and manage dev containers from a devcontainer.json, without an editor.
- [MOTSELL Compose Check](https://github.com/motsell/compose-check) | [Dev Container Feature](https://github.com/motsell/compose-check/releases/tag/devcontainer-v0.2.1) - MIT-licensed offline CLI and Dev Container Feature that compares two normalized Docker Compose configurations for volume-prefix drift, network name changes, and missing explicit mounts before migration.
- [Depot](https://depot.dev/docs/container-builds/how-to-guides/devcontainers) - Remote builders for dev container images. Run `depot configure-docker` once and the `docker buildx build` that dev container tools use goes to Depot, with a build cache shared across your team.
- [Emuly](https://github.com/codewarnab/emuly) - Runs Android emulators inside a dev container in your own GitHub Codespaces, so AI coding agents (Claude Code, Codex) can install, test, and record Android apps through an API and CLI while you watch in the browser. Open source (MIT).
- [Norynta free tools](https://norynta.com/try/) - Over 100 free tools that run in the browser with no account, including business paperwork, finance, crypto tax, contracts, PDFs, developer utilities, and short-video tools.
- [Carbium Dev Container Feature](https://github.com/carbium-sh/devcontainer-features) - Installs the `carbium` command line in a dev container, to call Solana RPC, DAS, WebSocket, quote and webhook services from the terminal. Runs on x64 and arm64 images based on Debian, Ubuntu or Alpine, and checks the binary against the SHA256SUMS of its release. Open source (MIT).
- [ChronoVM](https://chronovm.com) | [GitHub](https://github.com/apenugon/chronovm) - Bare-metal Linux microVM sandbox cloud for AI coding agents and parallel agent swarms (Claude Code, Codex, OpenCode, MCP), with sub-100ms boots, copy-on-write state forks, live scaling up to 32 vCPUs, and open-source SDKs and adapters.

<p align="right">(<a href="#top">back to top</a>)</p>

## Articles

- [Developing inside a Container](https://code.visualstudio.com/docs/remote/containers) - Visual Studio Code Remote Containers official documentation.
- [Your open source project needs a dev container. Here is why](https://www.aaron-powell.com/posts/2021-03-08-your-open-source-project-needs-a-dev-container-heres-why/) - Dev containers are awesome, we can use them to define an isolated development environment within Docker that has all that we need, and only what we need, installed in it.
- [Instantly set up a new dev environment using containers and VS Code](https://dev.to/itnext/instantly-set-up-a-new-dev-environment-using-containers-and-vs-code-51g8) - Discover how to get started in seconds on a new project, isolate all your dev environments and share them with your teammates using VS Code dev containers.
- [Development Containers in Education: A Guide for Instructors](https://code.visualstudio.com/blogs/2020/07/27/containers-edu) - Development containers with Visual Studio Code can serve as a fantastic tool in education to ensure students have a consistent coding environment. They take care of setup so that students and instructors can quickly move past configuration, and instead focus on what's truly important: learning and coding something great!
- [Using Remote Containers in WSL 2](https://code.visualstudio.com/blogs/2020/07/01/containers-wsl) - See how you can use remote containers in Windows Subsystem for Linux 2 (WSL 2).
- [Advanced tips from Microsoft's CSE team for Dev Containers](https://microsoft.github.io/code-with-engineering-playbook/developer-experience/going-further/) - A list of tips to enhance your Dev Containers to support Apple M1, include various tooling and customizations.

<p align="right">(<a href="#top">back to top</a>)</p>

## Tutorials

- [Use a Docker container as a development environment with Visual Studio Code](https://docs.microsoft.com/en-us/learn/modules/use-docker-container-dev-env-vs-code/?WT.mc_id=devcloud-11496-cxa) - Get, create, and configure a container-based development environment with the Visual Studio Code Remote - Containers extension.
- [Dev Containers from Beginner to Advanced](https://nicolas-cousin.com/en/academy/devcontainers-precommit-beginner) - A free, self-paced course in three levels — from opening your first Dev Container to designing multi-service setups, mirroring pre-commit hooks in CI, and auditing supply-chain risk. No sign-up required.

<p align="right">(<a href="#top">back to top</a>)</p>

## Videos

- [GitHub Codespaces - A Game Changer](https://www.youtube.com/watch?v=B_gtLXvDQhE) - In this demo, Alvaro Videla makes the RabbitMQ tutorials "Codespaces ready" and ran them directly from the browser without the need to install RabbitMQ or Node.js.
- [Remote Development with Visual Studio Code](https://www.youtube.com/watch?v=sakjpegUQsk) - In this session, Brigit Murtaugh demos how to use the VS Code Remote extensions to connect to remote environments and build and deploy applications using the same, familiar Visual Studio Code you already know locally.
- [A clean dev env, working every time, everywhere](https://www.youtube.com/watch?v=NNrq2641zTA) - In this session, Yohan Lasorsa demos how to isolate each of your projects' environment, and share it with your teammates to quickly onboard newcomers.
- [Beginner's Series to: Dev Containers](https://docs.microsoft.com/shows/beginners-series-to-dev-containers/) - A series of videos about dev containers in Visual Studio Code! We'll show you how to get, create, and configure a container-based development environment with the VS Code Remote - Containers extension.
- [Visual Studio Code Development Containers: A Guide for Students](https://www.youtube.com/watch?v=Uvf2FVS1F8k) - In this video, check out how you can get started with a VS Code dev container in just 5 minutes as a student.

<p align="right">(<a href="#top">back to top</a>)</p>

## Samples

### C/C++

- [Try Out Development Containers: C++](https://github.com/microsoft/vscode-remote-try-cpp) - C++ sample project for trying out the VS Code Remote - Containers extension (maintained by Microsoft).
- [C++ image](https://github.com/devcontainers/images/tree/main/src/cpp) - Develop C++ applications on Linux. Includes Debian C++ build tools (maintained by Microsoft).
- [STM32 C Template](https://github.com/vim4all/STM32_C_Template) - STM32G431 firmware template in C with STM32CubeMX, CMake and OpenOCD, plus ST-Link USB access from the container on Linux and Windows hosts.

### Go

- [Go Dev Container](https://github.com/qdm12/godevcontainer) - Ultimate Go development container for Visual Studio Code.
- [Try Out Development Containers: Go](https://github.com/microsoft/vscode-remote-try-go) - Go sample project for trying out the VS Code Remote - Containers extension (maintained by Microsoft).
- [Go image](https://github.com/devcontainers/images/tree/main/src/go) - Develop Go based applications. Includes appropriate runtime args, Go, common tools, extensions, and dependencies (maintained by Microsoft).

### Java

- [Try Out Development Containers: Java](https://github.com/microsoft/vscode-remote-try-java) - Java sample project for trying out the VS Code Remote - Containers extension (maintained by Microsoft).
- [Java image](https://github.com/devcontainers/images/tree/main/src/java) - Develop Java applications. Includes the JDK and Java extensions (maintained by Microsoft).

### .NET

- [Try Out Development Containers: .NET Core](https://github.com/microsoft/vscode-remote-try-dotnetcore) - .NET Core sample project for trying out the VS Code Remote - Containers extension (maintained by Microsoft).
- [.NET image](https://github.com/devcontainers/images/tree/main/src/dotnet) - Develop C# and .NET based applications. Includes all needed SDKs, extensions, and dependencies (maintained by Microsoft).

### Node.js

- [Try Out Development Containers: Node.js](https://github.com/microsoft/vscode-remote-try-node) - Node.js sample project for trying out the VS Code Remote - Containers extension (maintained by Microsoft).
- [Node.js image w/ JavaScript](https://github.com/devcontainers/images/tree/main/src/javascript-node) - Develop Node.js based applications. Includes Node.js, eslint, nvm, and yarn (maintained by Microsoft).
- [Node.js image w/ TypeScript](https://github.com/devcontainers/images/tree/main/src/typescript-node) - Develop Node.js based applications in TypeScript. Includes Node.js, eslint, nvm, yarn, and the TypeScript compiler (maintained by Microsoft).

### PHP

- [Try Out Development Containers: PHP](https://github.com/microsoft/vscode-remote-try-php) - PHP sample project for trying out the VS Code Remote - Containers extension (maintained by Microsoft).
- [PHP image](https://github.com/devcontainers/images/tree/main/src/php) - Develop PHP based applications. Includes needed tools, extensions, and dependencies (maintained by Microsoft).

### Python

- [Try Out Development Containers: Python](https://github.com/microsoft/vscode-remote-try-python) - Python sample project for trying out the VS Code Remote - Containers extension (maintained by Microsoft).
- [Python image](https://github.com/devcontainers/images/tree/main/src/python) - Develop Python 3 applications (maintained by Microsoft).
- [Python Project Template](https://github.com/pamelafox/python-project-template): A Dev Container with support for black, isort, ruff, pre-commit, pytest
- [SQLAlchemy SQLIte Playground](https://github.com/pamelafox/sqlalchemy-sqlite-playground): Dev Container with SQLAlchemy package, SQLTools extension
- [PostgreSQL playground](https://github.com/pamelafox/postgresql-playground): Similar to the SQLite playground, but includes local PostgreSQL setup in Dev Container
- [PostgreSQL + pgvector playground](https://github.com/pamelafox/pgvector-playground): Dev Container with PostgreSQL, pgvector extension, and multiple pgvector Python examples
- [python 3.10 playground](https://github.com/pamelafox/python-3.10-playground): A simple 3.10 Dev Container
- [python 3.11 playground](https://github.com/pamelafox/python-3.11-playground): A simple 3.11 Dev Container
- [python 3.12 playground](https://github.com/pamelafox/python-3.12-playground): A simple 3.12 Dev Container

### Ruby

- [Try Out Development Containers: Ruby](https://github.com/devcontainers/images/tree/main/src/ruby) - Ruby sample project for trying out the VS Code Remote - Containers extension (maintained by Microsoft).

### Rust

- [Try Out Development Containers: Rust](https://github.com/microsoft/vscode-remote-try-rust) - Rust sample project for trying out the VS Code Remote - Containers extension (maintained by Microsoft).
- [Rust image](https://github.com/devcontainers/images/tree/main/src/rust) - Develop Rust based applications. Includes appropriate runtime args and everything you need to get up and running (maintained by Microsoft).

### Misc

- [ROS dev container for VS Code](https://github.com/devrt/ros-devcontainer-vscode) - A preconfigured docker image for ROS (Robot Operating System) development. Preconfigured code completion for C++, Python, XML (package.xml, launchfiles, URDF, SDF). Preconfigured simulation environments (Flatland, TurtleBot3, ARIAC, Virtual RobotX, UUV).

<p align="right">(<a href="#top">back to top</a>)</p>

## AI

Development environments for AI applications, agents, data science, and model development. Existing devcontainers are listed separately from suggested stacks that need a custom configuration.

### AI devcontainers

- [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners/tree/main/.devcontainer) - Microsoft's devcontainer for learning LLM application development with Python, Jupyter notebooks, model APIs, and course dependencies.
- [AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners/tree/main/.devcontainer) - Microsoft's agent-development course environment with Python, Node.js, .NET, and notebook support. Includes Microsoft Agent Framework and MCP SDK dependencies for agent and tool-calling examples.
- [Jupyter Data Science Notebooks](https://github.com/devcontainers-community/templates-jupyter-datascience-notebooks) - Community devcontainer template based on Jupyter Docker Stacks, with selectable base images for dataset exploration, preprocessing, visualization, and machine learning.
- [Data Science with Python and R](https://github.com/microsoft/datascience-py-r) - Microsoft's Python, R, and Jupyter development environment for statistics and notebook-based experimentation. The published image is documented as x86-64.
- [PyTorch CPU/CUDA Devcontainers](https://github.com/pytorch/pytorch/tree/main/.devcontainer) - PyTorch's CPU and CUDA development configurations for building, debugging, and contributing to PyTorch itself, rather than a lightweight model-training starter. CUDA usage requires compatible NVIDIA hardware, drivers, and the NVIDIA Container Toolkit.

For embeddings, semantic search, and PostgreSQL-backed retrieval-augmented generation (RAG), see the PostgreSQL + pgvector playground in the [Python samples](#python).

### AI stack recipes

These are suggested combinations of tools, not ready-made devcontainer templates. Each link points to upstream documentation for building a custom environment. Use Docker Compose to keep databases and inference services separate from the development workspace.

- [TypeScript AI App (stack recipe)](https://ai-sdk.dev/docs/introduction) - Suggested stack: Node.js, TypeScript, pnpm, and AI SDK for streaming chat, structured outputs, and tool-calling applications. Hosted model APIs do not require a local GPU.
- [MCP Development Lab (stack recipe)](https://modelcontextprotocol.io/docs/tools/inspector) - Suggested stack: a Python or TypeScript Model Context Protocol SDK, Node.js, and MCP Inspector for creating and debugging servers, tools, resources, and prompts.
- [Local LLM with Ollama (stack recipe)](https://docs.ollama.com/docker) - Suggested stack: a Python or Node.js workspace, an Ollama service container, and persistent model storage for local inference on CPU or supported GPUs. For GPU acceleration on macOS, run Ollama on the host rather than inside Docker Desktop.
- [Hugging Face Fine-Tuning (stack recipe)](https://huggingface.co/docs/peft/main/en/quicktour) - Suggested stack: PyTorch, Transformers, Datasets, Accelerate, and PEFT, optionally with TRL, for reproducible fine-tuning and LoRA experiments. A compatible GPU is recommended for practical LLM workloads.
- [vLLM Inference Lab (stack recipe)](https://docs.vllm.ai/en/stable/deployment/docker/) - Suggested stack: a Python development workspace, a vLLM service, and client benchmarks for OpenAI-compatible model serving, batching, and throughput experiments. Choose the service image and runtime configuration for the host's supported hardware.
- [LLM Evaluation Lab (stack recipe)](https://www.promptfoo.dev/docs/intro/) - Suggested stack: Node.js, Python, promptfoo, and versioned evaluation datasets for comparing prompts and models, checking outputs, and catching quality regressions in CI. Hosted model evaluation does not require a local GPU.

<p align="right">(<a href="#top">back to top</a>)</p>

## Website

The website turns this list into a searchable collection with category and language
filters, light and dark themes, and a quick-start guide. This README remains the
source of truth: add or update resources here, and the next build includes them
automatically.

The Midnight & Amber palette pairs navy surfaces with ivory text in dark mode,
and warm ivory surfaces with navy text in light mode. The header theme toggle
remembers your choice locally; first-time visitors follow their system preference.
Use `?scoutTheme=light` or `?scoutTheme=dark` to preview a specific mode.

### Local development

Use Node.js 22 or newer. No dependencies need to be installed.

```sh
npm run dev
```

Open `http://127.0.0.1:4173/awesome-devcontainers/`. Edit the files in `website/`
or this README, run `npm run build`, and refresh the page. Set `PORT` to use a
different local port.

```sh
npm test
npm run build
```

The build produces `dist/index.html`, a self-contained static page with all
resources, styles, icons, and scripts included. Resources remain readable without
JavaScript. No analytics or third-party fonts are used. The header optionally
fetches this repository's star count from the public GitHub API, without a token.
This is the only runtime network request; it does not block the collection. If it
fails or takes longer than five seconds, the count stays hidden and the GitHub
link remains available.

See [Deploying the website](CONTRIBUTING.md#deploying-the-website) for Cloudflare Workers and GitHub Pages instructions.
