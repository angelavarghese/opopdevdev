# IS374TFA Development and Operations (DevOps) — Unit I Quiz — Answer Key

Chapters 1–3: Revolution in the Cloud • First Steps with Kubernetes • Getting Kubernetes  
Questions: 20 • Total marks: 26

## Section A — Multiple Choice Questions (1 mark each)

**Q1.** In the NIST service models, which one has the provider manage the servers, operating system and runtime, so that you deploy only your application and its data? *[Ch 1 • 1 mark]*

- (A) IaaS
- (B) PaaS
- (C) SaaS
- (D) On-premises hosting

> **Answer:** (B) PaaS  
> *PaaS: the provider runs everything below the application; with IaaS you still manage the OS and runtime.*

**Q2.** In the CAMS model of DevOps, what does the letter “M” stand for? *[Ch 1 • 1 mark]*

- (A) Monitoring
- (B) Microservices
- (C) Measurement
- (D) Management

> **Answer:** (C) Measurement  
> *CAMS = Culture, Automation, Measurement, Sharing.*

**Q3.** Linux containers on the same host are isolated from one another mainly by: *[Ch 1 • 1 mark]*

- (A) A hypervisor giving each container its own guest kernel
- (B) Kernel namespaces and control groups (cgroups)
- (C) Running each container on a separate physical server
- (D) BIOS-level disk partitions

> **Answer:** (B) Kernel namespaces and control groups (cgroups)  
> *Containers share the host kernel; namespaces limit what a process sees and cgroups limit what it uses.*

**Q4.** Which Kubernetes release removed the built-in Docker shim (dockershim)? *[Ch 1 • 1 mark]*

- (A) v1.20
- (B) v1.22
- (C) v1.24
- (D) v1.28

> **Answer:** (C) v1.24  
> *Kubernetes 1.24 (2022). Clusters now use CRI runtimes such as containerd or CRI-O.*

**Q5.** In the shopping-app demo, which endpoint and port does the Flask backend use for its health check? *[Ch 2 • 1 mark]*

- (A) /status on port 8080
- (B) /health on port 5000
- (C) /api/health on port 80
- (D) /ping on port 3000

> **Answer:** (B) /health on port 5000  
> *GET /health on port 5000 returns {"status": "ok"}; the Dockerfile HEALTHCHECK and compose.yaml call it.*

**Q6.** Which command, run in the shopping-app folder, builds both images and starts both services in the background? *[Ch 2 • 1 mark]*

- (A) docker run --build shopping-app
- (B) docker compose up --build -d
- (C) docker build -t shop .
- (D) kubectl apply -f compose.yaml

> **Answer:** (B) docker compose up --build -d  
> *docker compose up --build -d builds the images and starts the containers detached; the storefront is then at http://localhost:8080.*

**Q7.** Which control-plane component decides which worker node a newly created Pod should run on? *[Ch 3 • 1 mark]*

- (A) kubelet
- (B) kube-proxy
- (C) kube-scheduler
- (D) etcd

> **Answer:** (C) kube-scheduler  
> *The scheduler picks a node; the kubelet on that node then starts the containers.*

**Q8.** Which of the following is a tool for installing your own cluster, rather than a managed Kubernetes service? *[Ch 3 • 1 mark]*

- (A) Google Kubernetes Engine (GKE)
- (B) Amazon EKS
- (C) Azure Kubernetes Service (AKS)
- (D) kubeadm

> **Answer:** (D) kubeadm  
> *kubeadm bootstraps a cluster on machines you manage; GKE, EKS and AKS are hosted services.*

## Section B — Fill in the Blanks (1 mark each)

**Q9.** The term DevOps spread widely after the first __________ conference, held in Ghent, Belgium, in 2009. *[Ch 1 • 1 mark]*

> **Answer:** DevOpsDays  
> *Organised by Patrick Debois.*

**Q10.** The DORA metric that measures the time from a code commit until that change is running in production is called __________. *[Ch 1 • 1 mark]*

> **Answer:** change lead time  
> *The other DORA metrics are deployment frequency, failed deployment recovery time, change fail rate and deployment rework rate.*

**Q11.** In the shopping app, the nginx frontend forwards every request whose path starts with __________ to the backend on port 5000. *[Ch 2 • 1 mark]*

> **Answer:** /api/  
> *nginx.conf: location /api/ { proxy_pass http://backend:5000/api/; }*

**Q12.** A Pod whose container keeps crashing and being restarted by Kubernetes shows the status __________. *[Ch 2 • 1 mark]*

> **Answer:** CrashLoopBackOff  
> *Investigate with `kubectl logs frontend` and `kubectl describe pod frontend`.*

**Q13.** Kubernetes stores the entire desired and current state of the cluster in the distributed key-value store called __________. *[Ch 3 • 1 mark]*

> **Answer:** etcd  
> *Only the API server talks to etcd directly.*

**Q14.** Services such as AWS Fargate, Google Cloud Run and Azure Container Instances, which run containers without you managing any cluster, are called __________ container services. *[Ch 3 • 1 mark]*

> **Answer:** clusterless  
> *You supply a container image; the provider handles servers and scaling.*

## Section C — Short-Answer Questions (2 marks each)

**Q15.** Give two differences between virtual machines and containers. *[Ch 1 • 2 marks]*

> **Answer:** (1) A VM runs a full guest operating system with its own kernel on top of a hypervisor, whereas containers share the host's kernel and isolate processes with namespaces and cgroups. (2) As a result, VM images are typically gigabytes and take longer to boot, while container images are often megabytes and start in seconds, so many more containers fit on one host.

**Q16.** List any four of the five essential characteristics of cloud computing defined by NIST. *[Ch 1 • 2 marks]*

> **Answer:** Any four of: on-demand self-service; broad network access; resource pooling; rapid elasticity; measured service. (½ mark each)

**Q17.** When running the shopping app on Kubernetes, why must the backend be exposed with a Service named exactly `backend` before the frontend Pod is started? *[Ch 2 • 2 marks]*

> **Answer:** The frontend's nginx configuration proxies /api/ to http://backend:5000. Inside the cluster, the name “backend” resolves through cluster DNS to a Service of that name, so `kubectl expose pod backend --port=5000` must create it. If the Service is missing when nginx starts, nginx cannot resolve the upstream host, exits, and the frontend Pod goes into CrashLoopBackOff.

**Q18.** What does `kubectl port-forward pod/frontend 8080:80` do, and why is it useful in this demo? *[Ch 2 • 2 marks]*

> **Answer:** It opens a tunnel from port 8080 on your own machine to port 80 of the frontend Pod via the Kubernetes API server. This lets you open http://localhost:8080 and test the storefront without creating a LoadBalancer or NodePort Service; the tunnel lasts only while the command runs.

**Q19.** Why do highly available clusters run three (or five) control-plane / etcd members rather than two or four? *[Ch 3 • 2 marks]*

> **Answer:** etcd needs a majority (quorum) of members to accept writes. Three members tolerate one failure and five tolerate two. Adding a fourth member raises the majority to three, so it still tolerates only one failure — an even number adds cost without adding fault tolerance.

**Q20.** Give two reasons why a team might choose a managed Kubernetes service instead of self-hosting a cluster. *[Ch 3 • 2 marks]*

> **Answer:** Any two, e.g.: (1) the provider runs, patches, backs up and scales the control plane, including high availability; (2) version upgrades and security fixes are largely automated; (3) engineers' time is expensive, and the control-plane fee (for example about $0.10 per hour on EKS or GKE) is usually far less than the staff effort of running it yourself; (4) it integrates with the provider's load balancers, storage and identity services.

