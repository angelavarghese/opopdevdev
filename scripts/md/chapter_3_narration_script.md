# Chapter 3: Getting Kubernetes — Presentation Script

**Deck File:** `ch3-getting-kubernetes.html`  
**Total Slides:** 12  
**Estimated Duration:** ~14 Minutes  
**Controls:** Press `Space` or `→` at each **`[STEP n]`** cue to reveal the next element. Press `F` for Fullscreen, `H` to hide the control bar, and `S` to open this script inside the deck.  
**Note:** Narration is written in original wording; facts are checked against the sources listed at the end.

---

## Slide 1: Inside a Kubernetes Cluster: Control Plane and Nodes
* **Visual State:** Slide header (*"Inside a Kubernetes Cluster: Control Plane and Nodes"*).

> "Welcome to Chapter 3. In the last chapter we ran the shopping app on a one-node practice cluster. Before we decide how to run Kubernetes for real, we need to understand what a cluster is made of."

* **`[STEP 1]`** *(Top flow strip: You → Control Plane → Worker Nodes)*
> "Every interaction follows the same path. You — through kubectl, a CI/CD pipeline or a dashboard — talk to the control plane. The control plane decides what should happen, and the worker nodes actually run your Pods."

* **`[STEP 2]`** *(Control Plane outer box)*
> "The control plane has five main parts."

* **`[STEP 3]`** *(kube-apiserver)*
> "kube-apiserver is the single front door. It validates every request, and it is the only component that reads and writes the cluster database directly."

* **`[STEP 4]`** *(etcd)*
> "etcd is that database: a consistent key-value store that holds both what we asked for and what currently exists."

* **`[STEP 5]`** *(kube-scheduler)*
> "kube-scheduler looks for Pods that have no node yet and chooses a suitable one."

* **`[STEP 6]`** *(kube-controller-manager)*
> "kube-controller-manager runs many small control loops. Each loop compares the desired state with the actual state and makes changes to close the gap."

* **`[STEP 7]`** *(cloud-controller-manager)*
> "cloud-controller-manager is optional. When a cluster runs in a cloud, it talks to that cloud's API to create load balancers, set up routes and notice when virtual machines disappear."

* **`[STEP 8]`** *(Worker Nodes outer box)*
> "Every worker node runs three pieces."

* **`[STEP 9]`** *(kubelet)*
> "kubelet is the node agent. It watches for Pods assigned to its node, starts their containers and reports their health back to the API server."

* **`[STEP 10]`** *(kube-proxy)*
> "kube-proxy programs the node's networking rules, so traffic sent to a Service — like the backend Service from Chapter 2 — reaches one of the matching Pods."

* **`[STEP 11]`** *(Container Runtime)*
> "And the container runtime actually runs the containers, through the Container Runtime Interface. Today that is usually containerd or CRI-O. Since Kubernetes 1.24, Docker Engine can only be used through an extra adapter called cri-dockerd."

---

## Slide 2: Following a Pod from kubectl to a Running Container
* **Visual State:** Slide header (*"Following a Pod from kubectl to a Running Container"*).

* **`[STEP 12]`** *(1 · Record the Wish outer box)*
> "Let's watch those components cooperate. Phase one: recording what we want."

* **`[STEP 13]`** *(① kubectl Sends a Request)*
> "When we typed kubectl run backend in Chapter 2, kubectl turned it into an HTTPS request to the API server."

* **`[STEP 14]`** *(② Checked & Stored)*
> "The API server checks who we are, whether we are allowed to do this, and whether any admission policies object. Then it stores the new Pod in etcd. At this moment the Pod exists only as a record, with no node assigned."

* **`[STEP 15]`** *(2 · Decide Where outer box)*
> "Phase two: deciding where it should run."

* **`[STEP 16]`** *(③ Scheduler Notices an Unplaced Pod)*
> "The scheduler is watching for unplaced Pods. It filters out nodes that lack enough CPU or memory or don't match the Pod's rules, then scores the remaining nodes."

* **`[STEP 17]`** *(④ Binding Written Back)*
> "It records its choice — the node name — on the Pod, again through the API server."

* **`[STEP 18]`** *(3 · Make It Real outer box)*
> "Phase three: making it real."

* **`[STEP 19]`** *(⑤ kubelet Starts Containers)*
> "The kubelet on the chosen node sees a Pod assigned to it. It asks the container runtime to pull the image and start the container, then reports the status — that's how kubectl get pods learns the Pod is Running."

