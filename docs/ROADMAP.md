# bmb-test Roadmap

> The human verification layer for BMB

This document outlines the development roadmap for bmb-test, the trust interface between humans and AI-generated BMB code.

---

## Vision

**Problem**: BMB contracts are machine-verifiable but human-unreadable. Without human verification, there's no human trust.

**Solution**: Tests become the human-readable specification layer that bridges intent and implementation.

```
Human Intent → Tests (readable) → AI Code + Contracts (unreadable) → Machine Verification
                  ↑                                                            ↓
                  └──────────────── Trust established ←────────────────────────┘
```

### Self-Hosting

**bmb-test is written in BMB.** This proves:

1. BMB is mature enough for real tooling
2. AI can generate complex BMB applications
3. The ecosystem is self-consistent

bmb-test is both a tool and a demonstration of BMB's capabilities.

---

## Success Metrics

| Metric | Target |
|--------|--------|
| Example readability | Verifiable in <3 seconds |
| Contract coverage by examples | >90% of public functions |
| Human approval rate | >95% of AI-generated code passes examples |
| Time to trust | <30 seconds to understand any function |

---

## Current Status: Concept

```
[░░░░░░░░░░░░░░░░░░░░] 0% Complete
```

---

## Milestones

### v0.1.0 — Foundation (ETA: 3 weeks)

**Goal**: Basic `#[example]` test runner.

#### Core Features

- [ ] `#[example]` attribute parsing
- [ ] Test discovery and execution
- [ ] Pass/fail reporting
- [ ] Basic assertion support
  - [ ] `assert(expr)`
  - [ ] `assert_eq(a, b)`
  - [ ] `assert_ne(a, b)`

#### CLI

- [ ] `bmb test` — run all tests
- [ ] `bmb test <file>` — run specific file
- [ ] `bmb test --filter <pattern>` — filter tests

#### Output Format

```
$ bmb test

Running 12 examples...

sort_examples
  ✓ basic case
  ✓ empty array
  ✓ single element
  ✗ duplicates
    Expected: [1, 2, 2]
    Actual:   [1, 2]

binary_search_examples
  ✓ found at middle
  ✓ not found

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Passed: 10 | Failed: 2 | Total: 12
```

---

### v0.2.0 — Scenario Tests (ETA: +2 weeks)

**Goal**: Support multi-step scenarios for business logic.

#### Features

- [ ] `#[scenario]` attribute
- [ ] Step-by-step execution
- [ ] Intermediate state assertions
- [ ] Failure point identification

#### Syntax

```bmb
#[scenario]
fn checkout_flow() {
    let cart = Cart::new();
    
    // Step 1
    cart.add("Apple", 3);
    assert(cart.count() == 3);
    
    // Step 2
    cart.apply_discount("10OFF");
    assert(cart.discount_applied());
    
    // Step 3
    let order = cart.checkout();
    assert(order.is_ok());
}
```

#### Output

```
checkout_flow
  Step 1: cart.add ✓
  Step 2: cart.apply_discount ✓
  Step 3: cart.checkout ✗
    Failed at: assert(order.is_ok())
    order = Err(InsufficientStock)
```

---

### v0.3.0 — Contract Audit (ETA: +3 weeks)

**Goal**: Verify examples align with contracts.

#### Features

- [ ] `bmb test --audit` command
- [ ] Contract extraction from source
- [ ] Example-contract alignment check
- [ ] Missing example detection
- [ ] Redundant example detection

#### Audit Report

```
$ bmb test --audit

Contract Audit Report
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

sort (src/sort.bmb:15)
  Contracts:
    pre:  arr.len() <= 10000
    post: forall i: 0..ret.len()-1. ret[i] <= ret[i+1]
    post: ret.len() == arr.len()
    
  Example Coverage:
    ✓ Demonstrates: ascending order output
    ✓ Demonstrates: length preservation
    ✗ Missing: large array (near limit)
    ✗ Missing: negative numbers
    
  Suggestions:
    Add example: assert(sort(&[-3, -1, -2]) == [-3, -2, -1]);
    Add example: assert(sort(&large_array_9999()).len() == 9999);

binary_search (src/search.bmb:42)
  Contracts:
    pre:  is_sorted(arr)
    post: ret.is_some() implies arr[ret.unwrap()] == target
    
  Example Coverage:
    ✓ Demonstrates: found case
    ✓ Demonstrates: not found case
    ✓ Demonstrates: empty array
    
  Status: COMPLETE ✓

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Functions: 2
Complete: 1 (50%)
Needs examples: 1
```

