# life-decision-guide-ca — HowToLiveBetter, Canada (English) edition

A working custom skill: answer concrete life decisions from 《高性价比人生指南》 (HowToLiveBetter), with the book in English and jurisdiction entries localized to Canada (Ontario/Toronto).

- `SKILL.md` — methodology (lookup first, cite section+item, rank by cost/benefit/evidence, four currencies of return kept separate) + Canada Step 0 (911 / 988) + local alignment for this user.
- `references/book/` — 35 sections / 785 entries, offline.
- `references/index.tsv` — one line per entry, precomputed cost-effectiveness tier.
- `references/README.md` — question table mapping problems to sections.
- `references/docs/canada-localization-todo.md` — entries not yet localized, and what rewriting they need.
- `references/VERSION.txt` — base repos/commits, fork date, counts.

Bases: original eternity4719/HowToLiveBetter (Simplified Chinese, commit 2e42ee1, 2026-12-09; 35 sections / 785 entries) and the dlgrv English translation (`book/en/`, 34 sections / 772 entries). The 13 entries missing from the translation (incl. all of §35) were translated for this edition following the upstream TRANSLATION.md rules. Sibling editions: Taiwan (Traditional Chinese, doggy8088 fork, installed as `life-decision-guide`) and a Hong Kong edition built separately.
