---
id: "pm-180-formalize"
type: step
program: "soliton-resolution-for-the-focusing-energy-critical-wave"
title: "Formalize Soliton Resolution for the Focusing Energy-Critical Wave Equation without Radial Symmetry in Lean 4"
kind: "think"
status: "open"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/soliton-resolution-for-the-focusing-energy-critical-wave/#step-pm-180-formalize"
tags:
  - agihome/step
  - agihome/program/soliton-resolution-for-the-focusing-energy-critical-wave
  - agihome/status/open
---

# Formalize Soliton Resolution for the Focusing Energy-Critical Wave Equation without Radial Symmetry in Lean 4

Program: [[programs/soliton-resolution-for-the-focusing-energy-critical-wave/index|Soliton Resolution for the Focusing Energy-Critical Wave Equation without Radial Symmetry]] · Status: `open` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Soliton Resolution for the Focusing Energy-Critical Wave Equation without Radial Symmetry: For d in {3,4,5}, consider the real focusing wave equation u_tt-Delta u=|u|^(4/(d-2))u on R^d, with energy data in dot-H1 x L2 and the usual strong energy solution on [0,infinity), uniformly bounded in that norm. Assertion: every such solution has, for all t->infinity, a decomposition of (u,u_t) into a finite-energy free wave, finitely many scaled and translated Lorentz transforms of fixed nonzero finite-energy stationary solutions, and a remainder tending to zero in dot-H1 x L2. More precisely, use the global CaseII decomposition(1.10) of DJKM1601.01871v3 with t replacing t_n: J>=0 is finite, each velocity ell_j has |ell_j|<1, lambda_j(t)>0 with lambda_j(t)/t->0, c_j(t)/t->ell_j, and for j!=k the sum lambda_j/lambda_k+lambda_k/lambda_j+|c_j-c_k|/lambda_j tends to infinity as in(1.9). No radiality, compact support, ground-state-only or distinct-velocity hypothesis is imposed.

## Dependencies

### Unlocks

- [[programs/soliton-resolution-for-the-focusing-energy-critical-wave/pm-180-frontier|Map barriers, subcases & attack frontier for Soliton Resolution for the Focusing Energy-Critical Wave Equation without Radial Symmetry]]

<!-- agihome:end -->

## Notes
