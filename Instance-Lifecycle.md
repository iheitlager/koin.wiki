# Instance Lifecycle

> How Koin creates, caches, and destroys instances — the factory hierarchy and its edge cases.

## Factory Hierarchy

All instance management goes through [`InstanceFactory<T>`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/instance/InstanceFactory.kt), an abstract class with three concrete implementations:

```
InstanceFactory<T> (abstract)
├── SingleInstanceFactory<T>     ← single { }
├── FactoryInstanceFactory<T>    ← factory { }
└── ScopedInstanceFactory<T>     ← scoped { }
```

### Common Base: `InstanceFactory`

[`InstanceFactory.kt:31-75`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/instance/InstanceFactory.kt#L31):

```kotlin
abstract class InstanceFactory<T>(val beanDefinition: BeanDefinition<T>) : Lockable() {
    abstract fun get(context: ResolutionContext): T
    abstract fun isCreated(context: ResolutionContext? = null): Boolean
    abstract fun drop(scope: Scope? = null)
    abstract fun dropAll()

    open fun create(context: ResolutionContext): T {
        // Invokes beanDefinition.definition(scope, parameters)
    }
}
```

Key points:
- Extends `Lockable()` — provides platform-specific locking (`synchronized` on JVM, no-op on other targets)
- `create()` wraps the user's lambda (`{ MyService(get()) }`) with error handling
- On failure, throws `InstanceCreationException` with the full stack trace

## SingleInstanceFactory — `single { }`

[`SingleInstanceFactory.kt:26-60`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/instance/SingleInstanceFactory.kt):

```kotlin
class SingleInstanceFactory<T>(beanDefinition: BeanDefinition<T>) : InstanceFactory<T>(beanDefinition) {
    private var value: T? = null

    override fun get(context: ResolutionContext): T {
        KoinPlatformTools.synchronized(this) {
            if (!isCreated(context)) {
                value = create(context)
            }
        }
        return getValue()
    }
}
```

**Behavior**: Double-checked locking pattern. First call creates and caches; subsequent calls return cached value.

**Lifecycle**: Lives until `drop()` is called (on `Koin.close()` or module unload). `drop()` invokes `onClose` callback before nulling the reference.

### Shortcoming: No Lazy Creation Option

The `create()` override at line 44 has a subtlety:
```kotlin
override fun create(context: ResolutionContext): T {
    return if (value == null) {
        super.create(context)
    } else {
        getValue()  // Return existing — but create() shouldn't be called if value exists
    }
}
```

This `create()` method can be called directly (bypassing `get()`), and it silently returns the existing value instead of creating a new one. This is defensive, but it means `create()` and `get()` have different semantics on `SingleInstanceFactory` — `create()` is idempotent, not truly "create a new instance."

## FactoryInstanceFactory — `factory { }`

[`FactoryInstanceFactory.kt`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/instance/FactoryInstanceFactory.kt):

```kotlin
class FactoryInstanceFactory<T>(beanDefinition: BeanDefinition<T>) : InstanceFactory<T>(beanDefinition) {
    override fun isCreated(context: ResolutionContext?): Boolean = false
    override fun drop(scope: Scope?) {}
    override fun dropAll() {}
    override fun get(context: ResolutionContext): T = create(context)
}
```

**Behavior**: Stateless — every `get()` call creates a new instance. `drop()` is a no-op since nothing is cached.

**Lifecycle**: No lifecycle to manage. The factory itself lives in the registry, but instances are not tracked.

### Shortcoming: No Instance Tracking

Factory instances are fire-and-forget. If a factory-created instance holds resources (file handles, connections), there's no mechanism for Koin to close them when the container shuts down. Users must manage cleanup themselves.

## ScopedInstanceFactory — `scoped { }`

[`ScopedInstanceFactory.kt`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/instance/ScopedInstanceFactory.kt) — the most complex factory:

```kotlin
class ScopedInstanceFactory<T>(
    beanDefinition: BeanDefinition<T>,
    val holdInstance: Boolean = true
) : InstanceFactory<T>(beanDefinition) {

    private val _values = safeHashMap<ScopeID, T>()

    override fun get(context: ResolutionContext): T {
        // Checks _values[scope.id] first, creates if missing
    }

    override fun drop(scope: Scope?) {
        // Removes value for specific scope, calls onClose callback
    }
}
```

**Behavior**: Maintains a `HashMap<ScopeID, T>` — one instance per scope. When a scope resolves a scoped definition for the first time, the instance is created and cached for that scope's ID.

**Lifecycle**:
1. Instance created on first `get()` within a scope
2. Instance cached in `_values[scopeId]`
3. On `scope.close()` → `InstanceRegistry.dropScopeInstances()` → `factory.drop(scope)` → removes from map and calls `onClose`

### Shortcoming: `holdInstance = false` Path

The `holdInstance` flag at [`ScopedInstanceFactory.kt`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/instance/ScopedInstanceFactory.kt) creates a split behavior:

- `holdInstance = true` (default): Instance is stored in `_values` and persists
- `holdInstance = false`: Used by `Scope.declare()` when you want the definition to exist but **not** persist a pre-built instance across scope instances

This dual behavior is not well documented and can lead to confusion when using `scope.declare(instance, holdInstance = false)` — the declared definition exists in the registry but the value is only available in the current scope instance.

## Instance Creation Error Handling

[`InstanceFactory.kt:45-58`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/instance/InstanceFactory.kt#L45):

```kotlin
open fun create(context: ResolutionContext): T {
    try {
        val parameters = context.parameters ?: emptyParametersHolder()
        return beanDefinition.definition.invoke(context.scope, parameters)
    } catch (e: Exception) {
        val stack = KoinPlatformTools.getStackTrace(e)
        logger.error("* Instance creation error : could not create instance for '$beanDefinition': $stack")
        throw InstanceCreationException("Could not create instance for '$beanDefinition'", e)
    }
}
```

All creation errors are wrapped in `InstanceCreationException`. The original exception is preserved as a cause, and the full stack trace is logged. This is good for debugging but means the original exception type is lost for `catch` blocks that filter by type.

## Eager Instances — `createdAtStart = true`

[`InstanceRegistry.kt:59-69`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/registry/InstanceRegistry.kt#L59):

```kotlin
internal fun createAllEagerInstances() {
    val instances = arrayListOf(*eagerInstances.values.toTypedArray())
    eagerInstances.clear()
    createEagerInstances(instances)
}
```

Definitions marked `createdAtStart = true` are collected during module loading and instantiated immediately after all modules are loaded. The `eagerInstances` map is cleared after creation — this is a one-shot operation.

### Shortcoming: No Creation Order Guarantee

Eager instances are stored in a `HashMap` keyed by `beanDefinition.hashCode()`. The iteration order is not deterministic. If eager instance A depends on eager instance B, there's no guarantee B is created first. In practice this works because B will be lazily created during A's constructor via `get()`, but it means some "eager" instances are actually created lazily as transitive dependencies.

## Cleanup Flow

```
Koin.close()
  └→ scopeRegistry.close()
       └→ for each scope: scope.close()
            ├→ callbacks.forEach { it.onScopeClose(scope) }
            ├→ scopeRegistry.deleteScope(scope)
            └→ instanceRegistry.dropScopeInstances(scope)
                 └→ for each ScopedInstanceFactory: factory.drop(scope)
                      ├→ beanDefinition.callbacks.onClose?.invoke(value)
                      └→ _values.remove(scope.id)
  └→ instanceRegistry.close()
       └→ for each factory: factory.dropAll()
            └→ nulls all cached values
```

## Key Files

| File | Lines | Role |
|------|-------|------|
| [`InstanceFactory.kt`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/instance/InstanceFactory.kt) | 75 | Abstract base, `create()` with error handling |
| [`SingleInstanceFactory.kt`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/instance/SingleInstanceFactory.kt) | 60 | Double-checked locking singleton |
| [`FactoryInstanceFactory.kt`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/instance/FactoryInstanceFactory.kt) | ~30 | Stateless, new instance per call |
| [`ScopedInstanceFactory.kt`](../blob/main/projects/core/koin-core/src/commonMain/kotlin/org/koin/core/instance/ScopedInstanceFactory.kt) | ~90 | Per-scope caching with `holdInstance` flag |

---
*See also: [[Resolution Engine]] for how factories are located, [[Code Hotspots]] for complexity analysis*
