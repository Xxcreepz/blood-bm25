# bm25

[![BloodPkg](https://bloodpkg.org/badge/xxcreepz/blood-bm25.svg)](https://bloodpkg.org/pkg/xxcreepz/blood-bm25/)

Finds the passages of a set of texts that best answer a query, for [Blood](https://github.com/anomalyco/blood). Pure Blood: no C, no FFI, no `needs`, no model and no index file.

```blood
let s = bm25.Search.new("when does my lease end?")
for i in 0..texts.len() { s.add(i, titles[i], texts[i]) }
for hit in s.best(5, 2) {              // five passages, two at most of the same text
    let passage = texts[hit.doc][hit.start..hit.end]
}
```

- Texts go in one at a time and are not kept: memory grows with the passages that match, not with the collection.
- Passages of about 1,200 bytes that end at a blank line, a line or a sentence when there is one near. A character is never split.
- Ignores case and Latin accents. `stem` trims plurals and final vowels, which suits Spanish, Portuguese and English; other languages match whole words.
- Words of the query found in the title count too. A passage with several of the words beats one that repeats a single word.

Searching 600 files (26 MB) took 0.5 s on an M1, reading them included, with 8 MB of memory.

It matches words, not meanings: «car» does not find «vehicle». Text without spaces between words (Chinese, Japanese) is not segmented.

```
blood build bm25.tool.main -o find && ./find "how is it used" README.md
```

```
blood pkg add github:Xxcreepz/blood-bm25@v0.1.0 --name bm25
```

MIT licensed.
