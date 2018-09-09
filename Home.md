Welcome to the k8s-homelab wiki!
#### Table of contents
1. [Kubernetes bare-metal setup](#k8ssetup)
2. [Secrets management ](#secrets)  
3. [CI/CD toolset](#cicd)  
<space><space> 3.1 [Gitea](#gitea) <br/>
<space><space> 3.2 [Drone](#drone)  

### 1. Kubernetes bare-metal setup <a name="k8ssetup"/>
Different tools exist for K8s cluster bootstrapping:
- **Kubeadm**: a toolkit for bootstrapping a best-practises Kubernetes cluster on existing infrastructure. Extensible and modular, it attempts to cover all the gaps an organisation does not want/cannot handle while allowing freedom to configure the rest.
- **Kops**: based on the Kubernetes API, the scope for `kops` is to automate full cluster operations: installation, reconfiguration and upgrades plus eventual cluster deletion. 
- **Kubespray**: 

### 2. Secrets management <a name="secrets"/>
### 3. CI/CD toolset <a name="cicd"/>
#### 3.1 Gitea <a name="gitea"/>
#### 3.2 Drone <a name="drone"/>
> Check if Drone cannot handle more than one source provider.

Drone executes every build inside a Docker container, so that every build environment - including plugins - is defined by a Docker image.
As opposed Jenkins use filesystem for mange job and config, Drone use sqlite

Click [here](https://github.com/drone/awesome-drone) for a curated list of resources.
Read [this](https://highops.com/insights/continuous-delivery-pipelines-gocd-vs-jenkins/) and [this](https://www.thoughtworks.com/insights/blog/how-do-i-do-cd-go-part-1-domain-model-concepts-abstractions) series of articles for a good understanding of what a CI/CD tool should be.