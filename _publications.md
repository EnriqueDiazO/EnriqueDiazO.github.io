# Maintaining publications and talks

Edit [publications.qmd](publications.qmd). Each section uses Markdown definition lists, newest first. Copy an existing date and its indented entry. Keep the original title, use `lang=es` for Spanish titles and omit unavailable links.

- **Publications** — Enter the year, title, authors in published order, journal, volume, issue if applicable, and pages or article number. Bold Enrique's name as printed. Use verified DOI, article, PDF and code links.
- **Talks and presentations** — Under the year, set the ISO date in `datetime` and the matching English month and day. Include the title, activity type and documented event or host. Give each occurrence its own date. Use program, slides or recording links only for the corresponding event.
- **Research datasets** — Include year, title, credits, repository, version and DOI. Update a release in place. The two long author lists are abbreviated in order and link to the full PhysioNet records.

Run `quarto preview` to check the page and `quarto render` to rebuild the site. Review `docs/publications.html`, search, the contents links and the mobile layout. Commit the source and corresponding `docs/` changes, then push with `git push origin main`. GitHub Pages serves `main` → `/docs`. Check the [live page](https://enriquediazo.github.io/publications.html) after deployment.

## Source review, 18 December 2026

Keep the personal CVU outside the repository. This file stays outside the rendered site. Primary article, program and dataset links are stored with their entries.

- The [public ORCID works API](https://pub.orcid.org/v3.0/0000-0002-4021-4885/works) returned the 2026 and 2025 papers. The profile page challenges automated requests. No public preprint was verified.
- CVU p. 6, [COCID](https://posgrados.cocid.edu.mx/%F0%9F%93%84-publicaciones/), Crossref and the journal PDFs agree on the two latest articles. The BioRemmer PDF links to its code. Use the published titles over the variants in the site's one-page CV.
- The [2023 issue](https://www.rcs.cic.ipn.mx/2023_152_4/) and individual PDF confirm pp. 7–15. No DOI was identified. The [2022 Crossref record](https://api.crossref.org/works/10.1051/mmnp/2022038) and indexed publisher PDF confirm volume 17, article 32. The journal blocks direct automated requests to the DOI destination and PDF with HTTP 403.
- CVU p. 8 and the SMM programs confirm the two congress presentations. PDF pages 54 (2026) and 51 (2017) supply the collaborator credits. The UNAM announcement confirms AGATA. The workshop appears on CVU pp. 5 and 8 and is counted once.
- CVU pp. 8–10 document the five 2022 activities. August 16 lists conference participation and a poster. The September 23 and October 25 events had different hosts.
- The site's CV identifies a Bridge2AI-Voice contribution. The adult and pediatric PhysioNet releases each list Enrique Diaz-Ocampo. The [2023 ALA award](https://alahns.org/wp-content/uploads/2023/07/ALA-2023-Summer-Newsletter.pdf#page=4) alone does not establish a presentation. Consortium acknowledgments alone do not establish individual article authorship.

## Open questions

- **October 28, 2022.** The CVU spells the host “Colegio Teresa de Calcula Preparatoria”. The [Morelos school directory](https://iebem.morelos.gob.mx/sites/iebem.edu.mx/files/archivos_de_avisos/a_clases_1_de_oct.pdf#page=26) lists a Colegio Teresa de Calcuta. Confirm the connection to the event before naming a host.
- **October 29, 2022.** The CVU gives this date and ITESM. The [issue editorial](https://www.rcs.cic.ipn.mx/2023_152_4/Editorial.pdf) and [WILE archive](https://wile.mozello.com/editions/) link the work to MICAI 2022. The [conference schedule](https://www.micai.org/2022/2022-ProgramMICAI.pdf) places WILE on October 24 and ends on October 29. Retain the CVU date pending confirmation of the presentation day. The journal publication is a separate 2023 record.
