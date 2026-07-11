# Functions

## 1. Short
Blocks inside `if`/`else`/`while` should be one line, usually a call to a well-named function.

```javascript
// Bad
function uploadFile(file, userId) {
  const filePath = "uploads/" + userId + "/" + file.name;
  if (file.size > MAX_SINGLE_UPLOAD_SIZE) {
    // ...20 lines of chunking logic...
  } else {
    Storage.upload(filePath, file.buffer);
    return { path: filePath, method: "single" };
  }
}

// Good
function uploadFile(file, userId) {
  const filePath = buildFilePath(file, userId);
  if (file.size > MAX_SINGLE_UPLOAD_SIZE) return uploadFileInParts(file, filePath);
  return uploadFileAsSinglePart(file, filePath);
}
```

## 2. Do one thing
Test: can you extract a function whose name is *not* just a restatement of its implementation? If distinct labelable sections exist (`// Validation`, `// Calculation`), split them.

```javascript
// Good
function processOrder(order) {
  validateStockAvailability(order);
  const finalBill = calculateTotalBill(order);
  executeStripeCharge(order.token, finalBill);
  notifyWarehouse(order);
}
```

## 3. One level of abstraction per function
Code should read top-down, one level of abstraction deeper per step ("step-down rule").

```javascript
function processOrder(order) { // high-level intent only
  validateStockAvailability(order);
  const finalBill = calculateTotalBill(order);
  executeStripeCharge(order.token, finalBill);
  notifyWarehouse(order);
}
function calculateTotalBill(order) { // one level down
  const subtotal = sumItems(order.items);
  const discount = applyDiscount(subtotal);
  const tax = calculateTax(subtotal - discount);
  return subtotal - discount + tax;
}
```

## 4. Switch statements
A switch inherently does N things. Bury it once behind a factory; let polymorphism handle the rest.

```typescript
class EmployeeFactory {
  create(type: string, data: any): Employee {
    switch (type) {
      case 'fullTime': return new FullTimeEmployee(data);
      case 'partTime': return new PartTimeEmployee(data);
      default: throw new Error("Invalid type");
    }
  }
}
// callers just do: employee.calculatePay() — no switch in sight
```

## 5. Argument count
0 (niladic) best, 1–2 fine, 3 needs strong justification. Unrelated dyads (e.g. `message, smtp`) force order-checking — convert to a method call.

```javascript
// Bad
sendEmail(message, smtp);

// Good
smtp.sendEmail(message);
```

## 6. Group arguments into objects
4+ loose primitives → group into one object/concept.

```javascript
// Bad
function saveUser(name, email, age, city, isPremium) {}

// Good
function saveUser(user) {}
saveUser({ name: "John", email: "john@test.com", age: 25, city: "NYC", isPremium: true });
```

## 7. No flag or output arguments
A boolean flag means the function does two things. An argument mutated only to pass data back out breaks caller expectations.

```javascript
// Bad
function createUser(isAdmin) { if (isAdmin) setupAdminAccount(); else setupMemberAccount(); }
function findMax(numbers, result) { result["sum"] = Math.max(...numbers); }

// Good
function createAdminAccount() {} function createMemberAccount() {}
function findMax(numbers) { return Math.max(...numbers); }
```

## 8. No hidden side effects
Function name must promise exactly what happens — no secret mutation of external state.

```javascript
// Bad
function checkPassword(password) {
  if (password === storedPassword) { Session.initialize(); return true; } // hidden!
  return false;
}

// Good
function checkPassword(password) { return password === storedPassword; }
if (checkPassword(password)) initializeSession();
```

## 9. Command/query separation
A function either mutates state (command) or returns data (query) — never both.

```javascript
// Bad — is this checking or setting?
if (set("role", "admin")) {}

// Good
if (!attributeExists("role")) setAttribute("role", "admin");
```

## 10. Prefer exceptions over error codes
Error codes force deep nested checks. Throw, and isolate `try/catch` from the operational pipeline.

```javascript
// Good
function registerUser(userData) {
  try { performRegistration(userData); }
  catch (error) { showError(error.message); }
}
function performRegistration(userData) {
  createAccount(userData); createProfile(userData);
  sendWelcomeEmail(userData.email); redirectToDashboard();
}
```

## 11. Don't repeat yourself
Every piece of business knowledge should have one authoritative representation.

```javascript
// Good
async function fetchData(endpoint, timeout = 5000) {
  const res = await fetch(endpoint, { timeout });
  if (!res.ok) throw new Error('Failed');
  return res.json();
}
const getUsers = () => fetchData('/api/users');
const getPosts = () => fetchData('/api/posts');
```

## 12. Expect to rewrite
First draft is allowed to be messy. Get tests passing, then refactor/extract/rename behind that safety net — don't expect clean code on the first pass.
