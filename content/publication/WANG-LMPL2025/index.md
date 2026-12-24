---
title: 'Preguss: It Analyzes, It Specifies, It Verifies'
subtitle: ''

featured: false
draft: false

authors:
  - Zhongyi Wang
  - Tengjie Lin
  - Mingshuai Chen
  - Mingqi Yang
  - Haokun Li
  - Xiao Yi
  - Shengchao Qin
  - Jianwei Yin
author_notes:
  - 'equal contribution'
  - 'equal contribution'

date: '2025-08-09T00:00:00Z'
#lastmod: 2021-10-07T18:49:05-06:00

doi: '10.1145/3759425.3763394'

# Schedule page publish date (NOT publication's date).
publishDate: '2017-01-01T00:00:00Z'

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ['1']

# Publication name and optional abbreviated publication name.
publication: In *LMPL 2025*
publication_short: In *LMPL 2025*

abstract: 'Fully automated verification of large-scale software and hardware systems is arguably the holy grail of formal methods. Large language models (LLMs) have recently demonstrated their potential for enhancing the degree of automation in formal verification by, e.g., generating formal specifications as essential to deductive verification, yet exhibit poor scalability due to context-length limitations and, more importantly, the difficulty of inferring complex, interprocedural specifications. This paper outlines <span style="font-variant:small-caps;">Preguss</span> -- a modular, fine-grained framework for automating the generation and refinement of formal specifications. <span style="font-variant:small-caps;">Preguss</span> synergizes between static analysis and deductive verification by orchestrating two components: (i) potential runtime error (RTE)-guided construction and prioritization of verification units, and (ii) LLM-aided synthesis of interprocedural specifications at the unit level. We envisage that <span style="font-variant:small-caps;">Preguss</span> paves a compelling path towards the automated verification of large-scale programs.'

tags:
  - static analysis
  - abstract interpretation
  - deductive verification
  - verification
  - large language models

# Summary. An optional shortened abstract.
summary: ''

#TODO: Add links
# links:
# - name: ""
#   url: ""
links:
  - name: arXiv
    url: https://arxiv.org/abs/2508.14532
url_pdf: '/papers/LMPL2025.pdf'
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: ''
  focal_point: ''
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides:
---

<!-- {{% callout note %}}
Click the _Cite_ button above to demo the feature to enable visitors to import publication metadata into their reference management software.
{{% /callout %}} -->
