# Formatting

## 1. Read top-down like a newspaper
Entry/high-level function at the top of the file. Callees placed directly below their caller. Functions sharing a purpose (e.g. formatters) grouped together.

```javascript
function processUserReport(userId) { // headline
  let rawData = fetchUserData(userId);
  let report = buildReport(rawData);
  saveReport(report);
}
function fetchUserData(userId) { /* ... */ }      // directly below caller
function buildReport(data) { /* ... */ }
function saveReport(reportText) { /* ... */ }
function formatDate(dateString) { /* ... */ }     // grouped utilities at bottom
function formatScore(number) { /* ... */ }
```

## 2. Visual layout
Blank lines separate distinct concepts; related/sequential lines stay dense with no blank lines between them. Indentation should scale exactly with scope depth.

```typescript
class UserProfileService {
  private user: User;
  private cache: Map<string, string>;

  constructor(user: User) { /* ... */ }

  generateUserProfileBadge() {
    const { firstName, lastName, role, joinDate } = this.user; // dense cluster
    const yearsActive = new Date().getFullYear() - joinDate.getFullYear();

    const titlePrefix = yearsActive > 5 ? "Veteran" : "Member"; // dense cluster
    return `${titlePrefix} [${role}] - ${firstName} ${lastName}`;
  }
}
```

## 3. Placement
Local variables declared exactly where used, not hoisted to the top. Class properties are the exception — collect them at the top of the class body. Style choices (quotes, brackets, tabs/spaces) should follow team/linter convention, not personal preference.

```javascript
// Bad — declared long before use
function importUsers(csvData) {
  let skippedLog; let report;
  // ...30 lines...
  if (hasDuplicates) { skippedLog = buildDuplicateReport(); }
  // ...
  report = buildImportReport(validatedData);
  return report;
}

// Good
function importUsers(csvData) {
  // ...30 lines...
  if (hasDuplicates) {
    const skippedLog = buildDuplicateReport();
    notifyAdmin(skippedLog);
  }
  const report = buildImportReport(validatedData);
  return report;
}
```
