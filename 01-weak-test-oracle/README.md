# A green test that lied: validating a sale through the backend
 
*Case study: fixing a weak test oracle in a Playwright suite*
 
> **Resumen (ES):** Una prueba de pago en efectivo pasaba en verde aunque la venta no se registrara. Reemplacé la validación visual por una validación contra la respuesta del backend, la crucé con la base de datos y la regresé en 12+ tenants. Incluye los caminos que no funcionaron.
 
**Role:** QA automation (tech lead of the QA area) · **Stack:** Playwright, TypeScript, SQL · **Worked with:** Claude as a pairing assistant
**Date:** 24 November 2026
**Context:** multi-tenant ticketing platform, E2E suite shared by 18 tenants across 3 countries.
 
**TL;DR**
- **Problem:** a payment test passed even when the sale was never registered (a false positive).
- **Approach:** after a failed attempt to read the receipt window, I validated the backend response instead and cross-checked it against the database.
- **Result:** the test now fails if no ticket is created; regression on 12+ tenants found no failures, plus one real bug caught along the way.
*Code snippets are simplified, generic examples, not the original code.*
 
---
 
## 1. The problem: a false positive
 
The cash-payment flow had a **weak test oracle** (ISTQB: the mechanism a test uses to decide if the result is correct).
 
If no visual confirmation appeared (receipt window, dialog), the helper just returned without error. The test went green even when **the sale was never registered in the backend**. A test that passes without checking what matters.
 
Acceptance criteria: wait for the sale-registration response, read the receipt, confirm the cart is empty, and exclude the print window from the popup auto-close.
 
## 2. Attempt 1: a race condition in popup handling
 
An `auto` fixture closes any non-main window to avoid orphan windows between tests. It competed for the same `'page'` event as the code trying to read the receipt, and since it registered first, it won almost every time.
 
**Fix:** a per-page flag backed by a `WeakSet` (no state leaking between parallel tests) that tells the fixture "I'm expecting a popup, don't close it".
 
```ts
const expectingPopup = new WeakSet<Page>();
export const expectPopup = (p: Page) => expectingPopup.add(p);
export const clearExpectedPopup = (p: Page) => expectingPopup.delete(p);
export const isPopupExpected = (p: Page) => expectingPopup.has(p);
```
 
**Discarded:** reordering listeners (depends on Node's internal ordering, fragile) and removing the auto-close (it protects every other flow).
 
## 3. Attempt 2 (failed): reading the receipt visually
 
The receipt opened in a print view that closed itself. The AI's first guess was that it was a native PDF viewer, but I didn't want to guess: I asked the developers whether there was a way to exit the print view so I could read the page and learn what tools the structure was built with. Reading the app's source then showed it was plain HTML that calls `window.print()` and then `window.close()` on load, not a PDF.
 
A question of mine unlocked it: *"why doesn't the window close manually but it does under automation?"* In a real browser `window.print()` **blocks** until the human dismisses the dialog; under Playwright it doesn't, so the close timer fires almost instantly.
 
With temporary diagnostics, 4 real scenarios on one tenant showed the window was **never** detected. I dropped the visual approach based on that evidence.
 
## 4. The pivot: validate the backend response
 
I reframed the goal: *every sale must generate a ticket; if it doesn't, that's a bug.* I didn't need to read the receipt, I needed to confirm the ticket was created, which the backend already reports.
 
Two technical problems on the way:
 
- **`No resource with given identifier found`**: reading the body after `waitForResponse` fails because Chromium releases the network buffer. Fix: intercept with `page.route()` and read the body with `route.fetch()`.
- **`Unexpected token 'j'`**: the response was **JSONP**, not JSON. I wrote a small helper to unwrap it.
```ts
function parseJsonpBody(text: string) {
  const m = text.match(/^[^(]*\(([\s\S]*)\)\s*;?\s*$/);
  return JSON.parse(m ? m[1] : text);
}
 
await page.route('**/registerSale*', async (route) => {
  const response = await route.fetch();
  saleCaptured.resolve(parseJsonpBody(await response.text()));
  await route.fulfill({ response });
});
```
 
The assertion checks that a ticket ID exists; if the sale "succeeds" without one, the test fails with an explicit message.
 
## 5. Cross-checking against the database
 
I didn't want to trust the API alone. I ran a real sale on a staging tenant, took the returned ticket ID and queried the database: **100% match** between the API payload and the persisted row. (Side note: my first query failed because a field I assumed was a column was actually computed by concatenation in the controller. Reading the code again fixed it.)
 
## 6. A requirement that was wrong
 
The criteria asked to confirm the cart ends empty. The assertion failed consistently. Instead of forcing it, I looked at the failure screenshot: a new row was ready for the next ticket. By design, the counter supports continuous selling. I **removed the check** rather than bending it to a behavior that didn't exist.
 
## 7. The surprise during regression
 
The page object is shared by all tenants, so regression was mandatory. Watching the run headed, I noticed a window that didn't close. A diagnostic attachment showed my earlier conclusion was only true for one tenant:
 
| Tenant | Receipt behavior |
|---|---|
| A | No window, self-destructs |
| B | Real new window, detected (6/6 runs) |
| C | Real new window, detected (4/4 runs) |
| D | No window; a dialog appears on the same page |
 
When I simplified the code earlier, I had removed the window-closing logic for tenants where it **does** appear, which would have left orphan windows. I restored it, documented the reason, and **publicly corrected** my earlier ticket comment.
 
Several first-pass failures turned out to be environmental (the shared staging environment's active company had been switched manually). Re-runs were clean.
 
## 8. Approaches compared
 
| Approach | Pro | Con | Result |
|---|---|---|---|
| Read the receipt visually | Direct evidence | 0% detection on dev tenant; format varies per tenant | Discarded |
| UI state only | Simple | It *was* the false positive | Discarded |
| **Backend JSON + DB cross-check** | Reliable, fast, independent of rendering | No visual evidence of the receipt | **Chosen** |
| Hybrid (JSON + window) | "Double safety" | Extra code that adds nothing to the oracle | Kept only as diagnostic, not as an assert |
 
## 9. Outcome
 
- New oracle: intercepted, unwrapped and validated backend response, cross-checked against the database.
- Visible evidence in every report: a named step plus the validated JSON attached, using the existing custom reporter (no new infrastructure).
- Regression on 12 additional tenants (3 countries): no failures related to the change.
- One real bug caught during regression (orphan windows).
## 10. Lessons
 
1. **Verify before trusting**, including my own conclusions. "Never detected" held for 4 runs and failed on the 5th tenant.
2. **Real code beats assumptions.** Two reasonable hypotheses (native PDF, empty cart) fell apart when I read the source or looked at a real screenshot.
3. **When the UI can't be validated reliably, find a source of truth closer to the data.**
4. **Timing problems are usually races between uncoordinated pieces of code**, not slow tests.
5. **Removing a "dead" branch based on one case is risky.** True for one tenant does not mean true for 17 others.
## 11. How I worked with the AI
 
- I asked conceptual questions first (what is an oracle? is this verification or regression? do I need all 18 tenants?) before touching code.
- The AI proposed; I decided. When its assumptions were wrong (the PDF hypothesis, the DB column), I pushed for evidence instead of accepting them, including asking the developers directly.
- Every claim got evidence: diagnostic runs, source code, DB queries, screenshots.
- I kept the dead ends in this write-up on purpose. They are part of the work.
