# Naming

## 1. Intention-revealing names
Name must answer why it exists, what it does, how it's used. Scope size should match name length (single letters only for tiny loop counters).

```javascript
// Bad
for (let e = 0; e < 7; e++) { total += (data[e] * 4) / 5; }

// Good
const MAX_CLASSES_PER_STUDENT = 7;
const DAYS_PER_IDEAL_DAY = 4;
const WORK_DAYS_PER_WEEK = 5;
for (let i = 0; i < MAX_CLASSES_PER_STUDENT; i++) {
  sum += (taskEstimate[i] * DAYS_PER_IDEAL_DAY) / WORK_DAYS_PER_WEEK;
}
```

## 2. Avoid disinformation
Don't call a map a "List"; avoid names that differ only in near-invisible ways (`l` vs `1` vs `O` vs `0`).

```javascript
// Bad
let accountList = { "user1": {name: "John"} }; // it's a map, not a list

// Good
let accountsMap = { "user1": {name: "John"} };
```

## 3. Meaningful distinctions
If two names differ, they must mean different things. Reject noise suffixes (`Info`, `Data`, `Manager`, `Handler`) used only to dodge a naming collision.

```javascript
// Bad
function getUser() {} function getUserInfo() {} function getUserData() {}
class OrderManager {} class OrderHandler {}

// Good
class OrderValidator {} class OrderRepository {} class OrderNotifier {}
```

## 4. Pronounceable
```javascript
// Bad
class DtaRcrd102 { private genymdhms: Date; }

// Good
class Customer { private generationTimestamp: Date; }
```

## 5. Searchable
Single letters and magic numbers are unsearchable in a large codebase.

```javascript
// Bad
let d; const r = u.filter(x => x.s === 'a');

// Good
let elapsedTimeInDays;
const activeUsers = users.filter(user => user.status === 'active');
```

## 6. Avoid encodings (Hungarian notation)
Modern type systems make type prefixes redundant.

```typescript
// Bad
let strFirstName: string; let iAge: number; let bIsLoggedIn: boolean;

// Good
let firstName: string; let age: number; let isLoggedIn: boolean;
```

## 7. Avoid mental mapping
Don't force the reader to translate cryptic short names back to real concepts.

```javascript
// Bad
const r = 'https://api.example.com';
const u = fetchUser(r);
const a = u.permissions.includes('admin');

// Good
const apiUrl = 'https://api.example.com';
const user = fetchUser(apiUrl);
const isAdmin = user.permissions.includes('admin');
```