* **`[STEP 20]`** *(⑥ Controllers Keep Watching)*
> "And the work never really ends. Controllers keep comparing reality with the stored specification and act whenever they drift apart. This 'desired state' loop is the heart of how Kubernetes heals itself."

---

## Slide 3: Designing for Failure: Highly Available Clusters
* **Visual State:** Slide header (*"Designing for Failure: Highly Available Clusters"*).

* **`[STEP 21]`** *(Protecting the Control Plane outer box)*
> "Production clusters must assume that machines fail. Let's start with the control plane."

* **`[STEP 22]`** *(Replicate the Control Plane)*
> "We run several control plane machines, with the API servers behind a load balancer, so that a reboot or crash of one machine doesn't take the cluster down."

* **`[STEP 23]`** *(etcd Needs a Majority)*
> "etcd needs a majority of its members — a quorum — to accept writes. Three members can lose one and keep working; five can lose two. An even number adds cost without adding tolerance, which is why we use three or five."

* **`[STEP 24]`** *(If the Control Plane Is Lost)*
> "What if the whole control plane goes down? Containers that are already running keep running. But nothing new gets scheduled, and nothing is repaired automatically, until the control plane comes back."

* **`[STEP 25]`** *(Protecting Workloads outer box)*
> "Now the workloads."

* **`[STEP 26]`** *(Run More Than One Replica)*
> "Run more than one copy of each important service. When a node dies, controllers recreate its Pods on healthy nodes — but a single, standalone Pod like the ones we made in Chapter 2 has no backup."

* **`[STEP 27]`** *(Use Multiple Availability Zones)*
> "Spread nodes across two or three availability zones, so the application survives the loss of an entire data center."

* **`[STEP 28]`** *(Prove It with Failure Drills)*
> "Finally, test it. Deliberately drain or reboot nodes — the practice known as chaos engineering — rather than trusting that the architecture diagram is correct."

---

## Slide 4: What Self-Managing a Cluster Really Costs
* **Visual State:** Slide header (*"What Self-Managing a Cluster Really Costs"*).

* **`[STEP 29]`** *(Day-2 Work That Never Ends outer box)*
> "Creating a cluster is a one-time event. Running it is a permanent job. Here is what that job includes."

* **`[STEP 30]`** *(Security Hardening)*
> "Security: issuing and rotating TLS certificates, giving every user and tool the least privilege it needs with RBAC, and locking down access to etcd and the API."

* **`[STEP 31]`** *(Upgrades & Patching)*
> "Upgrades: Kubernetes publishes about three minor releases a year, and each receives patches for only about fourteen months, so upgrades are routine work. The nodes' operating systems need security patches too."

* **`[STEP 32]`** *(Backups, Monitoring & On-Call)*
> "And operations: backing up etcd and actually testing the restore, monitoring and alerting, and having someone on call when things break at three in the morning."

* **`[STEP 33]`** *(The Hidden Price Tag outer box)*
> "This is where the real cost hides."

* **`[STEP 34]`** *(Day 1 Is the Easy Part)*
> "Installers make the first day easy. The expensive part is every day after that."

* **`[STEP 35]`** *(Learn by Building — Once)*
> "Building a cluster by hand — for example with the public tutorial Kubernetes the Hard Way — is a great way to learn every moving part. It is a study exercise, not a production plan."

* **`[STEP 36]`** *(People Cost More Than Servers)*
> "And do the arithmetic. A managed control plane costs around seventy-three dollars a month on the big clouds. A single engineer's time costs far more than that, so for most teams, buying beats building."

---

## Slide 5: Spend Effort on Your Product, Not on Cluster Plumbing
* **Visual State:** Slide header (*"Spend Effort on Your Product, Not on Cluster Plumbing"*).

* **`[STEP 37]`** *(Operate Less Yourself outer box)*
> "That leads to a simple strategy: operate as little as you can yourself."

* **`[STEP 38]`** *(Prefer Proven, Widely Used Tools)*
> "Prefer proven, widely used technology. Its failure modes are known, it is well documented, and it's easier to hire people who can run it."

* **`[STEP 39]`** *(Hand Off Undifferentiated Work)*
> "Hand off work that doesn't set you apart. No customer chooses your product because your team patched etcd personally."

* **`[STEP 40]`** *(Invest Where You Differ)*
> "Use the freed-up engineering time on features users actually value. Engineering leader Rich Archbold summarised this idea as 'run less software'."

* **`[STEP 41]`** *(Does Managed Mean Locked In? outer box)*
> "A common worry is that a managed service locks you in."

