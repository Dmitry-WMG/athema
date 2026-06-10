# ATHEMA: Adaptive Thermal Metamaterials with Embedded Memory Architecture

## Overview

This repository contains COMSOL Multiphysics models developed within the ATHEMA project, which investigates adaptive thermal metamaterials with embedded thermal memory.

The central hypothesis of the project is that thermal transport pathways can be engineered to evolve in response to cumulative thermal and electrochemical exposure, creating structures that progressively adapt their heat-management behaviour throughout service life.

Unlike conventional thermal management systems, where thermal conductivity is assumed to be constant, the ATHEMA concept explores materials whose effective thermal transport properties depend on their previous thermal history.

The underlying constitutive concept may be expressed as:

_k = k(M)_

where:

- (k) is the effective thermal conductivity,
- (M) is a memory-state variable describing previous thermal exposure.

---

## Scientific Motivation

Modern battery systems, power electronics, and other high-power technologies increasingly suffer from localised thermal hotspots, which accelerate degradation and reduce operational lifetime.

Current thermal management systems rely on static architectures and fixed heat-transfer pathways. ATHEMA investigates an alternative approach in which thermal pathways evolve through material adaptation, creating history-dependent heat transport.

The project combines concepts from:

- thermal metamaterials,
- transformation thermotics,
- adaptive materials,
- responsive conductive networks,
- topology optimisation,
- multiphysics modelling,
- advanced manufacturing.

---

## Model Description

The COMSOL model investigates adaptive heat transport within a thermal metamaterial architecture.

The model includes:

- transient heat transfer,
- localised heat generation,
- memory-state evolution,
- conductivity modification,
- adaptive heat-flow pathways.

The thermal memory effect is represented using a state variable (M) governed by:

\frac{dM}{dt} = \alpha H(T-T_c)(T-T_c) - \frac{M}{\tau_r}

where:

- (T) is temperature,
- (T_c) is the activation temperature,
- (\alpha) controls memory formation,
- (\tau_r) controls memory retention.

The effective thermal conductivity is modified according to:

_k(M)=k_0(1+\beta M)_

where:

- (k_0) is the initial thermal conductivity,
- (\beta) controls memory sensitivity.

This framework allows investigation of history-dependent thermal transport and evolving heat-flow pathways.

---

## Current Capabilities

The current model supports:

- transient thermal analysis,
- cyclic heating and cooling,
- hotspot evolution,
- thermal memory formation,
- adaptive thermal conductivity,
- comparison between conventional and memory-enabled architectures.

---

## Future Development

Planned developments include:

- anisotropic thermal conductivity tensors,
- topology optimisation,
- electrochemical coupling,
- swelling-induced conductivity evolution,
- AI-assisted inverse design,
- battery module integration,
- hybrid thermal-memory material architectures.

---

## Software Requirements

- COMSOL Multiphysics
- Heat Transfer Module
- Mathematics Module (ODEs and DAEs)

Optional future modules:

- Optimisation Module
- Structural Mechanics Module
- Battery Design Module

---

## Citation

If you use this model in academic work, please cite Dmitry Isakov (d.isakov@warwick.ac.uk).

---

## Licence

This repository is provided for research and educational purposes.
