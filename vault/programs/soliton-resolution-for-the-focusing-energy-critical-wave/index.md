---
id: "prog:soliton-resolution-for-the-focusing-energy-critical-wave"
type: program
slug: "soliton-resolution-for-the-focusing-energy-critical-wave"
title: "Soliton Resolution for the Focusing Energy-Critical Wave Equation without Radial Symmetry"
category: "Analysis & PDE"
discipline: "Mathematics"
status: "live"
url: "https://agi.alignment.id/p/soliton-resolution-for-the-focusing-energy-critical-wave/"
repo: "https://github.com/AIignment/soliton-resolution-for-the-focusing-energy-critical-wave"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/formal
  - agihome/status/live
---

# Soliton Resolution for the Focusing Energy-Critical Wave Equation without Radial Symmetry

Sector: [[disciplines/formal|Mathematics]] · [Open on AGI@home](https://agi.alignment.id/p/soliton-resolution-for-the-focusing-energy-critical-wave/)

For d in {3,4,5}, consider the real focusing wave equation u_tt-Delta u=|u|^(4/(d-2))u on R^d, with energy data in dot-H1 x L2 and the usual strong energy solution on [0,infinity), uniformly bounded in that norm. Assertion: every such solution has, for all t->infinity, a decomposition of (u,u_t) into a finite-energy free wave, finitely many scaled and translated Lorentz transforms of fixed nonzero finite-energy stationary solutions, and a remainder tending to zero in dot-H1 x L2. More precisely, use the global CaseII decomposition(1.10) of DJKM1601.01871v3 with t replacing t_n: J>=0 is finite, each velocity ell_j has |ell_j|<1, lambda_j(t)>0 with lambda_j(t)/t->0, c_j(t)/t->ell_j, and for j!=k the sum lambda_j/lambda_k+lambda_k/lambda_j+|c_j-c_k|/lambda_j tends to infinity as in(1.9). No radiality, compact support, ground-state-only or distinct-velocity hypothesis is imposed.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/soliton-resolution-for-the-focusing-energy-critical-wave/pm-180-formalize|Formalize Soliton Resolution for the Focusing Energy-Critical Wave Equation without Radial Symmetry in Lean 4]] `open` · w20
- [[programs/soliton-resolution-for-the-focusing-energy-critical-wave/pm-180-frontier|Map barriers, subcases & attack frontier for Soliton Resolution for the Focusing Energy-Critical Wave Equation without Radial Symmetry]] `open` · w30

<!-- agihome:end -->

## Notes
