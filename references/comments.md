# Comments

## Good comments

**Explain why, not what** — business context or a constraint invisible to the code itself.
```javascript
// prevents abuse while keeping free tier viable
if (requestCount > 5) return rateLimitError();
```

**Warnings and TODOs** — TODOs need an actionable trigger, not just "clean up later."
```javascript
// WARNING: Takes too long to run. Skip during quick test cycles.
function testWithReallyBigFile() { writeLinesToFile(10_000_000); }

// TODO: Remove workaround when Chrome fixes bug #114883.
element.style.transform = 'translateZ(0)';
```

**Public API docs** (JSDoc etc.) — fine for downstream consumers; keep license headers collapsible at file top.

## Bad comments — avoid these

**Redundant/noise** — comment restates the code.
```javascript
// Bad
// if there are no items in the cart, return early
if (cart.items.length === 0) return;

// Good — just delete the comment
if (cart.items.length === 0) return;
```

**Misleading** — comment drifted from what the code now does. Delete rather than leave stale.

**Version-control-as-comment** — no author/changelog/commented-out-code blocks; git log already has this.

**Visual clutter** — no ASCII-art dividers, no embedded HTML markup in comments.

**Poor communication** — no cryptic personal notes ("R.J. said this might..."); write it as a clear actionable TODO instead.

## The refactoring principle
If a comment apologizes for or explains overly complex code, **fix the code, not the comment** — extract explanatory variables or a well-named function instead.

```javascript
// Bad
// Show banner if store is open during core business days
if (currentHour >= OPENING_HOUR && currentHour < CLOSING_HOUR && currentDay !== SATURDAY && currentDay !== SUNDAY && !isHoliday) {
  showOpenBanner();
}

// Good
const isBusinessHour = currentHour >= OPENING_HOUR && currentHour < CLOSING_HOUR;
const isBusinessDay = currentDay !== SATURDAY && currentDay !== SUNDAY && !isHoliday;
if (isBusinessHour && isBusinessDay) showOpenBanner();
```
