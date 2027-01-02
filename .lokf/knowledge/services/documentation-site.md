---
type: Service
id: https://w3id.org/lmodel/capec/knowledge/services/documentation-site
genre: reference
title: Documentation site
description: The knowledge website in `website/`, a Hugo site that the Knowledge website workflow publishes to GitHub Pages at `https://lmodel.github.io/capec`, built from the README, `docs/`, the schema's pages and the bundle. It replaces the mkdocs site.
resource: website
dependsOn:
  - https://w3id.org/lmodel/capec/knowledge/datasets/generated-artefacts
references:
  - https://w3id.org/lmodel/capec/knowledge/workflows/knowledge-website
sources:
  - id: website-readme
    resource: website/README.md
  - id: site-config
    resource: website/site.toml
    title: the site's address, title and redirects
generated:
  by: process:ktl-librarian
  at: "2026-11-15T03:01:23Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2027-01-02T12:22:35Z"
---

# Documentation site

`website/` holds a Hugo site with a page per concept, a health page, a graph, the schema's pages and the docs.[^website-readme]

The `params.redirects` entries in `site.toml` keep the retired mkdocs site's addresses: each old element page goes to its successor.[^site-config]

[^website-readme]: website/README.md
[^site-config]: website/site.toml, the site's address, title and redirects
