<div align="center">

![Awesome DevOps & CI/CD Platforms](assets/banner.svg)

# 🚀 Awesome DevOps & CI/CD Platforms

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Devops-CI-CD-Platform/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**The Definitive Curated List of DevOps, Continuous Integration (CI), Continuous Delivery (CD), GitOps Engines, Pipeline-as-Code Runners & Build Automation Tools**

*Last updated: December 2026*

</div>

---

This repository tracks the top **SaaS/commercial DevOps platforms** and **open-source CI/CD GitHub projects**. Whether you are evaluating enterprise cloud-native CI/CD tools, Kubernetes-native GitOps controllers, self-hosted pipeline runners, or automated release & dependency tooling, this guide helps DevOps engineers, SREs, platform teams, and developers compare pricing, free tier limits, company scale, and community adoption.

> 💡 **Contributions welcome!** Open a Pull Request to add or update entries. Keep descriptions factual and link to official sites or repositories.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **DevOps & CI/CD tools market** is estimated at **~$15B–$18B+ in 2026**, growing at roughly **18%–22% CAGR** as enterprises standardize on cloud-native delivery, Kubernetes GitOps, and AI-assisted software pipelines. The sector is **moderately concentrated at the top**—with hyperscalers and major platforms (Microsoft/GitHub, GitLab, Atlassian, Oracle) capturing the majority of enterprise spend—while remaining **vibrantly fragmented** in specialized niches like hybrid runners, progressive delivery, and open-source GitOps engines.

---

## ☁️ SaaS / Hosted Platforms

