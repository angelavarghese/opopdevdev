# Chapter 1: Introduction to DevOps & Cloud Native — Presentation Script

**Deck File:** `ch_1_cloud_native_visual_deck.html`  
**Total Slides:** 13  
**Estimated Duration:** ~14 Minutes  
**Controls:** Press `Space` or `→` at each **`[STEP n]`** cue to reveal the next element. Press `F` for Fullscreen, `H` to hide the control bar, and `S` to open this script inside the deck.  
**Note:** Narration is written in original wording; facts are checked against the sources listed at the end.

---

## Slide 1: Introduction to DevOps
* **Visual State:** Title *"Introduction to DevOps"* with the Chapter 1 • Unit I badge.

> "Welcome to Unit One of Development and Operations. Before we touch any tool, let us agree on what the word DevOps actually means."

* **`[STEP 1]`** *(In One Sentence card)*
> "Put simply, DevOps is a way of working where the people who build software and the people who run it share one goal. They lean on automation and quick feedback so that changes can go out often, and go out safely."

* **`[STEP 2]`** *(Three Ingredients panel + People & Culture)*
> "It rests on three ingredients. The first is people and culture: shared goals instead of finger-pointing, and learning from failures without blame."

* **`[STEP 3]`** *(Practices)*
> "The second is a set of practices: continuous integration and delivery, describing infrastructure as code, and monitoring what runs in production."

* **`[STEP 4]`** *(Tools & Automation)*
> "The third is tooling: version control, build pipelines, containers and orchestrators like Kubernetes. Tools matter, but on their own they are not DevOps."

* **`[STEP 5]`** *(Infinity loop)*
> "The usual picture is an infinity loop. There is no finish line — every release feeds information back into the next piece of work."

* **`[STEP 6]`** *(Plan, Code, Build, Test)*
> "On the development side of the loop we plan a change, write the code, build it, and test it automatically."

* **`[STEP 7]`** *(Release, Deploy, Operate, Monitor)*
> "On the operations side we release it, deploy it, operate it, and monitor it. What we learn from monitoring becomes the next plan."

* **`[STEP 8]`** *(Origin badge)*
> "The term itself spread after the first DevOpsDays conference, organised by Patrick Debois in Ghent, Belgium, in 2009. Today it is mainstream practice in most software teams."

---

## Slide 2: Three Forces Behind Cloud Native
* **Visual State:** Title *"Three Forces Behind Cloud Native"* with the Chapter Roadmap badge.

> "DevOps did not grow alone. Three forces arrived at roughly the same time and reinforced each other."

* **`[STEP 1]`** *(Roadmap panel + rotating rings)*
> "Here is the roadmap for this chapter."

* **`[STEP 2]`** *(01 On-Demand Cloud Computing + Cloud circle)*
> "First, the cloud: computing power you rent through an API instead of buying and racking yourself."

* **`[STEP 3]`** *(02 DevOps Culture & Automation + DevOps circle)*
> "Second, DevOps: the culture and automation we just introduced."

* **`[STEP 4]`** *(03 Containers & Orchestration + Containers circle)*
> "Third, containers: a light, portable way to package an application with everything it needs."

* **`[STEP 5]`** *(Cloud Native core)*
> "Where all three overlap we get cloud native computing — and Kubernetes is the platform that sits at its centre."

---

## Slide 3: From Time-Sharing Mainframes to the On-Demand Cloud
* **Visual State:** Header *"From Time-Sharing Mainframes to the On-Demand Cloud"*.

> "The idea of renting computing is older than most people think."

* **`[STEP 1]`** *(Time-Shared Mainframes panel)*
> "In the 1960s and 70s, computers were huge and expensive, so organisations owned one big machine and shared it."

* **`[STEP 2]`** *(Many Users, One Machine + Utility Computing arcs)*
> "Many users took turns on that one machine and were charged for the processor time they consumed. That is the seed of utility computing: pay for what you use, like electricity."

* **`[STEP 3]`** *(Elastic Cloud Platforms panel)*
> "Modern public clouds such as AWS, Google Cloud and Azure apply the same idea at internet scale."