#### Alignment Rules

| Contract Pattern | Required Example Type |
|------------------|----------------------|
| `pre x > 0` | Positive input example |
| `post ret >= 0` | Non-negative output example |
| `post ret.len() == arr.len()` | Length preservation example |
| `forall i: 0..n` | Multiple index examples |
| `T?` return | Both Some and None examples |

---

### v0.4.0 — Equivalence Testing (ETA: +2 weeks)

**Goal**: Compare AI code against reference implementations.

#### Features

- [ ] `#[equivalence]` attribute
- [ ] Reference function definition
- [ ] Automatic input generation
- [ ] Difference reporting

#### Syntax

```bmb
#[equivalence(iterations = 1000)]
fn sort_matches_reference() {
    reference fn bubble_sort(arr: &[i32]) -> Vec<i32> {
        // Simple, obviously correct implementation
        let mut v = arr.to_vec();
        for i in 0..v.len() {
            for j in i+1..v.len() {
                if v[i] > v[j] { swap(&mut v[i], &mut v[j]); }
            }
        }
        return v;
    }
    
    // Test target against reference
    compare(optimized_sort, bubble_sort);
}
```

#### Output

```
sort_matches_reference
  Iterations: 1000
  ✓ All outputs match reference
  
  Performance comparison:
    Reference: 45.2ms avg
    Target:    0.8ms avg
    Speedup:   56x
```

---

### v0.5.0 — Golden Testing (ETA: +2 weeks)

**Goal**: Snapshot testing for complex outputs.

#### Features

- [ ] `#[golden]` attribute
- [ ] Snapshot file management
- [ ] Diff visualization
- [ ] Snapshot update command

#### Syntax

```bmb
#[golden("snapshots/ast_output.golden")]
fn parser_produces_correct_ast() {
    let code = "fn add(a: i32, b: i32) -> i32 = a + b;";
    return format_ast(parse(code));
}
```

#### Commands

```bash
# Run golden tests
bmb test --golden

# Update snapshots
bmb test --golden --update

# Review changes
bmb test --golden --diff
```

#### Output

```
parser_produces_correct_ast
  ✗ Snapshot mismatch
  
  --- expected (snapshots/ast_output.golden)
  +++ actual
  
    Function {
      name: "add",
      params: [
  -     Param { name: "a", type: "i32" },
  +     Param { name: "a", type: "i64" },
        Param { name: "b", type: "i32" },
      ],
    }
    
  Run `bmb test --golden --update` to accept changes.
```

---

### v0.6.0 — Example Generation (ETA: +3 weeks)

**Goal**: AI-assisted example generation from contracts.

#### Features

- [ ] `bmb test --generate` command
- [ ] Contract analysis
- [ ] Example synthesis
- [ ] Human review workflow

#### Workflow

```bash
$ bmb test --generate src/sort.bmb

Analyzing contracts for: sort

Contracts found:
  pre:  arr.len() <= 10000
  post: forall i: 0..ret.len()-1. ret[i] <= ret[i+1]
  post: ret.len() == arr.len()

Generating examples...

Generated 6 examples:

#[example]
fn sort_generated_examples() {
    // Basic case
    assert(sort(&[3, 1, 2]) == [1, 2, 3]);
    
    // Empty array
    assert(sort(&[]) == []);
    
    // Single element
    assert(sort(&[42]) == [42]);
    
    // Already sorted
    assert(sort(&[1, 2, 3]) == [1, 2, 3]);
    
    // Reverse sorted
    assert(sort(&[3, 2, 1]) == [1, 2, 3]);
    
    // Duplicates
    assert(sort(&[2, 1, 2]) == [1, 2, 2]);
}

Actions:
  [a] Accept all
  [e] Edit before saving
  [r] Regenerate
  [s] Skip
  
Choice: e
```

#### Generation Strategies

