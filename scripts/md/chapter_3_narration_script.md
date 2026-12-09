# Chapter 3: Getting Kubernetes — Presentation Script

**Deck File:** `ch3-getting-kubernetes.html`  
**Total Slides:** 9  
**Estimated Duration:** ~9 Minutes  
**Controls:** Press `Space` or `→` at each **`[STEP]`** cue to reveal the next box. Press `F` for Fullscreen and `H` to hide the control pill.

---

## Slide 1: Kubernetes Cluster Architecture
* **Visual State:** Slide header (*"Kubernetes Cluster Architecture: Control Plane vs. Worker Nodes"*).

> "Welcome to Getting Kubernetes. Previously, we ran a single Pod locally. Now let's ask the big production question: how should you actually get and run Kubernetes? Before deciding between buying a managed service or building it yourself, let's look at how a cluster works."

* **`[STEP 1]`** *(Top architecture flow strip: Users → Control Plane → Worker Nodes)*
> "Users interact via the API, CLI, or UI with the cluster's brain—the Control Plane—which coordinates Worker Nodes that run your workloads."

* **`[STEP 2]`** *(Control Plane outer box)*
> "Inside the Control Plane, five core components coordinate the cluster:"

* **`[STEP 3]`** *(`kube-apiserver`)*
> "`kube-apiserver` serves as the frontend server handling every cluster API request."

* **`[STEP 4]`** *(`etcd`)*
> "`etcd` is the key-value database storing all nodes and cluster resources."

* **`[STEP 5]`** *(`kube-scheduler`)*
> "`kube-scheduler` decides which worker node runs each newly created Pod."

* **`[STEP 6]`** *(`kube-controller-manager`)*
> "`kube-controller-manager` runs resource controllers such as Deployments."

* **`[STEP 7]`** *(`cloud-controller-manager`)*
> "And `cloud-controller-manager` interacts with the cloud provider to manage load balancers and disk volumes."

* **`[STEP 8]`** *(Worker Nodes outer box)*
> "On each Worker Node, three components execute your applications:"

* **`[STEP 9]`** *(`kubelet`)*
> "`kubelet` drives the container runtime to start scheduled Pods and continuously monitors their status."

* **`[STEP 10]`** *(`kube-proxy`)*
> "`kube-proxy` handles the networking magic routing traffic between Pods across nodes and out to the internet."

* **`[STEP 11]`** *(Container Runtime)*
> "And the Container Runtime—such as `containerd`, `CRI-O`, or Docker—actually starts, stops, and connects containers."

---

## Slide 2: High Availability & Failure Resilience
* **Visual State:** Slide header (*"High Availability & Failure Resilience"*).

* **`[STEP 12]`** *(Control Plane HA & Quorum outer box)*
> "A production cluster must be highly available so a single node failure never breaks your operations."

* **`[STEP 13]`** *(Multiple Control Plane Nodes)*
> "Running multiple control plane nodes protects against individual node reboots, crashes, and network partitions."

* **`[STEP 14]`** *(`etcd` Replication & Quorum >50%)*
> "Because `etcd` replicates across nodes and requires a quorum of over half its replicas, the workable production minimum is three control plane nodes."

* **`[STEP 15]`** *(If the Control Plane Goes Down)*
> "Remember: if all control plane nodes go down, existing Pods keep running for a while, but you cannot deploy new containers or run Deployment controllers."

* **`[STEP 16]`** *(Worker Failure & Multi-Zone outer box)*
> "On the worker side, resilience comes from redundancy and distribution."

* **`[STEP 17]`** *(Automatic Pod Rescheduling)*
> "Losing a single worker node shouldn't hurt applications configured with more than one replica—Kubernetes automatically detects the failure and reschedules those Pods onto healthy nodes."

* **`[STEP 18]`** *(Multi-Zone Node Distribution 2–3 AZs)*
> "To survive an entire datacenter outage, distribute worker nodes across two or three cloud Availability Zones."

* **`[STEP 19]`** *("Trust, But Verify" Resilience Testing)*
> "Finally, follow 'trust, but verify': test resilience during scheduled maintenance windows by rebooting nodes or using automated tools like Netflix's Chaos Monkey."

---

## Slide 3: The Hidden Costs of Self-Hosting Kubernetes
* **Visual State:** Slide header (*"The Hidden Costs of Self-Hosting Kubernetes"*).

* **`[STEP 20]`** *(Production Readiness Checklist outer box)*
> "Setting up a basic Kubernetes cluster is easy—making it production-ready is a huge leap."

* **`[STEP 21]`** *(HA Setup, TLS Encryption & RBAC)*
> "You must engineer HA for both control plane and workers, enforce TLS encryption and trusted certificates, lock down RBAC permissions, and authenticate access to `etcd` and the cluster API."

* **`[STEP 22]`** *(CNCF Conformance & OS Patching)*
> "You need CNCF conformance checks, config-managed nodes rather than ad-hoc scripts, and regular OS and kernel security patches."

