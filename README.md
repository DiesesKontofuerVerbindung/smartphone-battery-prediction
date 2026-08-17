# Reduced-Order Electro-Thermal-Ageing Framework for Battery Prediction

A public portfolio overview of my research project on predicting lithium-ion battery behaviour under smartphone-like dynamic loads.

## Research question

How can we build a compact but physically meaningful model that connects:

```text
Dynamic usage pattern
        ↓
Battery electrochemical response
        ↓
Temperature variation
        ↓
Ageing-related drift
        ↓
Runtime and voltage prediction
```

## Overview

This project develops a reduced-order electro-thermal-ageing framework for lithium-ion battery prediction.

The framework combines:

- an adaptive electrochemical backbone;
- dynamic load coupling;
- temperature-aware modelling;
- ageing-aware state correction;
- lightweight residual refinement for prediction improvement.

The goal is not to reproduce every microscopic battery mechanism, but to build an interpretable prediction framework that connects physical understanding with practical device-level questions.

## Data sources

The research uses public battery datasets with different roles:

- CALCE battery data for electrochemical and temperature-related modelling;
- Oxford Battery Degradation Dataset for ageing-oriented validation.

## Evaluated tasks

The framework was evaluated for:

- terminal-voltage prediction;
- time-to-empty estimation;
- cutoff behaviour;
- low-state-of-charge prediction;
- temperature-conditioned robustness;
- ageing-related prediction drift.

## Key idea

A battery is not simply a percentage number on a phone screen. Behind that number is a changing physical system influenced by workload, temperature, and history.

This project explores how computational models can connect hidden physical processes with everyday user experience.

## Public-repository scope

This repository contains a research summary only.

It does not include:

- private research code;
- raw datasets;
- processed experimental data;
- parameter files;
- scripts required for full reproduction.

For academic reference, please refer to the associated publication materials.

---

**Focus:** data science · scientific machine learning · battery modelling · predictive systems
