# Chapter 2: First Steps with Kubernetes — Presentation Script

**Deck File:** `ch2-first-steps-kubernetes.html`  
**Total Slides:** 7  
**Estimated Duration:** ~8.5 Minutes  
**Controls:** Press `Space` or `→` at each **`[STEP]`** cue to reveal the next box. Press `F` for Fullscreen and `H` to hide the control pill.

---

## Slide 1: End-to-End Workflow
* **Visual State:** Slide header (*"First Steps with Kubernetes: End-to-End Workflow"*).

> "Welcome back. Previously, we explored the three revolutions driving cloud native computing. Now, we move from theory to hands-on practice by building a real containerized application and deploying it onto a local Kubernetes cluster."

* **`[STEP 1]`** *(1. Source Code outer box)*
> "Our journey follows a four-stage cloud native workflow. First, we start with source code."

* **`[STEP 2]`** *(Git Clone inner box)*
> "We use Git to clone the official demo repository and inspect the `demo/hello` subdirectory."

* **`[STEP 3]`** *(main.go inner box)*
> "Inside, we find `main.go`, a lightweight HTTP web server written in Go that listens on port 8888."

* **`[STEP 4]`** *(2. Containerize outer box)*
> "Second, we containerize that application using Docker."

* **`[STEP 5]`** *(Dockerfile inner box)*
> "Using a text recipe called a `Dockerfile`,"

* **`[STEP 6]`** *(myhello Image inner box)*
> "We compile our code into a single, self-contained binary container image named `myhello`."

* **`[STEP 7]`** *(3. Distribute outer box)*
> "Third, we distribute that image using a container registry."

* **`[STEP 8]`** *(Docker Hub inner box)*
> "By logging into Docker Hub,"

* **`[STEP 9]`** *(Unique Tag inner box)*
> "We tag the image with our unique Docker ID and push it to the cloud so any machine can download it."

* **`[STEP 10]`** *(4. Orchestrate outer box)*
> "Finally, we orchestrate the application on Kubernetes."

* **`[STEP 11]`** *(Local Cluster inner box)*
> "Using a local single-node cluster via Docker Desktop or Minikube,"

* **`[STEP 12]`** *(kubectl CLI inner box)*
> "We use the `kubectl` command-line tool to launch, inspect, and manage our container as a Kubernetes Pod."

---

## Slide 2: What Is Docker & Running Your First Image
* **Visual State:** Slide header (*"What Is Docker & Running Your First Image"*).

* **`[STEP 13]`** *(Docker = 4 Core Components outer box)*
> "Before running Kubernetes, let's clarify what Docker actually is. Rather than a single program, Docker comprises four related components."

* **`[STEP 14]`** *(01: Container Image Format)*
> "First is the container image format—think of an image like a single binary ZIP file with a unique ID that bundles everything your app needs to run."

* **`[STEP 15]`** *(02: Container Runtime Library)*
> "Second is the container runtime library that manages the full container execution lifecycle."

* **`[STEP 16]`** *(03: Command-Line Tool CLI)*
> "Third is the Docker CLI for building, tagging, pushing, and running containers,"

* **`[STEP 17]`** *(04: Management API)*
> "And fourth is the underlying management API for programmatic control."

* **`[STEP 18]`** *(Live Container Execution outer box)*
> "Let's see Docker in action."

* **`[STEP 19]`** *(Terminal window: `docker version` & `docker container run`)*
> "After installing Docker Desktop on Mac or Windows—or Docker Engine on Linux—we verify our setup with `docker version`. Then we run `docker container run -p 9999:8888 --name hello cloudnatived/demo:hello`. Even though we don't have this image locally, Docker automatically locates, downloads, unpacks, and starts it."

* **`[STEP 20]`** *(Browser result: `http://localhost:9999/` → "Hello, 世界")*
> "Opening `http://localhost:9999/` in our browser greets us with `'Hello, 世界'`."

---

## Slide 3: Inside the Demo App: Git & Go (`main.go`)
* **Visual State:** Slide header (*"Inside the Demo App: Git & Go (main.go)"*).

* **`[STEP 21]`** *(demo/hello/main.go outer box)*
> "How does that container work under the hood? After cloning the Git repository and opening `demo/hello/main.go`,"

* **`[STEP 22]`** *(Syntax-highlighted `main.go` code window)*
> "We see just seventeen lines of Go code."

* **`[STEP 23]`** *(How It Works outer box)*
> "Go—created at Google in 2009—is designed for simplicity, safety, and large-scale concurrent network services."

* **`[STEP 24]`** *(net/http Built-in Standard Library)*
> "Using Go's built-in `net/http` standard library, we don't need any external web frameworks."

* **`[STEP 25]`** *(handler() Unicode ResponseWriter)*
> "The `handler` function takes an `http.ResponseWriter` and writes back `'Hello, 世界'`—taking advantage of Go's native Unicode support."

* **`[STEP 26]`** *(ListenAndServe(":8888"))*
> "Inside `main()`, `http.HandleFunc` routes root requests to our handler, and `ListenAndServe(":8888", nil)` starts the HTTP server on port 8888."

* **`[STEP 27]`** *(Why Go Powers Cloud Native)*
> "Because Kubernetes, Docker, and Terraform are all written in Go, it is an ideal language for cloud native systems."

---

## Slide 4: Multistage Dockerfiles & Minimal Scratch Images
* **Visual State:** Slide header (*"Multistage Dockerfiles & Minimal Scratch Images"*).

