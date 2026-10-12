# Prism — Zero-Compromise Rules

> **This is the single most important document in the Prism project.** Every line of code, every byte, every decision must be flawless.

---

## The Absolute Mandate

**Every decision must outperform every equivalent IDE system in the world. No hacks. No shortcuts. No "good enough". No "we'll fix it later".**

---

## Absolute Bans

The following are NEVER allowed in production code:

| Pattern | Why | Alternative |
|---------|-----|-------------|
| `// @ts-ignore` in TypeScript | Type errors are real errors | Fix the type |
| `any` type in TypeScript | Loses all type safety | Proper type or generic |
| `unwrap()` in Rust library code | Panics on any error | `?`, `.expect("msg")`, proper error handling |
| `#[allow(dead_code)]` in Rust | Dead code is deleted | Delete the code |
| `unsafe` without `// Safety:` comment | Every invariant must be documented | Add the Safety comment |
| `unreachable!()` in production paths | All paths must be reachable | Handle the case |
| `todo!()` or `unimplemented!()` | Ship only complete code | Implement it |
| Swallowing errors with `.catch(() => {})` | Failures should be logged or propagated | Handle the error properly |
| Using `console.log` for error reporting | Structured errors must go through diagnostic system | Use proper error types |
| Dropped fields in conversions | Every field must be populated | Populate every field |

---

## Before Writing Code — Pre-Flight Check

Answer ALL of these:

1. **Is this the simplest correct solution?** If you chose "available" over "correct", stop and redesign.
2. **Does this leave any dead code?** If yes, delete it.
3. **Does this assume "good enough" instead of "perfect"?** If you hear "this is fine for now", STOP. Fix it now.
4. **Would you defend every byte of this in an audit?** If not, rewrite it.
5. **Does this error path handle the failure or swallow it?** Every error must be handled.

---

## After Writing Code — Verification Checklist

- [ ] TypeScript: no `any`, no `// @ts-ignore`, no `// @ts-nocheck`
- [ ] Rust: no `unwrap()` in library, no `#[allow(dead_code)]`, no `unsafe` without `// Safety:`
- [ ] All tests pass
- [ ] Every public API is documented
- [ ] All error paths are handled
- [ ] No `todo!()` or `unimplemented!()` present
