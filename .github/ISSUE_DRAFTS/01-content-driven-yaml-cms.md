# Add content-driven YAML configuration

**Summary**
Add a content-driven configuration system (YAML files) for site content (teams, overview, technologies, faqs, footer, location) so non-developers can edit site content without changing code.

**Why**
Currently the site content is hard-coded in `src/static/index.html` and `app.py` serves data. Adding YAML content files and a small loader will make content editable and easier to maintain.

**Acceptance criteria**
- Add `content/` directory with YAML files for `website`, `overview`, `teams`, `technologies`, `opportunities`, `faqs`, `footer`, `location`.
- Server or static site reads these files and renders content.
- Documentation: how to edit content files.

**Estimate**: small
