# Chapter 2: First Steps with Kubernetes — Presentation Script

**Deck File:** `ch2-first-steps-kubernetes.html`  
**Total Slides:** 11  
**Estimated Duration:** ~13 Minutes  
**Controls:** Press `Space` or `→` at each **`[STEP n]`** cue to reveal the next element. Press `F` for Fullscreen, `H` to hide the control bar, and `S` to open this script inside the deck.  
**Note:** Narration is written in original wording; facts are checked against the sources listed at the end.

---

## Slide 1: Hands-On Roadmap: Shopping App from Repo to Pods
* **Visual State:** Slide header (*"Hands-On Roadmap: Shopping App from Repo to Pods"*).

> "Welcome back. Chapter 1 explained why cloud, DevOps and containers matter. In this chapter we get our hands dirty: we will take a small, real shopping application, package it into containers, share it, and run it on a Kubernetes cluster on our own laptop."

* **`[STEP 1]`** *(1. Get the Code outer box)*
> "The journey has four stages. Stage one is getting the source code."

* **`[STEP 2]`** *(git clone inner box)*
> "We clone the shopping-app repository from GitHub."

* **`[STEP 3]`** *(Two Services inner box)*
> "Inside we find two separate services: a Python Flask API for the product catalog, and an nginx web server for the storefront."

* **`[STEP 4]`** *(2. Build Images outer box)*
> "Stage two is building container images."

* **`[STEP 5]`** *(Two Dockerfiles inner box)*
> "Each service has its own Dockerfile, so each one becomes its own image."

* **`[STEP 6]`** *(Compose Test Run inner box)*
> "Before touching Kubernetes, we prove the two images work together with Docker Compose on localhost port 8080."

* **`[STEP 7]`** *(3. Share outer box)*
> "Stage three is sharing the images."

* **`[STEP 8]`** *(Tag with Your ID inner box)*
> "We give each image a name that includes our registry account and a version tag, such as shop-backend colon one point zero."

* **`[STEP 9]`** *(docker push inner box)*
> "Then we push them, so any machine — including a cluster node — can pull them."

* **`[STEP 10]`** *(4. Run on K8s outer box)*
> "Stage four is running the application on Kubernetes."

* **`[STEP 11]`** *(Local Cluster inner box)*
> "We use a single-node practice cluster from Docker Desktop or minikube,"

* **`[STEP 12]`** *(Pods + Service inner box)*
> "and three kubectl verbs — run, expose and port-forward — to bring the storefront up as Pods behind a Service."

---

## Slide 2: Docker Building Blocks & a First Container Run
* **Visual State:** Slide header (*"Docker Building Blocks & a First Container Run"*).

* **`[STEP 13]`** *(The Pieces You Will Use outer box)*
> "First, some vocabulary we will use all chapter."

* **`[STEP 14]`** *(Image)*
> "An image is a read-only template: a stack of filesystem layers plus the command to start. We refer to it by a name and tag, and Docker also tracks a content digest."

* **`[STEP 15]`** *(Container)*
> "A container is a running instance of an image — an isolated process with its own view of the filesystem, its own network settings and its own resource limits."

* **`[STEP 16]`** *(Engine)*
> "The Docker Engine is a background daemon with a REST API; the docker command-line tool simply sends requests to it."

* **`[STEP 17]`** *(Registry)*
> "And a registry stores and distributes images. Docker Hub is the default, and images are downloaded only when they are needed."

* **`[STEP 18]`** *(First Run outer box)*
> "Let's check that our toolchain works."

* **`[STEP 19]`** *(Terminal window: docker version, hello-world, container ls)*
> "docker version prints both the client and the engine versions — if the engine section is missing, Docker Desktop or the daemon is not running. Next, docker container run with the rm flag and the hello-world image. We don't have that image yet, so Docker pulls it from Docker Hub and runs it, and it prints a short 'Hello from Docker!' message. docker container ls with dash a lists containers, including stopped ones."

* **`[STEP 20]`** *(Pull → Create → Start → Exit)*
> "That one command performed four actions: pull, create, start and — because the program finished — exit. The rm flag tidied up afterwards."

---

## Slide 3: Meet the Demo: A Two-Service Shopping Storefront
* **Visual State:** Slide header (*"Meet the Demo: A Two-Service Shopping Storefront"*).

* **`[STEP 21]`** *(Repository Layout outer box)*
> "Here is the demo application we will use for the rest of the chapter."

* **`[STEP 22]`** *(Repository tree code window)*
> "The repository has a backend folder with app.py, a products.json file holding six sample products, requirements.txt pinning Flask 3.1.1, a unit-test file and a Dockerfile. The frontend folder has the HTML, JavaScript and CSS for the store, an nginx configuration file and its own Dockerfile. At the top level, compose.yaml describes how to run both services together."

