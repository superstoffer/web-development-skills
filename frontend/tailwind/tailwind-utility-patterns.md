# Tailwind CSS: Utility-First Design Patterns

> Best practices for using Tailwind CSS in modern web applications

## Purpose

This skill helps AI assistants understand and apply Tailwind CSS utility classes effectively, following best practices for maintainable and scalable styling.

## Context

Use this skill when:
- Styling components with utility classes
- Creating responsive designs
- Implementing dark mode
- Building reusable component patterns
- Optimizing CSS bundle size

## Examples

### Example 1: Basic Component Styling

```vue
<template>
  <!-- Card component with Tailwind utilities -->
  <div class="rounded-lg border border-gray-200 bg-white p-6 shadow-md dark:border-gray-700 dark:bg-gray-800">
    <h2 class="mb-2 text-2xl font-bold text-gray-900 dark:text-white">
      Card Title
    </h2>
    <p class="text-gray-600 dark:text-gray-300">
      Card description text goes here.
    </p>
    <button class="mt-4 rounded-md bg-blue-600 px-4 py-2 text-white hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2">
      Action
    </button>
  </div>
</template>
```

### Example 2: Responsive Grid Layout

```vue
<template>
  <div class="container mx-auto px-4">
    <!-- Responsive grid: 1 column on mobile, 2 on tablet, 3 on desktop -->
    <div class="grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3">
      <div v-for="item in items" :key="item.id" class="rounded-lg bg-gray-100 p-4">
        {{ item.title }}
      </div>
    </div>
  </div>
</template>
```

### Example 3: Custom Component Classes with @apply

```vue
<template>
  <button class="btn-primary">
    Click me
  </button>
</template>

<style>
/* Create reusable component classes when needed */
.btn-primary {
  @apply rounded-md bg-blue-600 px-4 py-2 font-semibold text-white shadow-sm hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2;
}

.btn-secondary {
  @apply rounded-md bg-gray-200 px-4 py-2 font-semibold text-gray-900 shadow-sm hover:bg-gray-300 focus:outline-none focus:ring-2 focus:ring-gray-400 focus:ring-offset-2;
}
</style>
```

### Example 4: Dark Mode Implementation

```vue
<template>
  <div class="min-h-screen bg-white dark:bg-gray-900">
    <nav class="border-b border-gray-200 bg-white dark:border-gray-700 dark:bg-gray-800">
      <div class="mx-auto max-w-7xl px-4">
        <div class="flex h-16 items-center justify-between">
          <div class="text-xl font-bold text-gray-900 dark:text-white">
            Logo
          </div>
          <button @click="toggleDarkMode" class="rounded-md p-2 hover:bg-gray-100 dark:hover:bg-gray-700">
            <Icon :name="isDark ? 'sun' : 'moon'" class="h-5 w-5" />
          </button>
        </div>
      </div>
    </nav>
    <main class="mx-auto max-w-7xl px-4 py-8">
      <slot />
    </main>
  </div>
</template>

<script setup lang="ts">
const colorMode = useColorMode()
const isDark = computed(() => colorMode.value === 'dark')

const toggleDarkMode = () => {
  colorMode.preference = isDark.value ? 'light' : 'dark'
}
</script>
```

## Best Practices

1. **Use semantic spacing scale**: Stick to Tailwind's spacing scale (4, 8, 12, 16, etc.)
   ```html
   <!-- Good -->
   <div class="mb-4 p-6">
   
   <!-- Avoid arbitrary values unless necessary -->
   <div class="mb-[13px] p-[23px]">
   ```

2. **Group related utilities logically**: Order classes by category
   ```html
   <!-- Layout → Spacing → Typography → Colors → Effects -->
   <div class="flex items-center gap-4 rounded-lg border p-4 text-lg font-semibold bg-white shadow-md">
   ```

3. **Use responsive prefixes consistently**: Mobile-first approach
   ```html
   <!-- Base styles apply to mobile, then override for larger screens -->
   <div class="grid-cols-1 md:grid-cols-2 lg:grid-cols-4">
   ```

