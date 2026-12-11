---
title: "Empirical Auditing of Edge-Private Graph Generators"
featured: true
authors:
- me
-  Stratis-Limnios
-  James-Adams
-  Lukasz-Szpruch
-  Carsten-Maple
-  Gesine-Reinert
-  Andrew-Elliott
date: "2026-09-21"

# Schedule page publish date (NOT publication's date).
publishDate: "2026-09-21T00:00:00Z"

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ["article"]

# Publication metadata — structured fields used by citation styles and BibTeX export.
# Preprints typically have no formal venue; omit `publication` until the work is accepted.

peer_reviewed: false
open_access: true
license: CC-BY-4.0

# funding:
#  - funder: "Wellcome Trust"
#    grant: "WT-219123/Z/19/Z"

abstract: We empirically audit privacy leakage by testing whether outputs from edge-neighbouring inputs remain distinguishable, using statistically valid lower bounds on the privacy loss witnessed by our attacks. Our framework compares direct-edge, local-structural, and GNN-based attacks through the geometry surrounding a target edge. Experiments across two generators and two networks show that privacy leakage is both mechanism- and network-dependent, with learned representations revealing information not captured by conventional local statistics.

# Summary. An optional shortened abstract.
# summary: Lorem ipsum dolor sit amet, consectetur adipiscing elit. Duis posuere tellus ac convallis placerat. Proin tincidunt magna sed ex sollicitudin condimentum.

tags:
- Differential privacy
- Empirical auditing

featured: true

hugoblox:
  ids:
    	arXiv: 2609.25155 [stat.ML]

links:
- type: preprint
  provider: arxiv
  id: 2609.25155
# - type: code
 # url: https://github.com/HugoBlox/kit
# - type: slides
 # url: https://www.slideshare.net/
 # - type: dataset
# url: "#"
- type: poster
  url: "#"
# - type: source
 # url: "#"
# - type: video
 # url: https://youtube.com
# - type: custom
 # label: Custom Link
 # url: http://example.org

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder. 
image:
  caption: # 'Image credit: [**Unsplash**](https://unsplash.com/photos/s9CC2SKySJM)'
  focal_point: ""
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/projects/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects:
- internal-project

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides: ""
---

This work is driven by the results in my [previous paper](/publications/conference-paper/) on LLMs.

> [!NOTE]
> Create your slides in Markdown - click the *Slides* button to check out the example.

Add the publication's **full text** or **supplementary notes** here. You can use rich formatting such as including [code, math, and images](https://docs.hugoblox.com/content/writing-markdown-latex/).
