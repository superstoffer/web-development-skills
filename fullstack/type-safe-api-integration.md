# Full-Stack: Type-Safe API Integration

> Patterns for type-safe communication between frontend and backend

## Purpose

This skill helps AI assistants create type-safe API integrations between Nuxt 4 frontends and NestJS backends, ensuring consistency and reducing runtime errors.

## Context

Use this skill when:
- Sharing types between frontend and backend
- Creating API clients
- Implementing request/response validation
- Setting up end-to-end type safety
- Building API wrappers

## Examples

### Example 1: Shared Types Package

```typescript
// packages/shared-types/src/user.types.ts
export interface User {
  id: string
  email: string
  name: string
  role: UserRole
  createdAt: Date
  updatedAt: Date
}

export enum UserRole {
  USER = 'USER',
  ADMIN = 'ADMIN',
  MODERATOR = 'MODERATOR'
}

export interface CreateUserDto {
  email: string
  name: string
  password: string
}

export interface UpdateUserDto {
  name?: string
  email?: string
}

export interface UserListResponse {
  users: User[]
  total: number
  page: number
  limit: number
}
```

### Example 2: Type-Safe API Client (Frontend)

```typescript
// frontend/composables/useApi.ts
import type { User, CreateUserDto, UpdateUserDto, UserListResponse } from '@my-app/shared-types'

export const useUserApi = () => {
  const config = useRuntimeConfig()
  const baseURL = config.public.apiUrl
  
  const getUsers = async (page = 1, limit = 10): Promise<UserListResponse> => {
    return await $fetch<UserListResponse>('/users', {
      baseURL,
      params: { page, limit }
    })
  }
  
  const getUser = async (id: string): Promise<User> => {
    return await $fetch<User>(`/users/${id}`, {
      baseURL
    })
  }
  
  const createUser = async (dto: CreateUserDto): Promise<User> => {
    return await $fetch<User>('/users', {
      baseURL,
      method: 'POST',
      body: dto
    })
  }
  
  const updateUser = async (id: string, dto: UpdateUserDto): Promise<User> => {
    return await $fetch<User>(`/users/${id}`, {
      baseURL,
      method: 'PUT',
      body: dto
    })
  }
  
  const deleteUser = async (id: string): Promise<void> => {
    return await $fetch<void>(`/users/${id}`, {
      baseURL,
      method: 'DELETE'
    })
  }
  
  return {
    getUsers,
    getUser,
    createUser,
    updateUser,
    deleteUser
  }
}
```

### Example 3: Backend with Shared Types

```typescript
// backend/src/users/dto/create-user.dto.ts
import { IsEmail, IsString, MinLength } from 'class-validator'
import type { CreateUserDto as ICreateUserDto } from '@my-app/shared-types'

export class CreateUserDto implements ICreateUserDto {
  @IsEmail()
  email: string

  @IsString()
  @MinLength(3)
  name: string

  @IsString()
  @MinLength(8)
  password: string
}

// backend/src/users/users.controller.ts
import { Controller, Get, Post, Put, Delete, Body, Param, Query } from '@nestjs/common'
import { ApiTags, ApiResponse } from '@nestjs/swagger'
import type { User, UserListResponse } from '@my-app/shared-types'
import { UsersService } from './users.service'
import { CreateUserDto, UpdateUserDto } from './dto'

@ApiTags('users')
@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get()
  @ApiResponse({ status: 200, type: 'UserListResponse' })
  async findAll(
    @Query('page') page: number = 1,
    @Query('limit') limit: number = 10
  ): Promise<UserListResponse> {
    const [users, total] = await this.usersService.findAndCount({ page, limit })
    return { users, total, page, limit }
  }

  @Get(':id')
  @ApiResponse({ status: 200, type: 'User' })
  async findOne(@Param('id') id: string): Promise<User> {
    return this.usersService.findOne(id)
  }

  @Post()
  @ApiResponse({ status: 201, type: 'User' })
  async create(@Body() dto: CreateUserDto): Promise<User> {
    return this.usersService.create(dto)
  }

  @Put(':id')
  @ApiResponse({ status: 200, type: 'User' })
  async update(
    @Param('id') id: string,
    @Body() dto: UpdateUserDto
  ): Promise<User> {
    return this.usersService.update(id, dto)
  }

  @Delete(':id')
  @ApiResponse({ status: 204 })
  async remove(@Param('id') id: string): Promise<void> {
    return this.usersService.remove(id)
  }
}
```

### Example 4: Composable with Error Handling

```typescript
// frontend/composables/useTypedApi.ts
import type { User } from '@my-app/shared-types'

export const useTypedApi = <T>(
  url: string,
  options: any = {}
) => {
  const config = useRuntimeConfig()
  const data = ref<T | null>(null)
  const error = ref<Error | null>(null)
  const pending = ref(false)
  
  const execute = async () => {
    pending.value = true
    error.value = null
    
    try {
      data.value = await $fetch<T>(url, {
        baseURL: config.public.apiUrl,
        ...options
      })
    } catch (e: any) {
      error.value = e
      throw e
    } finally {
      pending.value = false
    }
  }
  
  return {
    data: readonly(data),
    error: readonly(error),
    pending: readonly(pending),
    execute
  }
}

// Usage
const { data: user, error, pending, execute } = useTypedApi<User>('/users/123')
```

