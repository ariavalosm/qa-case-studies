# QA Case Studies
 
Real-world QA automation cases: the problem, the analysis, the dead ends and the solution. Not polished success stories; I keep the wrong turns because that's where the learning is.
 
> 🇪🇸 **Resumen:** casos reales de automatización QA con el razonamiento detrás de cada decisión, incluyendo lo que no funcionó.
 
---
 
## Cases
 
| # | Case | What it's about | Tools |
|---|------|-----------------|-------|
| 01 | [Fixing a weak test oracle](./01-weak-test-oracle) | A payment test passed even when the sale wasn't registered. I replaced the visual check with backend validation, cross-checked it against the database and ran regression across multiple tenants. | Playwright, TypeScript, SQL |
 
*More cases coming. I'm adding one at a time.*
 
## How each case is written
 
Every case follows the same structure so it's quick to scan:
 
1. **Context and risk**: what was happening and why it mattered.
2. **Analysis**: how I thought about it, what I prioritized and what I discarded.
3. **Solution**: strategy, test design and code where it helps.
4. **Result**: what improved.
5. **Lessons**: what I'd do differently.
## What you'll find here
 
- Test strategy and test oracle design
- E2E automation with Playwright
- API and database validation
- Regression across shared, multi-tenant code
- Working with AI as a pairing partner in QA: what it got right, where it assumed wrong and how I verified it
## A note on the examples
 
All cases come from real work, but they are **anonymized**: no company, client or system names, no real data or credentials. Code snippets are rewritten as generic examples.
 
## About me
 
QA Engineer with a full-stack background (React, Next.js, TypeScript). I build test automation frameworks and care about tests that verify what actually matters. Based in Lima, Peru.

 
