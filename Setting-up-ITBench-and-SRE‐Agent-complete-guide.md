## Overview
This is a two component system. The first component is ITBench, a simulated application environment into which faults are injected. This component can be run either locally or remotely. A local cluster on a VM and used remotely. The second component is SRE-Agent, an agent designed to diagnosis and remediate the problem in the bench. The agent is typically run locally using docker, but can also be run on a VM.  
  
## Requirements
[Homebrew (Mac only)](https://brew.sh/)  
[Python 3.12.9](https://www.python.org/downloads)  
[Helm 3.16](https://helm.sh/docs/intro/install)  
[Kubectl](https://kubernetes.io/docs/tasks/tools)  

## Clone Repos
ITBench
```bash
git clone git@github.com:IBM/ITBench-Scenarios.git
```
SRE-Agent
```bash
git clone git@github.com:IBM/ITBench-SRE-Agent.git
```
  
## ITBench Setup
### Create a local or remote cluster
[Mac](https://github.com/IBM/ITBench-Scenarios/blob/main/sre/local_cluster/README.md)  
[RHEL](https://github.com/IBM/ITBench-Scenarios/blob/main/sre/local_cluster/README_RHEL.md)
