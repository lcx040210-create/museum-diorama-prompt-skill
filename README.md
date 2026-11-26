# Museum Diorama Prompt — 可验收的 3D 场景提示词范式

A reusable prompt-writing skill for museum-grade interactive 3D dioramas,
architectural cutaways, and single-file Three.js/WebGL scenes.

Distilled from the "CHONGQING 8D RAIN BOX" prompt （重庆 8D 山城雨夜微缩沙盘）:
treat the prompt as an engineering contract, not a mood description —
every requirement must be checkable by a number, a named object, a
screenshot, or a deterministic hook.

## Contents

- `SKILL.md` — the 7-part paradigm: lock the deliverable → layer the
  content → embed anti-laziness clauses → quantify interaction → list
  technical landmines → require deterministic QA hooks → self-verify
  before delivery. Includes the anti-laziness clause library,
  Three.js/WebGL (Chrome Metal ANGLE) safety rules, HUD/callout rules,
  and priority triage for over-dense specs.
- `template.md` — a fill-in-the-slots prompt template that produces a
  contract-grade diorama prompt for any subject.

## Use

Ask your agent to write, review, or execute a diorama/WebGL scene prompt
"per the museum-diorama-prompt skill", or fill `template.md` directly.
