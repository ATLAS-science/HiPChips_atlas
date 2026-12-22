# HiPChips Authors Atlas

**Open the atlas: https://atlas-science.github.io/HiPChips_atlas/**

A map of the people of **HiPChips, the Workshop on High Performance Chiplet and Interconnect Architectures**: a workshop on chiplets: small chips that are put together like bricks to make a big one.

- Every circle is a person who took part in HiPChips.
- The programme has talks only, no written papers, so a line joins people who organized the workshop or gave a talk together.

Click a circle to see what the person did at HiPChips.
Type a name or a word of a title in the search box.

## A workshop with several hosts

HiPChips has its own organizers. Its first and third editions met with ISCA, the second with HPCA, and the fourth and fifth with MICRO.

| Host | Conference | Years in this atlas |
|---|---|---|
| ISCA | The International Symposium on Computer Architecture | 2022, 2023 |
| HPCA | The IEEE International Symposium on High-Performance Computer Architecture | 2023 |
| MICRO | The IEEE/ACM International Symposium on Microarchitecture | 2024, 2025 |

## Where the data come from

- The programme comes from the pages of the workshop (https://hipchips.github.io/isca2022/, https://hipchips.github.io/hpca2023/, https://hipchips.github.io/isca2023/, https://hipchips.github.io/micro2024, https://hipchips.github.io/micro2025). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- Every known edition is here.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
