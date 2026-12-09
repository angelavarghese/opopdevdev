# IS374TFA Development and Operations (DevOps) — Unit I Quiz

Chapters 1–3: Revolution in the Cloud • First Steps with Kubernetes • Getting Kubernetes  
Questions: 20 • Total marks: 26

## Section A — Multiple Choice Questions (1 mark each)

**Q1.** In the NIST service models, which one has the provider manage the servers, operating system and runtime, so that you deploy only your application and its data? *[Ch 1 • 1 mark]*

- (A) IaaS
- (B) PaaS
- (C) SaaS
- (D) On-premises hosting

**Q2.** In the CAMS model of DevOps, what does the letter “M” stand for? *[Ch 1 • 1 mark]*

- (A) Monitoring
- (B) Microservices
- (C) Measurement
- (D) Management

**Q3.** Linux containers on the same host are isolated from one another mainly by: *[Ch 1 • 1 mark]*

- (A) A hypervisor giving each container its own guest kernel
- (B) Kernel namespaces and control groups (cgroups)
- (C) Running each container on a separate physical server
- (D) BIOS-level disk partitions

**Q4.** Which Kubernetes release removed the built-in Docker shim (dockershim)? *[Ch 1 • 1 mark]*

- (A) v1.20
- (B) v1.22
- (C) v1.24
- (D) v1.28

**Q5.** In the shopping-app demo, which endpoint and port does the Flask backend use for its health check? *[Ch 2 • 1 mark]*

- (A) /status on port 8080
- (B) /health on port 5000
- (C) /api/health on port 80
- (D) /ping on port 3000

**Q6.** Which command, run in the shopping-app folder, builds both images and starts both services in the background? *[Ch 2 • 1 mark]*

- (A) docker run --build shopping-app
- (B) docker compose up --build -d
- (C) docker build -t shop .
- (D) kubectl apply -f compose.yaml

**Q7.** Which control-plane component decides which worker node a newly created Pod should run on? *[Ch 3 • 1 mark]*

- (A) kubelet
- (B) kube-proxy
- (C) kube-scheduler
- (D) etcd

**Q8.** Which of the following is a tool for installing your own cluster, rather than a managed Kubernetes service? *[Ch 3 • 1 mark]*

- (A) Google Kubernetes Engine (GKE)
- (B) Amazon EKS
- (C) Azure Kubernetes Service (AKS)
- (D) kubeadm

## Section B — Fill in the Blanks (1 mark each)

**Q9.** The term DevOps spread widely after the first __________ conference, held in Ghent, Belgium, in 2009. *[Ch 1 • 1 mark]*

**Q10.** The DORA metric that measures the time from a code commit until that change is running in production is called __________. *[Ch 1 • 1 mark]*

**Q11.** In the shopping app, the nginx frontend forwards every request whose path starts with __________ to the backend on port 5000. *[Ch 2 • 1 mark]*

**Q12.** A Pod whose container keeps crashing and being restarted by Kubernetes shows the status __________. *[Ch 2 • 1 mark]*

**Q13.** Kubernetes stores the entire desired and current state of the cluster in the distributed key-value store called __________. *[Ch 3 • 1 mark]*

**Q14.** Services such as AWS Fargate, Google Cloud Run and Azure Container Instances, which run containers without you managing any cluster, are called __________ container services. *[Ch 3 • 1 mark]*

## Section C — Short-Answer Questions (2 marks each)

**Q15.** Give two differences between virtual machines and containers. *[Ch 1 • 2 marks]*

**Q16.** List any four of the five essential characteristics of cloud computing defined by NIST. *[Ch 1 • 2 marks]*

**Q17.** When running the shopping app on Kubernetes, why must the backend be exposed with a Service named exactly `backend` before the frontend Pod is started? *[Ch 2 • 2 marks]*

**Q18.** What does `kubectl port-forward pod/frontend 8080:80` do, and why is it useful in this demo? *[Ch 2 • 2 marks]*

**Q19.** Why do highly available clusters run three (or five) control-plane / etcd members rather than two or four? *[Ch 3 • 2 marks]*

**Q20.** Give two reasons why a team might choose a managed Kubernetes service instead of self-hosting a cluster. *[Ch 3 • 2 marks]*

