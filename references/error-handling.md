# Error Handling

## 1. Exceptions over return codes
Error codes force the caller to interleave validation with normal logic, producing deep nesting.

```javascript
// Good
function sendMessage(msg) {
  try { deliverMessage(msg); }
  catch (error) { notifySender(msg.token, error); }
}
function deliverMessage(msg) {
  const sender = verifySession(msg.token);
  const channel = resolveChannel(msg.to);
  const content = moderate(msg.text);
  broadcast(channel, sender, content);
}
```

## 2. Write try/catch first
Sketch the `try/catch/finally` contract before filling in the algorithm — it defines the boundary up front.

```javascript
function withdraw(accountId, amount) {
  try { /* algorithm goes here */ }
  catch (error) { throw new TransactionFailed(error); }
  finally { await lock.release(accountId); }
}
```

## 3. Wrap third-party APIs
Don't let library-specific exception types leak into app logic — translate them at a wrapper boundary.

```java
public class ObjectStore {
  private S3Client s3;
  public File fetch(String key) {
    try { return s3.getObject(key); }
    catch (Exception e) { throw new StorageFailure(e); } // uniform app-level exception
  }
}
```

## 4. Special Case pattern
Don't use exceptions for expected, normal fallback paths — return a Special Case / Null Object matching the interface instead.

```java
public class StandardTaxRule implements TaxRule {
  public double calculate(double subtotal) { return subtotal * STANDARD_RATE; }
}
public TaxRule findFor(String region) {
  if (rules.containsKey(region)) return rules.get(region);
  return new StandardTaxRule(); // no exception needed for the common "no custom rule" case
}
```

## 5. Never return null (for collections/values)
Forces every caller to null-check. Return empty collections or sensible defaults instead.

```java
// Good
public List<Order> getOrders() { return orders == null ? List.of() : orders; }
public double getDiscount() { return discount == null ? 0.0 : discount; }

for (Order o : customer.getOrders()) { total += o.getAmount() - o.getDiscount(); } // no guards needed
```