* **`[STEP 4]`** *(Capital Cost → Operating Cost)*
> "Financially, the big shift is from capital spending — buying servers up front — to operating spending, where you pay monthly for what you actually used."

* **`[STEP 5]`** *(Minutes, Not Months)*
> "Operationally, a new server is a self-service API call that takes minutes, not a purchase order that takes months."

* **`[STEP 6]`** *(Managed Services)*
> "And providers now run whole building blocks for you — databases, queues, monitoring — so your team can focus on its own product."

---

## Slide 4: What Counts as "Cloud"? Characteristics & Models
* **Visual State:** Header *"What Counts as 'Cloud'? Characteristics & Models"* with the NIST SP 800-145 badge.

> "The word cloud gets used loosely, so let us use a precise definition. The US National Institute of Standards and Technology, NIST, published one that is still the standard reference."

* **`[STEP 1]`** *(5 Essential Characteristics column)*
> "NIST lists five essential characteristics: on-demand self-service, broad network access, resource pooling across many customers, rapid elasticity to grow and shrink, and measured service so usage is metered. If one is missing, it is not really cloud."

* **`[STEP 2]`** *(Service-model grid with layer labels and legend)*
> "Next, three service models. The question each one answers is: which layers do you manage, and which does the provider manage?"

* **`[STEP 3]`** *(IaaS column)*
> "With Infrastructure as a Service, the provider gives you virtual machines, storage and networks. You still manage the operating system, the runtime and your application."

* **`[STEP 4]`** *(PaaS column)*
> "With Platform as a Service, the provider also runs the operating system and runtime. You bring only your application and its data."

* **`[STEP 5]`** *(SaaS column)*
> "With Software as a Service, you simply use a finished application, such as web mail. The provider manages everything."

* **`[STEP 6]`** *(4 Deployment Models column)*
> "Finally, four deployment models describe who the cloud is for: public, open to anyone; private, for one organisation; community, shared by groups with common needs; and hybrid, which joins two or more of these."

---

## Slide 5: Tearing Down the Wall Between Dev and Ops
* **Visual State:** Header *"Tearing Down the Wall Between Dev and Ops"*.

> "Now let us see why DevOps was needed in the first place."

* **`[STEP 1]`** *(Old way: Dev, wall, Ops)*
> "Traditionally, developers were rewarded for shipping change, while operations was rewarded for keeping things stable. Code was thrown over a wall, and each side blamed the other when it broke."

* **`[STEP 2]`** *(Shared loop: Ship ↔ Learn)*
> "DevOps replaces the wall with one loop: ship small changes, learn from how they behave in production, and repeat."

* **`[STEP 3]`** *(Culture)*
> "A common way to summarise the movement is CAMS, an acronym popularised by Damon Edwards and John Willis around 2010. C is for culture — shared ownership."

* **`[STEP 4]`** *(Automation)*
> "A is for automation — let machines do repeatable work such as builds, tests and deployments."

* **`[STEP 5]`** *(Measurement)*
> "M is for measurement — decide using data rather than opinion."

* **`[STEP 6]`** *(Sharing)*
> "And S is for sharing — knowledge, tools and lessons spread across teams."

* **`[STEP 7]`** *(Infrastructure as Code panel)*
> "A key practice is infrastructure as code. Servers and networks are described in text files that are reviewed in Git, so the same code produces the same environment every time."

* **`[STEP 8]`** *(Myth: No More Ops)*
> "One misunderstanding is that DevOps means no more operations. In reality, operations work moves earlier, into the pipeline, as automated tests, security scans and policy checks."

---

## Slide 6: Delivery Pipelines and How to Measure Them
* **Visual State:** Header *"Delivery Pipelines and How to Measure Them"*.

> "Automation in DevOps usually takes the shape of a delivery pipeline."

* **`[STEP 1]`** *(Pipeline frame)*
> "A pipeline is a series of automated stages that every change passes through."

* **`[STEP 2]`** *(Commit, Build, Test — Continuous Integration)*
> "Continuous integration covers the first part: developers merge small changes often, and each change is automatically built and tested, including security scans."

