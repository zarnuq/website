# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users
Two audiences, weighted equally:
- **Recruiters and hiring managers** for security internships and jobs. They skim fast and want proof: results, roles, projects, dates.
- **Security peers**: CTF teammates, CCSO club members, other engineers. They read the detail pages, especially projects and the homelab.

## Product Purpose
Personal portfolio of Miles Alford, a cybersecurity student at Penn State (B.S. Cybersecurity Analytics & Operations). It has to show at a glance that he competes, builds and runs real infrastructure, and let anyone who wants depth reach it in one click. Success: a recruiter can name his top results and roles after one screen, and a peer finds the technical detail on the subpages.

## Positioning
Most student security portfolios list certifications and course labs. This one is backed by things he built and runs himself: his own window manager (reach, Zig), an intercepting proxy (ferrite, Rust), a Gentoo installer with LUKS, Secure Boot and TPM2 (lazygentoo), Obsidian plugins with 1,500+ downloads, a five-node Proxmox homelab with Kubernetes, plus ranked competition results and authorized red-team work.

## Operating Context
- Content lives in Markdown under `content/` and is the source of truth: Miles edits the .md files to see and change what is on the site. Design must not move content into templates or data files.
- Hugo static site, deployed to GitHub Pages by `.github/workflows/hugo.yml` (Hugo 0.166.0 extended in CI). Custom domain `milesalford.org` via `static/CNAME`.
- Local Hugo is Portage `www-apps/hugo` 0.163.3; templates must work on both versions.

## Capabilities and Constraints
- Structure: a long home page with highlights from every section, plus the seven detail pages (About, Experience, Competitions, Projects, Homelab, Education, Skills), each rendered from its own .md file.
- No blog yet; no taxonomies.
- Static only: no backend, no analytics, no forms.

## Brand Commitments
- Name: Miles Alford. Contact: mta5459@psu.edu, GitHub @zarnuq.
- Reference the owner likes: lukasoppermann.com, for its calm whitespace, the résumé strip of roles with years, and big headlines. He also said it "still looks like AI", so its templated parts (repeated Challenge/Role/Outcome blocks, small caps eyebrow labels, arrows on every link) are out.
- Wants the site "flashy" and explicitly not generic or AI-looking.

## Evidence on Hand
- All facts are in `content/*.md`: roles, competition placements, projects, homelab, education, skills.
- Images: `static/images/homelab/` (rack.png, proxmox-summary.png, proxmox-tree.png, rancher-dashboard.png).
- No headshot, no project screenshots other than the homelab ones, no testimonials. Do not invent any.

## Product Principles
1. Proof before adjectives: placements, numbers, dates and shipped code carry the page.
2. Markdown stays readable and authoritative; the design reads it, never replaces it.
3. Skim in seconds, depth in one click.
4. Distinctive by choice, not by decoration.
