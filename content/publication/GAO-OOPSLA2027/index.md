---
title: 'Operator-Valued Generating Functions for Classical-Quantum Programs'
featured: true
draft: false

authors:
  - Minbo Gao
  - Bohan Ma
  - Tianshi Yu
  - Mingshuai Chen
  - Jianwei Yin
  - Li Zhou
author_notes:
  - ''
  - ''
  - ''
  - ''
  - ''
  - 'Corresponding author'

# Use the SPLASH start date for ordering until the PACMPL issue appears.
date: '2027-10-10T00:00:00Z'
publishDate: '2026-12-18T00:00:00Z'
doi: ''
publication_types: ['2']
publication: '*Proc. ACM Program. Lang. (OOPSLA 2027)*, to appear'
publication_short: '*Proc. ACM Program. Lang. (OOPSLA 2027)*'

abstract: >-
  Can one finite symbolic description of a quantum loop answer questions about both almost-sure termination and expected running time? For probabilistic programs, generating functions can track the distribution of a counter that records how many iterations a loop executes. In quantum programs, we also need to capture correlations between classical outcomes and quantum states. We develop a compositional semantics using operator-valued formal power series (OFPSs) to describe these joint outputs. We identify a class of classical-quantum homogeneous-bounded loops whose output series have rational representations. We compute these representations exactly by finite linear algebra, without requiring the user to supply invariants or the loop to terminate almost surely. From the same representation we can recover probabilities, moments, and the quantum state conditioned on a classical outcome. For loops outside this class, we derive sound bounds using superinvariants.

tags:
  - classical-quantum programs
  - operator-valued generating functions
  - denotational semantics
  - symbolic loop analysis
  - quantitative program analysis

links:
  - name: arXiv
    url: https://arxiv.org/abs/2611.38474
url_pdf: ''

image:
  alt_text: 'An unbounded sequence of quantum retry steps folds into a finite graph with one self-loop and an exit.'
  focal_point: Center
  preview_only: false
---
