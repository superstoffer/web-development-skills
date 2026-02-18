# Nuxt 4: Composables Pattern

> Comprehensive guide to creating and using Vue composables in Nuxt 4 applications

## Purpose

This skill helps AI assistants understand and implement Vue composables in Nuxt 4 applications following best practices. Composables are reusable stateful logic that can be shared across components, making code more maintainable and DRY.

## Context

Use this skill when:
- Creating reusable business logic
- Managing state that needs to be shared
- Abstracting API calls or data fetching
- Implementing common UI patterns (modals, tooltips, etc.)
- Building utility functions with reactive state

Nuxt 4 auto-imports composables from the `composables/` directory, making them available throughout your application without explicit imports.

## Examples

### Example 1: Basic Counter Composable

```typescript
// composables/useCounter.ts
export const useCounter = (initialValue = 0) => {
  const count = ref(initialValue)
  
  const increment = () => {
    count.value++
  }
  
  const decrement = () => {
    count.value--
  }
  
  const reset = () => {
    count.value = initialValue
  }
  
  return {
    count: readonly(count),
    increment,
    decrement,
    reset
  }
}
```

**Usage in a component:**
```vue
<script setup lang="ts">
const { count, increment, decrement, reset } = useCounter(10)
</script>

<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="increment">+</button>
    <button @click="decrement">-</button>
    <button @click="reset">Reset</button>
  </div>
</template>
```

### Example 2: API Data Fetching Composable

```typescript
// composables/useApi.ts
export const useApi = <T>(url: string) => {
  const data = ref<T | null>(null)
  const error = ref<Error | null>(null)
  const loading = ref(false)
  
  const fetch = async () => {
    loading.value = true
    error.value = null
    
    try {
      const response = await $fetch<T>(url)
      data.value = response
    } catch (e) {
      error.value = e as Error
    } finally {
      loading.value = false
    }
  }
  
  // Auto-fetch on creation
  onMounted(() => {
    fetch()
  })
  
  return {
    data: readonly(data),
    error: readonly(error),
    loading: readonly(loading),
    refetch: fetch
  }
}
```

**Usage:**
```vue
<script setup lang="ts">
interface User {
  id: number
  name: string
  email: string
}

const { data: user, loading, error, refetch } = useApi<User>('/api/user/123')
</script>

<template>
  <div>
    <div v-if="loading">Loading...</div>
    <div v-else-if="error">Error: {{ error.message }}</div>
    <div v-else-if="user">
      <h1>{{ user.name }}</h1>
      <p>{{ user.email }}</p>
      <button @click="refetch">Refresh</button>
    </div>
  </div>
</template>
```

### Example 3: Modal State Composable

```typescript
// composables/useModal.ts
export const useModal = () => {
  const isOpen = ref(false)
  
  const open = () => {
    isOpen.value = true
  }
  
  const close = () => {
    isOpen.value = false
  }
  
  const toggle = () => {
    isOpen.value = !isOpen.value
  }
  
  // Close on escape key
  const handleKeydown = (e: KeyboardEvent) => {
    if (e.key === 'Escape') {
      close()
    }
  }
  
  onMounted(() => {
    document.addEventListener('keydown', handleKeydown)
  })
  
  onUnmounted(() => {
    document.removeEventListener('keydown', handleKeydown)
  })
  
  return {
    isOpen: readonly(isOpen),
    open,
    close,
    toggle
  }
}
```

## Best Practices

1. **Use the `use` prefix**: All composables should start with `use` to follow Vue conventions
   - `useCounter`, `useAuth`, `useModal`
   - This makes it clear that the function is a composable

2. **Return readonly reactive values**: Expose state as readonly to prevent external mutations
   ```typescript
   return {
     count: readonly(count), // Prevent external mutations
     increment // Methods can modify internal state
   }
   ```

3. **Place composables in the `composables/` directory**: Nuxt auto-imports from this directory
   - `composables/useAuth.ts`
   - `composables/useCounter.ts`
   - Subdirectories are also supported: `composables/user/useUserProfile.ts`

4. **Keep composables focused**: Each composable should have a single responsibility
   - ✅ `useAuth` handles authentication
   - ✅ `useUserProfile` handles user profile data
   - ❌ `useEverything` tries to do too much

5. **Handle cleanup properly**: Use lifecycle hooks to clean up side effects
   ```typescript
   onUnmounted(() => {
     // Remove event listeners
     // Cancel timers
     // Abort API requests
   })
   ```

