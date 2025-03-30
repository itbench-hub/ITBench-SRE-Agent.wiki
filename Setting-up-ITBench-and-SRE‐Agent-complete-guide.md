## Overview
This is a two component system. The first component is ITBench, a simulated application environment into which faults are injected. This component can be run either locally or remotely. The second component is SRE-Agent, an agent designed to diagnosis and remediate the problems in the ITBench. The agent is typically run locally using docker, but can also be run on a VM.  

### This guide covers how to setup ITBench on a RHEL VM and access it from a local machine.

## Clone Repos
ITBench
```bash
git clone git@github.com:IBM/ITBench-Scenarios.git
```
SRE-Agent
```bash
git clone git@github.com:IBM/ITBench-SRE-Agent.git
```
  
## ITBench (Setup on RHEL VM)
Follow the setup instructions [here](https://github.com/IBM/ITBench-Scenarios/tree/main/sre#readme). In the [local cluster](https://github.com/IBM/ITBench-Scenarios/tree/main/sre#local-cluster) section follow the guide for setting up on RHEL.

## SRE-Agent (Setup on local machine)
For just running the agent as-is follow the setup instructions [here](https://github.com/IBM/itbench-sre-agent?tab=readme-ov-file#running-with-dockerpodman).  
For development follow the setup instructions [here](https://github.com/IBM/itbench-sre-agent?tab=readme-ov-file#development-setup-instructions).