* **`[STEP 23]`** *(How a Request Travels outer box)*
> "Let's follow a request through the system."

* **`[STEP 24]`** *(Browser)*
> "The browser shows the storefront. You can search, filter by category, sort, and add items to a bag that is saved in the browser's localStorage."

* **`[STEP 25]`** *(frontend :80)*
> "The frontend container runs nginx on port 80. It serves the static files, and any URL starting with slash api is forwarded to a host called backend on port 5000."

* **`[STEP 26]`** *(backend :5000)*
> "The backend is the Flask API: GET slash api slash products returns the catalog as JSON, and GET slash health returns a simple status."

* **`[STEP 27]`** *(No DB)*
> "There is no database, login or checkout. That's intentional — it keeps our attention on containers and orchestration rather than application logic."

---

## Slide 4: Reading the Backend: Flask API in 26 Lines
* **Visual State:** Slide header (*"Reading the Backend: Flask API in 26 Lines"*).

* **`[STEP 28]`** *(backend/app.py outer box)*
> "Let's open the backend source file."

* **`[STEP 29]`** *(app.py code window)*
> "The whole API is 26 lines of Python. load_products opens products.json and parses it. Two routes are registered with Flask: slash api slash products returns that list as JSON, and slash health returns status ok. At the bottom, app.run starts the server on port 5000."

* **`[STEP 30]`** *(Why Each Line Matters outer box)*
> "A few details make this code container-friendly."

* **`[STEP 31]`** *(Data — Catalog Read from a File)*
> "The catalog is a file that sits beside app.py, so the Dockerfile only has to copy it into the image."

* **`[STEP 32]`** *(/health — A Cheap Liveness Signal)*
> "The health route does no real work. That makes it a cheap way for Docker — and later Kubernetes — to ask whether the process is alive."

* **`[STEP 33]`** *(0.0.0.0 — Listen on All Interfaces)*
> "The host is 0.0.0.0, meaning all network interfaces. If the server listened only on 127.0.0.1, traffic forwarded into the container from outside would never reach it — a very common beginner mistake."

* **`[STEP 34]`** *(Tests — test_app.py Ships in the Image)*
> "Finally, test_app.py contains two unit tests: the catalog must hold six products, each with an id, name, price and image, and the health route must answer ok. Because the test file is copied into the image, we can run the tests inside the container."

---

## Slide 5: Turning Each Service into an Image
* **Visual State:** Slide header (*"Turning Each Service into an Image"*).

* **`[STEP 35]`** *(The Two Recipes outer box)*
> "Now let's turn each service into an image."

* **`[STEP 36]`** *(backend/Dockerfile code window)*
> "The backend Dockerfile starts from the official python 3.12 slim image and sets the working directory to slash app. It copies requirements.txt and installs Flask first, then copies the application files. EXPOSE notes port 5000, HEALTHCHECK calls the health route every five seconds, and CMD starts the app."

* **`[STEP 37]`** *(frontend/Dockerfile code window)*
> "The frontend Dockerfile is even shorter: start from nginx alpine, replace the default site configuration with ours, copy the three web files into nginx's web root, and note port 80."

* **`[STEP 38]`** *(Build & Inspect outer box)*
> "Time to build."

* **`[STEP 39]`** *(Terminal window: clone & build)*
> "We clone the repository and change into it. docker image build with dash t names the result — shop-backend version 1.0 from the backend folder, and shop-frontend version 1.0 from the frontend folder. Finally, docker image ls with a reference filter shows just our two new images."

* **`[STEP 40]`** *(Cache — Dependencies Before Code)*
> "Notice the order in the backend recipe. Each instruction becomes a cached layer. Because requirements are installed before the code is copied, changing app.py reuses the cached pip layer, so rebuilds take seconds."

* **`[STEP 41]`** *(Base — Small Official Base Images)*
> "Both recipes use small official base images — slim and alpine variants — so there is less to download, less to store and less to patch."