* **`[STEP 23]`** *(Backups, 24/7 Alerting & Upgrades)*
> "Plus, you need tested backups and restores for `etcd` and persistent storage, 24/7 monitoring and paging alerts, and continuous Kubernetes upgrades."

* **`[STEP 24]`** *(Engineering & Operations Overhead outer box)*
> "What about installation tooling?"

* **`[STEP 25]`** *(Point-and-Click Installers Fall Short)*
> "Most 'zero-effort' point-and-click installers only solve the easy initial setup problems while ignoring hard Day-2 operations."

* **`[STEP 26]`** *(Kubernetes the Hard Way)*
> "Kelsey Hightower's *Kubernetes the Hard Way* is a great learning exercise precisely because it reveals how many complex moving parts run under the hood."

* **`[STEP 27]`** *(Startups vs. Large Enterprises)*
> "While a large enterprise can fund a dedicated cluster operations team, for startups and mid-sized teams that administration overhead is prohibitive."

---

## Slide 4: "Run Less Software" & Vendor Lock-In Reality
* **Visual State:** Slide header (*"'Run Less Software' & Vendor Lock-In Reality"*).

* **`[STEP 28]`** *(Run Less Software outer box)*
> "That brings us to Rich Archbold's 'Run Less Software' philosophy."

* **`[STEP 29]`** *(1. Choose Standard "Boring" Technology)*
> "First, choose standard, 'boring,' proven technology—Kubernetes itself is the safe, well-supported bet."

* **`[STEP 30]`** *(2. Outsource Undifferentiated Heavy Lifting)*
> "Second, outsource undifferentiated heavy lifting: installing, patching, securing, and upgrading clusters costs money instead of making money."

* **`[STEP 31]`** *(3. Create Enduring Competitive Advantage)*
> "Third, use those freed-up engineers to create enduring competitive advantage for your business."

* **`[STEP 32]`** *(The Truth About Vendor Lock-In outer box)*
> "Wait—doesn't a managed service cause vendor lock-in?"

* **`[STEP 33]`** *(Standard K8s APIs Stay Portable)*
> "Actually, it's the opposite. Because Kubernetes is a standard certified platform, apps built for GKE run on any other certified provider with only minor tweaks."

* **`[STEP 34]`** *(Self-Hosting Creates More Lock-In)*
> "Self-hosting creates *more* lock-in because provisioning cloud VMs, VPCs, and storage ties your automation directly to one cloud provider's API."

* **`[STEP 35]`** *(Target Kubernetes, Not Raw Infrastructure)*
> "As long as you design your automation around standard Kubernetes manifests rather than raw infrastructure APIs, you remain portable across clouds and bare metal."

---

## Slide 5: Managed Kubernetes Services
* **Visual State:** Slide header (*"Managed Kubernetes Services: GKE, EKS, AKS & More"*).

* **`[STEP 36]`** *(Google GKE card — Originators of K8s)*
> "Let's compare the major managed services. First, Google Kubernetes Engine (GKE), built by the originators of Kubernetes, integrates tightly with GCP via the console, `gcloud`, or Terraform, offering multizone HA, auto-patching, and Cluster Autoscaling."

* **`[STEP 37]`** *(GKE Autopilot inner box)*
> "Its Autopilot tier goes even further—abstracting away worker node VMs so you only pay for the CPU and memory your Pods request."

* **`[STEP 38]`** *(Amazon EKS card — Deep AWS Integration)*
> "Amazon EKS is the most popular public cloud option for teams already on AWS, connecting managed control planes to EC2 workers via `eksctl` or Terraform,"

* **`[STEP 39]`** *(Configurable Add-Ons inner box)*
> "Though CloudWatch logging and cluster autoscaling require extra configuration."

* **`[STEP 40]`** *(Azure AKS card — Latest K8s Versions First)*
> "Microsoft's Azure AKS often rolls out newer Kubernetes versions before competitors,"

* **`[STEP 41]`** *(Free Control Plane inner box)*
> "Charges nothing for the control plane, bills only for worker nodes, and supports cluster autoscaling."

* **`[STEP 42]`** *(IBM & DO card — IBM Cloud K8s Service)*
> "Finally, IBM Cloud Kubernetes Service offers straightforward vanilla clusters,"

* **`[STEP 43]`** *(DigitalOcean K8s inner box)*
> "And DigitalOcean Kubernetes pairs great developer documentation with a free managed control plane."

---

## Slide 6: Self-Hosting Kubernetes Installer Tools
* **Visual State:** Slide header (*"Self-Hosting Kubernetes Installer Tools"*).

* **`[STEP 44]`** *(Core & Cloud Installers outer box)*
> "If you truly have special requirements that prevent using a managed service, don't build from scratch—use mature open-source installers."

* **`[STEP 45]`** *(`kubeadm`)*
> "`kubeadm` is the official Kubernetes tool for bootstrapping best-practice clusters on existing bare-metal or cloud VMs, and many other tools rely on it internally."

* **`[STEP 46]`** *(`kops`)*
> "`kops` is a mature declarative CLI for provisioning, scaling, resizing, and upgrading HA clusters—widely used on AWS and expanding to GCP, Azure, and DigitalOcean."