* **`[STEP 42]`** *(Certified Kubernetes Is Portable)*
> "The CNCF's Certified Kubernetes conformance program tests that each provider exposes the same core APIs, so standard manifests move between providers with little change."

* **`[STEP 43]`** *(Lock-In Hides in the Extras)*
> "Real lock-in usually hides in the extras: a provider's own load balancers, identity system or storage classes."

* **`[STEP 44]`** *(Automate Against Kubernetes APIs)*
> "So write automation against standard Kubernetes APIs and keep the cloud-specific parts small and isolated, so they are easy to swap."

---

## Slide 6: Comparing Hosted Kubernetes Offerings
* **Visual State:** Slide header (*"Comparing Hosted Kubernetes Offerings"*).

> "Let's compare the main managed services. Prices are list prices at the time of writing — always check the provider's pricing page."

* **`[STEP 45]`** *(Google GKE card — Standard Mode)*
> "Google Kubernetes Engine charges a management fee of ten cents per cluster per hour. A monthly free-tier credit covers one zonal or Autopilot cluster."

* **`[STEP 46]`** *(Autopilot Mode)*
> "In Autopilot mode Google also manages the nodes, and you pay for the CPU and memory your Pods request rather than for whole machines."

* **`[STEP 47]`** *(Amazon EKS card — Managed Control Plane)*
> "Amazon EKS also charges ten cents per cluster per hour while your Kubernetes version is in standard support. Clusters are created from the console, with the eksctl tool, or with Terraform."

* **`[STEP 48]`** *(Extended Support Costs More)*
> "If you stay on an old version that has moved into extended support, the fee rises to sixty cents an hour — a strong nudge to keep upgrading."

* **`[STEP 49]`** *(Azure AKS card — Free Tier)*
> "Azure Kubernetes Service has a Free tier with no control-plane charge but no financially backed SLA, which suits development and testing."

* **`[STEP 50]`** *(Standard / Premium Tiers)*
> "Production clusters use the Standard tier, which adds an uptime SLA, or Premium, which adds long-term support for older versions."

* **`[STEP 51]`** *(Others card — DigitalOcean DOKS)*
> "Smaller clouds compete on simplicity. DigitalOcean includes the control plane at no cost and charges extra for a highly available control plane."

* **`[STEP 52]`** *(IBM, Oracle, Linode…)*
> "IBM, Oracle, Linode and others offer the same certified APIs, so compare price, regions and support quality."

---

## Slide 7: Choosing How to Run Kubernetes: Match Option to Need
* **Visual State:** Slide header (*"Choosing How to Run Kubernetes: Match Option to Need"*).

* **`[STEP 53]`** *(Ask These Questions outer box)*
> "With so many options, a few questions in order make the decision easier."

* **`[STEP 54]`** *(Q1 — Do I Need a Cluster at All?)*
> "First: do you need a cluster at all? If you are running one stateless container, a clusterless service may be enough."

* **`[STEP 55]`** *(Q2 — Can It Run in a Public Cloud?)*
> "Second: can the workload run in a public cloud? If yes, start with that cloud's managed Kubernetes."

* **`[STEP 56]`** *(Q3 — Must It Stay On-Premises?)*
> "Third: must it stay on your own premises — because of regulation, data residency or an air-gapped site? Then you need a self-managed cluster or an enterprise platform."

* **`[STEP 57]`** *(Typical Fit outer box)*
> "Here is how the options line up."

* **`[STEP 58]`** *(Learn — Laptop Clusters)*
> "For learning: laptop clusters such as minikube, kind or Docker Desktop. They're free and disposable, but they live on one machine."

* **`[STEP 59]`** *(Most Teams — Managed Kubernetes)*
> "For most teams: managed Kubernetes. Low operational effort and the full Kubernetes API — though you still own your workloads, and the worker nodes unless you choose a mode like Autopilot."

* **`[STEP 60]`** *(Full Control — Self-Managed)*
> "For full control: self-managed clusters. You get every knob and every responsibility, which really requires a dedicated platform team."

* **`[STEP 61]`** *(Least Ops — Clusterless Containers)*
> "And for the least operations: clusterless container services. Very little to manage, but also fewer features and settings than Kubernetes offers."

---

## Slide 8: Tools for Building and Upgrading Your Own Cluster
* **Visual State:** Slide header (*"Tools for Building and Upgrading Your Own Cluster"*).

* **`[STEP 62]`** *(Kubernetes Project Tools outer box)*
> "If you do run your own cluster, don't assemble it by hand. Start with tools from the Kubernetes project itself."

