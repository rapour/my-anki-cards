# my-anki-cards

Flashcards written as Markdown and built into an Anki package (`.apkg`) on every push to `main`.

## Writing a card

Each `.md` file under `src/` is one card. The question comes first, followed by a line containing only `---`, followed by the answer:

````markdown
What does `SELECT DISTINCT` do?

---

Removes duplicate rows from the result set.

```sql
SELECT DISTINCT country FROM customers;
```
````

- Both sides are Markdown: paragraphs, lists, tables, inline code and fenced code blocks.
- Math uses `$...$` inline and `$$...$$` for blocks, and is rendered by Anki's MathJax.
- The first `---` outside a code block is the separator. Any later `---` in the answer is rendered as a horizontal rule.
- The file name is never shown on the card. Name files in whatever way helps you find them.

## Writing good cards

- **Make every card stand on its own.** Cards are shuffled, so never refer to "the next card" or "the card on X". Put what is needed on the card itself.
- **Define terms where they are used**, in the question or the answer. Name a data structure by what it holds, for example "a *parent map*: a map that stores, for each node, the node it was first reached from".
- **State the problem in full.** If a card is based on a named problem, say what the problem asks. Do not rely on knowing it.
- **One idea per card**, with the answer first and the details after.
- **Test the code.** Rust examples should compile and run, with assertions that check them.

## Topics

Folders under `src/` are topics, nested as deep as you like. `src/databases/sql/select-distinct.md` becomes:

| Where | Value |
|---|---|
| Deck | `My Anki Cards::databases::sql` |
| Tag | `databases::sql` (spaces in folder names become `_`) |
| Card header | `databases › sql` |

Cards placed directly in `src/` go into the `My Anki Cards` deck and have no topic.

## Sources and licences

The cards in `src/algorithms/math/binary-exponentiation/`, `src/algorithms/math/divisors/` and `src/algorithms/strings/rolling-hash/` are adapted from three articles on cp-algorithms, [Binary Exponentiation](https://cp-algorithms.com/algebra/binary-exp.html), [Number of divisors / sum of divisors](https://cp-algorithms.com/algebra/divisors.html) and [String Hashing](https://cp-algorithms.com/string/string-hashing.html), which are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The explanations are rewritten, and the Rust examples and diagrams are new. Under that licence these cards are shared under the same terms. They also refer to practice problems by name; the problem texts belong to their sites.

The rolling hash cards use the form of the hash in which the degree-0 term comes last. The cp-algorithms article defines it the other way round, so those cards go beyond what the article covers.

The divisor cards on overflow in the loop condition, on tables for every number up to `n`, on numbers with an odd number of divisors and on LeetCode 319 *Bulb Switcher* are not from the article.

The cards in `src/algorithms/succinct/rise-rs/` describe how [rise-rs](https://github.com/AngeloSav/rise-rs) (Rossano Venturini and Angelo Savino, MIT licence) samples and encodes its lists, as of commit `0917123`. The constant names they quote come from its `src/config.rs`. The Rust examples are short versions written for the cards, not code copied from rise-rs.

## Getting the deck

### Latest build

Every push to `main` runs the **Build deck** workflow, which replaces the `latest` release. The newest deck is always at:

https://github.com/rapour/my-anki-cards/releases/download/latest/my-anki-cards.apkg

You don't need to sign in to GitHub to download it. For a few seconds during each run the link returns 404 while the release is replaced. See [Importing into Anki](#importing-into-anki) for how to use it on each device.

### A specific commit

Each run also keeps `my-anki-cards.apkg` as an artifact. Open the run on the Actions tab to download it. Downloading artifacts requires signing in to GitHub.

### Building locally

With [uv](https://docs.astral.sh/uv/):

```sh
uv run --with-requirements requirements.txt scripts/build_deck.py src dist/my-anki-cards.apkg
```

Without uv:

```sh
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
.venv/bin/python scripts/build_deck.py src dist/my-anki-cards.apkg
```

The build fails and names the file when a card has no `---` separator, when either side is empty, or when `src/` holds no cards.

## Importing into Anki

The link points straight at the `.apkg` file, so every Anki app imports it the same way: download the file, then open it in Anki.

| Setup | How to import |
|---|---|
| Android (AnkiDroid) | Open the link in your browser. When the download finishes, tap it and choose AnkiDroid. Alternatively, open the ⋮ menu in AnkiDroid's deck list, choose **Import** and pick the file from Downloads. |
| Desktop (Windows, macOS, Linux) | Download the file with your browser. In Anki, choose **File › Import** and pick it. Double-clicking the file also works when Anki is registered to open `.apkg` files. |
| iPhone and iPad (AnkiMobile) | Open the link in Safari and download the file. Find it in Safari's downloads or the Files app, open its share menu and choose AnkiMobile. |
| AnkiWeb | AnkiWeb can't import files. Import on one of the apps above and sync. |

### Several devices

If your devices sync through AnkiWeb, import on one device only and let sync carry the cards to the others. Importing the same deck separately on several synced devices can create duplicate cards.

## Re-importing

To get new and edited cards, download from the same link and import again. If the import screen shows an **Update notes** option, leave it on **If newer**, the default, so edited cards are updated.

Each card's identity comes from its path under `src/`. Importing a newer build updates existing cards in place and keeps their review history. Note that:

- **Renaming or moving a file** creates a new card. Delete the old one in Anki.
- **Deleting a file** does not remove the card from Anki, because importing only adds and updates. Delete it in Anki yourself.
