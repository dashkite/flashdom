# Flash DOM Interfaces

This document defines the architectural boundaries for `@dashkite/flashdom`, a lightweight native DOM diffing and in-place patching library for browser environments.
For complete function signatures, parameter types, and examples, read [Reference](reference.md) and the package [README](../README.md).

## Public Interface

The public interface consists of the three functions exported from the root `@dashkite/flashdom` module (`src/index.coffee`), along with the patch instruction descriptors bridging `diff` and `patch`.
Callers at this boundary are untrusted.
Public entry points MUST validate preconditions upon invocation and fail fast on contract violations rather than silently ignoring malformed targets, sources, or patch sequences.

- **[`flash`](reference.md#flash)** (named export): Curried binary entry point dispatched via `@dashkite/generic` that resolves a target (`Node` or CSS selector `String`) against a desired future state (`Node`, `Array` of nodes, or raw HTML `String` parsed via `Document.parseHTMLUnsafe`), computes minimal structural differences, and applies updates in place.
- **[`diff`](reference.md#diff)** (named export): Compares the child nodes of a `current` DOM `Node` against a `future` `Node` or `Array` of nodes using node equality, `id` matching, and attribute similarity scoring, returning an ordered array of patch descriptors (`{ name, specifier, apply }`) covering `text`, `attribute`, `remove attribute`, `add`, `move`, and `remove` mutations.
- **[`patch`](reference.md#patch)** (named export): Executes an ordered iterable of patch instruction objects produced by `diff`, invoking each descriptor's `apply()` method in sequence to mutate the live DOM tree in a single pass.

## Boundary Evolution

Boundaries remain fluid during active development.
Developers and agents MAY adjust public exports or extract internal subsystems provided they update the Contract Triad in lockstep:

1. **Update Code**: Add boundary precondition validation when exposing new public functions, or remove redundant runtime guards when extracting trusted internal modules.
2. **Update Tests**: Add or update boundary rejection tests and postcondition assertions in the corresponding test module while keeping `test/index.coffee` as a concise top-level coordinator.
3. **Update Documentation**: Reconcile `docs/interfaces.md` and `docs/reference.md` to match the updated public and internal surface area.