* **`[STEP 63]`** *(kubeadm)*
> "kubeadm is the standard bootstrapper. kubeadm init sets up a control plane on a machine, and kubeadm join adds more machines. It expects the machines to exist already, and many other installers use it internally."

* **`[STEP 64]`** *(kOps)*
> "kOps goes a step further: it creates the cloud machines and networking as well as the cluster, and it manages upgrades. It is officially supported on AWS and Google Cloud, with other providers in beta or alpha."

* **`[STEP 65]`** *(Cluster API)*
> "Cluster API takes a declarative approach: whole clusters are described as Kubernetes objects and reconciled by a separate management cluster — Kubernetes managing Kubernetes."

* **`[STEP 66]`** *(Automation & Distributions outer box)*
> "From the wider community:"

* **`[STEP 67]`** *(Kubespray)*
> "Kubespray is a collection of Ansible playbooks for building highly available clusters on bare metal, virtual machines or clouds."

* **`[STEP 68]`** *(RKE2)*
> "RKE2 is SUSE Rancher's security-focused Kubernetes distribution. It replaced the original Rancher Kubernetes Engine, RKE1, which reached end of life on the 31st of July 2025."

* **`[STEP 69]`** *(Installers Don't Remove Day-2 Work)*
> "Remember, these tools automate installation and upgrades. Security, backups and on-call duty are still your responsibility."

---

## Slide 9: Small Clusters for Laptops, Labs and the Edge
* **Visual State:** Slide header (*"Small Clusters for Laptops, Labs and the Edge"*).

* **`[STEP 70]`** *(minikube card)*
> "Not every cluster lives in a data center. minikube creates a local cluster with a single command on Linux, macOS or Windows, and has add-ons such as a dashboard and an ingress controller."

* **`[STEP 71]`** *(Used in Chapter 2)*
> "It's one of the two options we used for the shopping-app lab in Chapter 2."

* **`[STEP 72]`** *(kind card)*
> "kind stands for Kubernetes IN Docker. Each cluster 'node' is actually a Docker container, so clusters are created and destroyed in seconds."

* **`[STEP 73]`** *(Popular in CI Pipelines)*
> "That makes kind popular in CI pipelines, where each test run can get a fresh, throwaway cluster."

* **`[STEP 74]`** *(k3s card)*
> "k3s is a certified Kubernetes distribution packaged as a single small binary, trimmed for devices with little memory and for ARM processors."

* **`[STEP 75]`** *(Raspberry Pi Friendly)*
> "That's why it is a common choice for Raspberry Pi home labs, IoT gateways and edge sites like retail stores."

* **`[STEP 76]`** *(MicroK8s card)*
> "MicroK8s is Canonical's Kubernetes, installed as a snap package. It runs as a single node or as a small highly available cluster, with add-ons enabled by one command."

* **`[STEP 77]`** *(Same kubectl Everywhere)*
> "The good news: the same kubectl commands work on all of them, so skills you build on a laptop carry straight over to production."

---

## Slide 10: Kubernetes Beyond the Public Cloud
* **Visual State:** Slide header (*"Kubernetes Beyond the Public Cloud"*).

* **`[STEP 78]`** *(Your Own Hardware outer box)*
> "Being cloud native doesn't require a public cloud."

* **`[STEP 79]`** *(Cloud Native ≠ Public Cloud)*
> "Containers, declarative APIs and automation work just as well in a company's own data center."

* **`[STEP 80]`** *(Bare Metal, VMs or a Pi Rack)*
> "The hardware can be bare-metal servers, a private virtual-machine farm, or even a handful of Raspberry Pis running k3s for a classroom lab."

* **`[STEP 81]`** *(One Console, Many Clusters outer box)*
> "Large organisations often end up with many clusters in many places. Hybrid platforms give them one place to manage them."

* **`[STEP 82]`** *(Red Hat OpenShift)*
> "Red Hat OpenShift packages Kubernetes with built-in developer tooling, CI/CD and security policies, and runs on-premises or in public clouds."

* **`[STEP 83]`** *(VMware Tanzu & SUSE Rancher)*
> "VMware Tanzu and SUSE Rancher provide central management for many clusters across data centers and clouds."

* **`[STEP 84]`** *(Google GKE Enterprise)*
> "Google's GKE Enterprise, formerly called Anthos, manages fleets of clusters across Google Cloud, other clouds and on-premises. Platforms like these add real complexity, so they only pay off at real scale."

---

## Slide 11: Running Containers Without Managing a Cluster
* **Visual State:** Slide header (*"Running Containers Without Managing a Cluster"*).

> "Finally, what if you want containers without running any cluster yourself? A cluster still exists, but the provider operates it, and you never see the nodes."

* **`[STEP 85]`** *(AWS Fargate outer card)*
> "First, AWS Fargate."

* **`[STEP 86]`** *(Fargate — How It Works)*
> "You declare the image, vCPU and memory, and AWS supplies the compute — either for ECS tasks or for EKS Pods."

* **`[STEP 87]`** *(Fargate — Billing)*
> "You pay per second for the vCPU and memory you requested while the task runs."

* **`[STEP 88]`** *(Fargate — Good For)*
> "It suits batch jobs, APIs, and teams that never want to patch a node."

* **`[STEP 89]`** *(Azure Container Instances outer card)*
> "Second, Azure Container Instances."

* **`[STEP 90]`** *(ACI — How It Works)*
> "A single CLI command starts a container, or a small group of containers, with no virtual machines to manage."

* **`[STEP 91]`** *(ACI — Burst from AKS)*
> "AKS can also use ACI through 'virtual nodes', placing extra Pods there when traffic spikes."

* **`[STEP 92]`** *(ACI — Good For)*
> "It is a good fit for short tasks, build agents and simple event-driven jobs."

* **`[STEP 93]`** *(Google Cloud Run outer card)*
> "Third, Google Cloud Run."

* **`[STEP 94]`** *(Cloud Run — How It Works)*
> "You deploy a container image and receive an HTTPS URL. Instances scale with incoming traffic — all the way down to zero when idle."

* **`[STEP 95]`** *(Cloud Run — Limits to Know)*
> "Each request has a timeout that defaults to five minutes and can be raised to sixty."

* **`[STEP 96]`** *(Cloud Run — Good For)*
> "It is ideal for stateless web APIs, webhooks and handlers triggered by Pub/Sub messages."

---

## Slide 12: Thank You & Closing

* **`[STEP 97]`** *(Thank You! main card)*
> "Thank you. You now know the parts of a cluster, how a Pod comes to life, how to design for failure, and how to choose the option with the least effort that still meets your needs."

* **`[STEP 98]`** *(Q&A — Questions & Discussion box)*
> "The floor is open for questions on architecture, high availability, managed versus self-hosted clusters, or clusterless services."

* **`[STEP 99]`** *(UP NEXT — Unit II teaser box)*
> "That completes Unit I. In Unit II we start working with Kubernetes objects: Deployments, Pods and Services."

---

## Sources

- Kubernetes components: https://kubernetes.io/docs/concepts/overview/components/
- Container runtimes and dockershim removal (v1.24): https://kubernetes.io/docs/setup/production-environment/container-runtimes/
- Scheduler overview: https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/
- Controllers and desired state: https://kubernetes.io/docs/concepts/architecture/controller/
- etcd fault tolerance / cluster size: https://etcd.io/docs/v3.5/faq/
- Kubernetes release cadence: https://kubernetes.io/releases/
- Certified Kubernetes conformance: https://www.cncf.io/training/certification/software-conformance/
- GKE pricing: https://cloud.google.com/kubernetes-engine/pricing
- Amazon EKS pricing: https://aws.amazon.com/eks/pricing/
- AKS pricing tiers: https://learn.microsoft.com/en-us/azure/aks/free-standard-pricing-tiers
- DigitalOcean Kubernetes pricing: https://docs.digitalocean.com/products/kubernetes/details/pricing/
- kubeadm: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/
- kOps: https://kops.sigs.k8s.io/
- Cluster API: https://cluster-api.sigs.k8s.io/
- Kubespray: https://kubespray.io/
- RKE1 end of life / RKE2: https://rke.docs.rancher.com/ and https://docs.rke2.io/
- minikube: https://minikube.sigs.k8s.io/ · kind: https://kind.sigs.k8s.io/ · k3s: https://k3s.io/ · MicroK8s: https://microk8s.io/
- Kubernetes the Hard Way: https://github.com/kelseyhightower/kubernetes-the-hard-way
- Cloud Run request timeout: https://cloud.google.com/run/docs/configuring/request-timeout
- AWS Fargate pricing: https://aws.amazon.com/fargate/pricing/
- Azure Container Instances / AKS virtual nodes: https://learn.microsoft.com/en-us/azure/container-instances/ and https://learn.microsoft.com/en-us/azure/aks/virtual-nodes
