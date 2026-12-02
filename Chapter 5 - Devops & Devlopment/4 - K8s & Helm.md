# Container Orchestration Foundations: Kubernetes & Helm

Before deploying production-grade services, it is important to understand how container orchestration works.

This module introduces Kubernetes and Helm as the standard tools for managing containerized applications at scale.

The goal is to understand *how systems are deployed, configured, and managed*, and to gain hands-on experience using real-world labs.

---

### ⏳ Timeline  
Estimated Duration: 2 Days  

**Day 0.5 – Theory & Concepts**  
- Kubernetes core architecture    
- Helm fundamentals and packaging
- Introduction to GitOps

**Day 1.5 – Hands-On Labs**  
- Kubernetes practical labs  
- Helm chart deployment  
- Debugging and inspection
- K8s & Openshift Concepts  

---

### 📚 Resources  
Use the resources below as your primary reference:

- [Kubernetes Documentation](https://kubernetes.io/docs/)  
- [Helm Documentation](https://helm.sh/docs/)  
- [OpenShift Documentation](https://docs.openshift.com/)
- [K8s & Openshift Concepts.md](https://github.com/netagolani/Onboarding-Newbies/blob/refactor/openshift/Chapter%204%20-%20Devops%20%26%20Devlopment/assets/K8s%20%26%20Openshift%20Concepts.md) - Must Knows

---

# Day 1 – Kubernetes & Helm Concepts

### ❓ Guide Questions

1. What is Kubernetes, and what problems does it solve compared to running containers manually on vm?  

Kubernetes is a container orchestration platform that automates the deployment, management, and scaling of containerized applications.
It eliminates the manual steps required to configure and run applications or allocate resources.

Kubernetes is focused on container orchestration - compared to running containers manually on VMs, K8S operates at the infrastructure level, managing how containers are deployed, scaled, and maintained across clusters of machines.
It also schedules containers based on available resources, monitors application health, restarts failed containers, and handles networking so distributed applications continue running smoothly.

2. Describe the main Kubernetes components and architecture.  
   Include: cluster, nodes, control plane, kubelet, API server, etcd, controllers.

The 2 main components of a Kubernetes cluster are the control plane, which coordinates the nodes, and the worker nodes [which run container pods], which function in a master-slave architecture.

The control plane is built from:
- An API server - the front end for the Kubernetes control plane.
The main implementation of a Kubernetes API server is kube-apiserver, which can scale horizontally.
- etcd - Consistent and highly available key-value store used as Kubernetes' backing store for all cluster data.
- A Scheduler - watches for newly created Pods with no assigned node, and selects a node for them to run on.
- A Controller Manager - runs controller processes.
Each controller is a separate process, but they are all compiled into a single binary and run in a single process for simplicity; these include:
   - Node controller - notices and responds when nodes go down.
   - Job controller - watches for Job objects that represent one-off tasks, then creates Pods to run those tasks to completion.
   - ServiceAccount controller - creates default ServiceAccounts for new namespaces.
   - Node controller - checks the provider to determine if a node has been deleted in the cloud after it stops responding.
   - Service controller - For creating, updating, and deleting provider load balancers.

The node is built from:
- kubelet - runs on each node in the cluster.
It makes sure that containers are running “healthily” in a Pod.
The kubelet only manages Kubernetes-created containers.
- kube-proxy  - a network proxy that maintains network rules on nodes.
It uses the operating system packet filtering layer if there is one and it's available; otherwise, it forwards the traffic itself.
- Container runtime - responsible for managing the execution and lifecycle of containers within the Kubernetes environment.

3. You deploy a deployment specifying replicas: 3 to your cluster, but a node crash reduces the running pods to 2. How does the Kubernetes Controller Manager detect and resolve this discrepancy between the manifest and the cluster? (include `declarative manifest`, `reconciliation` and `controller managers` in your answer)

The Kubernetes controller continuously monitors node heartbeats.
If a node stops sending heartbeats, the controller identifies it as unresponsive and initiates the necessary recovery and resource-cleanup procedures.

It also operates through a reconciliation loop, continuously comparing the desired state defined in the declarative manifest with the cluster's actual state.
For example, if the manifest specifies 3 replicas but only 2 are currently running, the controller detects the discrepancy and creates an additional Pod to restore the desired replica count.

The kube-controller-manager is a critical component of the Kubernetes control plane.
It runs the various controllers responsible for continuously monitoring and maintaining the cluster's desired state.

4. What is Helm, and why is it used?  
   Explain charts, values.yaml, templating, and how Helm simplifies deployments.

Helm is a package manager for Kubernetes that makes it easy to deploy multipliable applications on a Kubernetes cluster.
It’s used because doing it just through Kubernetes is both hard to understand and hard to configure.

Helm charts are a collection of files that describe a Kubernetes cluster’s resources and package them together as an application.
They comprise three basic components: 
- The chart - `Chart.yaml` defines the application metadata like name, version, dependencies, etc.
- Values - `values.yaml` sets values, which is how you will set variable substitutions for reusing your chart
- The templates directory - `templates/` houses your templates and combines them with the values set in your values.yaml file to create manifests
- The charts directory - `charts/` stores any chart dependencies you define in Chart.yaml and reconstructs with helm dependency build or helm dependency update.

5. What is GitOps? Compare GitOps to DevOps. What is ArgoCD? Describe the basics operations in ArgoCD. Describe what is Iac and why do we need to use it? 

GitOps is a set of practices for managing infrastructure and application configurations to expand upon existing processes and improve the application lifecycle.
It uses Git repositories as a single source of truth.

GitOps gives you tools and a framework to take DevOps practices, like collaboration, CI/CD, and version control, and apply them to infrastructure automation and application deployment, as well as to platform engineering practices like internal developer platforms.

Argo CD: A declarative continuous delivery tool for Kubernetes. It allows development teams to deploy and manage applications without needing full knowledge of Kubernetes and full access to the Kubernetes system. By monitoring running applications, ArgoCD ensures that your applications do not fall out of sync with your desired state. 

Infrastructure as Code (IaC) is an automated approach to managing and provisioning IT infrastructure.

With IaC, you define your infrastructure specifications in configuration files.
This makes it easier to edit and distribute configurations at scale, while making sure you provision the same environment every time.
By codifying and documenting your configuration specifications, IaC aids configuration management and helps you avoid undocumented, ad hoc configuration changes.
IaC paves the way tforfaster scaling and flexibility.
You can release applications to production faster and spin up, scale, and take down infrastructure frequently.
IaC makes all of this possible while improving consistency and reducing errors that can happen with manual configuration.

שאלות סקילה 88961298219612983892731873218973219872318979
איך שולטים בסדר בdocker compose אם בכלל אפשר
depends_on:

מה בתכלס מרים את הcontainer על השרת בK8S
Also the kubelet 😔

Scheduler חוקים - איך הוא יודע לאן לשלוח pod - לאיזה node
You can customize the behavior of the kube-scheduler by writing a configuration file and passing its path as a command line argument.

האם אפשר יותר מcontainer 1 על Pod ואם כן למה [no compose]
Kubernetes Multicontainer Pods

איזה עוד שדות יש בpod
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80


מה מריץ pod חוץ מdeployment
Service, PV, ingress; it’s like Linux where everything is a file, but here everything is a pod. 

מה זה PV, מה זה PVC, מה הקשר בינהם ואיך מגדירים אחסון לpod
PersistentVolume is a piece of storage in the cluster that has been provisioned by an administrator or dynamically provisioned using StorageClasses.
PersistentVolumeClaim is a user's request for and claim to a persistent volume.
PVs are resources in the cluster. PVCs are requests for those resources and also act as claim checks to the resource.

מה זה access mode
Access Modes define how a PersistentVolume can be mounted by nodes and accessed by Pods for reading and writing.
The access modes are:
ReadWriteOnce: The volume can be mounted as read-write by a single node; it can allow multiple pods to access (read from or write to) that volume when the pods are running on the same node. For single pod access, please see ReadWriteOncePod.
ReadOnlyMany: The volume can be mounted as read-only by many nodes.
ReadWriteMany: The volume can be mounted as read-write by many nodes.
ReadWriteOncePod: The volume can be mounted as read-write by a single Pod.
Use ReadWriteOncePod access mode if you want to ensure that only one pod across the whole cluster can read that PVC or write to it.

איך מנגישים port החוצה בk8s - ללמוד על הסוגים של האובייקט
Services expose an application running in your cluster behind a single outward-facing endpoint, even when the workload is split across multiple backends.
Types:
ClusterIP
Exposes the Service on a cluster-internal IP.
Choosing this value makes the Service only reachable from within the cluster.
This is the default service.
You can expose the Service to the public internet using an Ingress or a Gateway.
NodePort
Exposes the Service on each Node's IP at a static port.
To make the NodePort available, Kubernetes sets up a cluster IP address.
LoadBalancer
Exposes the Service externally using an external load balancer.
Kubernetes does not directly offer a load balancing component; you must provide one.
ExternalName
Maps the Service to the contents of the externalName field.
The mapping configures your cluster's DNS server to return a CNAME record with that external hostname value.
No proxying of any kind is set up.

מה זה configmap
A ConfigMap is an API object used to store non-confidential data in key-value pairs.
Pods can consume ConfigMaps as environment variables, command-line arguments, or as configuration files in a volume.

מה זה secret
A Secret is an object that contains a small amount of sensitive data, such as a password, token, or key.
Using a Secret means that you don't need to include confidential data in your application code.

מה זה rolebindng
RoleBinding references a role, but does not contain it.
It can reference a Role in the same namespace or a ClusterRole in the global namespace.
It adds who information via Subjects and namespace information about which namespace it exists in.
RoleBindings in a given namespace only have effect in that namespace.

מה זה RBAC
Role-based access control (RBAC) regulates access to computer or network resources based on users' roles within your organization.

מה זה namespace
Namespaces provide a mechanism for isolating groups of resources within a single cluster.
Names of resources need to be unique within a namespace, but not across namespaces.


מה זה charts.yaml
Chart.yaml defines the application metadata like name, version, dependencies, etc. 

איך מריצים helm
Helm upgrade?

אלגוריתנים לעדכון pod בk8s
Rollout - all pods are updated at once
Rolling Update - gradual replacement

Update version command in Helm
Helm upgrade

למה ArgoCD - רמז gitops
GitOps: Argo CD is built around the GitOps methodology, where Git repositories serve as the source of truth for the desired state of applications. Changes to the desired state are made through Git commits, which Argo CD then syncs to the Kubernetes clusters.

מה נמצא בrepo
argoCD looks like a helm repo: charg.yaml, values.yaml, .helmignore, templates/, and charts/

איזה פעולות אפשר לעשות בargo
Define: Users define application manifests and configuration in a Git repository.
Deploy: Argo CD pulls the desired state from the repository and deploys it to the target Kubernetes cluster.
Monitor: Argo CD continuously monitors the live state of the application and compares it with the desired state.
Sync: If a change in the desired state (deviation) is detected, Argo CD automatically or manually syncs the application to bring it back to that state.



סקילה אבל מאתמול אני חפשן מסתבר
Container runtime
The container runtime is responsible for managing the execution and lifecycle of containers within the Kubernetes environment.
It does so in the following steps: [I MADE UP THE 4 LETTER NAMES]
- RECV - The container runtime is asked to create a new container instance with a reference to where the container image can be retrieved, as well as a unique identifier.
- VALD - The container runtime reads and validates the container image's configuration.
- STUP - Next, the namespace and mount points are created, and any quotas are applied while unpacking and merging the container image layers.
This way, the container's file system is in place and ready to go.
- STRT - Then the start is issued, which launches a new process with its root filesystem set to the mount point that was created in the previous step so that the container can only see those specific files and can only operate within the specified quotas and security policies.
- STOP - A stop can be issued to shut down the running container instance.
- SDWN - The final step that can be performed is to delete the container instance, which will remove all references to the container and clean up the file system.

Node selector
The node selector provides a simple way to schedule pods on nodes with particular labels.
It allows you to set simple scheduling rules to ensure workloads run on nodes matching their needs.
It’s really useful in:
- Assigning workloads to specialized hardware
- Running workloads separated by environments
- Applying security and regulatory policies

Taint וtoleration
Node affinity is a property of Pods that attracts them to a set of nodes. Taints are the opposite - they allow a node to repel a set of pods.
Tolerations are applied to pods - they allow the scheduler to schedule pods with matching taints.


Taints and tolerations work together to ensure that pods are not scheduled onto inappropriate nodes.

Sidecontainer
Sidecar containers are the secondary containers that run along with the main application container within the same Pod, they’re used to enhance or to extend the functionality of the primary app container by providing additional services, or functionality such as logging, monitoring, security, or data synchronization, without directly altering the primary application code.

Example: A web application that requires a local web-server; the local web-server is a sidecar, and the web application itself is the app container.

Init container
Init containers are specialized containers that run before app containers in a Pod.
Init containers can contain utilities or setup scripts not present in an app image.

Init containers can run with a different view of the filesystem than app containers in the same Pod, meaning they can be given access to Secrets that app containers cannot access.
Because init containers run to completion before any app containers start, init containers offer a mechanism to block or delay app container startup until a set of preconditions are met.
Init containers can securely run utilities or custom code that would otherwise make an app container image less secure.

Kubernetes implements sidecar containers as a special case of init containers; sidecar containers remain running after Pod startup.

למה יש labels בpod ולמה זה חשוב
Labels are key/value pairs that are attached to objects such as Pods.
Labels are intended to be used to specify identifying attributes of objects that are meaningful and relevant to users.
Labels can be attached to objects at creation time and subsequently added and modified at any time.
Each Key must be unique for a given object.
Labels enable users to map their own organizational structures onto system objects in a loosely coupled fashion, without requiring clients to store these mappings.

למה replicaset ולא deployment
A ReplicaSet's purpose is to maintain a stable set of replica Pods running at any given time; usually, you define a Deployment and let that Deployment manage ReplicaSets automatically.

A ReplicaSet ensures that a specified number of Pod replicas are running at any given time.
However, a Deployment is a higher-level concept that manages ReplicaSets and provides declarative updates to Pods along with a lot of other useful features.
They are useful when you require custom update orchestration or don't require updates at all.

Serviceaccount
A service account is a type of non-human account that, in Kubernetes, provides a distinct identity in a Kubernetes cluster.
Application Pods, system components, and entities inside and outside the cluster can use a specific ServiceAccount's credentials to identify as that ServiceAccount.
This identity is useful in various situations, including authenticating to the API server or implementing identity-based security policies.
The main use case of ServiceAccounts is inter-Kubernetes component communication [e.g., pod-api server, external services, auth to cluster].

איזה אלגוריתם משומש בsecret
Base64 Encoding
Possible Alternatives:
- KMS Provider - External key management.
- AESCBC Provider - Manual key management.
- Secretbox Provider: Manual key management.
- Identity Provider: Testing only.
- Configurable Encryption: Allows combining multiple encryption methods for flexible and layered security.

למה secret זה לא אבטחתי כל כך
BASE 64??????????????????
https://gchq.github.io/CyberChef/#recipe=To_Base64('A-Za-z0-9%2B/%3D')&input=VGhpcyBpcyBhIHNlY3JldCBtZXNzYWdlIEkgZW5jcnlwdGVkIGluIGJhc2U2NA
https://gchq.github.io/CyberChef/#recipe=From_Base64('A-Za-z0-9%2B/%3D',true,false)&input=VkdocGN5QnBjeUJoSUhObFkzSmxkQ0J0WlhOellXZGxJRWtnWlc1amNubHdkR1ZrSUdsdUlHSmhjMlUyTkE

למה כן להשתמש בsecret
Kubernetes secrets allow you to protect your password by controlling access to the secret, instead of by encrypting it.
- Secrets can only be accessed by those in the same namespace.
- Secrets have permissions like any other file, so you choose who has access to them.
- They are only sent to pods whenever required, not before.
- They're not written to local disk storage.

למה statefulset ולא deployment
A StatefulSet runs a group of Pods and maintains a sticky* identity for each of those Pods.
This is useful for managing applications that need persistent storage or a stable, unique network identity.
StatefulSet is the workload API object used to manage stateful applications.
* Sticky: A client’s requests consistently reach the same pod as long as that pod remains available.

It gives the advantages of a Deployment in managing Pods that are based on an identical container spec; however, it also provides the “stickiness” we talked about earlier.
Each pod has a persistent identifier that it maintains across any rescheduling.

מה קורה לpod אחרי job - איזה status
Succeeded 

מה קורה אם מעלים script על deployment
The pod will enter a crash loop where it runs the script, succeeds, exits with exit code 0, but the pod will be marked as failed and will be restarted.

איפה מגדירים אחסון ואיך חולקים PV
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-volume-name
  labels: 
    storage-tier: standard
spec:
  capacity:
    storage: LIMITMi
  accessModes:
    - ACCESS-MODE-POLICY
  persistentVolumeReclaimPolicy: Retain 
  hostPath:
      path: DIRECTORYPOLICY

You can share a PV, but it’s required that its access mode is either ReadWriteOnce, ReadOnlyMany, or ReadWriteMany.

AccessMode
Access modes in Kubernetes define how nodes and pods can access a Persistent Volume; these modes are crucial for setting up the correct storage access patterns for our applications.

RBAC ואיך זה עובד
Role-based access control (RBAC) is a model for authorizing end-user access to systems, applications, and data based on a user’s predefined role.
For example, a security analyst can configure a firewall but can’t view customer data, while a sales rep can see customer accounts but can’t touch firewall settings.

It works like this:
- Each user is assigned one or more roles.
- User roles are assigned permissions.
- Users gain access to permissions by being active members of a role.

דנדוש - איך הבאת לי הרשאות
מצא מה המשתמש שלי
ליצור role לnamespace המתאים
ליצור rolebinding

Sync בagro ואיך מגדירים את זה
ArgoCD provides several synchronization strategies that determine how the desired state in Git is reflected in your Kubernetes cluster. In this When ArgoCD detects a new version of your application in Git, it handles synchronization in one of two ways:
- Automatic Synchronization: ArgoCD immediately applies changes by updating or creating new resources in the target Kubernetes cluster.
- Manual Synchronization: ArgoCD identifies changes in Git but waits for a manual trigger via the UI (by clicking the Synchronize button) or the CLI before updating the cluster.

ABAC והאם זה קיים בargo
Attribute-based access control (ABAC), also known as policy-based access control for IAM, defines an access control paradigm whereby a subject's authorization to perform a set of operations is determined by evaluating attributes associated with the subject, object, requested operations, and, in some cases, environment attributes.

No, no ABAC in Argo, sorry F.😔

Liveness probe
The Liveness Probe determines whether a container is still running.
If a container fails the liveness check, Kubernetes will restart the container.

App of apps
The App of Apps pattern uses a single Argo CD Application to manage many other Argo CD Applications.
It enables modular, scalable, and environment-specific deployment structures.

Application set
ApplicationSet provides a more scalable way to define and manage applications in Argo CD.
ApplicationSet lets you deploy multiple applications across multiple clusters.
It simplifies the management and makes it easier to handle a large number of applications and clusters.



---

# Day 2 – Hands-On Labs (Kubernetes & Helm)

### ⚠️ Important

There are **two versions of this exercise**:

- Internal lab (provided by the team)  
- External lab (public platforms)  

👉 **You must ask your mentor which version you are required to complete before starting.**

---

## 🧪 Lab Tasks (External Option)

### Kubernetes Core Practice

👉 Start here:  
- [KillerCoda Kubernetes Labs](https://killercoda.com/kubernetes)

**You must complete the following scenarios:**

- Kubernetes Basics  
- Kubernetes Pods  
- Kubernetes Deployments  

---

### 🎯 Required Skills (Must Demonstrate)

During the labs, you must perform:

- Deploy an application (nginx or similar)  
- Expose it using a Service  
- **Scale the deployment (replicas up/down)**  
- **Perform a Rolling Update (change image/version)**  
- Inspect logs and running pods  

---

### Helm Hands-On Lab

👉 Helm practice:  
- [KillerCoda Helm Labs](https://killercoda.com/helm)

Tasks:

- Install a Helm chart  
- Modify values.yaml  
- Perform upgrade  
- Uninstall release  

---

## 🔄 Alternatives

Assignment: Compare two Kubernetes deployment approaches:

- Helm Charts vs Raw Kubernetes YAML manifests

Deliverable:
- 1–2 sentences comparison  
- Include a real-world use case for each  

Goal:
Understand the trade-offs between templated/package-based deployments and manual resource definitions.

---

## 🎯 User Story & Scenario

Assignment: Describe a real-world Kubernetes deployment using Helm.

Deliverable (2 paragraphs):

- Describe a service (e.g., API) deployed to Kubernetes  
- Explain how deployment is managed using Helm (chart, values.yaml, releases)  
- Describe how Helm helps manage environments (dev/staging/prod) and simplifies updates (e.g., rolling upgrades)  

---

## 🎯 Deliverable

By the end of this module, you should have:

- Completed the assigned labs (internal or external, per mentor decision)  
- Successfully deployed and exposed an application in Kubernetes  
- Demonstrated scaling and rolling updates  
- Used Helm to install and manage an application  
- Demonstrated ability to inspect and debug workloads 
