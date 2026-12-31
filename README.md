# Lucid Studios `.github`

Looking for software? The [organization profile](profile/README.md#choose-a-starting-point) separates downloadable tools, experiments and historical research. This repository maintains shared contributor guidance. Open product reports in the relevant project.

This is the Lucid Studios organization `.github` repository.

It serves four roles:

- organization profile content through [`profile/README.md`](profile/README.md)
- default community health files for repositories that do not define their own overrides
- shared governance and policy documentation for engineering, AI, data, and contribution standards
- reusable GitHub workflows for repository health and standards checks

## How GitHub uses this repository

- `profile/README.md` is rendered on the Lucid Studios organization profile
- root-level and supported community-health files act as organization defaults for repositories that do not provide their own versions
- reusable workflows under [`.github/workflows`](.github/workflows) can be called from Lucid Studios repositories

## Repository Layout

- [`profile/README.md`](profile/README.md): organization-facing profile content
- [`CONTRIBUTING.md`](CONTRIBUTING.md): default contributor guidance
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md): organization collaboration rules
- [`SECURITY.md`](SECURITY.md): default security reporting guidance
- [`SUPPORT.md`](SUPPORT.md): support routing
- [`pull_request_template.md`](pull_request_template.md): default PR checklist
- [`.github/ISSUE_TEMPLATE`](.github/ISSUE_TEMPLATE): default issue templates
- [`docs`](docs): canonical Lucid Studios governance and policy documents
- [`.github/workflows`](.github/workflows): reusable and org-level workflows

## Override Model

Product repositories may override these defaults when they need stricter or domain-specific rules. Overrides should narrow or specialize the Lucid Studios baseline, not weaken it without maintainer approval.

## Public Research Posture

The shared public research boundary is recorded in
[`docs/RESEARCH_POSTURE.md`](docs/RESEARCH_POSTURE.md). It explains how Lucid
uses evidence, provenance, human review, digital-cognitive hazard awareness,
and authority routing without implying legal, professional, regulatory,
public-service, or model-safety certification by default.

## Scope

This repository is not the place for product implementation issues, roadmap work, or project-specific support requests unless the request is about shared org governance, templates, or workflows.


## Software release policy

Lucid Studios publishes its software under the [MIT License](LICENSE). Separately licensed material retains its own notices.
