# bmb-test

> **Test is the new code. Code is just the implementation.**

The testing framework for BMB — where tests define intent and AI implements.

---

## Philosophy

In AI-first development, humans don't write implementations. They write expectations.

```bmb
#[test]
fn sort_preserves_elements() {
    let arr = [3, 1, 4, 1, 5];
    let sorted = sort(&arr);
    assert(is_permutation(sorted, arr));
}

#[property]
fn sort_is_idempotent(arr: [i32; 100]) {
    assert(sort(sort(arr)) == sort(arr));
}
```

Tell AI what you want. Let it figure out how.

---

## Features

### Property-Based Testing

Generate thousands of inputs automatically.

```bmb
#[property]
fn reverse_twice_is_identity(arr: Vec<i32>) {
    assert(arr.reverse().reverse() == arr);
}
```

### Contract-Aware Generation

Inputs respect preconditions. No wasted test cases.

```bmb
fn binary_search(arr: &[i32], target: i32) -> i32?
  pre is_sorted(arr)

#[property]
fn binary_search_finds_existing(arr: Vec<i32>, idx: usize) {
    // arr is automatically generated as sorted
    // idx is automatically bounded by arr.len()
    let target = arr[idx];
    assert(binary_search(&arr, target).is_some());
}
```

### Mutation Testing

Does your test actually catch bugs?

```bash
bmb test --mutate src/sort.bmb
# Injected 47 mutations, 45 caught, 2 survived
# Surviving mutations in: src/sort.bmb:23, src/sort.bmb:41
```

### Contract Coverage

Not line coverage. Specification coverage.

```bash
bmb test --contract-coverage
# is_sorted: 100% (12 positive, 8 negative)
# is_permutation: 73% (missing: empty array case)
```

---

## Usage

```bash
# Run all tests
bmb test

# Property-based with custom iterations
bmb test --property --iterations 10000

# Mutation testing
bmb test --mutate

# Contract coverage report
bmb test --contract-coverage

# Watch mode
bmb test --watch
```

---

## Writing Tests

### Unit Tests

```bmb
#[test]
fn test_add() {
    assert(add(2, 3) == 5);
}
```

### Property Tests

```bmb
#[property]
fn addition_is_commutative(a: i32, b: i32) {
    assert(a + b == b + a);
}

#[property(iterations = 10000)]
fn sqrt_is_inverse_of_square(x: f64)
  pre x >= 0.0
{
    assert(abs(sqrt(x * x) - x) < 1e-10);
}
```

### Contract Tests

```bmb
#[contract_test]
fn binary_search_contracts() {
    // Automatically tests:
    // - Valid inputs satisfy postconditions
    // - Invalid inputs are rejected by preconditions
    // - Edge cases at contract boundaries
    verify_contracts(binary_search);
}
```

---

## Integration

### With CI (action-bmb)

```yaml
- uses: lang-bmb/action-bmb@v1
  with:
    command: test --property --contract-coverage
    fail-under: 80
```

### With IDE (vscode-bmb)

- Inline test results
- Property failure counterexamples
- Contract coverage highlighting

---

## License

MIT
