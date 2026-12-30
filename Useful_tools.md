# Useful tools and developer resources

Use this list as a starting point, not as a requirement that every project must adopt every tool. Before adding a tool to a team, check licensing, security and privacy requirements, supported platforms, maintenance status, and whether it adds enough value to offset onboarding and configuration costs.

**Table of Contents**

- [Useful tools and developer resources](#useful-tools-and-developer-resources)
  - [Container and infrastructure tools](#container-and-infrastructure-tools)
    - [Portainer](#portainer)
    - [Podman](#podman)
  - [Browser extensions](#browser-extensions)
    - [Grammarly](#grammarly)
    - [Markdown Viewer](#markdown-viewer)
    - [Wappalyzer](#wappalyzer)
    - [Selection Highlighter](#selection-highlighter)
    - [JSON Formatter](#json-formatter)
    - [Refined GitHub](#refined-github)
  - [Diagram and documentation tools](#diagram-and-documentation-tools)
    - [draw.io / diagrams.net](#drawio--diagramsnet)
  - [Debugging and recording tools](#debugging-and-recording-tools)
    - [Microsoft ProcDump / ProcMon](#microsoft-procdump--procmon)
    - [Loom](#loom)
  - [Protocol and serialization tools](#protocol-and-serialization-tools)
    - [Google Protocol Buffers](#google-protocol-buffers)
  - [Shell productivity tools](#shell-productivity-tools)
    - [zoxide](#zoxide)
    - [Starship](#starship)
    - [fzf](#fzf)
  - [Editor resources](#editor-resources)
    - [AI Engineering Fluency](#ai-engineering-fluency)
    - [Markdown All in One](#markdown-all-in-one)
    - [Jupyter](#jupyter)
    - [Git and GitHub extensions](#git-and-github-extensions)
      - [GitHub Pull Requests](#github-pull-requests)
      - [GitHub Repositories](#github-repositories)
      - [Git Graph](#git-graph)
      - [GitLens](#gitlens)
      - [Git Extension Pack](#git-extension-pack)
    - [AI coding assistants](#ai-coding-assistants)
      - [GitHub Copilot](#github-copilot)
      - [Claude Code](#claude-code)
      - [Gemini Code Assist](#gemini-code-assist)
    - [Language and framework extensions](#language-and-framework-extensions)
    - [Debugger](#debugger)
    - [Prettier](#prettier)

## Container and infrastructure tools

### [Portainer](https://www.portainer.io/)

A web-based management platform for Docker, Docker Swarm, Podman, Kubernetes, and other container environments. It provides a visual interface for deploying workloads, monitoring services, managing users and environments, and applying GitOps workflows.

**When to use it:** Prefer Portainer when teams need a shared UI over containers or clusters, or when less experienced operators should not need direct CLI and kubeconfig access.

**Consider before adopting:** It adds an administrative control plane and identity model. For a small local development environment, Docker Desktop or the native CLIs may be simpler; for production, review the edition, licensing, backup, upgrade, and access-control requirements.

### [Podman](https://podman.io/)

An open-source container engine that supports Docker-compatible commands and a daemonless, rootless workflow on Linux, macOS, and Windows.

**When to use it:** Consider Podman for environments that prefer rootless containers, do not need a central Docker daemon, or want to avoid Docker Desktop licensing or daemon requirements.

**Consider before adopting:** Docker Compose compatibility and third-party tooling vary by version and platform. Test CI runners, bind mounts, networking, build scripts, and IDE integrations before standardizing on it.

## Browser extensions

### [Grammarly](https://www.grammarly.com/)

A writing assistant that provides spelling, grammar, clarity, and tone suggestions across browser text fields and supported applications.

**When to use it:** Useful for tickets, documentation, pull-request descriptions, and external communication. For teams that handle sensitive text, review its privacy, retention, data-processing, and organization-policy settings before use.

### [Markdown Viewer](https://chromewebstore.google.com/detail/markdown-viewer/ckkdlimhmcjmikdlpkmbgfkaikojcbjk?hl=en)

A Chrome extension that renders Markdown files opened in the browser as formatted documents.

**When to use it:** Helpful for quickly reviewing local README or specification files without starting a separate preview server or Markdown application.

**Consider before adopting:** For team repositories, a local VS Code Markdown preview or an existing documentation platform is often more useful and avoids granting a browser extension broad file permissions.

### [Wappalyzer](https://chromewebstore.google.com/detail/wappalyzer-technology-pro/gppongmhjkpfnbhagpmjfkannfbllamg?hl=en)

A browser extension that identifies technologies used by a website, including frameworks, analytics services, hosting providers, and other libraries.

**When to use it:** Useful for reconnaissance during competitive analysis, accessibility or architecture reviews, troubleshooting, and estimating the technology stack of a third-party service.

**Consider before adopting:** Detection is heuristic and can be incomplete or inaccurate. It should inform investigation, not be treated as authoritative proof of implementation details.

### [Selection Highlighter](https://chromewebstore.google.com/search/Selection%20Highlighter)

A Chrome extension that highlights repeated occurrences of selected text across a page.

**When to use it:** Helpful when reading logs, forms, documentation, source listings, or large browser-rendered reports and you want to track repeated names or values.

**Consider before adopting:** Review the extension permissions and exact extension ID before installation, and prefer a name-specific search result to avoid choosing an unrelated similarly named extension.

### [JSON Formatter](https://chromewebstore.google.com/detail/json-formatter/bcjindcccaagfpapjjmafapmmgkkhgoa)

Formats and colorizes JSON responses in the browser, with support for collapsing and navigating structured data.

**When to use it:** Useful for API debugging and for reviewing JSON returned by local development services or browser DevTools.

**Consider before adopting:** Do not assume the formatter removes sensitive values. Review the privacy policy and permissions, and avoid opening secret-bearing responses on untrusted or shared devices.

### [Refined GitHub](https://chromewebstore.google.com/detail/refined-github/hlepfoohegkhhmjieoechaddaejaokhf)

Adds interface improvements and workflow features to GitHub. Its source is available at the [Refined GitHub repository](https://github.com/refined-github/refined-github).

**When to use it:** Helpful for teams that regularly work in GitHub and want improved navigation, pull-request actions, merge-queue visibility, or repository controls.

**Consider before adopting:** Because GitHub UI changes can affect extension compatibility, test updates before rolling it out broadly. Individual extensions are generally not a substitute for repository configuration or CI checks.

For a CSS entry that moves merge-queue failure rows so successful and skipped checks appear first, add this to Refined GitHub's **Custom CSS** option:

```css
.Details-content--hidden > .overflow-auto {
  display: flex;
  flex-direction: column;
}

.Details-content--hidden
  > .overflow-auto
  > .d-flex.flex-items-baseline.Box-row:has(
    .octicon-check,
    .octicon-skip,
    .octicon-square-fill
  ) {
  order: 2;
  opacity: 0.5;
}
```

For an expanded, resizable repository left sidebar, add:

```css
div.Layout-sidebar {
  resize: horizontal;
  overflow: auto;
}

.container-xl {
  max-width: 1280px;
  margin-left: auto;
  margin-right: auto;
}
```

## Diagram and documentation tools

### [draw.io / diagrams.net](https://app.diagrams.net/)

A browser-based diagramming tool for architecture diagrams, sequence diagrams, flowcharts, network diagrams, and other technical documentation.

**When to use it:** Prefer it for diagrams that must be easy to share or store alongside code. Drawings can be saved to GitHub, Google Drive, OneDrive, or local files, depending on the integration.

**Consider before adopting:** Decide whether diagrams will live in source control with a reviewable format, as exported images, or in a shared drive. For repeatable infrastructure diagrams, compare it with code-defined diagram tools or your team's existing documentation platform.

## Debugging and recording tools

### [Microsoft ProcDump / ProcMon](https://learn.microsoft.com/sysinternals/downloads/procmon)

ProcMon is Microsoft's Windows process and system-monitoring tool for tracing file-system, registry, process, and network activity. [ProcDump](https://learn.microsoft.com/sysinternals/downloads/procdump) is the companion Sysinternals utility for generating dumps from crashes or exceptional conditions.

**When to use it:** Useful on Windows for diagnosing unexpected file access, registry changes, process behavior, access-denied errors, hangs, and crashes.

**Consider before adopting:** ProcMon captures potentially sensitive system and application data. Restrict captures to the relevant process or operation, avoid recording secrets or personal data, and obtain appropriate authorization before monitoring managed machines.

### [Loom](https://www.loom.com/)

A recorded video-messaging platform for screen, camera, and voice walkthroughs.

**When to use it:** Useful for bug reports, design reviews, onboarding, demos, and situations where a short recording is clearer than a long text description.

**Consider before adopting:** Check hosting region, retention, account, guest-access, and privacy settings. Add accurate captions or a written summary for accessibility and for teammates who cannot play video.

There is also a similarly named Java project: [OpenJDK Project Loom](https://openjdk.org/projects/loom/), which explores lightweight JVM threads and continuations. Use the OpenJDK link if the intended tool is virtual-thread or concurrency research rather than screen recording.

## Protocol and serialization tools

### [Google Protocol Buffers](https://protobuf.dev/)

A language-neutral serialization format and code-generation ecosystem for structured data.

**When to use it:** Use Protocol Buffers for strongly typed, compact wire formats or stable cross-language API contracts, especially in gRPC, event, or service-to-service systems.

**Consider before adopting:** Schema evolution, backward compatibility, runtime dependencies, code-generation placement, and generated-code ownership all need team conventions. Do not add protobufs only for a small local JSON API when JSON or another existing format already meets the requirements.

Install the compiler:

**Linux**

```sh
sudo apt install -y protobuf-compiler
protoc --version
```

For C bindings:

```sh
sudo apt-get install libprotobuf-c-dev protobuf-c-compiler
```

**macOS**

```sh
brew install protobuf
protoc --version
```

**Windows**

```powershell
winget install protobuf
protoc --version
```

The binaries are also available from the [Protocol Buffers release page](https://github.com/protocolbuffers/protobuf/releases).

Generate bindings as needed:

```sh
# C#
dotnet add package Google.Protobuf
protoc --csharp_out=. complex_obj.proto

# C
protoc-c --c_out=. complex_obj.proto
```

For team projects, pin the compiler and runtime versions or generate code in CI; otherwise a developer can silently produce a different API shape from the same `.proto` file.

## Shell productivity tools

### [zoxide](https://github.com/ajeetdsouza/zoxide)

A smarter `cd` command that learns frequently and recently visited directories.

**When to use it:** Useful for developers who move frequently between many project directories. It supports common shells and can be combined with fuzzy finders.

**Consider before adopting:** Initialize it for the team's supported shell and decide on an alias such as `z`. It requires shell setup and a period of usage before directory ranking becomes useful.

### [Starship](https://starship.rs/)

A fast, configurable shell prompt that displays context such as the current directory, Git branch, runtime versions, and command status.

**When to use it:** Useful for a consistent developer experience across Bash, Zsh, Fish, PowerShell, and other supported shells.

**Consider before adopting:** Requires a Nerd Font for symbols. Keep configuration small and portable: many prompt modules spawn extra processes or expose repository or environment details on shared screens.

### [fzf](https://github.com/junegunn/fzf)

A general-purpose command-line fuzzy finder for filtering files, history, processes, Git objects, and custom lists.

**When to use it:** Combine it with shell completion and search workflows when users need to navigate large lists quickly, such as reverse-searching history or selecting files.

**Consider before adopting:** It is most valuable after shell integration and team conventions are documented. It complements zoxide and ripgrep rather than replacing either tool.

## Editor resources

### [AI Engineering Fluency](https://marketplace.visualstudio.com/search?term=AI%20Engineering%20Fluency&target=VSCode&category=All%20categories&sortBy=Relevance)

A VS Code extension associated with author Rob Bos for AI engineering fluency and related guidance.

**When to use it:** Consider it if your team wants an in-editor learning resource or reference for AI-assisted engineering practices.

**Consider before adopting:** Verify the exact publisher, extension version, source, permissions, and current Marketplace listing before installation. Confirm whether the extension sends prompts or workspace context to external services and whether that complies with the team's AI and data-handling policy.

### [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one)

Adds Markdown editing features to VS Code, including shortcuts, table formatting, automatic list continuation, outline navigation, and generated table-of-contents support.

**When to use it:** Useful for README files, architecture notes, release documentation, and repositories where Markdown is the primary documentation format.

**Consider before adopting:** Enable or disable formatter and preview features according to the team's Markdown conventions. Check that it does not conflict with a separate Markdown linter, formatter, or preview extension.

### [Jupyter](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)

Provides Jupyter Notebook support in VS Code, including opening `.ipynb` files, selecting kernels, running cells, viewing plots, and debugging notebook code.

**When to use it:** Best for Python data analysis, machine learning experiments, demos, and exploratory work that benefits from interactive execution.

**Consider before adopting:** Notebook files can contain output, secrets, credentials, and misleading stale results. Standardize kernel setup, execution order, environment isolation, diff review, and output cleanup. Install [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) for a typical Python/Jupyter workflow.

### Git and GitHub extensions

#### [GitHub Pull Requests](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github)

Lets developers create, review, comment on, and manage GitHub pull requests from VS Code.

**When to use it:** Useful for teams that want code review, issue context, comments, and branch actions close to the editor.

**Consider before adopting:** Review authentication, organization access, and workspace-trust requirements. It should complement, not bypass, repository branch protection and required CI checks.

#### [GitHub Repositories](https://marketplace.visualstudio.com/items?itemName=GitHub.remotehub)

Allows browsing, searching, and editing files in remote GitHub repositories without maintaining a full local clone.

**When to use it:** Helpful for small documentation changes, source inspection, or environments where creating a local clone is unnecessary or impractical.

**Consider before adopting:** Use a normal local clone when builds, tests, integrations, or iterative development are required. Confirm how changes are committed and which branch protections apply.

#### [Git Graph](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph)

Provides a visual graph of repository branches, commits, tags, and merges.

**When to use it:** Helpful for understanding complex branch histories, selecting commits, rebasing, reviewing merge ancestry, or demonstrating Git workflows.

**Consider before adopting:** Visual convenience does not replace repository rules. Use caution with destructive operations such as force-pushing, rebasing shared branches, or resetting history.

#### [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)

Adds blame annotations, commit and file history, repository comparison, and branch and contributor views to VS Code.

**When to use it:** Useful for tracing the origin of code, investigating regressions, understanding ownership, and reviewing changes across branches.

**Consider before adopting:** GitLens has free and paid feature sets, and some views depend on external services or account features. Establish team expectations before relying on its visual blame or contributor metadata.

#### [Git Extension Pack](https://marketplace.visualstudio.com/items?itemName=donjayamanne.git-extension-pack)

An extension bundle that includes Git-related tools such as GitLens and repository or productivity helpers.

**When to use it:** Useful for a new VS Code setup when the team wants a quick Git-focused baseline.

**Consider before adopting:** Extension packs can change over time and install tools the team does not need. Pin or document the specific extensions required instead of relying on a mutable bundle.

### AI coding assistants

#### [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot)

Provides AI code completion and editor/chat assistance backed by GitHub Copilot services.

**When to use it:** Useful for drafting boilerplate, exploring unfamiliar APIs, generating tests, and assisting with repetitive implementation tasks.

**Consider before adopting:** Review organization licensing, data policies, privacy controls, model availability, and public-code or prompt settings. Always review generated code for correctness, security, licensing, and repository conventions.

#### [Claude Code](https://marketplace.visualstudio.com/items?itemName=Anthropic.claude-code)

An Anthropic coding agent for VS Code that can inspect and modify projects and perform multi-step development tasks.

**When to use it:** Consider it for agent-assisted implementation, refactoring, debugging, or repository analysis where an Anthropic organization account is approved.

**Consider before adopting:** Confirm workspace permissions, prompt and model data handling, command execution behavior, billing, and whether external agent access is permitted. Keep human review and CI checks in the change process.

#### [Gemini Code Assist](https://marketplace.visualstudio.com/items?itemName=Google.geminicodeassist)

Provides Google Gemini-powered code completion, chat, and coding assistance inside supported IDEs.

**When to use it:** Consider it when a team already uses Google Cloud or Gemini and wants an integrated AI coding workflow.

**Consider before adopting:** Check licensing, supported IDE versions, workspace context permissions, data-retention settings, and Google Cloud organization policies. Validate generated dependencies, APIs, and security-sensitive changes locally.

### Language and framework extensions

Choose extensions that match the project language and runtime. Standardizing a smaller base set gives team members predictable builds and debugging behavior.

- [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python): Adds Python discovery, environments, debugging, testing, linting, and editor support. Use a version aligned with the project; configure the interpreter and virtual environment explicitly.
- [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance): Adds fast static analysis and type-aware IntelliSense for Python. Pair it with a configured type checker and formatter for consistent code quality.
- [Java Extension Pack](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack): Bundles Java language support, debugging, Maven/Gradle tools, and project management. Verify that it supports the project's JDK and build-tool versions.
- [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools): Adds IntelliSense, debugging, and build/analysis support for C and C++. Configure the compiler, include paths, and debugger through project-level files.
- [C# Dev Kit](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csdevkit): Adds C#, solution, testing, and project support for .NET development. Suitable for teams using supported .NET SDK and VS Code editions.
- [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker): Adds Dockerfile, Compose, container, image, and registry tooling to VS Code. It is useful for local container workflows, but it should not replace CI validation or deployment configuration.
- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint): Integrates JavaScript and TypeScript lint rules. Use repository configuration and scripts so editor feedback matches CI.
- [TypeScript](https://marketplace.visualstudio.com/items?itemName=vscode.typescript-language-features): VS Code includes TypeScript language support as a built-in extension. Pin the workspace TypeScript SDK for projects that require a specific compiler version.
- [Spring Boot Tools](https://marketplace.visualstudio.com/items?itemName=vmware.vscode-boot-dev-pack): Adds Java and Spring configuration, project, and runtime assistance. Use it only for Spring applications and keep generated project configuration under source control.

**Framework and extension selection:** Prefer the official or maintainer-backed extension, verify its publisher and permissions, and avoid installing multiple extensions that provide the same language server or formatter. Document required versions in `.vscode/extensions.json` and shared workspace settings.

### [Debugger](https://marketplace.visualstudio.com/search?term=debugger&target=VSCode&category=Debuggers&sortBy=Relevance)

VS Code's built-in debugger supports breakpoints, variables, call stacks, watches, and launch configurations. Language-specific extensions add the required runtime or protocol adapter.

**When to use it:** Use a debugger for reproducible application, test, notebook, container, or remote-process failures that are difficult to diagnose from logging alone.

**Consider before adopting:** Store launch configurations in `.vscode/launch.json` when they are portable and useful to the team. Never keep tokens, secrets, or environment credentials in launch settings. For production issues, prefer observability, logs, and authorized diagnostics over attaching a debugger.

### [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

Integrates the Prettier formatter with VS Code for JavaScript, TypeScript, JSON, HTML, CSS, Markdown, YAML, and additional supported languages through plugins or formatters.

**When to use it:** Use Prettier when the team wants a deterministic formatting baseline and can agree on a shared configuration.

**Consider before adopting:** Add a repository Prettier configuration, use format-on-save only when it matches CI, and avoid competing formatters for the same files. Prettier also does not replace ESLint or a language's type checks.
