# Resolution Engine

> How Koin resolves `get<T>()` calls — the 7-step chain, scope traversal, and known shortcomings.

## Entry Point: `Scope.get()`

Every dependency resolution starts at [`Scope.kt:220`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/scope/Scope.kt#L220):

```kotlin
fun <T> get(clazz: KClass<*>, qualifier: Qualifier?, parameters: ParametersDefinition?): T {
    return resolve(clazz, qualifier, parameters?.invoke())
}
```

This calls `resolve()` → `resolveInstance()` → builds a `ResolutionContext` → delegates to `CoreResolver`.

### Debug vs. Production Path

At [`Scope.kt:242`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/scope/Scope.kt#L242), there's a branch:
- **Production** (logger not at DEBUG): Direct call to `resolveInstance()` — zero overhead
- **Debug**: Wraps resolution in `measureTimedValue` for timing logs

This is a smart optimization — the timing infrastructure has zero cost in production.

## The 7-Step Resolution Chain

[`CoreResolver.kt:72`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/resolution/CoreResolver.kt#L72) implements a **chain of responsibility** with a fixed priority:

```kotlin
private fun <T> resolveFromContextOrNull(scope, ctx, lookupParent = true): T? {
    return resolveFromInjectedParameters(ctx)          // 1. Runtime parameters
        ?: resolveFromRegistry(scope, ctx)             // 2. Instance registry
        ?: resolveFromStackedParameters(scope, ctx)    // 3. Stacked parameters
        ?: resolveFromScopeSource(scope, ctx)          // 4. Scope source value
        ?: resolveFromScopeArchetype(scope, ctx)       // 5. Scope archetype (experimental)
        ?: if (lookupParent)                           // 6. Parent/linked scopes
             resolveFromParentScopes(scope, ctx)
           else null
        ?: resolveInExtensions(scope, ctx)             // 7. Extensions
}
```

### Step-by-Step Breakdown

| # | Strategy | Source File | What it does |
|---|----------|------------|--------------|
| 1 | **Injected Parameters** | [`CoreResolver.kt:90`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/resolution/CoreResolver.kt#L90) | Checks `parametersOf()` passed at call site — `params.getOrNull(clazz)` |
| 2 | **Instance Registry** | [`CoreResolver.kt:83`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/resolution/CoreResolver.kt#L83) → [`InstanceRegistry.kt:126`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/registry/InstanceRegistry.kt#L126) | HashMap lookup by `IndexKey(type, qualifier, scopeQualifier)` — O(1) |
| 3 | **Stacked Parameters** | [`CoreResolver.kt:98`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/resolution/CoreResolver.kt#L98) | Thread-local parameter stack for nested resolution (`scope.parameterStack`) |
| 4 | **Scope Source** | [`CoreResolver.kt:108`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/resolution/CoreResolver.kt#L108) | The object that created the scope (e.g., an Activity). Checked via `clazz.isInstance(sourceValue)` |
| 5 | **Scope Archetype** | [`CoreResolver.kt:114`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/resolution/CoreResolver.kt#L114) | Experimental — inherited scope definitions via `TypeQualifier` archetype |
| 6 | **Parent Scopes** | [`CoreResolver.kt:121`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/resolution/CoreResolver.kt#L121) → [`CoreResolver.kt:127`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/resolution/CoreResolver.kt#L127) | Traverses `linkedScopes` list. Flattens to `Set` if >1 linked scope (DFS) |
| 7 | **Extensions** | [`CoreResolver.kt:146`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/resolution/CoreResolver.kt#L146) | Calls `ResolutionExtension.resolve()` on registered extensions (e.g., Dagger bridge) |

If all 7 steps return `null`, throws `NoDefinitionFoundException` (or returns `null` for `getOrNull()`).

## Parameter Stacking

[`Scope.kt:279-316`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/scope/Scope.kt#L279) manages a thread-local stack of `ParametersHolder`:

```
get<A> { parametersOf(x) }
  └→ A's constructor calls get<B>
       └→ B can see x in the stacked parameters (step 3)
```

The stack is pushed before resolution and popped in a `try/finally` block. This enables transitive parameter passing through nested resolution.

### Shortcoming: ThreadLocal Lifecycle

At [`Scope.kt:314`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/scope/Scope.kt#L314):
```kotlin
private fun getOrCreateParameterStack(): ArrayDeque<ParametersHolder> {
    return parameterStack?.get() ?: ArrayDeque<ParametersHolder>().let {
        parameterStack = ThreadLocal(); parameterStack?.set(it); it
    }
}
```

A new `ThreadLocal` is created **every time** if `parameterStack` is null. In high-concurrency scenarios with many scoped resolutions, this creates GC pressure from short-lived `ThreadLocal` instances. The `ThreadLocal` is cleaned up when the stack empties, so it's recreated on the next parameterized resolution.

## Scope Traversal

When resolving from parent scopes, [`CoreResolver.kt:127-137`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/resolution/CoreResolver.kt#L127):

```kotlin
private fun <T> findInOtherScope(scope, ctx): T? {
    val parentScopes = if (scope.linkedScopes.size > 1)
        flatten(scope.linkedScopes)    // DFS flatten for diamond deps
    else
        scope.linkedScopes             // fast path for single parent
    return parentScopes.firstNotNullOfOrNull { ... }
}
```

The [`flatten()`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/resolution/CoreResolver.kt#L158) function uses iterative DFS with a `LinkedHashSet` to handle diamond scope hierarchies (scope A links to B and C, both link to D — D is only visited once).

### Shortcoming: `lookupParent = false` prevents deep traversal

When resolving in a linked scope, the recursive call at line 135 passes `lookupParent = false`:
```kotlin
resolveFromContextOrNull(it, instanceContext, lookupParent = false)
```

This means **only one level** of linked scope is traversed per resolution step. If scope A → B → C, resolving from A will check B but **not** C. The `flatten()` pre-step mitigates this for `linkedScopes`, but the `lookupParent = false` constraint means resolution extensions (step 7) in grandparent scopes are unreachable.

## Key Files

| File | Role | Complexity |
|------|------|-----------|
| [`CoreResolver.kt`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/resolution/CoreResolver.kt) | 7-step chain, scope traversal | `findInOtherScope`: CC=5 |
| [`Scope.kt`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/scope/Scope.kt) | Resolution entry point, parameter stacking | `getOrNull`: CC=7 |
| [`InstanceRegistry.kt`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/registry/InstanceRegistry.kt) | O(1) type-indexed lookup | `saveMapping`: CC=5 |

---
*See also: [[Instance Lifecycle]] for how factories create/cache instances, [[Code Hotspots]] for complexity analysis*