| Contract Pattern | Generated Example |
|------------------|-------------------|
| `pre x > 0` | `x = 1`, `x = 100` |
| `pre arr.len() <= N` | Empty, single, near-limit |
| `post is_sorted(ret)` | Unsorted → sorted pairs |
| `post ret.is_some() implies P` | Cases where Some expected |
| `post ret.is_none() implies Q` | Cases where None expected |

---

### v0.7.0 — Coverage Reporting (ETA: +2 weeks)

**Goal**: Behavior coverage, not line coverage.

#### Features

- [ ] `bmb test --coverage` command
- [ ] Behavior identification from contracts
- [ ] Example-behavior mapping
- [ ] Coverage report generation

#### Report

```
$ bmb test --coverage

Behavior Coverage Report
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

sort (src/sort.bmb)
  Input behaviors:
    ✓ empty array
    ✓ single element
    ✓ multiple elements
    ✓ already sorted
    ✓ reverse sorted
    ✓ with duplicates
    ✗ large array (>1000)
    ✗ negative numbers
    
  Output behaviors:
    ✓ ascending order
    ✓ same length
    ✓ same elements
    
  Coverage: 9/12 (75%)

binary_search (src/search.bmb)
  Input behaviors:
    ✓ empty array
    ✓ single element
    ✓ target at start
    ✓ target at end
    ✓ target at middle
    ✓ target not present (smaller)
    ✓ target not present (larger)
    ✓ target not present (between)
    
  Coverage: 8/8 (100%)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total Coverage: 17/20 (85%)
```

---

### v1.0.0 — Production Ready (ETA: +4 weeks)

**Goal**: Stable release with full feature set.

#### Polish

- [ ] Performance optimization
- [ ] Error message improvements
- [ ] Documentation completion
- [ ] API stabilization

#### Integration

- [ ] bmb-mcp integration
  - [ ] Tests as AI specification input
  - [ ] Example validation in generation loop
  
- [ ] vscode-bmb integration
  - [ ] Inline test results
  - [ ] "Generate example" code action
  - [ ] Contract-example alignment warnings
  
- [ ] action-bmb integration
  - [ ] `bmb test` CI action
  - [ ] Coverage thresholds
  - [ ] Audit failure blocking

#### Documentation

- [ ] User guide
- [ ] Best practices
- [ ] Migration guide (from traditional testing)
- [ ] Integration tutorials

---

## Post-1.0 Features

### v1.1 — Interactive Mode

```bash
$ bmb test --interactive

sort_examples
  ✗ duplicates
    Expected: [1, 2, 2]
    Actual:   [1, 2]
    
  [r] Retry
  [d] Debug (show trace)
  [e] Edit test
  [s] Skip
  [f] Mark as known failure
```

### v1.2 — Test Organization

```bmb
#[example_group("edge cases")]
mod sort_edge_cases {
    #[example]
    fn empty() { ... }
    
    #[example]
    fn single() { ... }
}

#[example_group("performance")]
mod sort_performance {
    #[example(timeout_ms = 100)]
    fn large_array() { ... }
}
```

### v1.3 — Parameterized Examples

```bmb
#[example]
#[cases(
    ([], []),
    ([1], [1]),
    ([3, 1, 2], [1, 2, 3]),
    ([3, 2, 1], [1, 2, 3]),
)]
fn sort_cases(input: &[i32], expected: &[i32]) {
    assert(sort(input) == expected);
}
```

### v1.4 — Natural Language Examples

```bmb
#[example]
#[description("Sorting an empty array returns an empty array")]
fn sort_empty() {
    assert(sort(&[]) == []);
}

// Generates documentation:
// ## sort
// - Sorting an empty array returns an empty array
// - Sorting a single element returns that element
// - ...
```

---

## Architecture

**bmb-test is written in BMB itself.** This is intentional:

1. **Dogfooding** — Proves BMB is mature enough for real tools
2. **Consistency** — Entire ecosystem uses one language
3. **Example** — bmb-test source serves as BMB code examples

