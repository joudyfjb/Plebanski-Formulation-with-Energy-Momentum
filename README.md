# Plebanski-Formulation-with-Energy-Momentum
Computational tools for studying and applying the Plebanski formulation of general relativity with energy–momentum, including self-dual variables, Kulkarni–Nomizu representation of matter couplings, and examples such as perfect fluids and the derivation of Reissner–Nordström spacetime from a spherically symmetric charged ansatz.

## Overview
This repository accompanies our paper on the incorporation of energy–momentum into the Plebanski formulation of general relativity.

The notebooks provide symbolic computations related to the construction and application of the Plebanski energy–momentum contribution by implementing algorithms to compute relavent self-dual variables. In particular, they show how the Plebanski matter source $T^i$ can be constructed from the Kulkarni–Nomizu (KN) product of the traceless energy–momentum tensor with the metric, as shown in the paper. 

For the mathematical background, definitions, and derivations, please refer to the accompanying paper (https://arxiv.org/abs/2606.20042).

## Contents
- `Gen_EM_Pleb.ipynb`  
   Template script for implementing the Plebanski formulation with energy–momentum contribution for general problems, given a metric ansatz and an energy–momentum tensor $T_{\mu \nu}$. It computes the required Plebanski variables and can be adapted to a wide range of gravity problems.

- `Perf_Fluid_Pleb.ipynb`  
  Example of applying the KN product construction to compute the Plebanski matter source $T^i$ from a perfect fluid energy–momentum tensor $T_{\mu \nu}$. This is an implementation of a specific example considered in Krasnov (https://arxiv.org/abs/0904.0423).

- `RN_Pleb.ipynb`  
  Application of the Plebanski formulation, using the KN product construction, to a spherically symmetric charged ansatz leading to the Reissner–Nordström spacetime. This notebook shows how the Plebanski variables are obtained; refer to the paper for the details on how to extract the solution to the field equations from the variables.

## Requirements
These files are compatible with SageManifolds version 10.6 or later (https://sagemanifolds.obspm.fr/).
