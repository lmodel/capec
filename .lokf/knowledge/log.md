# Change Log

## 2027-01-02

* **Changed**: knowledge-librarian.yaml now fires daily, going ahead on one weekday the repository picks or names, and runs as six jobs (earlier, refresh, apply, publish, record, keep); its header comment says so.
* **Changed**: knowledge-release.yaml also packs an evidence table and, when `KNOWLEDGE_M365_ENABLED` is set, Copilot skill zips, and skips unchanged releases unless `force` is given; its header comment says so.
* **Changed**: knowledge-sync.yaml runs daily (`10 4 * * *`), not weekly; its header comment says so.
* **Changed**: SECURITY.md now names two release assets, the adapt copy and the bundle zip, and no longer names a Copilot skill zip there.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The documentation site and the sources map name the Hugo site's redirects and build script, which replaced the Astro ones.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `capec.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.

## 2026-11-04

* **Changed**: lmodel/cwe's neighbour copy is its v0.1.0 release asset.
* **Prose**: reworded 4 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Changed**: the neighbour copies and the mappings now include lmodel/cwe.
* **Changed**: the concept names the citations with no reference row and the references nothing cites.
* **Changed**: the concept names the six keys that gen-owl warns about, as `docs/about.md` now does.
* **Changed**: the map leaves out the generated element pages.
* **Added**: capec LinkML schema.
* **Added**: Core module.
* **Added**: Entries module.
* **Added**: Generated artefacts.
* **Added**: Example data.
* **Added**: Exploiting Software: How to Break Code, as a typed example.
* **Added**: The schema's adapt copy.
* **Added**: Copy of the upstream.
* **Added**: Mapping term list.
* **Added**: Neighbours' adapt copies.
* **Added**: CAPEC catalogue.
* **Added**: CAPEC XSD.
* **Added**: CAPEC Terms of Use.
* **Added**: Keys and values.
* **Added**: From XML to data.
* **Added**: Identifiers and references.
* **Added**: Why abstraction levels are values.
* **Added**: Rules in Python.
* **Added**: Faults in the catalogue.
* **Added**: Mappings.
* **Added**: What the generators do with these keys.
* **Added**: What the schema leaves out.
* **Added**: Attack pattern.
* **Added**: Category.
* **Added**: View.
* **Added**: Abstraction level.
* **Added**: Execution flow.
* **Added**: Structured text.
* **Added**: Adapt copy.
* **Added**: Validate a catalogue.
* **Added**: Regenerate and test.
* **Added**: Release.
* **Added**: Move to another version.
* **Added**: AI covenant.
* **Added**: Licence and attribution.
* **Added**: Security policy.
* **Added**: Documentation site.
* **Added**: XML converter.
* **Added**: Build and test (main.yaml).
* **Added**: Lint and docs (lint-and-docs.yaml).
* **Added**: Semantic release (semantic-release.yml).
* **Added**: Upstream watch (upstream-watch.yaml).
* **Added**: Knowledge librarian (knowledge-librarian.yaml).
* **Added**: Knowledge registrar (knowledge-registrar.yaml).
* **Added**: Knowledge release (knowledge-release.yaml).
* **Added**: Knowledge sync (knowledge-sync.yaml).
* **Added**: Knowledge website (knowledge-website.yaml).
* **Added**: Knowledge sources map.
* **Removal**: the sidecar's dummy services, which real concepts now stand in place of.
* **Initialization**: Scaffolded the LOKF bundle for capec with placeholder
  services. Real concepts to follow.