```
bmb-test/
├── src/
│   ├── lib.bmb             # Core library
│   ├── main.bmb            # CLI entry point
│   ├── discovery.bmb       # Test discovery
│   ├── runner.bmb          # Test execution
│   ├── attributes/
│   │   ├── mod.bmb         # Attribute module
│   │   ├── example.bmb     # #[example] handling
│   │   ├── scenario.bmb    # #[scenario] handling
│   │   ├── equivalence.bmb # #[equivalence] handling
│   │   └── golden.bmb      # #[golden] handling
│   ├── audit/
│   │   ├── mod.bmb         # Audit module
│   │   ├── contract.bmb    # Contract extraction
│   │   ├── coverage.bmb    # Example coverage analysis
│   │   └── alignment.bmb   # Contract-example alignment
│   ├── generate/
│   │   ├── mod.bmb         # Generation module
│   │   ├── synthesis.bmb   # Example generation
│   │   └── strategies.bmb  # Generation strategies
│   └── report/
│       ├── mod.bmb         # Report module
│       ├── terminal.bmb    # Terminal output
│       ├── json.bmb        # JSON output
│       └── html.bmb        # HTML report
├── tests/
│   └── *.bmb               # bmb-test tests itself with #[example]
└── gotgan.toml             # Package manifest
```

### Bootstrap Note

bmb-test requires a working BMB compiler. The bootstrap process:

```
1. BMB compiler (existing) compiles bmb-test
2. bmb-test tests BMB code
3. bmb-test tests itself (self-hosting complete)
```

---

## Dependencies

```toml
# gotgan.toml
[package]
name = "bmb-test"
version = "0.1.0"
edition = "2026"

[dependencies]
bmb-core = "0.1"      # BMB standard library
bmb-parser = "0.1"    # AST parsing for contract extraction
bmb-cli = "0.1"       # CLI argument parsing

[dev-dependencies]
# bmb-test tests itself
```

| Dependency | Purpose |
|------------|---------|
| bmb-core | Standard library (io, collections, strings) |
| bmb-parser | Contract extraction from source |
| bmb-cli | Command-line interface |
| Z3 (external) | Contract-example alignment verification |

---

## Open Questions

1. **BMB maturity dependency**
   - bmb-test requires stable BMB features
   - Coordinate with BMB compiler roadmap
   - Fallback: Start with minimal feature set

2. **How to handle async code in examples?**
   - Option A: `#[async_example]` attribute
   - Option B: Implicit async runtime

3. **Should examples support setup/teardown?**
   - Risk: Complexity reduces readability
   - Alternative: Each example is fully self-contained

4. **How to version golden snapshots?**
   - Option A: Git-tracked snapshots
   - Option B: Separate snapshot repository

5. **Self-testing bootstrap**
   - bmb-test needs to test itself
   - Initial version may need manual verification
   - Milestone: bmb-test fully tests its own codebase

---

## Timeline Summary

```
2026
│
├── Feb W1 ─── v0.1.0 (Foundation)
│              └── Basic #[example] runner
│
├── Feb W3 ─── v0.2.0 (Scenarios)
│              └── Multi-step #[scenario] tests
│
├── Mar W2 ─── v0.3.0 (Contract Audit)
│              └── Example-contract alignment
│
├── Mar W4 ─── v0.4.0 (Equivalence)
│              └── Reference implementation comparison
│
├── Apr W2 ─── v0.5.0 (Golden)
│              └── Snapshot testing
│
├── May W1 ─── v0.6.0 (Generation)
│              └── AI-assisted example generation
│
├── May W3 ─── v0.7.0 (Coverage)
│              └── Behavior coverage reporting
│
└── Jun W3 ─── v1.0.0 (Production)
               └── Stable release
```

---

## Principles

1. **Readability over power** — If an example can't be verified in 3 seconds, simplify it.

2. **Examples over properties** — Properties are for machines. Examples are for humans.

3. **Trust over coverage** — The goal isn't 100% coverage. It's 100% understanding.

4. **Human approves, machine verifies** — Examples express intent. Contracts prove correctness.

---

## References

- [BMB Language Specification](https://github.com/lang-bmb/lang-bmb/blob/main/docs/SPECIFICATION.md)
- [BMB Ecosystem](https://github.com/lang-bmb/lang-bmb/blob/main/docs/ECOSYSTEM.md)
- [bmb-mcp (Chatter)](https://github.com/lang-bmb/bmb-mcp)