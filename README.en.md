# Family Migration Story

[Türkçe](README.md) | **English**

**Hand over your family tree; Claude researches every place your ancestors lived in its own time, writes a sourced report, and tells your family's migration in a narrated map video.**

`family-migration-story` is a skill and plugin for [Claude Code](https://code.claude.com). It accepts a Turkish e-Devlet "Alt-Üst Soy Bilgisi" PDF (the government's ancestry record), a GEDCOM file exported from MyHeritage / Ancestry / FamilySearch, or a list you typed yourself.

![From the example video: the exchange route from Salonica to Izmir](docs/ornek-rota.gif)

<sub>The images on this page come from the made-up "Örnek family" below. The people are fictional; the places, dates and sources are real. The example was made in Turkish, so the text in the images is Turkish.</sub>

## What does it produce?

1. **Research dossier** (`research/dossier.json`): every place the family lived in is researched for the years the family was there. Sources include the Ottoman archive catalogue, provincial yearbooks (salnames), censuses, Wikidata, academic papers (OpenAlex, Crossref, DergiPark) and digitised books (Internet Archive, HathiTrust). Each finding is written down with its source and a confidence grade.
2. **HTML report** (`report.html`), which contains:
   - the ancestry mix by origin
   - the people, generation by generation
   - each place then and now
   - a timeline that merges family events with world events
   - open questions
   - a bibliography
3. **Map video** (`video/out/*.mp4`), made with [Remotion](https://www.remotion.dev):
   - The mother's and father's sides are interleaved on a single timeline, not told one after the other.
   - Migration routes are drawn on the map and period photographs are shown.
   - World and national events such as wars, treaties, the population exchange and Turkey's Surname Law are part of the story.
   - The narration is generated on your computer; Turkish uses [yazgi-tts](https://huggingface.co/erkamk/yazgi-tts-1).

## Recommended model: Claude Opus 5.5, effort `xhigh`

This skill does a long, multi-step job: it reads dozens of sources, makes hundreds of tool calls, grades the findings, then builds and checks the story and the video. It gives the best result with **Claude Opus 5.5** and **xhigh** effort. A smaller model or a lower effort reads fewer sources and produces shallower research.

Start Claude Code with these settings:

```bash
claude --model claude-opus-5-5 --effort xhigh
```

In an open session you can do the same with `/model claude-opus-5-5` followed by `/effort xhigh`. Opus 5.5 needs an up-to-date Claude Code; run `claude update` first if necessary.

The skill's own settings also contain `model: claude-opus-5-5` and `effort: xhigh`, so when you call it with `/family-migration-story`, Claude Code uses this model and effort for that turn. If the model is not available on your account, it continues with your session's model; in that case pick the strongest model and the highest effort you have.

## Installation

Two commands in the terminal:

```bash
claude plugin marketplace add f/family-migration-story
```

```bash
claude plugin install family-migration-story@family-migration-story
```

Or in an open Claude Code session:

```text
/plugin marketplace add f/family-migration-story
/plugin install family-migration-story@family-migration-story
```

After installing, restart Claude Code or type `/reload-plugins` in the session.

To update or remove it:

```bash
claude plugin update family-migration-story@family-migration-story
```

```bash
claude plugin uninstall family-migration-story@family-migration-story
```

If you prefer to use only the skill folder instead of the plugin system:

```bash
git clone https://github.com/f/family-migration-story.git && cp -R family-migration-story/skills/family-migration-story ~/.claude/skills/
```

### Requirements

| For | You need |
|---|---|
| Everything | An up-to-date Claude Code with web search enabled |
| Reading the e-Devlet PDF | [uv](https://docs.astral.sh/uv/) (installs pypdf temporarily) |
| Research and report | Python 3.10+ (standard library only) |
| Video | Node.js 20+, ffmpeg/ffprobe, uv and about 5 GB of free disk space |

What the video needs is downloaded once, on first use:
- the yazgi-tts model (~1.2 GB)
- faster-whisper for checking the narration (~0.5 GB)
- the browser Remotion uses

The skill was developed and tested on macOS. Languages other than Turkish use the built-in macOS voices (`say`).

## Usage

Give Claude Code your family tree and write what you want:

- "Research the attached e-Devlet family tree; prepare a sourced report and a map video narrated in Turkish."
- "Find out where the family in `family.ged`, which I exported from MyHeritage, came from, and write a sourced report. No video for now."
- "My grandmother's family came from Kavala in 1924, and my father's side is from Rize. I have these names and birth years; let's make a migration video."

To call the skill directly, type `/family-migration-story`.

**How do I get the e-Devlet PDF?**
1. Open the "Alt-Üst Soy Bilgisi Sorgulama" service on turkiye.gov.tr.
2. Create the document and download it as a PDF.
3. Drag the PDF into the chat.

### Phases

Each phase leaves files that the next one reads. The work can stop at any phase and pick up later where it left off.

| Phase | What happens | Output |
|---|---|---|
| 0. Intake | The family tree is converted to a single format and validated. You are asked for the stories told in the family (a steamer, a trunk, why they moved). | `familytree.json` |
| 1. Research | Every place is researched for the years the family lived there. Findings are written with sources and grades. World events and "the other side of the mirror" (for example, who left that village in the exchange) are added too. | `research/dossier.json` |
| 2. Report | The findings become a readable report. It is shown to you, and you are asked whether anything is missing or wrong. | `report.html` |
| 3. Story | The scenes are written: one timeline, "meanwhile…" cuts between the branches, chapter cards. You see the outline before any narration is generated. | `video/src/data/story.json` |
| 4. Video | The narration is generated locally and every line is checked with local speech recognition. Then the video is rendered, and its loudness and text jitter are checked. | 1080p and 720p `.mp4` |

### Confidence grades

Every finding carries a grade, and the grade decides how the narration words it:

| Grade | Meaning | How the video says it |
|---|---|---|
| documented | Stated explicitly in a primary or reliable secondary source | As a plain statement |
| probable | The sources point to it strongly | "most likely", "the records point to" |
| tradition | Told in the family or the village, not documented | "the family says" |
| speculative | Reasonable but unproven | "perhaps", "it may have been" |

## Example: the Örnek family (made up)

This family is entirely fictional (*örnek* is Turkish for "example") and ships with the skill in [`assets/example/`](skills/family-migration-story/assets/example). The places, dates and sources are real. Birthplaces keep the spelling of the Turkish civil register: Selanik is Salonica, today's Thessaloniki.

```mermaid
flowchart BT
  ali["Ali Örnek<br/>1895, Selanik"] --> hasan
  emine["Emine Örnek<br/>1900, Selanik"] --> hasan
  hasan["Hasan Örnek<br/>1925, İzmir"] --> murat
  fatma["Fatma Örnek<br/>1930, İzmir"] --> murat
  mehmet["Mehmet Yılmaz<br/>1935, Of"] --> ayse
  zehra["Zehra Yılmaz<br/>1938, Of"] --> ayse
  murat["Murat Örnek<br/>1960, İzmir"] --> deniz
  ayse["Ayşe Örnek<br/>1964, Of"] --> deniz
  deniz["Deniz Örnek<br/>1992, Kadıköy"]
```

This is all that is known: birthplaces, years, and a single sentence told in the family:

> "In 1924 they boarded a steamer with a single trunk and came to Izmir."

Deniz writes:

> From this family tree, prepare a migration video narrated in Turkish and a sourced report. Interleave my mother's and father's sides in date order.

**What the research found** (each with its source in the report):
- **Salonica:** At the turn of the century Jews were Salonica's largest community; Muslims, Greeks and Bulgarians also lived in the city. *(documented)*
- **Balkan War:** The Greek army entered the city on 8 November 1912. Ali was 17, and the city he was born in now belonged to another state. *(documented)*
- **The great fire:** The fire of 18 August 1917 burned most of the city's historic centre. *(documented)*
- **The exchange:** Under the convention signed at Lausanne on 30 January 1923, Muslims in Greece and Greeks in Turkey changed places. *(documented)*
- **The steamer and the trunk:** The family's story of the steamer and the trunk stays a family tradition. The video says it that way too: "The family says…" *(tradition)*
- **The surname:** With the Surname Law of 1934 the family takes the surname "Örnek". *(documented)*

**Report:**

![Example report: ancestry mix, people and the history of the places](docs/ornek-rapor.jpg)

**Video** (8 scenes, 18 lines, 2 minutes 15 seconds). [Watch the full video with sound, narrated in Turkish (720p, 5.2 MB)](https://github.com/f/family-migration-story/releases/download/v1.0.0/ornek-aile-720p.mp4).

| | |
|---|---|
| ![1895, Salonica](docs/ornek-selanik.jpg) | ![1923-1924, the exchange route](docs/ornek-mubadele.jpg) |
| **1895 · A port city.** The story begins in Salonica; a period photograph and the family facts appear on screen. | **1923-1924 · One steamer, one trunk.** The Lausanne convention and the family's route to Izmir, drawn as a representative line. |
| ![1935, Of](docs/ornek-of.jpg) | ![1895-today, the whole family](docs/ornek-hepsi.jpg) |
| **1935 · Meanwhile, on the Black Sea.** The story cuts to the other branch: Mehmet, the mother's father, is born in Of. | **1895-today · One map, one family.** All the routes and the ancestry mix together. |

Building the example on your own computer also tests the installation; it takes a few minutes:

```bash
SKILL=~/.claude/skills/family-migration-story   # if you installed the plugin: ask Claude for the skill folder's path
zsh $SKILL/scripts/new_project.sh /tmp/example/video && cd /tmp/example/video
cp $SKILL/assets/example/video-data/*.json src/data/
python3 -I $SKILL/scripts/research/commons_fetch.py $SKILL/assets/example/images.tsv public/img src/data/credits.json
zsh $SKILL/scripts/setup_tts.sh
npm run geo && npm run vo -- --engine yazgi && npm run check && npm run render
```

## Privacy

Family trees contain the names, birth dates and birthplaces of living people. The skill protects them like this:

- **No names in searches.** Web searches, archive and paper APIs and image searches contain only places, years and topics.
- **Audio is generated and checked locally.** Narration (yazgi-tts, macOS `say`) and speech recognition (faster-whisper) run on your computer; the script is never sent to a cloud voice service.
- **Outputs stay local.** The report and the video are files on your computer; nothing is uploaded anywhere unless you ask for it.
- **Searching records by name needs your approval.** Searches such as passenger lists, archive name indexes and FamilySearch are done only if you explicitly allow them.

Your family tree is processed as part of your conversation with Claude. The rules above keep the data from leaving that conversation (to search engines, archives or voice services).

## Folder structure

```text
.claude-plugin/          plugin and marketplace definition
skills/family-migration-story/
  SKILL.md               workflow (the instructions Claude reads)
  references/            research guide, archives by region, story and video guides, data formats
  scripts/               e-Devlet and GEDCOM import, family tree tools, research tools, report, narration check, delivery
  assets/template/       Remotion video project template
  assets/example/        the made-up Örnek family
evals/                   two test scenarios that run with `claude plugin eval`
docs/                    images on this page
```

## Limits

- This is a research assistant, not an official genealogical record. Check important findings yourself in the sources given in the report.
- Some archives (Library of Congress, Gallica, the Turkish State Archives catalogue) are closed to automated access. For these the skill gives you links to open in a browser.
- The borders on the map are today's borders. Dotted routes are representative; if the family's actual route is not documented, the narration says so.

## Contributing

Bug reports and pull requests are welcome. Contributions on these topics are especially useful:
- archive sources for other regions (`references/archives-by-region.md`)
- other e-Devlet PDF layouts
- local voices for other languages

Please don't add real family data when you contribute; examples must be made up.

## License

The code is licensed under [MIT](LICENSE). The third-party components have their own licenses:

- **Remotion** is distributed under its own license. It is free for individuals and small teams; larger companies need a company license ([remotion.dev/license](https://www.remotion.dev/license)).
- **yazgi-tts-1** is licensed under Apache-2.0 and **faster-whisper** under MIT. **Natural Earth** map data is in the public domain.
- **Wikimedia Commons images** are used under their own licenses. Every video shows the author and license of its images on screen and in the closing credits. The photographs in the example frames on this page are in the public domain:
  - Salonica: Bain News Service
  - Trabzon: Dmitri Ermakov
