# বাংলা কত পারো?

A 60-second Bangla browser game for Ekushey. Ten quick rounds: fuse falling letters into juktakkhor, build words, catch wrong spellings, split conjuncts and pick meanings. Ends with a title, a score card and a challenge link.

**Play:** https://prantoverse.github.io/banglakotoparo/

## Run

One static `index.html`, no build step or dependencies.

```
python3 -m http.server 8000
```

Every push to `main` deploys to GitHub Pages.

## Edit

Everything is in the script at the bottom of `index.html`.

| Constant | What it holds |
|---|---|
| `MERGE` | before, after, letters, juktakkhor, clue |
| `GATHER` | word pieces, clue |
| `SPELL` | correct spelling first, then wrong ones |
| `BREAK` | juktakkhor, correct split first |
| `MEAN` | word, correct meaning first |
| `PLAN` | order of the 10 rounds (`m` merge, `w` word, `s` spelling, `b` break, `d` meaning) |
| `TITLES` | minimum score, title, line |
| `TOTAL` | seconds on the clock |

Challenge links look like `#qabc12-8`: a seed that picks the questions, then the score to beat. Changing the word bank changes the questions behind old links.

## Before a public campaign

The word bank has not been checked against the Bangla Academy dictionary yet.
