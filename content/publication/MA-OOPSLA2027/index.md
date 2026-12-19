---
title: 'Probabilistic Loop Kernels: Exact Inference and Equivalence'
featured: true
draft: false

authors:
  - Bohan Ma
  - Mingqi Yang
  - Mingshuai Chen
  - Shenghua Feng
  - Li Zhou
  - Jianwei Yin
author_notes:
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
  How can we compute the output distribution of a probabilistic loop for an arbitrary input distribution, or determine whether two loops agree on every input? We introduce probabilistic loop kernels to address both questions. By combining occupation measures with second-order generating functions, we capture the behavior of a discrete probabilistic loop from every initial state in one symbolic expression. We show that rational kernels can describe strictly more behaviors than the loop-free specifications used as equivalence witnesses in earlier work on generating functions. We give a sound method for synthesizing rational kernels from templates. For exact inference, we derive D-finite series for the output distributions, which can be nonrational even when both the input and the kernel are rational. For equivalence checking, we fully automate the verification of probabilistic loops, including loops with symbolic parameters.

tags:
  - probabilistic programs
  - loop kernels
  - exact inference
  - program equivalence
  - generating functions
  - occupation measures
  - D-finite series

links:
  - name: arXiv
    url: https://arxiv.org/abs/2612.01773
url_pdf: ''

image:
  alt_text: 'A loop kernel records the output distribution for each input and supports both inference and equivalence checking.'
  focal_point: Center
  preview_only: false
---
