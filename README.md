# vlc.fr — the short-link resolver

This repository is the deployed content of the AWS Amplify app that serves
`vlc.fr` and `www.vlc.fr`. It exists so that CITATION LINKS — permanent,
human-readable short URLs minted for legal filings and correspondence —
resolve on the short domain.

**Nothing here is hand-written.** Every file is generated from the
constellation_1 database (`web_citation_links_1.v_citation_link_emit`) by
`project-websites/tools/generate-citation-links.py`. The registry is the only
editable layer; this tree and the app's redirect rules are disposable
projections of it, regenerated together and parity-checked.

Two resolution layers, so a citation link never depends on one host:

1. **Amplify redirect rules** — real 301s at the edge; what answers today.
2. **These static pages** (zero-second meta-refresh + canonical link) — the
   host-independent layer, so the same links still resolve if this domain is
   ever served from a plain web server instead.

`index.html` forwards the bare domain to https://www.vincentlecorre.fr/ ,
matching the app's blanket rule.
