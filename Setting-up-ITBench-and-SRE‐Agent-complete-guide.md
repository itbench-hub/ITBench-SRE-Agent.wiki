## Overview
This is a two component system. The first component is ITBench, a simulated application environment into which faults are injected. This component can be run either locally or remotely. A local cluster can also be create on a VM and used remotely. The second component is SRE-Agent, an agent designed to diagnosis and remediate the problems in the ITBench. The agent is typically run locally using docker, but can also be run on a VM.  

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
Follow the setup instructions [here](https://github.com/IBM/ITBench-Scenarios/tree/main/sre#readme)

## SRE-Agent Setup
Follow the setup instructions [here](https://github.com/IBM/itbench-sre-agent#readme)