* **`[STEP 3]`** *(Package, Deploy, Observe — Continuous Delivery/Deployment)*
> "Continuous delivery continues from there: the change is packaged — today usually as a container image — and kept in a state where it can be released at any time. With continuous deployment, it goes all the way to production automatically, and then we observe it."

* **`[STEP 4]`** *(Feedback arrow)*
> "What we observe in production flows back and shapes the next commit."

* **`[STEP 5]`** *(DORA metrics frame)*
> "How do we know if a team is delivering well? Google's DORA research programme publishes a small set of software-delivery metrics that balance speed against stability."

* **`[STEP 6]`** *(Throughput metrics)*
> "Three measure throughput: change lead time, from commit to running in production; deployment frequency; and failed deployment recovery time, which is how quickly you recover from a bad release."

* **`[STEP 7]`** *(Instability metrics)*
> "Two measure instability: change fail rate, the share of deployments that need a fix or rollback, and deployment rework rate, the share of deployments that were unplanned fixes for incidents. Strong teams do well on both sides at once."

---

## Slide 7: Packaging Software: Virtual Machines vs. Containers
* **Visual State:** Header *"Packaging Software: Virtual Machines vs. Containers"*.

> "The third force is containers. To appreciate them, compare them with virtual machines."

* **`[STEP 1]`** *(Virtual Machines panel + Physical Server)*
> "Virtual machines start from a physical server."

* **`[STEP 2]`** *(Hypervisor)*
> "A hypervisor sits on top and presents virtual hardware to each VM."

* **`[STEP 3]`** *(Guest OS + App A)*
> "Each VM boots a complete guest operating system with its own kernel before your application runs."

* **`[STEP 4]`** *(Guest OS + App B)*
> "A second application means a second full operating system, which is why VM images are often gigabytes in size and take time to start."

* **`[STEP 5]`** *(VS + Containers panel + shared kernel)*
> "Containers take a different approach. All containers on a host share the host's Linux kernel. Isolation comes from kernel features called namespaces, which limit what a process can see, and control groups, which limit what it can use."

* **`[STEP 6]`** *(Container runtime + shared layers)*
> "A container runtime starts and stops them. Images are built in layers, so a common base layer is stored once and reused by many images."

* **`[STEP 7]`** *(Container 1)*
> "Each container holds just the application and its libraries."

* **`[STEP 8]`** *(Container 2)*
> "That makes it portable: the same image runs on a laptop, a test server or the cloud."

* **`[STEP 9]`** *(Container 3)*
> "Images are often just megabytes, start in seconds, and each container can be scaled on its own."

---

## Slide 8: Milestones on the Road to Containers and Kubernetes
* **Visual State:** Header *"Milestones on the Road to Containers and Kubernetes"* with the 1979 → 2022 badge.

> "Containers feel new, but they are built on decades of operating-system work."

* **`[STEP 1]`** *(Timeline axis, 1979 chroot, 2000 FreeBSD Jails)*
> "In 1979, Unix gained chroot, which gives a process its own view of the root folder. In 2000, FreeBSD jails went further and created isolated mini-systems on a single host."

* **`[STEP 2]`** *(2008 cgroups + LXC)*
> "Around 2008, the Linux kernel had control groups and namespaces, and the LXC project combined them into Linux containers."

* **`[STEP 3]`** *(2013 Docker)*
> "In 2013, Docker made containers easy for everyday developers, with a simple image format and tools to build and share images."

* **`[STEP 4]`** *(2014 Kubernetes)*
> "In 2014, Google open-sourced Kubernetes, drawing on its experience running containers internally at very large scale."

* **`[STEP 5]`** *(2015 K8s 1.0, CNCF, OCI)*
> "2015 was a big year: Kubernetes reached version 1.0, the Cloud Native Computing Foundation, CNCF, was formed to look after it, and the Open Container Initiative began standardising image and runtime formats."

* **`[STEP 6]`** *(2018 CNCF graduation)*
> "In 2018, Kubernetes became the first project to graduate from the CNCF, a signal that it was mature and widely adopted."