6. **Type your composables**: Use TypeScript for better IDE support and type safety
   ```typescript
   export const useApi = <T>(url: string): UseApiReturn<T> => {
     // Implementation
   }
   ```

## Common Pitfalls

### ❌ Pitfall 1: Not making values reactive

```typescript
// Wrong - returns non-reactive value
export const useCounter = () => {
  let count = 0 // Not reactive!
  
  return { count }
}
```

**Why this is wrong:** The value won't update in the UI when it changes.

**Solution:**
```typescript
// Correct - use ref for reactivity
export const useCounter = () => {
  const count = ref(0) // Reactive!
  
  return { count }
}
```

### ❌ Pitfall 2: Creating composables that are too generic

```typescript
// Wrong - trying to do too much
export const useEverything = () => {
  const user = ref(null)
  const posts = ref([])
  const comments = ref([])
  const likes = ref([])
  // ... 50 more things
}
```

**Solution:** Split into focused composables:
```typescript
// Better - focused composables
export const useUser = () => { /* ... */ }
export const usePosts = () => { /* ... */ }
export const useComments = () => { /* ... */ }
```

### ❌ Pitfall 3: Not cleaning up side effects

```typescript
// Wrong - memory leak
export const useTimer = () => {
  const timer = setInterval(() => {
    console.log('tick')
  }, 1000)
  
  // Never cleaned up!
}
```

**Solution:**
```typescript
// Correct - cleanup on unmount
export const useTimer = () => {
  const timer = setInterval(() => {
    console.log('tick')
  }, 1000)
  
  onUnmounted(() => {
    clearInterval(timer)
  })
}
```

## Advanced Usage

### Composable with Options Pattern

```typescript
// composables/useFetch.ts
interface UseFetchOptions {
  immediate?: boolean
  refetch?: boolean
}

export const useFetch = <T>(
  url: string,
  options: UseFetchOptions = {}
) => {
  const { immediate = true, refetch = false } = options
  
  const data = ref<T | null>(null)
  const error = ref<Error | null>(null)
  const loading = ref(false)
  
  const execute = async () => {
    loading.value = true
    try {
      data.value = await $fetch<T>(url)
    } catch (e) {
      error.value = e as Error
    } finally {
      loading.value = false
    }
  }
  
  if (immediate) {
    execute()
  }
  
  if (refetch) {
    // Set up automatic refetching
    const timer = setInterval(execute, 30000)
    onUnmounted(() => clearInterval(timer))
  }
  
  return { data, error, loading, execute }
}
```

### Composing Composables

```typescript
// composables/useAuthenticatedApi.ts
export const useAuthenticatedApi = <T>(url: string) => {
  const { token } = useAuth() // Use another composable
  
  const headers = computed(() => ({
    Authorization: `Bearer ${token.value}`
  }))
  
  const { data, error, loading } = useApi<T>(url, headers.value)
  
  return { data, error, loading }
}
```

## Testing

```typescript
// tests/composables/useCounter.spec.ts
import { describe, it, expect } from 'vitest'
import { useCounter } from '~/composables/useCounter'

describe('useCounter', () => {
  it('should initialize with default value', () => {
    const { count } = useCounter()
    expect(count.value).toBe(0)
  })
  
  it('should initialize with custom value', () => {
    const { count } = useCounter(10)
    expect(count.value).toBe(10)
  })
  
  it('should increment', () => {
    const { count, increment } = useCounter()
    increment()
    expect(count.value).toBe(1)
  })
  
  it('should reset to initial value', () => {
    const { count, increment, reset } = useCounter(5)
    increment()
    increment()
    reset()
    expect(count.value).toBe(5)
  })
})
```

## References

- [Nuxt Composables Documentation](https://nuxt.com/docs/guide/directory-structure/composables)
- [Vue Composition API](https://vuejs.org/guide/reusability/composables.html)
- [VueUse - Collection of Essential Vue Composition Utilities](https://vueuse.org/)

## Related Skills

- [nuxt-auto-imports.md](./nuxt-auto-imports.md) - Understanding Nuxt's auto-import system
- [nuxt-state-management.md](./nuxt-state-management.md) - Advanced state patterns

---

**Tags**: #nuxt #vue #composables #composition-api
**Difficulty**: Beginner to Intermediate
**Last Updated**: 2024-02-18
