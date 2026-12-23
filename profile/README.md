# CAMAT · Computer-Assisted Music Analysis Toolbox

Computational music analysis and open scholarly MEI editions at the
**University of Music Franz Liszt Weimar (HfM Weimar)**.

CAMAT brings **MEI**, **Python**, and **Jupyter notebooks** into musicological
and music-theoretical research and teaching. This organization serves as the
institutional hub connecting the toolbox, documentation, open web editions,
staging corpora, and teaching materials.

## Start here

- **[CAMAT toolbox (`camat_v2`)](https://github.com/egorpol/camat_v2)** —
  source code, releases, and issue tracking ([PyPI](https://pypi.org/project/camat/)).
- **[Documentation (Read the Docs)](https://camat-v2.readthedocs.io/en/stable/)** —
  workflow guides, technical references, [CLI reference](https://camat-v2.readthedocs.io/en/stable/cli/),
  and Python API.
- **[Tutorial notebooks](https://camat-v2.readthedocs.io/en/stable/notebooks/)** —
  independent learning tracks for editing, parsing, and analysing music.
- **[Cloud notebooks](https://camat-v2.readthedocs.io/en/stable/cloud-notebooks/)** —
  zero-install setup on [Jupyter4NFDI](https://nfdi-jupyter.de/) and Google Colab.
- **[HfM Weimar project & teaching wiki](https://analyse.hfm-weimar.de/)** —
  project background and earlier teaching resources.

## What you can do with CAMAT

1. **Edit music with MEI.** Convert symbolic formats to MEI, link scores to
   IIIF or PDF facsimiles, validate against MEI 5.1 CMN (RELAX NG + Schematron),
   collate measure by measure (`camat-collate`), review readings (`camat-review-page`),
   and publish static web editions (`camat-build-site`).
2. **Parse musical representations.** Extract note (`df_pitch`) and event
   (`df_events`) tables via Verovio, inspect piano rolls, and trace every result
   back to the score via `xml:id`.
3. **Analyse music.** Compute pitch, duration, interval, and onset statistics,
   or search for motifs, chord progressions, and textures with binary matrices
   and score overlays.

## Live open web editions

The *Denkmäler deutscher Tonkunst* (*DdT*) editions start from page-level
optical music recognition supplied through the Bayerische Staatsbibliothek (BSB)
and **musiconn.scoresearch**, assembled and corrected against the source
facsimiles. *(Active edition repositories currently live under `egorpol/` during
ongoing peer review.)*

| Edition | Live web viewer | Repository & release | Facsimile source | Current status |
| --- | --- | --- | --- | --- |
| **DdT I, Vol. 1** — Samuel Scheidt, *Tabulatura Nova* (ed. M. Seiffert, 1892) | [Open viewer](https://egorpol.github.io/DdT_1_vol_1/) | [`egorpol/DdT_1_vol_1`](https://github.com/egorpol/DdT_1_vol_1) | [BSB `bsb00023110`](https://www.digitale-sammlungen.de/en/view/bsb00023110) | 42/46 numbered items (53/57 SSWV works) assembled; 12 SSWV human-verified (`corrected`), 41 AI-audited under human review |
| **DdT I, Vol. 11** — Dietrich Buxtehude, *Instrumentalwerke* (ed. C. Stiehl, 1903) | [Open viewer](https://egorpol.github.io/DdT_1_vol_11/) | [`egorpol/DdT_1_vol_11`](https://github.com/egorpol/DdT_1_vol_11) ([`v0.14.0`](https://github.com/egorpol/DdT_1_vol_11/releases/tag/v0.14.0)) | [BSB `bsb00023199`](https://www.digitale-sammlungen.de/en/view/bsb00023199) | All 17/17 works (14 sonatas + 3 appendix works) `corrected` |
| **DdT I, Vols. 29/30** — *Instrumentalkonzerte deutscher Meister* (ed. A. Schering, 1907) | [Open viewer](https://egorpol.github.io/DdT_1_vol_29_30/) | [`egorpol/DdT_1_vol_29_30`](https://github.com/egorpol/DdT_1_vol_29_30) | [BSB `bsb00023250`](https://www.digitale-sammlungen.de/en/view/bsb00023250) | 7 concertos (300 OMR pages); Pisendel & Hasse `combined` + live; C. P. E. Bach, Telemann & Graupner in proofreading |
| **Webern, Op. 27** — *Variations for Piano* (U.E. 10881, 1937) | [Open viewer](https://egorpol.github.io/webern_op27/) | [`egorpol/webern_op27`](https://github.com/egorpol/webern_op27) ([`v0.10.0`](https://github.com/egorpol/webern_op27/releases/tag/v0.10.0)) | [IMSLP 28271](https://imslp.org/wiki/Special:ImagefromIndex/28271) | All 3 movements (143 measure zones) proofread; MIDI playback + Yvonne Loriod (1961) sync |

See the [Edition corpora guide](https://camat-v2.readthedocs.io/en/stable/guides/edition-corpora/)
for status definitions and editorial conventions.

## Raw-OMR staging volumes (*DdT* I, Vols. 2–6)

These repositories currently hold **unproofread page-level BSB / musiconn.scoresearch
OMR data** prior to work-level assembly and editorial proofreading:

- [`analyse-hfm-weimar/DdT_1_vol_2`](https://github.com/analyse-hfm-weimar/DdT_1_vol_2) — Hans Leo Hassler, *Cantiones sacrae* (`bsb00023111`)
- [`analyse-hfm-weimar/DdT_1_vol_3`](https://github.com/analyse-hfm-weimar/DdT_1_vol_3) — Franz Tunder, *Gesangswerke* (`bsb00023112`)
- [`analyse-hfm-weimar/DdT_1_vol_4`](https://github.com/analyse-hfm-weimar/DdT_1_vol_4) — Johann Kuhnau, *Klavierwerke* (`bsb00023113`)
- [`analyse-hfm-weimar/DdT_1_vol_5`](https://github.com/analyse-hfm-weimar/DdT_1_vol_5) — Johann Rudolph Ahle, *Ausgewählte Gesangswerke* (`bsb00023114`)
- [`egorpol/DdT_1_vol_6`](https://github.com/egorpol/DdT_1_vol_6) — Matthias Weckmann & Christoph Bernhard, *Solokantaten und Chorwerke mit Instrumentalbegleitung* (`bsb00023115`)

## Planned *Denkmäler deutscher Tonkunst* (1. Folge) editions

Agreed pool of 12 single/double volumes for upcoming scholarly MEI editions (no priority order yet):

| *DdT* I Vol. | Composer(s) & Work(s) | Orig. Year | Notes |
| --- | --- | --- | --- |
| **6** | Matthias Weckmann & Christoph Bernhard — *Solokantaten und Chorwerke mit Instrumentalbegleitung* | 1901 | Raw BSB `bsb00023115` OMR in [`egorpol/DdT_1_vol_6`](https://github.com/egorpol/DdT_1_vol_6) |
| **14** | Dietrich Buxtehude — *Abendmusiken und Kirchenkantaten* | 1903 | Planned |
| **15** | Carl Heinrich Graun — *Montezuma* | 1904 | Planned |
| **20** | Johann Adolph Hasse — *La conversione di Sant'Agostino* | 1905 | Planned |
| **37/38** | Reinhard Keiser — *Der hochmütige, gestürzte und wieder erhabene Croesus* | 1912 | Planned |
| **46/47** | Philipp Heinrich Erlebach — *Harmonische Freude musikalischer Freunde* | 1914 | Planned |
| **48** | Johann Ernst Bach — *Passionsoratorium* | 1914 | Planned |
| **49/50** | *Thüringische Motetten der ersten Hälfte des 18. Jahrhunderts* | 1915 | Planned |
| **56** | Johann Christoph Friedrich Bach — *Die Kindheit Jesu* / *Die Auferweckung Lazarus* | 1917 | Planned |
| **57** | Georg Philipp Telemann — *Vierundzwanzig Oden* / Johann Valentin Görner — *Sammlung neuer Oden und Lieder* | 1917 | Planned |
| **60** | Antonio Lotti — *Messen* | 1930 | Planned |
| **61/62** | Georg Philipp Telemann — *Tafelmusik* | 1927 | Planned |

## Teaching & seminars

- **WS 2026/27 — *Von der digitalen Edition zur computergestützten Musikanalyse*:**
  [Live course site](https://egorpol.github.io/camat_lectures/) ·
  [`egorpol/camat_lectures`](https://github.com/egorpol/camat_lectures)
  (4 sessions with browser demos and Jupyter notebooks).
- **Upcoming seminar:** *Computergestützte Mustersuche in Notentexten:
  Einführung in Methoden des Machine Learning mit CAMAT*.

## Project, team & funding

**A Comprehensive Cloud-Based Toolbox for Sheet Music Analysis** is funded by
the **German Research Foundation (DFG)**, programme Library and Information
Services — E-Research Technologies (LIS), grant **PF 669/18-1**
(September 2025 – August 2028).

- **Principal investigator:** [Martin Pfleiderer](https://www.hfm-weimar.de/geschichte-des-jazz-und-der-populaeren-musik/lehrende-und-mitarbeiterinnen/detailansicht/detail/prof-dr-martin-pfleiderer)
- **Research and development:** [Egor Polyakov](https://github.com/egorpol)
- **Research assistant:** [Pia Steuck](https://github.com/piasteuck)

Student assistants contributing to the edition corpora are credited in the
[CAMAT documentation](https://camat-v2.readthedocs.io/en/stable/about/#student-assistants).

For software questions and bug reports, use
[CAMAT Issues](https://github.com/egorpol/camat_v2/issues).
For edition-specific feedback, open an issue in the relevant edition repository.