* **`[STEP 42]`** *(Docs — EXPOSE Documents, It Doesn't Publish)*
> "And remember: EXPOSE is documentation. It does not open the port to your laptop. For that you need a port mapping in Docker, or a port-forward or Service in Kubernetes."

---

## Slide 6: Running Both Services Together with Compose
* **Visual State:** Slide header (*"Running Both Services Together with Compose"*).

* **`[STEP 43]`** *(compose.yaml outer box)*
> "Running two containers by hand gets tedious, so the repository includes a Compose file."

* **`[STEP 44]`** *(compose.yaml code window)*
> "compose.yaml defines two services. The backend is built from the backend folder, exposes port 5000 only on the internal network, and has a health check. The frontend is built from the frontend folder, publishes host port 8080 to container port 80, and depends on the backend with the condition service_healthy."

* **`[STEP 45]`** *(One Command, Whole App outer box)*
> "Here is the workflow from the README."

* **`[STEP 46]`** *(Terminal window: compose up, logs, run tests, down)*
> "docker compose up with build and detach builds both images and starts both containers; browse to localhost 8080 to shop. docker compose logs dash f follows the output. docker compose run with build and rm starts a one-off backend container that runs the unit tests. And docker compose down stops and removes everything."

* **`[STEP 47]`** *(DNS — Services Find Each Other by Name)*
> "Compose puts both containers on one project network with built-in DNS, which is why nginx can reach the API simply as backend port 5000."

* **`[STEP 48]`** *(Order — Health-Gated Startup)*
> "The depends_on condition makes the frontend wait until the backend's health check reports healthy."

* **`[STEP 49]`** *(Limit — Great on One Machine)*
> "Compose is excellent for development on one machine, but it does not spread containers across many servers or replace failed ones on other hosts. That gap is what Kubernetes fills."

---

## Slide 7: Publishing Ports and Pushing Images to a Registry
* **Visual State:** Slide header (*"Publishing Ports and Pushing Images to a Registry"*).

* **`[STEP 50]`** *(Port Publishing outer box)*
> "Let's look more closely at ports."

* **`[STEP 51]`** *(Terminal window: run backend alone)*
> "We can run just the API: docker container run, detached, removed on exit, named shop-api, with dash p 5000 colon 5000. Browsing to localhost port 5000 slash api slash products now shows the raw JSON catalog. Stop it with docker container stop."

* **`[STEP 52]`** *(HOST — Left Number)*
> "In a port mapping, the left number is the port on your laptop. Compose uses 8080 on the host for the storefront."

* **`[STEP 53]`** *(CONTAINER — Right Number)*
> "The right number is the port inside the container. If you don't map it, the port is reachable only on the container network — exactly how the backend stays private in Compose."

* **`[STEP 54]`** *(Publishing to a Registry outer box)*
> "A cluster node can't see images that exist only on your laptop, so we publish them to a registry."

* **`[STEP 55]`** *(Terminal window: login, tag, push)*
> "docker login authenticates. docker image tag adds a second name to each image that includes your Docker ID. docker image push uploads both images layer by layer."

* **`[STEP 56]`** *(Name — registry/namespace/repo:tag)*
> "Image names follow the pattern registry, namespace, repository, tag. When no registry host is given, Docker assumes Docker Hub. Tagging only adds a label — nothing is rebuilt."

* **`[STEP 57]`** *(Options — Other Registries)*
> "The same commands work with other registries, such as GitHub Container Registry, Amazon ECR, Google Artifact Registry or Azure Container Registry — you just include that registry's hostname in the image name."

---

## Slide 8: First Pods on a Local Cluster with kubectl
* **Visual State:** Slide header (*"First Pods on a Local Cluster with kubectl"*).

* **`[STEP 58]`** *(Classroom Recipe outer box)*
> "Now the main event: running the shopping app on Kubernetes with kubectl, the Kubernetes command-line client."

* **`[STEP 59]`** *(Terminal window: kubectl recipe)*
> "First, kubectl config current-context confirms which cluster we're talking to. Next, kubectl run backend creates a Pod from our backend image on port 5000 with the label app equals backend. kubectl expose pod backend creates a Service in front of that Pod. Then kubectl run frontend creates the nginx Pod on port 80. kubectl port-forward opens a tunnel from port 8080 on our laptop to port 80 in the frontend Pod, so browsing to localhost 8080 shows the store. kubectl get pods comma services lists what we created, and the two delete commands clean up."

* **`[STEP 60]`** *(What Each Object Does outer box)*
> "Let's unpack the objects we just made."

* **`[STEP 61]`** *(Pod)*
> "A Pod is the smallest unit Kubernetes schedules. It wraps one or more containers that share a network identity."

* **`[STEP 62]`** *(Service)*
> "The Service gives the API a stable name. Because we exposed a Pod called backend, the Service is also called backend — exactly the hostname nginx.conf forwards to. Without it, the frontend could not find the API."

* **`[STEP 63]`** *(Tunnel — port-forward Is for Testing)*
> "port-forward is a temporary tunnel for testing from your own machine. Real traffic reaches applications through Services and Ingress, which we cover in later units."

* **`[STEP 64]`** *(Note — The Repo Has No K8s Manifests)*
> "One honest note: the shopping-app repository contains Dockerfiles and a Compose file, but no Kubernetes manifests. These imperative commands are our classroom recipe. Declarative YAML Deployments come in the next unit."

---

## Slide 9: Local Kubernetes Labs: Docker Desktop and Minikube
* **Visual State:** Slide header (*"Local Kubernetes Labs: Docker Desktop and Minikube"*).

* **`[STEP 65]`** *(Docker Desktop outer box)*
> "Where does that practice cluster come from? Two popular options."

* **`[STEP 66]`** *(Enable — Settings → Kubernetes)*
> "In Docker Desktop on Windows or macOS, open Settings, choose Kubernetes and enable it. Docker Desktop installs a small cluster and configures kubectl to use it."

* **`[STEP 67]`** *(Context — docker-desktop)*
> "Its kubectl context is called docker-desktop. Make it a habit to check the current context before you create or delete anything."

* **`[STEP 68]`** *(Images — Use Pinned Tags)*
> "Use explicit version tags such as 1.0. If the tag is latest, or missing, Kubernetes defaults to pulling the image from the registry every time a container starts."

* **`[STEP 69]`** *(minikube outer box)*
> "minikube is the Kubernetes project's own local cluster tool and runs on Linux, macOS and Windows."

* **`[STEP 70]`** *(Terminal window: minikube lab)*
> "minikube start creates the cluster, minikube status reports on it, and kubectl get nodes shows a single node named minikube. Instead of pushing to Docker Hub, minikube image load copies our locally built images straight into the cluster. minikube dashboard opens a web UI, and minikube stop — or delete — shuts everything down."

* **`[STEP 71]`** *(Tip — Loaded Images Use Local Names)*
> "If you load images this way, use the local names in kubectl run — for example, image equals shop-backend colon 1.0 — rather than the Docker Hub name."

---

## Slide 10: Reading Pod Status and Fixing Common Failures
* **Visual State:** Slide header (*"Reading Pod Status and Fixing Common Failures"*).

* **`[STEP 72]`** *(What the STATUS Column Tells You outer box)*
> "Things will go wrong in the lab, so let's learn to read the signs. kubectl get pods shows a STATUS column."

* **`[STEP 73]`** *(Running 1/1)*
> "Running with one of one ready means the container started and is ready."

* **`[STEP 74]`** *(ContainerCreating)*
> "ContainerCreating usually means image layers are still downloading. Give it a few seconds."

* **`[STEP 75]`** *(ImagePullBackOff)*
> "ImagePullBackOff, or ErrImagePull, means the node cannot fetch the image: a typo in the name or tag, a private repository, or an image you forgot to push or load."

* **`[STEP 76]`** *(CrashLoopBackOff)*
> "CrashLoopBackOff means the container starts and then keeps exiting. With our app, a classic cause is creating the frontend before the backend Service exists: nginx can't resolve the hostname backend at startup, so it stops, and Kubernetes keeps restarting it."

* **`[STEP 77]`** *(Debugging Toolkit outer box)*
> "Here is a small toolkit for investigating."

* **`[STEP 78]`** *(Terminal window: get, describe, logs, describe service)*
> "get pods with dash o wide adds the node and Pod IP. describe pod shows the Events section, where pull and scheduling errors appear. kubectl logs shows a container's output — nginx errors for the frontend, Flask messages for the backend. And describe service backend shows an Endpoints line, confirming the Service has actually found the backend Pod's IP."

* **`[STEP 79]`** *(Habit — describe → Events → logs)*
> "Build the habit: describe, read the Events, then check the logs. Events explain platform problems; logs explain application problems."

---

## Slide 11: Thank You & Closing

* **`[STEP 80]`** *(Thank You! main card)*
> "Thank you. In this chapter we went from a cloned repository to two container images, a registry, and running Pods on a local cluster."

* **`[STEP 81]`** *(Q&A — Questions & Discussion box)*
> "The floor is open for questions on images, Compose, registries, kubectl or local clusters."

* **`[STEP 82]`** *(UP NEXT — How Clusters Work teaser box)*
> "Next, we look inside a Kubernetes cluster and compare the different ways to run one in production."

---

## Sources

- Shopping app repository (code, Dockerfiles, compose.yaml, README): https://github.com/aditya-karumbaiah/shopping-app
- Docker overview (images, containers, engine, registries): https://docs.docker.com/get-started/docker-overview/
- Dockerfile reference (EXPOSE, HEALTHCHECK, build cache): https://docs.docker.com/reference/dockerfile/
- Docker Compose documentation: https://docs.docker.com/compose/
- kubectl reference (run, expose, port-forward, logs, describe): https://kubernetes.io/docs/reference/kubectl/
- Kubernetes image pull policy defaults: https://kubernetes.io/docs/concepts/containers/images/
- Debugging Pods: https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/
- minikube start and image load: https://minikube.sigs.k8s.io/docs/start/ and https://minikube.sigs.k8s.io/docs/handbook/pushing/
- Docker Desktop Kubernetes: https://docs.docker.com/desktop/features/kubernetes/
