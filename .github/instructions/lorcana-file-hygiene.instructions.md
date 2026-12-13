---
name: lorcana-file-hygiene
description: Preserve readable UTF-8 and clean Markdown during authorized edits.
---

Preserve UTF-8, existing useful structure and unrelated edits. Correct obvious
mojibake introduced/encountered within scope, duplicate lines/references and broken
separators such as `- ---`. After encoding repairs verify readable Spanish/English.
Do not finish with empty headings, truncated sections or clearly broken links.
Keep cases consistent with their live template; do not use cleanup to rewrite
unrelated content.
