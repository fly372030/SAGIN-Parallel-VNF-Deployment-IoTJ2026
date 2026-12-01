# SAGIN-Parallel-VNF-Deployment-IoTJ2026
Official project page for IEEE IoT Journal (2026) paper: Joint Optimization of Parallel VNF Deployment and Traffic Allocation Under Load-Induced Service Degradation in SDN/NFV-Enabled Space–Air–Ground Integrated Networks (SAGIN).
# Joint Optimization of Parallel VNF Deployment and Traffic Allocation Under Load-Induced Service Degradation in SDN/NFV-Enabled Space–Air–Ground Integrated Networks

[![IEEE IoTJ](https://img.shields.io/badge/IEEE%20IoT%20Journal-Early%20Access-blue)](https://doi.org/10.1109/JIOT.2026.3748154)
[![DOI](https://img.shields.io/badge/DOI-10.1109%2FJIOT.2026.3748154-green)](https://doi.org/10.1109/JIOT.2026.3748154)

Official project page for the paper **"Joint Optimization of Parallel VNF Deployment and Traffic Allocation Under Load-Induced Service Degradation in SDN/NFV-Enabled Space–Air–Ground Integrated Networks"**, published in *IEEE Internet of Things Journal* (Early Access, Oct. 2026).

## Overview

In SDN/NFV-enabled **Space–Air–Ground Integrated Networks (SAGINs)**, Service Function Chains (SFCs) are provisioned by sharing Virtual Network Function Instances (VNFIs) across multiple IoT services. However, existing joint VNF deployment and traffic allocation studies typically overlook **processing-load-induced service degradation**: as aggregate traffic increases, VNFI utilization rises, degrading its effective-service capability and increasing processing delay.

To address this gap, we formulate a **mixed-integer nonconvex program (MINCP)** that minimizes total deployment cost subject to resource-capacity, effective-service, and end-to-end latency constraints, incorporating a degradation-aware load-service coupling model.

## Proposed Algorithms

We design two degradation-aware alternating optimization algorithms that alternate between **traffic-splitting updates** (for QoS feasibility) and **discrete deployment/mapping updates** (for cost reduction):

*   **DAAO-AOA**: Uses an Adaptive Outer-Approximation (AOA) discrete update to achieve high solution quality.
*   **DAAO-GRLS**: Employs a Greedy-Repair-Local-Search (GRLS) discrete update to significantly improve scalability.

## Key Experimental Results

*   **Deployment Cost Reduction**: Achieves **25.31% – 47.26%** lower deployment cost compared with baseline algorithms while maintaining high QoS feasibility.
*   **Runtime Efficiency**: **DAAO-GRLS** reduces running time by **53.23% – 78.54%**.

## Citation

If you find this work helpful for your research on SAGIN, VNF deployment, or SFC provisioning, please cite:

```bibtex
@ARTICLE{11755963,
  author={Zhang, Pengfei and Liu, Feng},
  journal={IEEE Internet of Things Journal}, 
  title={Joint Optimization of Parallel VNF Deployment and Traffic Allocation Under Load-Induced Service Degradation in SDN/NFV-Enabled Space–Air–Ground Integrated Networks}, 
  year={2026},
  volume={},
  number={},
  pages={1-1},
  keywords={Delays;Joining processes;Costing;Loading;Algorithms;Internet of Things;Degradation;Modeling;Optimization;Virtual links;Space-air-ground integrated networks;service function chains;VNF deployment;load-induced service degradation;traffic allocation},
  doi={10.1109/JIOT.2026.3748154}}
