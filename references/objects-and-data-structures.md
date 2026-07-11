# Objects & Data Structures

## 1. Data abstraction
Private fields with plain getters/setters aren't abstraction — they still expose the data's shape. Hide the underlying representation behind behavior.

```java
// Bad — shape fully exposed despite "privacy"
public class Point { private double x, y; public double getX(){...} public void setX(double x){...} }

// Good — interface hides whether it's rectangular or polar internally
public interface Point {
  double getX(); double getY(); void setCartesian(double x, double y);
  double getR(); double getTheta(); void setPolar(double r, double theta);
}
```

## 2. Data/object anti-symmetry
Procedural code (data structures + functions) makes adding new *operations* easy but new *types* hard. OO code makes adding new *types* easy but new *operations* hard.

- Expect to add new **behaviors** often → use data structures + procedures.
- Expect to add new **types** often → use objects + polymorphism.

```java
// Procedural: easy to add area(), perimeter(); hard to add new shapes without touching Geometry
public class Geometry {
  public double area(Object shape) {
    if (shape instanceof Square) { /* ... */ }
    if (shape instanceof Rectangle) { /* ... */ }
  }
}

// OO: easy to add new Shape classes; hard to add a new operation without touching every class
public interface Shape { double area(); }
public class Square implements Shape { public double area() { return side * side; } }
```

## 3. Law of Demeter
A method should only talk to: itself, objects it created, objects passed in as arguments, or its own instance variables. Avoid "train wrecks" (chained lookups reaching through strangers).

```java
// Bad
String outputDir = ctxt.getOptions().getScratchDir().getAbsoluteFile().getPath();

// Good — tell the object what you want, let it hide the traversal
BufferedOutputStream bos = ctxt.createScratchFileStream(classFileName);
```

## 4. Hybrids, DTOs, Active Records
- **Hybrid** (data + business logic mixed) = worst of both worlds — avoid.
- **DTO**: pure data, no behavior — for moving data across boundaries.
- **Active Record**: DTO + `save()`/`delete()` only — no business rules added on top.

```java
// Bad — Active Record turned Hybrid
public class Product extends ActiveRecord {
  private double price;
  public void save() { ... }
  public double applyDiscount(double pct) { return price * (1 - pct / 100); } // business logic snuck in
}

// Good — separated
public class Product extends ActiveRecord { private double price; public void save(){...} }
public class ProductPricing {
  public double applyDiscount(Product product, double pct) { return product.getPrice() * (1 - pct / 100); }
}
```
