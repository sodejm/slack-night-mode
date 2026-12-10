# Software bill of materials

`sbom.cdx.json` is a deterministic CycloneDX 1.6 inventory of tracked SCSS, compiled CSS, helper scripts and the Makefile, together with identified external tools. sassc, make, bash, xclip and sqlite3 are unpinned. Browser extensions, Slack, their environments, transitive or operating system dependencies and CI tools are outside this source inventory. No lockfile establishes versions; this inventory does not establish that the project builds or runs.

When a reviewed file changes, review dependencies and inventory scope, update its hash and inventory in `scripts/generate_sbom.py`, regenerate the SBOM and commit both. Any new tracked file must be reviewed and included in scope. Run `python3 scripts/generate_sbom.py --check` to verify the committed inventory. CI checks this on pull requests.
