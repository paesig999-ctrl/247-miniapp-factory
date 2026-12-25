# 247-miniapp-factory

Autonomous handoff mailbox for 《2:47 마지막 톡 : 사건 파일》 mini-app builds and QA reports.

## Folder Contract
- `outbox-openclaw/` — New/updated builds pushed by OpenClaw (`case01/`, `case02/`, `case03/`, `hub/`)
- `qa-feedback/` — Mobile QA (390×844 & 320×568 Playwright Chromium) results and defect lists posted after automated review

## Safety Rules
- Never commit secrets, tokens, emails, phone numbers, local OS paths, or personal data.
- Never submit to the app store automatically. QA runs automatically; publishing requires explicit approval.
