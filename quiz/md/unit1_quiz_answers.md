# IS374TFA Development and Operations (DevOps) — Unit I Quiz — Answer Key

Chapters 1–3: Revolution in the Cloud • First Steps with Kubernetes • Getting Kubernetes  
Questions: 20 • Total marks: 20

## Multiple Choice Questions (1 mark each)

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

**Q5.** The term DevOps spread widely after the first conference of which series, held in Ghent, Belgium, in 2009? *[Ch 1 • 1 mark]*

- (A) DevOpsDays
- (B) KubeCon
- (C) DockerCon
- (D) re:Invent

> **Answer:** (A) DevOpsDays  
> *The first DevOpsDays was organised by Patrick Debois in Ghent in 2009.*

**Q6.** Which DORA metric measures the time from a code commit until that change is running in production? *[Ch 1 • 1 mark]*

- (A) Deployment frequency
- (B) Change fail rate
- (C) Failed deployment recovery time
- (D) Change lead time

> **Answer:** (D) Change lead time  
> *The others measure how often you deploy, how often deployments fail, and how fast you recover.*

**Q7.** Which of the following is NOT one of the five essential characteristics of cloud computing defined by NIST? *[Ch 1 • 1 mark]*

- (A) On-demand self-service
- (B) Rapid elasticity
- (C) Guaranteed zero downtime
- (D) Measured service

> **Answer:** (C) Guaranteed zero downtime  
> *The five are on-demand self-service, broad network access, resource pooling, rapid elasticity and measured service.*

**Q8.** In the shopping-app demo, which endpoint and port does the Flask backend use for its health check? *[Ch 2 • 1 mark]*

- (A) /status on port 8080
- (B) /health on port 5000
- (C) /api/health on port 80
- (D) /ping on port 3000

> **Answer:** (B) /health on port 5000  
> *GET /health on port 5000 returns {"status": "ok"}; the Dockerfile HEALTHCHECK and compose.yaml call it.*

**Q9.** Which command, run in the shopping-app folder, builds both images and starts both services in the background? *[Ch 2 • 1 mark]*

- (A) docker run --build shopping-app
- (B) docker compose up --build -d
- (C) docker build -t shop .
- (D) kubectl apply -f compose.yaml

> **Answer:** (B) docker compose up --build -d  
> *docker compose up --build -d builds the images and starts the containers detached; the storefront is then at http://localhost:8080.*

**Q10.** In the shopping app, the nginx frontend forwards requests to the backend on port 5000 when their path starts with: *[Ch 2 • 1 mark]*

- (A) /api/
- (B) /static/
- (C) /health/
- (D) /admin/

> **Answer:** (A) /api/  
> *nginx.conf: location /api/ { proxy_pass http://backend:5000/api/; }*

**Q11.** A Pod whose container keeps crashing and being restarted by Kubernetes shows which status? *[Ch 2 • 1 mark]*

- (A) Pending
- (B) ImagePullBackOff
- (C) Completed
- (D) CrashLoopBackOff

> **Answer:** (D) CrashLoopBackOff  
> *Investigate with `kubectl logs frontend` and `kubectl describe pod frontend`.*

**Q12.** When running the shopping app on Kubernetes, why must the backend be exposed as a Service named exactly `backend` before the frontend Pod starts? *[Ch 2 • 1 mark]*

- (A) Kubernetes only allows Services named after their image
- (B) nginx proxies to http://backend:5000, and that name is resolved through cluster DNS to the Service
- (C) Flask refuses connections from any other hostname
- (D) kubectl port-forward only works with a Service called backend

> **Answer:** (B) nginx proxies to http://backend:5000, and that name is resolved through cluster DNS to the Service  
> *If the Service is missing when nginx starts, nginx cannot resolve the upstream, exits, and the frontend Pod goes into CrashLoopBackOff.*

**Q13.** What does `kubectl port-forward pod/frontend 8080:80` do? *[Ch 2 • 1 mark]*

- (A) Creates a permanent LoadBalancer Service on port 8080
- (B) Rebuilds the frontend image and publishes port 80
- (C) Opens a tunnel from port 8080 on your machine to port 80 of the frontend Pod while the command runs
- (D) Changes the container's listening port from 80 to 8080

> **Answer:** (C) Opens a tunnel from port 8080 on your machine to port 80 of the frontend Pod while the command runs  
> *It lets you test the storefront at http://localhost:8080 without creating a Service; the tunnel stops when the command ends.*

**Q14.** On minikube, how can you make a locally built image such as `shop-backend:1.0` available to the cluster without pushing it to a registry? *[Ch 2 • 1 mark]*

- (A) `minikube image load shop-backend:1.0`
- (B) `kubectl cp shop-backend:1.0`
- (C) `docker compose push`
- (D) `kubectl import image shop-backend:1.0`

> **Answer:** (A) `minikube image load shop-backend:1.0`  
> *minikube image load copies the image from your local Docker into the minikube node.*

**Q15.** Which control-plane component decides which worker node a newly created Pod should run on? *[Ch 3 • 1 mark]*

- (A) kubelet
- (B) kube-proxy
- (C) kube-scheduler
- (D) etcd

> **Answer:** (C) kube-scheduler  
> *The scheduler picks a node; the kubelet on that node then starts the containers.*

**Q16.** Which of the following is a tool for installing your own cluster, rather than a managed Kubernetes service? *[Ch 3 • 1 mark]*

- (A) Google Kubernetes Engine (GKE)
- (B) Amazon EKS
- (C) Azure Kubernetes Service (AKS)
- (D) kubeadm

> **Answer:** (D) kubeadm  
> *kubeadm bootstraps a cluster on machines you manage; GKE, EKS and AKS are hosted services.*

**Q17.** Kubernetes stores the entire desired and current state of the cluster in: *[Ch 3 • 1 mark]*

- (A) etcd
- (B) the kubelet
- (C) CoreDNS
- (D) the container registry

> **Answer:** (A) etcd  
> *etcd is a distributed key-value store; only the API server talks to it directly.*

**Q18.** Why do highly available clusters run three or five etcd members rather than two or four? *[Ch 3 • 1 mark]*

- (A) Kubernetes cannot start with an even number of nodes
- (B) Odd numbers use less memory
- (C) etcd needs a majority (quorum); an extra member that makes the count even adds cost but no extra failure tolerance
- (D) Cloud providers only sell nodes in odd numbers

> **Answer:** (C) etcd needs a majority (quorum); an extra member that makes the count even adds cost but no extra failure tolerance  
> *Three members tolerate one failure and five tolerate two; four still tolerates only one.*

**Q19.** What is the main reason teams choose a managed Kubernetes service instead of self-hosting? *[Ch 3 • 1 mark]*

- (A) Managed services do not need container images
- (B) The provider runs, patches, upgrades and scales the control plane, saving expensive engineering time
- (C) Managed clusters never charge any fee
- (D) Self-hosted clusters cannot run more than one Pod

> **Answer:** (B) The provider runs, patches, upgrades and scales the control plane, saving expensive engineering time  
> *Control-plane fees (for example about $0.10 per hour on EKS or GKE) are usually far less than the staff effort of running it yourself.*

**Q20.** AWS Fargate, Google Cloud Run and Azure Container Instances are examples of: *[Ch 3 • 1 mark]*

- (A) Kubernetes installers
- (B) Service meshes
- (C) Clusterless container services
- (D) Container registries

> **Answer:** (C) Clusterless container services  
> *You supply a container image and the provider handles servers and scaling, with no cluster to manage.*