* **`[STEP 28]`** *(demo/hello/Dockerfile outer box)*
> "Next, how do we package `main.go` into our own image?"

* **`[STEP 29]`** *(Dockerfile code window: `golang:1.17-alpine` AS build + `FROM scratch`)*
> "We examine the `Dockerfile`, which uses a powerful pattern called a multistage build. In stage one, we start from `golang:1.17-alpine` and run `go build` with `CGO_ENABLED=0` to compile a standalone executable binary named `/bin/demo`. In stage two, we start `FROM scratch`—a completely empty container image—and copy only the compiled `/bin/demo` binary into it."

* **`[STEP 30]`** *(Terminal window: `docker image build -t myhello .`)*
> "Running `docker image build -t myhello .` executes each instruction sequentially and tags our image."

* **`[STEP 31]`** *(Image Footprint Comparison outer box)*
> "Why use two build stages? Look at the footprint comparison."

* **`[STEP 32]`** *(Official Ruby Base Image: 850 MB bar)*
> "An official Ruby base image starts at 850 megabytes before adding a single line of application code."

* **`[STEP 33]`** *(Single-Stage Go + Alpine: ~350 MiB bar)*
> "A single-stage Go image with Alpine Linux weighs around 350 mebibytes—meaning 98 percent of it is build tooling never used at runtime."

* **`[STEP 34]`** *(Multistage FROM scratch: ~6 MiB bar)*
> "Our multistage `scratch` image is just 6 mebibytes."

* **`[STEP 35]`** *(Faster Startups + Smaller Attack Surface)*
> "Smaller images download and boot dramatically faster, and because they contain no shell or extra utilities, they dramatically reduce your security attack surface."

---

## Slide 5: Port Forwarding (`-p`) & Container Registries
* **Visual State:** Slide header (*"Port Forwarding (-p) & Container Registries"*).

* **`[STEP 36]`** *(Host-to-Container Port Mapping outer box)*
> "When we run `myhello`, why do we pass the `-p 9999:8888` flag?"

* **`[STEP 37]`** *(HOST: Local Machine Port 9999)*
> "Containers are isolated from the host machine's network. Any port below 1024 is a privileged port requiring root permissions, so we pick unprivileged host port 9999."

* **`[STEP 38]`** *(Traffic Forwarded banner)*
> "Docker forwards incoming browser traffic from `HOST_PORT` 9999"

* **`[STEP 39]`** *(ISOLATED: Private Container Port 8888)*
> "Directly into the container's private `CONTAINER_PORT` 8888."

* **`[STEP 40]`** *(Publishing to Docker Hub outer box)*
> "To run this image on Kubernetes or share it with teammates, we push it to a container registry—by default, Docker Hub."

* **`[STEP 41]`** *(Terminal window: `docker login`, `docker image tag`, `docker image push`)*
> "First we authenticate via `docker login`. Next, without rebuilding, we run `docker image tag myhello YOUR_DOCKER_ID/myhello` so Docker knows which account owns the repository, and then run `docker image push`."

* **`[STEP 42]`** *(GLOBAL: Run Anywhere on the Internet)*
> "Your container image is now globally accessible from any internet-connected machine."

---

## Slide 6: Running & Debugging Pods with `kubectl`
* **Visual State:** Slide header (*"Running & Debugging Pods with kubectl"*).

* **`[STEP 43]`** *(Deploying to Local Cluster outer box)*
> "Now for the main event: running our container in Kubernetes. After enabling Kubernetes in Docker Desktop—or starting Minikube on Linux—we use `kubectl`, the primary CLI for interacting with Kubernetes clusters."

* **`[STEP 44]`** *(Terminal window: `kubectl run`, `kubectl port-forward`, `kubectl get pods`, `kubectl delete pod`)*
> "We execute `kubectl run demo --image=YOUR_DOCKER_ID/myhello --port=9999 --labels app=demo`. In Kubernetes, containers run inside Pods, which are the smallest deployable units. Just like with Docker, we forward local port 9999 to the Pod's port 8888 using `kubectl port-forward pod/demo 9999:8888`, and verify health with `kubectl get pods`."

* **`[STEP 45]`** *(Pod Lifecycle & Local Clusters outer box)*
> "When inspecting Pods, three status values tell you what's happening."

* **`[STEP 46]`** *(Running 1/1 — Healthy Active Pod)*
> "`Running` with `1/1` ready means your container is live and serving traffic."

* **`[STEP 47]`** *(ContainerCreating — Pulling Image Layers)*
> "`ContainerCreating` means Kubernetes is still downloading layers and starting up—just wait a few seconds."

* **`[STEP 48]`** *(ErrImagePull / ImagePullBackOff)*
> "However, `ErrImagePull` or `ImagePullBackOff` indicates a typo in your image name or a private repository permissions issue. Finally, we clean up with `kubectl delete pod demo`."

* **`[STEP 49]`** *(Docker Desktop vs. Minikube)*
> "Whether you use Docker Desktop or Minikube, you now have a working local Kubernetes lab ready for production architecture."

---

## Slide 7: Thank You & Closing
* **`[STEP 50]`** *(Thank You! main card)*
> "Thank you for following the end-to-end workflow from Go source code through a minimal container image to a running Kubernetes Pod."

* **`[STEP 51]`** *(Q&A — Questions & Discussion box)*
> "The floor is open for questions about Docker builds, registries, or `kubectl` workflows."

* **`[STEP 52]`** *(UP NEXT — Getting Kubernetes teaser box)*
> "Up next, we will explore Kubernetes cluster architecture and compare managed Kubernetes services with self-hosted clusters."