* **`[STEP 47]`** *(Automation & Config-Managed outer box)*
> "On the configuration-management and playbook side:"

* **`[STEP 48]`** *(`Kubespray`)*
> "`Kubespray` (formerly Kargo) uses Ansible Playbooks to deploy production HA clusters, especially on-premise and on bare metal."

* **`[STEP 49]`** *(`RKE` — Rancher Kubernetes Engine)*
> "Rancher Kubernetes Engine (`RKE`) offers a fast HA control plane installer if Docker is already installed on your nodes,"

* **`[STEP 50]`** *(Puppet Kubernetes Module)*
> "And the official Puppet Kubernetes Module configures HA control planes and `etcd` via configuration management."

---

## Slide 7: On-Prem Bare-Metal & Multicloud Control Planes
* **Visual State:** Slide header (*"On-Prem Bare-Metal & Multicloud Control Planes"*).

* **`[STEP 51]`** *(Bare-Metal & On-Premise K8s outer box)*
> "Remember that being cloud native doesn't require public cloud."

* **`[STEP 52]`** *(Cloud Native ≠ Public Cloud)*
> "Everything we've discussed applies equally to colocated servers and on-premise datacenters without outsourcing to AWS or Azure."

* **`[STEP 53]`** *(Private VM Clouds & Raspberry Pi Clusters)*
> "You can run private VM clouds on-prem—or even learn on a budget Raspberry Pi cluster."

* **`[STEP 54]`** *(Multicloud & Hybrid Platforms outer box)*
> "For large organizations spanning public clouds and on-prem infrastructure, multicloud platforms unify operations."

* **`[STEP 55]`** *(VMware Tanzu Mission Control)*
> "VMware Tanzu Mission Control centrally manages, builds, deploys, and monitors clusters wherever they run."

* **`[STEP 56]`** *(Red Hat OpenShift Full PaaS)*
> "Red Hat OpenShift provides a full Platform-as-a-Service with CI/CD, builds, testing, and orchestration across bare-metal, VMs, and clouds."

* **`[STEP 57]`** *(Google Anthos)*
> "Google Anthos similarly manages workloads across GKE, AWS, and on-prem while connecting to Google Cloud's registry and networking. Still, small and mid-sized teams shouldn't take on multicloud complexity prematurely."

---

## Slide 8: Clusterless Container Services (Serverless Containers)
* **Visual State:** Slide header (*"Clusterless Container Services (Serverless Containers)"*).

> "Want even less overhead than managed Kubernetes? Look at clusterless container services—there is still a cluster under the hood, but you never manage nodes or run `kubectl`."

* **`[STEP 58]`** *(AWS Fargate outer card)*
> "First, AWS Fargate is like EC2 for containers."

* **`[STEP 59]`** *(Fargate — How It Works)*
> "You define a task with your container image, CPU, and memory and launch it—without provisioning EC2 nodes."

* **`[STEP 60]`** *(Fargate — Billing & Scaling Model)*
> "Pricing is per second based strictly on consumed CPU and memory,"

* **`[STEP 61]`** *(Fargate — Best Use Cases & Fit)*
> "Making it ideal for self-contained compute, batch data crunching, and short-lived build containers."

* **`[STEP 62]`** *(Azure Container Instances outer card)*
> "Second, Azure Container Instances (ACI) offers server-free container execution."

* **`[STEP 63]`** *(ACI — How It Works)*
> "You launch containers on demand without maintaining idle nodes or `kubectl` access."

* **`[STEP 64]`** *(ACI — Billing & Scaling Model)*
> "Better yet, AKS clusters can burst temporary extra Pods into ACI to handle traffic spikes,"

* **`[STEP 65]`** *(ACI — Best Use Cases & Integrations)*
> "And ACI integrates with Azure Event Grid, Azure Functions, and Power Automate for ad-hoc batch and event-driven workflows."

* **`[STEP 66]`** *(Google Cloud Run outer card)*
> "Third, Google Cloud Run brings serverless containers to GCP."

* **`[STEP 67]`** *(Cloud Run — How It Works)*
> "It hides all server infrastructure as a Container-as-a-Service offering: just publish a container image."

* **`[STEP 68]`** *(Cloud Run — Billing & Scaling Model)*
> "Launched containers scale automatically with a 5-minute default timeout, extendable up to 60 minutes,"

* **`[STEP 69]`** *(Cloud Run — Best Use Cases & Integrations)*
> "And trigger directly from incoming HTTP web requests or Google Cloud Pub/Sub messages."

---

## Slide 9: Thank You & Closing
* **`[STEP 70]`** *(Thank You! main card)*
> "Thank you for exploring Kubernetes cluster architecture, high availability, and the options for running clusters in production."

* **`[STEP 71]`** *(Q&A — Questions & Discussion box)*
> "The floor is open for questions about managed services, self-hosting installers, or clusterless platforms."

* **`[STEP 72]`** *(UP NEXT — Working with Kubernetes Objects teaser box)*
> "Up next, we will dive into working with Kubernetes objects, including Pods, Deployments, and Services."