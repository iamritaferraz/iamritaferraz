# Repository Overview

This repository contains Rita Ferraz's GitHub profile README and one profile image. It is a static documentation repository: `README.md` is rendered as the repository/profile page, and `assets/profile.jpeg` is referenced from that document.

There is no application source, package manifest, build system, test suite, or lint configuration in this repository.

# Editing and Validation

- Make content changes in `README.md`; keep the existing HTML-based layout unless the requested change explicitly calls for a redesign.
- Asset references should use repository-relative paths, as the profile image currently does: `./assets/profile.jpeg`.
- Optimize and inspect images before replacing `assets/profile.jpeg`; preserve the existing approximately square/circular presentation used by the README.
- There are no repository build, test, or lint commands. Before finishing a README change, inspect the diff and verify that changed relative links resolve and HTML remains balanced:
  - `git --no-pager diff -- README.md`
  - `test -f assets/profile.jpeg`
  - `git --no-pager diff --check`
- When external profile links or mail links change, verify the URL or email value directly in the updated Markdown/HTML.

# Repository Conventions

- The README is organized from `Bio`, through `Specializations`, `Technologies and Tools`, and `Agentic QA Workflows`, to `Contacts`.
- Preserve the professional, first-person tone and use title-case headings as in the existing document.
- Keep technology and role descriptions concise; the README uses short, scannable lists for skills and tool categories.
- The profile image is embedded inside a table-based HTML layout rather than a standalone Markdown image block. Preserve the surrounding table structure and the image's `alt`, width, height, and circular styling when editing that section.
- External tool/brand icons in the Contacts section are loaded from `skillicons.dev`; if that section changes, keep the existing HTML-and-anchor pattern consistent.
