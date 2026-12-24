# 配对矩阵 Match Grid

A neon-tech Chinese vocabulary matching game for **Integrated Chinese Levels 1–2, Lessons 1–20**.
Three hex tiles make one word — the characters, the pinyin and the English. Click the three
that go together and they flare and vanish. Get it wrong and they flash red.

**Ms. Zhu's Mandarin Classroom · 祝老師** · Arroyo High School, San Lorenzo USD

---

## How students play

1. Choose a lesson, or a mixed review (All L1–20, L1–10, L11–20).
2. Read the colour key: **cyan = 汉字**, **amber = 拼音**, **green = English** (each tile is also labelled).
3. Press **▶ 开始 Start**.
4. Click one cyan, one amber and one green tile that make the same word. Say it out loud.
5. Clear the whole grid to finish. The clock runs, and each student's best time is saved
   in their own browser.

Press **N** for a new round. **← 课文 Lessons** goes back to the lesson list.

## Teacher options

On the lesson screen: **4 / 5 / 6 / 8 words** a round, **汉字 + 拼音 + English** (three
tiles) or **汉字 + English** (two tiles, faster), and sound on or off. The choices are
remembered on that device, so set them once per class computer.

Works on a projector, a Chromebook or a phone. Nothing to log into, nothing to install.

## Publish on GitHub Pages

1. Push this folder to a **public** repository.
2. **Settings → Pages →** Source: *Deploy from a branch*, Branch: **main**, Folder: **/ (root)**.
3. The site is live about a minute later at `https://<username>.github.io/<repo>/`.

## Files

- `index.html` — the entire site: game, lesson list and vocabulary, in one self-contained
  file. No build step, no dependencies, works offline once it has loaded.

## Vocabulary

703 words across 38 dialogues, taken from the Lesson 1–20 study guides used in class.

| Lesson | Dialogue | Words |
|---|---|---|
| 1 | Dialogue 1 | 15 |
| 1 | Dialogue 2 | 11 |
| 2 | Dialogue 1 | 18 |
| 2 | Dialogue 2 | 17 |
| 3 | Dialogue 1 | 28 |
| 3 | Dialogue 2 | 14 |
| 4 | Dialogue 1 | 20 |
| 4 | Dialogue 2 | 16 |
| 5 | Dialogue 1 | 24 |
| 5 | Dialogue 2 | 11 |
| 6 | Dialogue 1 | 29 |
| 6 | Dialogue 2 | 12 |
| 7 | Dialogues 1 & 2 | 40 |
| 8 | Dialogue 1 | 22 |
| 8 | Dialogue 2 | 14 |
| 9 | Dialogue 1 | 28 |
| 9 | Dialogue 2 | 19 |
| 10 | Dialogue 1 | 23 |
| 10 | Dialogue 2 | 15 |
| 11 | Dialogue 1 | 13 |
| 11 | Dialogue 2 | 15 |
| 12 | Dialogue 1 | 33 |
| 12 | Dialogue 2 | 21 |
| 13 | Dialogue 1 | 14 |
| 13 | Dialogue 2 | 26 |
| 14 | Dialogues 1 & 2 | 43 |
| 15 | Dialogue 1 | 15 |
| 15 | Dialogue 2 | 16 |
| 16 | Dialogue 1 | 10 |
| 16 | Dialogue 2 | 11 |
| 17 | Dialogue 1 | 17 |
| 17 | Dialogue 2 | 23 |
| 18 | Dialogue 1 | 13 |
| 18 | Dialogue 2 | 17 |
| 19 | Dialogue 1 | 22 |
| 19 | Dialogue 2 | 18 |
| 20 | Dialogue 1 | 13 |
| 20 | Dialogue 2 | 15 |

To change a word, edit the `VOCAB` object near the top of the `<script>` block in
`index.html`. Each entry is `["汉字", "pīnyīn", "English", "part of speech"]`.
