---
name: no-compromises
description: Use on EVERY task. The zero-compromise mandate for Prism. Every line of code must be flawless, no hacks, no shortcuts, no dead code, no swallowed errors.
---

# No Compromises — Prism Zero-Compromise Mandate

## The Rule

**Every line, every byte, every decision must be flawless.**

## Absolute Bans

| Pattern | Alternative |
|---------|-------------|
| `// @ts-ignore` | Fix the type |
| `any` type in TypeScript | Proper type or generic |
| `unwrap()` in Rust library code | `?`, `.expect("msg")`, proper error handling |
| `#[allow(dead_code)]` | Delete the code |
| `unsafe` without `// Safety:` | Add the Safety comment |
| `todo!()` or `unimplemented!()` | Implement it |
| Swallowing errors | Handle the error properly |

## Verification Checklist

- [ ] No `// @ts-ignore` or `// @ts-nocheck`
- [ ] No `any` types
- [ ] No `unwrap()` in library code
- [ ] No `#[allow(dead_code)]`
- [ ] All tests pass
- [ ] All error paths handled