## Best Practices

1. **Share types via a common package**: Use a monorepo or separate package
   ```
   my-app/
   ├── packages/
   │   └── shared-types/
   ├── frontend/
   └── backend/
   ```

2. **Use DTOs on the backend**: Validate with class-validator
   ```typescript
   export class CreateUserDto implements ICreateUserDto {
     @IsEmail()
     email: string
   }
   ```

3. **Type API responses**: Always specify response types
   ```typescript
   const users = await $fetch<User[]>('/api/users')
   ```

4. **Handle errors consistently**: Create typed error responses
   ```typescript
   interface ApiError {
     statusCode: number
     message: string
     error: string
   }
   ```

5. **Use enums for constants**: Share enums between frontend and backend
   ```typescript
   export enum UserRole {
     USER = 'USER',
     ADMIN = 'ADMIN'
   }
   ```

6. **Version your types**: Include version in shared package
   ```json
   {
     "name": "@my-app/shared-types",
     "version": "1.0.0"
   }
   ```

## Common Pitfalls

### ❌ Pitfall 1: Not sharing types

```typescript
// Wrong - duplicated types
// frontend/types/user.ts
interface User { id: string; name: string }

// backend/src/types/user.ts
interface User { id: string; name: string }
```

**Solution:**
```typescript
// Correct - shared types
// packages/shared-types/user.ts
export interface User { id: string; name: string }
```

### ❌ Pitfall 2: Using `any` for API responses

```typescript
// Wrong - no type safety
const user = await $fetch('/api/users/123')
console.log(user.naem) // Typo not caught
```

**Solution:**
```typescript
// Correct - typed response
const user = await $fetch<User>('/api/users/123')
console.log(user.name) // Type-checked
```

### ❌ Pitfall 3: Inconsistent error handling

```typescript
// Wrong - different error formats
// Backend
throw new HttpException('Not found', 404)

// Frontend expects different format
catch (error: ApiError) { }
```

**Solution:**
```typescript
// Define consistent error interface
interface ApiError {
  statusCode: number
  message: string
  timestamp: string
}

// Use everywhere
```

## Advanced Usage

### API Client Generator

```typescript
// tools/generate-api-client.ts
import type { User, Post } from '@my-app/shared-types'

type ApiEndpoints = {
  'GET /users': { response: User[] }
  'GET /users/:id': { params: { id: string }, response: User }
  'POST /users': { body: CreateUserDto, response: User }
  'PUT /users/:id': { params: { id: string }, body: UpdateUserDto, response: User }
  'DELETE /users/:id': { params: { id: string }, response: void }
}

// Type-safe API client
export const createApiClient = () => {
  const call = async <K extends keyof ApiEndpoints>(
    endpoint: K,
    data?: any
  ): Promise<ApiEndpoints[K]['response']> => {
    // Implementation
  }
  
  return { call }
}
```

### tRPC Alternative

For even better type safety, consider using tRPC:

```typescript
// backend/src/trpc/router.ts
import { z } from 'zod'
import { initTRPC } from '@trpc/server'

const t = initTRPC.create()

export const appRouter = t.router({
  users: t.router({
    list: t.procedure
      .input(z.object({ page: z.number(), limit: z.number() }))
      .query(({ input }) => {
        // Return typed response
      }),
    create: t.procedure
      .input(z.object({ name: z.string(), email: z.string().email() }))
      .mutation(({ input }) => {
        // Create user
      })
  })
})

export type AppRouter = typeof appRouter
```

```typescript
// frontend/composables/useTrpc.ts
import { createTRPCProxyClient } from '@trpc/client'
import type { AppRouter } from '~/server/trpc/router'

export const useTrpc = () => {
  const client = createTRPCProxyClient<AppRouter>({
    // Config
  })
  
  return client
}

// Usage - fully type-safe!
const users = await useTrpc().users.list({ page: 1, limit: 10 })
```

## Project Structure

```
monorepo/
├── packages/
│   └── shared-types/
│       ├── src/
│       │   ├── user.types.ts
│       │   ├── post.types.ts
│       │   └── index.ts
│       ├── package.json
│       └── tsconfig.json
├── apps/
│   ├── frontend/
│   │   ├── composables/
│   │   │   └── useUserApi.ts
│   │   └── package.json (depends on @my-app/shared-types)
│   └── backend/
│       ├── src/
│       │   └── users/
│       │       ├── dto/
│       │       ├── users.controller.ts
│       │       └── users.service.ts
│       └── package.json (depends on @my-app/shared-types)
├── package.json
└── pnpm-workspace.yaml
```

## References

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [tRPC Documentation](https://trpc.io)
- [Zod Validation](https://zod.dev)
- [Monorepo with pnpm](https://pnpm.io/workspaces)

## Related Skills

- [nestjs-controller-design.md](../../backend/nestjs/nestjs-controller-design.md)
- [nuxt-composables-patterns.md](../../frontend/nuxt/nuxt-composables-patterns.md)

---

**Tags**: #fullstack #typescript #type-safety #api #monorepo
**Difficulty**: Intermediate to Advanced
**Last Updated**: 2024-02-18
