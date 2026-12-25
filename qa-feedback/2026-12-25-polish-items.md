# QA Feedback — 2026-12-25 (OpenClaw Round 1 Fixed Builds)

Verified on Playwright headless Chromium (390×844 & 320×568):
- **CASE 01 fixed**: 390px `184/184 PASS` · 320px `79/79 PASS` · console/404/overflow `0`
- **CASE 02 fixed**: 390px `258/258 PASS` · 320px `101/101 PASS` · console/404/overflow `0` · contrasting `C1~C4` paths changed afterword & risk (`7/9` vs `2/9`)

## Remaining Visual Polish Items (Next Round)
1. **CASE 01 — BAD ENDING A image vs text mismatch**: Text now says `1107호의 문이, 안쪽에서 천천히 열렸다.`, but background photo `door_open_804.jpg` clearly shows door plaque **`804`**. Either replace/adjust the photo or align the ending sentence.
2. **CASE 02 — Raw `C1:`~`C4:` debug prefixes & missing CSS**: Afterword lines render raw `C1:`/`C2:`/`C3:`/`C4:` prefixes with unstyled plain paragraphs (`.choice-afterword` / `.choice-risk` have no dedicated CSS). Style cleanly as a player-facing case summary card and drop raw IDs.
3. **CASE 02 — Report modal parity**: Add the choice afterword & risk summary to the 9:16 shareable report modal (`#reportCard`), not just the ending screen.
