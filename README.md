# Awesome-Devops-CI-CD-Platform

## Top DevOps & CI/CD Platform Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Continuous Integration, Continuous Delivery, GitOps Engines, Pipeline-as-Code Runners & Build Automation*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **DevOps & CI/CD Platforms**. These tools automate software builds, unit/integration testing, security scanning, container image packaging, multi-environment progressive rollouts, and declarative GitOps deployments across cloud-native, Kubernetes, and hybrid infrastructures.



**Examples** include Oracle Developer Cloud Service, GitHub Actions, GitLab CI/CD, CircleCI, Harness, Buildkite, Azure DevOps, Bitbucket Pipelines, Travis CI, and TeamCity (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, Kubernetes-native CI/CD engines, GitOps continuous delivery controllers, programmable pipeline runners, and lightweight self-hosted CI servers — ideal for DevOps engineers, SREs, platform teams, and software developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[Jenkins](https://github.com)**  

  Flagship, battle-tested open-source automation server supporting declarative/scripted Pipelines-as-Code (`Jenkinsfile`), distributed build agents, and over 1,800 community plugins.



- **[Argo CD](https://github.com)**  

  CNCF graduated declarative GitOps continuous delivery tool for Kubernetes that continuously monitors Git repositories and synchronizes desired application state to target clusters.



- **[Argo Workflows](https://github.com)**  

  CNCF container-native workflow engine for orchestrating parallel CI pipelines, DAG jobs, and ML/data build steps natively on Kubernetes.



- **[Flux CD](https://github.com)**  

  CNCF graduated, composable GitOps toolkit for Kubernetes automating continuous delivery of manifests, Helm charts, and Kustomize overlays with automated image updates.



- **[Tekton Pipelines](https://github.com)**  

  Cloud-native, Kubernetes-style open-source CI/CD framework providing standardized Custom Resource Definitions (`Tasks`, `Pipelines`, `PipelineRuns`) for portable software delivery.



- **[Woodpecker CI](https://github.com)**  

  Simple, lightweight, container-native open-source CI/CD engine (community fork of Drone) executing declarative YAML pipelines triggered by GitHub, GitLab, Forgejo, or Gitea.



- **[Concourse CI](https://github.com)**  

  Container-based, declarative continuous thing-doer built around immutable resources, jobs, and tasks with visual pipeline graphs and zero hidden server state.



- **[Dagger](https://github.com)**  

  Programmable open-source CI/CD engine allowing developers to write portable, containerized build, test, and deployment pipelines in Go, Python, or TypeScript that run identically locally and in CI.



- **[Earthly](https://github.com)**  

  Open-source, repeatable build automation tool combining the best of Dockerfiles and Makefiles to execute containerized, cache-accelerated CI builds anywhere.



- **[act (`nektos/act`)](https://github.com)**  

  Popular open-source CLI tool that runs GitHub Actions workflows locally using Docker containers for rapid pipeline debugging without pushing commits.



- **[Actions Runner Controller (ARC)](https://github.com)**  

  Open-source Kubernetes operator that orchestrates and auto-scales ephemeral, self-hosted GitHub Actions runners based on webhook demand.



- **[Forgejo Actions & Runner](https://codeberg.org)**  

  Open-source, self-hosted CI/CD execution engine integrated into Forgejo and Gitea, offering YAML workflow syntax compatible with GitHub Actions.



- **[GoCD](https://github.com)**  

  Open-source continuous delivery server specialized in modeling complex deployment pipelines, value stream maps (VSM), fan-in/fan-out dependencies, and artifact promotion.



- **[Spinnaker](https://github.com)**  

  Multi-cloud open-source continuous delivery platform originally created at Netflix supporting automated canary analysis (Kayenta), blue/green rollouts, and pipeline baking.



- **[Zuul CI](https://opendev.org)**  

  Enterprise open-source project gating system built for high-velocity repositories featuring speculative merging and cross-repository dependency testing before code lands.



- **[Buildbot](https://github.com)**  

  Flexible, Python-based open-source continuous integration framework enabling teams to programmatically define complex multi-platform build and test topologies.



- **[Agola](https://github.com)**  

  Modern, cloud-native open-source CI/CD platform featuring declarative Jsonnet/Starlark/YAML workflows, user-direct local runs, and high-availability scaling.



- **[Vela](https://github.com)**  

  Linux-foundation-friendly open-source Pipeline Automation (CI/CD) framework built on Go and containers, designed for cloud-native microservice delivery.



- **[Keptn](https://github.com)**  

  CNCF open-source cloud-native application lifecycle orchestration toolkit adding SLO-based quality gates, pre/post-deployment checks, and OpenTelemetry observability to CI/CD.



- **[werf](https://github.com)**  

  Open-source GitOps CLI tool uniting Git, Docker/Buildah image building, and Helm deployment into deterministic, converged CI/CD pipelines.



### Additional Strong Open-Source Options



- **[OneDev](https://github.com)** — All-in-one self-hosted Git server with a visual CI/CD pipeline editor, build matrix support, and built-in package registries.

- **[Laminar](https://github.com)** — Fast, lightweight, zero-bloat open-source CI service for Linux designed around simple shell scripts and minimal resource usage.

- **[Kaniko / Buildah](https://github.com)** — Open-source daemonless container image builders used inside unprivileged Kubernetes CI/CD pods without mounting Docker sockets.

- **[Semantic Release](https://github.com)** — Fully automated open-source version management and package publishing tool driven by Conventional Commits in CI pipelines.

- **[Renovate](https://github.com)** — Open-source automated dependency update bot that creates pull requests and triggers CI verification across dozens of package managers.
