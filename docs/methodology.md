# Methodology Overview

The framework models adaptive data quality governance as a constrained Markov decision process.

## State

The state representation combines:

- data-quality indicators;
- drift measurements;
- model uncertainty;
- governance risk;
- remaining review capacity;
- recent governance history.

## Actions

The governance policy selects among operational and policy-management actions:

- accept;
- repair;
- quarantine;
- escalate;
- tighten threshold;
- relax threshold;
- retain policy.

## Reward

The operational reward favors usable, trustworthy data while penalizing:

- critical defect leakage;
- unnecessary quarantine;
- human-review burden;
- unstable governance changes.

## Constraints

Governance cost is modeled separately from operational reward. The constrained agent uses a reward critic, a governance-cost critic, and an adaptive Lagrange multiplier.

## Safety shield

A runtime shield evaluates proposed actions against governance requirements and can replace unsafe actions before execution.

## Human oversight

Low-confidence and high-risk decisions can be sent for expert review subject to a limited budget. Reviewer disagreement, noisy labels, correction, and oracle adjudication are evaluated explicitly.