* **`[STEP 7]`** *(2022 Kubernetes 1.24)*
> "And in 2022, Kubernetes 1.24 removed its built-in Docker shim. Clusters now use runtimes that implement the Container Runtime Interface, such as containerd or CRI-O. Images built with Docker still run, because they follow the OCI standard."

---

## Slide 9: Orchestrating Containers at Scale with Kubernetes
* **Visual State:** Header *"Orchestrating Containers at Scale with Kubernetes"*.

> "Running one container is easy. Running hundreds across many machines needs an orchestrator. Kubernetes — Greek for helmsman — is the most widely used one."

* **`[STEP 1]`** *(Cluster Control Plane)*
> "At the top is the control plane. You tell it the state you want — for example, three copies of this app — and it works continuously to keep reality matching that wish."

* **`[STEP 2]`** *(Worker Node 1)*
> "The actual containers run on worker nodes."

* **`[STEP 3]`** *(Worker Node 2)*
> "A cluster can have a handful of nodes or thousands."

* **`[STEP 4]`** *(Worker Node 3)*
> "The control plane decides which node should run each workload."

* **`[STEP 5]`** *(Workloads: rollout, autoscale, restart, reschedule)*
> "Look at what it handles for us: rolling out version two of the web app without downtime, adding an extra API replica when load rises, restarting a crashed worker, and moving the cache to another node if one fails."

* **`[STEP 6]`** *(Scheduling • Self-Healing • Rollouts • Autoscaling)*
> "In short: scheduling, self-healing, rollouts and autoscaling, all automatic."

* **`[STEP 7]`** *(Same API everywhere)*
> "And because the Kubernetes API is the same on AWS, Google Cloud, Azure or your own data centre, your deployment files are portable between them."

---

## Slide 10: Where Kubernetes Fits — and Where Simpler Options Win
* **Visual State:** Header *"Where Kubernetes Fits — and Where Simpler Options Win"*.

> "Kubernetes is powerful, but it is not always the right answer."

* **`[STEP 1]`** *(Stateful Databases panel)*
> "Databases are a good example. A primary accepts writes, replicas must stay in sync, and backups must actually restore. You can run that on Kubernetes, but it takes real expertise. Many teams prefer a managed database service, or let a provider run Kubernetes itself, for instance with GKE Autopilot."

* **`[STEP 2]`** *(Serverless / FaaS panel)*
> "At the other end of the scale is serverless, also called Functions as a Service, offered by AWS Lambda, Google Cloud Run functions and Azure Functions."

* **`[STEP 3]`** *(HTTP Request trigger)*
> "A function runs only when something calls it, such as an HTTP request. AWS Lambda, for example, allows a single run of up to fifteen minutes."

* **`[STEP 4]`** *(File Uploaded trigger)*
> "It can react to an event, like a file upload that needs a thumbnail, and you are billed only for the milliseconds it runs."

* **`[STEP 5]`** *(Queue Message trigger)*
> "Or it can process background messages from a queue, with no idle servers to pay for."

* **`[STEP 6]`** *(Knative & OpenFaaS)*
> "And if you want that serverless style on your own cluster, projects like Knative and OpenFaaS provide it on top of Kubernetes."

---

## Slide 11: Traits of a Cloud Native System
* **Visual State:** Header *"Traits of a Cloud Native System"* with the CNCF badge.

> "So what exactly is cloud native? The CNCF publishes an official definition, and it describes a set of qualities rather than a list of products."

* **`[STEP 1]`** *(Framing banner)*
> "First, cloud native is about how software is built and run. It applies in public, private or hybrid clouds."

* **`[STEP 2]`** *(1. Loosely Coupled)*
> "Systems are loosely coupled: small services with clear APIs, so one part can change without redeploying everything."

* **`[STEP 3]`** *(2. Resilient)*
> "They are resilient: they expect failure and recover using replicas, health checks and self-healing."

* **`[STEP 4]`** *(3. Observable)*
> "They are observable: metrics, logs and traces let us see what is happening inside while they run."

