# Hey, I'm Pratik 👋

```console
pratik@bangkok ~ % whoami
infra guy · senior software engineer, infra operations @ agoda
pratik@bangkok ~ % cat motto.txt
I build things that are boring that people don't look at, and I make things more reliable.
```

I love infrastructure. Give me a manual process that everyone is a little scared of, and I will want to turn it into something that runs by itself, with a dry run, a canary, and a way back.

The thing I love most is **Go and Kubernetes controllers**. You tell the cluster what the world should look like, and the controller keeps pushing reality until it agrees. That idea never gets old for me. I have built a few, for Kubernetes infrastructure and SLO dashboards.

[![Portfolio](https://img.shields.io/badge/Portfolio-222?style=flat-square&logo=gnubash&logoColor=white)](https://portfolio.pratikghose1999.workers.dev/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/pratikghose)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:pratikghose1999@gmail.com)

### 🐉 Quick facts

| | |
|---|---|
| **Based in** | Bangkok 🇹🇭 |
| **Say it like** | PRUH-teek GHOSH |
| **Day job** | Keeping Linux fleets, Kubernetes, and telemetry honest |
| **Naming scheme** | Dragon Ball. Everything. You'll see. |
| **Known weakness** | DNS. It is always DNS. |
| **Fuel** | Coffee, pre-workout and energy drinks ⚡ |
| **Desk** | Three screens |
| **Off the clock** | Brazilian jiu-jitsu, CrossFit, cooking, travelling, photography |
| **Social battery** | Limited. But "I just talk and talk and talk." |

### 🏆 A few things I'm proud of

- **Ten thousand drifts to zero.** Production Kubernetes at Agoda had drifted away from what the repos said: more than **10,000** drifts and orphans. I built a drift platform and we got it to **zero within one month**.
- **97 jobs → 1 pipeline.** Patching on Rundeck was "the same job repeated" **97** times. I replaced those jobs with one fail-closed Ansible/AWX pipeline, built for a fleet of **12,000–15,000 hosts**. It is live on about 200 Linux hosts. Windows is in pilot.
- **Rollouts that stop small.** I rebuilt the OpenTelemetry collector rollout for **12,000–15,000 hosts**: staged canaries, pre/post-checks and QA-gated releases. Rollouts stopped breaking telemetry. "I, as usual, started with an RFC."
- **20 TB → 2 TB.** At Highspot I led Prometheus Operator in production. Recording rules and filtering cut daily metrics from **20 TB to 2 TB**. "Dude, the data was so much." I also led the move from GCP-native tooling to New Relic and Prometheus, which cut observability spend from ~$80K to ~$20K a month (**~$720K a year**).
- **Flags for everyone.** Also at Highspot: I built the sole company-wide LaunchDarkly platform, so every engineering team ships behind off-by-default feature flags.
- **Bills on a diet.** At ThoughtSpot I cut logging cost by **38%**: I caught logs that were overflowing and switched off telemetry nobody was reading. Grafana Adaptive Metrics and unused-metric detection cut overall Grafana cost by **over 40%**.

<sub>Before that: more than 300 reusable APIs at Apisero, and Terraform libraries for Azure at EPAM.</sub>

### 🛠️ Things I build

All public. All MIT.

- **[Capsule Corp](https://github.com/pratikgh0se/capsule-corp)** · `v0.2.0-alpha.1`, pre-release. Yes, it's named after Bulma's company. It is a software factory: AI agents write code in sealed, no-network containers, and no commit reaches main until independent reviewers and a clean-clone re-test pass. Blind tests are opt-in. Korin writes the post-mortems. It built a timer app that passed 1,301 tests, and my verdict was "extremely bad, and not at all what I expected." I want it to work like a whole engineering team.
- **[lossless-handoff](https://github.com/pratikgh0se/lossless-handoff)** · `v0.23.0`. Claude Code hooks that keep long sessions lossless across auto-compaction: a handoff, a per-project decisions list, and recall of your exact earlier words. Based on the LCM paper.
- **[youtube-mcp](https://github.com/pratikgh0se/youtube-mcp)** · `v0.3.3`. Local-first MCP server that lets AI assistants search YouTube, manage your channel and read analytics. Every change waits for your approval.
- **[Dojo](https://github.com/pratikgh0se/dojo)** · `v2.2.1`. Local-first Mac app for a long study plan: a daily ticket, a sprint board, locally graded code and system-design practice.
- **[instagram-mcp](https://github.com/pratikgh0se/instagram-mcp)** · `v1.0.0`. Self-hosted MCP server for Instagram creators: publish, schedule, handle comments and DMs, and read insights through Meta's official API, with approval before every write.
- **[Scouter](https://github.com/pratikgh0se/scouter)** · `v0.3.0`. MCP server for editing photos in darktable by conversation. Lightroom got too expensive, so I moved to darktable, and I'm honestly not that good at it yet. So I say "warmer" or "lift the shadows", and every edit is read back from the XMP sidecar. It's still my photo, just edited faster. Extended from [w1ne/darktable-mcp](https://github.com/w1ne/darktable-mcp).

Small tools I use every day:

| Project | What it does |
|---|---|
| [Bento](https://github.com/pratikgh0se/machine-setup) | 6 Claude Code plugins (live panes, a status band, toasts, guard rails) and a one-command macOS setup |
| [llm-map](https://github.com/pratikgh0se/llm-map) | Labels each item of a large list with a small model, in parallel batches, with exact per-item output |
| [claude-efficiency-hooks](https://github.com/pratikgh0se/claude-efficiency-hooks) | Claude Code and Codex hooks that cut token waste and watch context size |
| [auto-docs-skill](https://github.com/pratikgh0se/auto-docs-skill) | Keeps docs and changelogs current as I commit, so nobody has to remember |
| [meta-prompt-skill](https://github.com/pratikgh0se/meta-prompt-skill) | Generates prompt templates using Anthropic's metaprompt technique |
| [obsidian-second-brain](https://github.com/pratikgh0se/obsidian-second-brain) | My fork of a plain-markdown memory for coding agents. I got tired of re-explaining my projects every session |

### 💬 Talk to me about

Kubernetes controllers · reconcile loops · why your alert fired at 3 a.m. · safe rollouts · observability bills · photography · agents doing real ops work

---

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000?style=flat-square&logo=opentelemetry&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)

<sub>If it's toil, I'll automate it. If it's DNS, I'll sigh first, then automate it.</sub>