| Product | Description | Starting Paid Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[GitHub Actions](https://github.com)** | Cloud-native CI/CD and workflow automation platform tightly integrated with GitHub repositories, featuring matrix builds, reusable workflows, OIDC cloud authentication, and a vast marketplace of community actions. | **$4/user/month** (Team plan) or pay-as-you-go overage at **$0.006/min** (Linux), **$0.010/min** (Windows), **$0.062/min** (macOS) | **Free forever:** Unlimited minutes for public repos; **2,000 CI/CD minutes/month** and **500 MB** Packages storage for private repos (self-hosted runners are free) | **~$331.83B** annual revenue (Microsoft FY26) |
| **[Azure DevOps (Azure Pipelines)](https://microsoft.com)** | Enterprise cloud DevOps suite providing multi-platform YAML CI/CD pipelines, hosted Linux/Windows/macOS agents, artifact feeds, and release gates. | **$40/month** per extra Microsoft-hosted parallel job (unlimited minutes) or **$15/month** per extra self-hosted parallel job | **Free forever:** **1 Microsoft-hosted parallel job** with **1,800 minutes/month** (60-min max/job) + **1 self-hosted parallel job** with unlimited minutes | **~$331.83B** annual revenue (Microsoft FY26) |
| **[Oracle Visual Builder Studio (formerly Oracle Developer Cloud Service)](https://oracle.com)** | Cloud DevOps and application development platform providing Git repository hosting, automated CI/CD build/test pipelines, issue tracking, and direct deployment to Oracle Cloud Infrastructure. | Included with OCI; separate OCI runtime/compute starts at standard OCI consumption rates (~$0.01–$0.03+/OCPU-hr) | **Free forever (OCI Always Free):** Up to **4,700 compute hours/month** for CI/CD build jobs and **20 GB** storage for Git repos, issues, and wikis | **~$67.36B** annual revenue (Oracle FY26) |
| **[Bitbucket Pipelines](https://bitbucket.org)** | Integrated CI/CD service inside Bitbucket Cloud allowing teams to configure containerized build, test, and deployment pipelines directly via `bitbucket-pipelines.yml`. | **$3.65/user/month** (Standard plan, includes 2,500 build mins/mo; extra minutes $10 per 1,000 mins) | **Free forever:** Up to **5 users**, **50 build minutes/month**, 10 concurrent steps, 1 GB Git LFS storage, and 10 deployment environments | **~$6.57B** annual revenue (Atlassian FY26) |
| **[GitLab CI/CD](https://gitlab.com)** | Unified DevSecOps CI/CD engine built into GitLab offering Auto DevOps, dynamic child pipelines, built-in container registries, security scanning, and multi-cloud deployment environments. | **$29/user/month** (Premium, billed annually; includes 10,000 compute mins/mo; extra $10 per 1,000 mins) | **Free forever:** **400 compute minutes/month** on GitLab-hosted runners, up to **5 users** per private namespace (unlimited minutes on self-hosted runners) | **~$955M** annual revenue (GitLab FY26) |
| **[TeamCity (JetBrains)](https://jetbrains.com)** | Powerful commercial CI/CD server available on-premises and in the cloud featuring Kotlin DSL pipeline configurations, build chains, smart test retries, and deep IDE integration. | **$15/committer/month** billed annually (min. 3 committers = **$540/year** or ~$45/month; includes 8,000 build credits & 40 GB storage per committer) | **Free forever tier** with strict monthly caps on build credits, concurrent agents, and storage; **14-day free trial** with **12,000 build credits**, unlimited committers/parallel builds, and 120 GB storage | **~$650M–$700M+** annual revenue (JetBrains) |
| **[Harness Continuous Delivery & Integration](https://harness.io)** | AI-powered software delivery platform combining fast CI builds with automated canary/blue-green deployments, continuous verification, feature flags, and cloud cost governance. | **Essentials/Enterprise** usage-based or per-developer licensing (typically starting around ~$15–$25+/developer/month depending on modules) | **Free forever:** **2,000 cloud build credits/month** (~1,000 Linux Small mins), **50 GiB** repo storage, and **50 GB/month** network transfer | **~$250M+** ARR / **$5.5B** valuation |
| **[CircleCI](https://circleci.com)** | High-speed cloud CI/CD platform known for fine-grained caching, parallelism, Docker/machine executors, reusable configuration Orbs, and fast feedback loops. | **$15/month** (Performance plan, includes 30,000 credits/mo & 5 active users; extra credits $15 per 25,000) | **Free forever:** **30,000 credits/month** (~3,000 Medium Linux mins), up to **5 active users**, 30 concurrent jobs, 1-hr job timeout (400,000 credits/mo for OSS) | **~$55M–$65M** est. ARR / **$1.7B–$2.2B** valuation |
| **[Buildkite](https://buildkite.com)** | Hybrid CI/CD platform pairing a managed SaaS orchestration control plane with fast, auto-scaling self-hosted build agents running inside your own private infrastructure. | **Pro plan** (~$15–$30/user/month) with usage-based hosted agent minutes | **Free forever:** Up to **5 users**, unlimited self-hosted agents (10 concurrent jobs), **2,000 Linux AMD64 vCPU mins/month** (hosted), **50 GB** artifact storage, and 250k test executions/mo | **~$15M–$20M** est. annual revenue / **$200M+** valuation |
| **[Travis CI](https://travis-ci.com)** | Cloud-hosted continuous integration service supporting automated builds and multi-runtime test matrices across GitHub, Bitbucket, and GitLab repositories. | **$15/month** (Usage-based plan with ~35,000 Linux credits) or **$78/month** (Unlimited concurrency plan) | **14-day free trial:** **10,000 trial credits** valid for up to 14 days (credit card required; 120-min max per job) | **~$1M–$4M** est. annual revenue (Idera subsidiary) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted descending by GitHub_Stars. Click any Stars_Badge to view the repository's stargazers.*

- **[act (`nektos/act`)](https://github.com/nektos/act)** [![GitHub_Stars](https://img.shields.io/github/stars/nektos/act?style=social&color=white)](https://github.com/nektos/act/stargazers)  
  Popular open-source CLI tool that runs GitHub Actions workflows locally using Docker containers for rapid pipeline debugging without pushing commits.

- **[Drone](https://github.com/drone/drone)** [![GitHub_Stars](https://img.shields.io/github/stars/drone/drone?style=social&color=white)](https://github.com/drone/drone/stargazers)  
  Container-native, self-service continuous integration platform using simple YAML pipelines where every step executes inside isolated Docker containers.

- **[Jenkins](https://github.com/jenkinsci/jenkins)** [![GitHub_Stars](https://img.shields.io/github/stars/jenkinsci/jenkins?style=social&color=white)](https://github.com/jenkinsci/jenkins/stargazers)  
  Flagship, battle-tested open-source automation server supporting declarative/scripted Pipelines-as-Code (`Jenkinsfile`), distributed build agents, and over 1,800 community plugins.

- **[Argo CD](https://github.com/argoproj/argo-cd)** [![GitHub_Stars](https://img.shields.io/github/stars/argoproj/argo-cd?style=social&color=white)](https://github.com/argoproj/argo-cd/stargazers)  
  CNCF graduated declarative GitOps continuous delivery tool for Kubernetes that continuously monitors Git repositories and synchronizes desired application state to target clusters.

- **[Semantic Release](https://github.com/semantic-release/semantic-release)** [![GitHub_Stars](https://img.shields.io/github/stars/semantic-release/semantic-release?style=social&color=white)](https://github.com/semantic-release/semantic-release/stargazers)  
  Fully automated open-source version management and package publishing tool driven by Conventional Commits in CI pipelines.

- **[Renovate](https://github.com/renovatebot/renovate)** [![GitHub_Stars](https://img.shields.io/github/stars/renovatebot/renovate?style=social&color=white)](https://github.com/renovatebot/renovate/stargazers)  
  Open-source automated dependency update bot that creates pull requests and triggers CI verification across dozens of package managers.

- **[Argo Workflows](https://github.com/argoproj/argo-workflows)** [![GitHub_Stars](https://img.shields.io/github/stars/argoproj/argo-workflows?style=social&color=white)](https://github.com/argoproj/argo-workflows/stargazers)  
  CNCF container-native workflow engine for orchestrating parallel CI pipelines, DAG jobs, and ML/data build steps natively on Kubernetes.

- **[Dagger](https://github.com/dagger/dagger)** [![GitHub_Stars](https://img.shields.io/github/stars/dagger/dagger?style=social&color=white)](https://github.com/dagger/dagger/stargazers)  
  Programmable open-source CI/CD engine allowing developers to write portable, containerized build, test, and deployment pipelines in Go, Python, or TypeScript that run identically locally and in CI.

- **[GoReleaser](https://github.com/goreleaser/goreleaser)** [![GitHub_Stars](https://img.shields.io/github/stars/goreleaser/goreleaser?style=social&color=white)](https://github.com/goreleaser/goreleaser/stargazers)  
  Fast, automated release engineering tool for Go, Rust, Zig, and TypeScript projects that builds binaries, Docker images, and Homebrew/Snap packages in CI.

- **[Kaniko](https://github.com/GoogleContainerTools/kaniko)** [![GitHub_Stars](https://img.shields.io/github/stars/GoogleContainerTools/kaniko?style=social&color=white)](https://github.com/GoogleContainerTools/kaniko/stargazers)  
  Open-source daemonless container image builder used inside unprivileged Kubernetes CI/CD pods without mounting Docker sockets.

- **[OneDev](https://github.com/theonedev/onedev)** [![GitHub_Stars](https://img.shields.io/github/stars/theonedev/onedev?style=social&color=white)](https://github.com/theonedev/onedev/stargazers)  
  All-in-one self-hosted Git server with a visual CI/CD pipeline editor, build matrix support, and built-in package registries.

- **[Earthly](https://github.com/earthly/earthly)** [![GitHub_Stars](https://img.shields.io/github/stars/earthly/earthly?style=social&color=white)](https://github.com/earthly/earthly/stargazers)  
  Open-source, repeatable build automation tool combining the best of Dockerfiles and Makefiles to execute containerized, cache-accelerated CI builds anywhere.

- **[Spinnaker](https://github.com/spinnaker/spinnaker)** [![GitHub_Stars](https://img.shields.io/github/stars/spinnaker/spinnaker?style=social&color=white)](https://github.com/spinnaker/spinnaker/stargazers)  
  Multi-cloud open-source continuous delivery platform originally created at Netflix supporting automated canary analysis (Kayenta), blue/green rollouts, and pipeline baking.

- **[Tekton Pipelines](https://github.com/tektoncd/pipeline)** [![GitHub_Stars](https://img.shields.io/github/stars/tektoncd/pipeline?style=social&color=white)](https://github.com/tektoncd/pipeline/stargazers)  
  Cloud-native, Kubernetes-style open-source CI/CD framework providing standardized Custom Resource Definitions (`Tasks`, `Pipelines`, `PipelineRuns`) for portable software delivery.

- **[Flux CD](https://github.com/fluxcd/flux2)** [![GitHub_Stars](https://img.shields.io/github/stars/fluxcd/flux2?style=social&color=white)](https://github.com/fluxcd/flux2/stargazers)  
  CNCF graduated, composable GitOps toolkit for Kubernetes automating continuous delivery of manifests, Helm charts, and Kustomize overlays with automated image updates.

- **[Woodpecker CI](https://github.com/woodpecker-ci/woodpecker)** [![GitHub_Stars](https://img.shields.io/github/stars/woodpecker-ci/woodpecker?style=social&color=white)](https://github.com/woodpecker-ci/woodpecker/stargazers)  
  Simple, lightweight, container-native open-source CI/CD engine (community fork of Drone) executing declarative YAML pipelines triggered by GitHub, GitLab, Forgejo, or Gitea.

- **[Concourse CI](https://github.com/concourse/concourse)** [![GitHub_Stars](https://img.shields.io/github/stars/concourse/concourse?style=social&color=white)](https://github.com/concourse/concourse/stargazers)  
  Container-based, declarative continuous thing-doer built around immutable resources, jobs, and tasks with visual pipeline graphs and zero hidden server state.

- **[GoCD](https://github.com/gocd/gocd)** [![GitHub_Stars](https://img.shields.io/github/stars/gocd/gocd?style=social&color=white)](https://github.com/gocd/gocd/stargazers)  
  Open-source continuous delivery server specialized in modeling complex deployment pipelines, value stream maps (VSM), fan-in/fan-out dependencies, and artifact promotion.

- **[Actions Runner Controller (ARC)](https://github.com/actions/actions-runner-controller)** [![GitHub_Stars](https://img.shields.io/github/stars/actions/actions-runner-controller?style=social&color=white)](https://github.com/actions/actions-runner-controller/stargazers)  
  Open-source Kubernetes operator that orchestrates and auto-scales ephemeral, self-hosted GitHub Actions runners based on webhook demand.

- **[Buildbot](https://github.com/buildbot/buildbot)** [![GitHub_Stars](https://img.shields.io/github/stars/buildbot/buildbot?style=social&color=white)](https://github.com/buildbot/buildbot/stargazers)  
  Flexible, Python-based open-source continuous integration framework enabling teams to programmatically define complex multi-platform build and test topologies.

- **[werf](https://github.com/werf/werf)** [![GitHub_Stars](https://img.shields.io/github/stars/werf/werf?style=social&color=white)](https://github.com/werf/werf/stargazers)  
  Open-source GitOps CLI tool uniting Git, Docker/Buildah image building, and Helm deployment into deterministic, converged CI/CD pipelines.

- **[Keptn](https://github.com/keptn/keptn)** [![GitHub_Stars](https://img.shields.io/github/stars/keptn/keptn?style=social&color=white)](https://github.com/keptn/keptn/stargazers)  
  CNCF open-source cloud-native application lifecycle orchestration toolkit adding SLO-based quality gates, pre/post-deployment checks, and OpenTelemetry observability to CI/CD.

- **[Agola](https://github.com/agola-io/agola)** [![GitHub_Stars](https://img.shields.io/github/stars/agola-io/agola?style=social&color=white)](https://github.com/agola-io/agola/stargazers)  
  Modern, cloud-native open-source CI/CD platform featuring declarative Jsonnet/Starlark/YAML workflows, user-direct local runs, and high-availability scaling.

- **[Vela](https://github.com/go-vela/server)** [![GitHub_Stars](https://img.shields.io/github/stars/go-vela/server?style=social&color=white)](https://github.com/go-vela/server/stargazers)  
  Linux-foundation-friendly open-source Pipeline Automation (CI/CD) framework built on Go and containers, designed for cloud-native microservice delivery.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Devops-CI-CD-Platform&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Devops-CI-CD-Platform&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome DevOps & CI/CD Platforms**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your DevOps, SRE, and engineering teams

If you'd like to support ongoing maintenance and research, consider buying me a coffee on GitHub Sponsors:

[![Sponsor ishandutta2007](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ff69b4?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007)