* **`[STEP 5]`** *(4. Manageable)*
> "They are manageable: changes are declarative and automated, so they are repeatable."

* **`[STEP 6]`** *(5. Secure)*
> "They are secure: security is built in from the start — least privilege, signed images — not bolted on later."

* **`[STEP 7]`** *(6. Sustainable)*
> "And they are sustainable: they scale with demand and avoid wasting resources. Containers, microservices, immutable infrastructure and declarative APIs are the techniques that help achieve these traits."

---

## Slide 12: How Operations Roles Are Evolving
* **Visual State:** Header *"How Operations Roles Are Evolving"*.

> "Finally, what does all this mean for people working in operations?"

* **`[STEP 1]`** *(Shared Ownership banner)*
> "The big idea is shared ownership. As Amazon's CTO Werner Vogels put it: you build it, you run it. Teams that write a service also look after it in production."

* **`[STEP 2]`** *(Platform Engineering — Internal Developer Platform)*
> "Operations specialists increasingly form platform engineering teams. They build an internal developer platform: self-service pipelines, clusters and monitoring, with recommended 'golden paths' that make the right way the easy way."

* **`[STEP 3]`** *(Product Team A — SLOs & error budgets)*
> "Product teams use that platform and adopt site reliability engineering practices, which come from Google. One is setting service level objectives and an error budget — the amount of unreliability you can tolerate before you slow down new features."

* **`[STEP 4]`** *(Product Team B — on-call & postmortems)*
> "Another is sharing on-call duty and writing blameless postmortems after incidents, so the system improves instead of people being blamed."

* **`[STEP 5]`** *(Product Team C — automate toil)*
> "A third is automating away toil — repetitive manual work that does not add lasting value. Operations does not disappear; it becomes engineering."

---

## Slide 13: Thank You & Closing

* **`[STEP 1]`** *(Thank You! main card)*
> "Thank you. We covered what DevOps is, how the cloud and containers emerged, how Kubernetes orchestrates them, and what cloud native really means."

* **`[STEP 2]`** *(Q&A — Questions & Discussion box)*
> "The floor is open for questions on DevOps practices, cloud models, containers or Kubernetes."

* **`[STEP 3]`** *(UP NEXT — Hands-On teaser box)*
> "In the next chapter we move to hands-on work: we containerise a real shopping application and run it on Kubernetes."

---

## Sources

- AWS — What is DevOps?: https://aws.amazon.com/devops/what-is-devops/
- Microsoft Learn — What is DevOps?: https://learn.microsoft.com/en-us/devops/what-is-devops
- Atlassian — DevOps history and CALMS/CAMS: https://www.atlassian.com/devops/what-is-devops/history-of-devops
- NIST SP 800-145, The NIST Definition of Cloud Computing: https://csrc.nist.gov/pubs/sp/800/145/final
- DORA — software delivery performance metrics: https://dora.dev/guides/dora-metrics/
- Docker overview (containers, images, layers): https://docs.docker.com/get-started/docker-overview/
- Kubernetes overview: https://kubernetes.io/docs/concepts/overview/
- Kubernetes — "Don't Panic: Kubernetes and Docker" / dockershim removal FAQ: https://kubernetes.io/blog/2022/02/17/dockershim-faq/
- CNCF — Kubernetes graduation announcement (2018): https://www.cncf.io/announcements/2018/03/06/cloud-native-computing-foundation-announces-kubernetes-first-graduate/
- CNCF Cloud Native Definition v1.1: https://github.com/cncf/toc/blob/main/DEFINITION.md
- AWS Lambda quotas (15-minute timeout): https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html
- Knative: https://knative.dev/docs/
- Google SRE book — Service Level Objectives, eliminating toil: https://sre.google/sre-book/table-of-contents/
- Werner Vogels interview, "You build it, you run it" (ACM Queue, 2006): https://queue.acm.org/detail.cfm?id=1142065
- CNCF Platforms White Paper (platform engineering): https://tag-app-delivery.cncf.io/whitepapers/platforms/
