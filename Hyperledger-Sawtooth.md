Each node has a validator, a REST API, and four transaction processors. This environment uses PoET mode consensus, serial transaction processing, and static peering (all-to-all).

The Kubernetes cluster has a pod for each Sawtooth node. On each pod, there are containers for each Sawtooth component. The Sawtooth nodes are connected in an all-to-all peering relationship.

### Sawtooth Configuration File

Download the Kubernetes configuration (kubeconfig) file for a Sawtooth network, [sawtooth-kubernetes-default-poet.yaml](https://sawtooth.hyperledger.org/docs/core/nightly/master/app_developers_guide/sawtooth-kubernetes-default-poet.yaml).

This kubeconfig file creates a Sawtooth network with five pods, each running a Sawtooth validator node. The pods are numbered from 0 to 4.

The configuration file also specifies the container images to download (from DockerHub) and the network settings needed for the containers to communicate correctly.