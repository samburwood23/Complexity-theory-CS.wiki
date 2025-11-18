# Type Theory and Parametricity

## Overview

Type theory provides the mathematical foundation for understanding how we can write code that works uniformly across different data types. Parametricity, often called "theorems for free," shows how type signatures alone can tell us profound things about what a function can and cannot do.

## Core Concepts

### Parametric Polymorphism

Parametric polymorphism allows functions to be written generically, operating on values without depending on their type. This is distinct from:
- **Ad-hoc polymorphism** (overloading): Different implementations for different types
- **Subtype polymorphism** (inheritance): Operating on subtypes through a base type interface

```haskell
-- A parametrically polymorphic function
identity :: ∀a. a → a
identity x = x
```

### The Parametricity Theorem

Given a polymorphic function, its behavior is constrained by its type signature. The function cannot inspect, create, or modify values of the polymorphic type - it can only shuffle them around.

#### Example: List Functions

```haskell
mystery :: ∀a. [a] → [a]
```

This function can only:
- Return the empty list
- Return a subset of the input
- Rearrange elements
- Duplicate elements

It **cannot**:
- Create new elements of type `a`
- Modify existing elements
- Make decisions based on element values

### Free Theorems

From type signatures alone, we can derive properties that must hold:

```haskell
map :: ∀a b. (a → b) → [a] → [b]

-- Free theorem:
map f . map g = map (f . g)
```

This fusion law comes "for free" from the type signature - any correct implementation must satisfy it.

## The Curry-Howard Correspondence

Types are propositions, programs are proofs. This deep connection means:
- Type checking = Proof verification
- Type inference = Proof search
- Polymorphic types = Universal quantification

### Practical Implications

```typescript
// TypeScript example showing type-level programming
type If<C extends boolean, T, F> = C extends true ? T : F;
type IsEmpty<T extends readonly unknown[]> = T extends readonly [] ? true : false;

// The type system becomes a logic programming language
```

## System F and Higher Kinds

### System F (Polymorphic Lambda Calculus)

The theoretical foundation for parametric polymorphism:
- Type abstraction: `Λα. e`
- Type application: `e [τ]`

### Higher-Kinded Types

Abstraction over type constructors, not just types:

```haskell
class Functor f where
  fmap :: ∀a b. (a → b) → f a → f b
```

Here `f` has kind `* → *` (takes a type, returns a type).

## Limitations and Boundaries

### The Expression Problem

The fundamental tension between:
- Adding new data variants (easy in functional languages)
- Adding new operations (easy in object-oriented languages)

Parametric polymorphism doesn't solve this - it's a fundamental trade-off in code organization.

### Parametricity Breaking

Real-world languages often break parametricity:
- Type casting/reflection
- `null` values
- Side effects
- Type classes/interfaces

```java
// Java breaks parametricity with null
public static <T> T identity(T x) {
    return null;  // Valid but violates parametric reasoning
}
```

## Engineering Applications

### Infrastructure as Code

Terraform's type system shows practical parametricity:

```hcl
variable "resources" {
  type = list(object({
    name = string
    tags = map(string)
  }))
}

# Functions must work uniformly over the structure
```

### Container Patterns

Docker, Kubernetes, and other container systems embody parametric principles:
- Containers are parametric over their contents
- Orchestration works uniformly regardless of application type

### CI/CD Pipelines

Generic pipeline stages that work over different artifact types:

```yaml
# GitHub Actions - parametric over job types
jobs:
  build:
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest, macos-latest]
    runs-on: ${{ matrix.os }}
```

## Connection to Other Theories

### Category Theory

Parametric polymorphism corresponds to natural transformations in category theory - mappings that preserve structure.

### Complexity Theory

Parametric functions often have predictable complexity:
- Cannot inspect elements → O(n) maximum for lists
- Cannot create elements → Space bounded by input

### Abstract Interpretation

Types as abstract interpretations:
- Concrete values → Abstract type
- Loss of information enables reasoning

## Practical Takeaways for Engineers

1. **Design for Parametricity**: When possible, make functions parametric to increase reusability
2. **Recognize the Limits**: Know when you need to break parametricity (serialization, logging)
3. **Use Types as Documentation**: Parametric types communicate constraints clearly
4. **Leverage Free Theorems**: Use laws that come from types for optimization and verification

## Common Pitfalls

- **Over-abstraction**: Making everything parametric can hurt readability
- **Performance costs**: Virtual dispatch and boxing in some languages
- **Type erasure**: Runtime type information loss (Java, TypeScript)

## Further Reading

- Wadler, P. (1989). "Theorems for Free!" - The foundational paper on parametricity
- Reynolds, J. C. (1983). "Types, Abstraction and Parametric Polymorphism"
- Cardelli, L., & Wegner, P. (1985). "On Understanding Types, Data Abstraction, and Polymorphism"

## Code Examples



Contains implementations in:
- Haskell (pure parametricity)
- Rust (parametricity with traits)
- TypeScript (structural typing)
- Terraform (infrastructure parametricity)

---

