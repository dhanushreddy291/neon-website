---
title: 'Code block line-number wrapping repro'
subtitle: 'Minimal reproduction for shouldWrap combined with showLineNumbers'
author: dhanush-reddy
enableTableOfContents: true
isDraft: true
createdAt: '2026-12-22T00:00:00.000Z'
updatedOn: '2026-12-22T00:00:00.000Z'
---

The code block below uses both `shouldWrap` and `showLineNumbers`. Lines 1-9 render normally, but lines 10 and above split their line numbers across two lines.

```ts shouldWrap filename="example.ts" showLineNumbers
const a = 1;
const b = 2;
const c = 3;
const d = 4;
const e = 5;
const f = 6;
const g = 7;
const h = 8;
const i = 9;
const j = 10;
const k = 11;
const l = 12;
```
