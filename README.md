# Manga Translation Workflow

A practical workflow for translating Japanese manga, Korean manhwa, and Chinese manhua from page images. Start with one representative page, compare the result with the original, and check the chapter before exporting it.

**[Translate a manga page with QuickManga](https://quickmanga.app/#translator)** · [Read the complete guide](https://quickmanga.app/guides/how-to-translate-manga)

## Prepare one page

Choose a clear page with a complete exchange between characters. Keep the speech bubbles and the surrounding panels visible. For a tall webtoon strip, prepare shorter sections and cut between panels. Number separate images in reading order, such as `001.jpg`, `002.jpg`, and `003.jpg`.

If you already have a chapter, QuickManga can import JPG, PNG and WebP images, ZIP or CBZ archives, and PDFs. A successful single-page test helps you choose the source language and spot reading or lettering issues before you translate more pages.

## Translate and compare

1. **Choose the language pair.** Set the source to the language printed on your page and the target to the language you want to read.
2. **Translate the representative page.** Open the original and the translated image together. Follow the speakers through the scene and check names, short replies, and captions.
3. **Inspect the lettering.** Look for remaining source characters, clipped lines, or a translation that is hard to read at phone size. Expand **Dialogue and captions** when available to inspect the recognized text and translation.
4. **Continue with the chapter.** Check the image order, translate the remaining pages, and download finished images together as a ZIP.

## Copyable review prompt

Give the reviewer the original page and its corresponding translated image. Include the source and target languages. If you have a text transcript, attach it with the two images.

```text
Review this comic translation page by page. Compare each translated line
with the supplied original and keep the panel order as shown.

For each issue, list the page, panel or bubble, the visible evidence, and
one suggested correction. Check meaning, speaker, names and forms of
address, and lettering that is clipped, missing, or left in the source
language. Mark unclear text as uncertain and identify what needs a
closer crop or a human language review.

Finish with the issues to fix before exporting the chapter.
```

## Chapter review checklist

- [ ] Pages and panels appear in the intended reading order.
- [ ] Replies belong to the right speaker.
- [ ] Character names, titles, and recurring terms are consistent.
- [ ] Dialogue and captions remain readable at the intended viewing size.
- [ ] Source lettering, missing lines, and uncertain translations have been reviewed.
- [ ] The downloaded files open correctly and contain the expected pages.

## Try a language-specific workflow

- [Japanese manga translator](https://quickmanga.app/japanese-manga-translator) for Japanese dialogue, including vertical speech balloons.
- [Korean manhwa translator](https://quickmanga.app/korean-manhwa-translator) for Korean webtoon dialogue and a Korean-to-English example.

Maintained by [QuickManga](https://quickmanga.app/).