4. **Extract repeated patterns**: Use @apply for truly reusable components
   - Only when you have 3+ identical patterns
   - Keep most styling as utilities for better performance

5. **Leverage Tailwind's opacity modifiers**: Use `/` syntax for colors
   ```html
   <div class="bg-blue-600/90 text-white/80">
   ```

6. **Use arbitrary values sparingly**: Prefer extending the config
   ```javascript
   // tailwind.config.js
   module.exports = {
     theme: {
       extend: {
         colors: {
           brand: '#ff6b6b'
         }
       }
     }
   }
   ```

## Common Pitfalls

### ❌ Pitfall 1: Overusing @apply

```vue
<style>
/* Wrong - defeating the purpose of utility-first */
.card {
  @apply rounded-lg border border-gray-200 bg-white p-6 shadow-md;
}
.card-title {
  @apply mb-2 text-2xl font-bold text-gray-900;
}
.card-body {
  @apply text-gray-600;
}
</style>
```

**Solution:**
```vue
<!-- Better - use utilities directly -->
<div class="rounded-lg border border-gray-200 bg-white p-6 shadow-md">
  <h2 class="mb-2 text-2xl font-bold text-gray-900">Title</h2>
  <p class="text-gray-600">Body</p>
</div>
```

### ❌ Pitfall 2: Not using responsive modifiers

```vue
<!-- Wrong - same layout on all screens -->
<div class="grid grid-cols-4 gap-4">
```

**Solution:**
```vue
<!-- Correct - responsive grid -->
<div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
```

### ❌ Pitfall 3: Arbitrary values everywhere

```vue
<!-- Wrong - hard to maintain -->
<div class="mb-[17px] p-[13px] text-[15px]">
```

**Solution:**
```vue
<!-- Better - use standard scale or extend config -->
<div class="mb-4 p-3 text-base">
```

## Advanced Usage

### Custom Variants

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      // Custom breakpoint
      screens: {
        '3xl': '1920px',
      },
    },
  },
  plugins: [
    // Custom variant plugin
    function({ addVariant }) {
      addVariant('child', '& > *')
      addVariant('hocus', ['&:hover', '&:focus'])
    }
  ]
}
```

### Component Layer

```css
/* globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer components {
  .btn {
    @apply rounded-md px-4 py-2 font-semibold focus:outline-none focus:ring-2 focus:ring-offset-2;
  }
  
  .btn-primary {
    @apply btn bg-blue-600 text-white hover:bg-blue-700 focus:ring-blue-500;
  }
  
  .btn-secondary {
    @apply btn bg-gray-200 text-gray-900 hover:bg-gray-300 focus:ring-gray-400;
  }
}
```

### Animation with Tailwind

```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      animation: {
        'fade-in': 'fadeIn 0.3s ease-in-out',
        'slide-up': 'slideUp 0.3s ease-out',
      },
      keyframes: {
        fadeIn: {
          '0%': { opacity: '0' },
          '100%': { opacity: '1' },
        },
        slideUp: {
          '0%': { transform: 'translateY(10px)', opacity: '0' },
          '100%': { transform: 'translateY(0)', opacity: '1' },
        },
      },
    },
  },
}
```

```vue
<template>
  <div class="animate-fade-in">
    <p class="animate-slide-up">Content</p>
  </div>
</template>
```

## References

- [Tailwind CSS Documentation](https://tailwindcss.com)
- [Tailwind UI Components](https://tailwindui.com)
- [Headless UI](https://headlessui.com)
- [Tailwind Play](https://play.tailwindcss.com)

## Related Skills

- [nuxt-ui-components.md](../nuxt-ui/nuxt-ui-components.md) - Using Nuxt UI with Tailwind
- [responsive-design.md](../general/responsive-design.md) - Responsive patterns

---

**Tags**: #tailwind #css #styling #responsive #dark-mode
**Difficulty**: Beginner to Intermediate
**Last Updated**: 2024-02-18
