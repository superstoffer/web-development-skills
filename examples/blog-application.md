# Example: Blog Application with Nuxt 4 and NestJS

This example demonstrates a full-stack blog application using the skills defined in this repository.

## Tech Stack

- **Frontend**: Nuxt 4, Nuxt UI, Tailwind CSS
- **Backend**: NestJS, Prisma, PostgreSQL
- **Authentication**: JWT
- **Testing**: Vitest, Playwright

## Project Structure

```
blog-app/
├── frontend/          # Nuxt 4 application
│   ├── components/
│   ├── composables/   # Use nuxt-composables-patterns.md
│   ├── pages/
│   └── nuxt.config.ts
├── backend/           # NestJS application
│   ├── src/
│   │   ├── auth/
│   │   ├── posts/     # Uses nestjs-controller-design.md
│   │   ├── users/
│   │   └── main.ts
│   └── prisma/
│       └── schema.prisma  # Uses prisma-schema-design.md
└── docker-compose.yml
```

## Skills Applied

### Frontend
- [nuxt-composables-patterns.md](../frontend/nuxt/nuxt-composables-patterns.md)
  - Used for `useAuth()`, `usePosts()`, `useModal()`

### Backend
- [nestjs-controller-design.md](../backend/nestjs/nestjs-controller-design.md)
  - Used for Posts, Users, and Auth controllers

- [prisma-schema-design.md](../backend/prisma/prisma-schema-design.md)
  - Used for User, Post, Comment models

## Key Features

1. **User Authentication**
   - JWT-based authentication
   - Protected routes
   - Role-based access control

2. **Blog Posts**
   - CRUD operations
   - Rich text editor
   - Draft/Published states
   - Tags and categories

3. **Comments**
   - Nested comments
   - Real-time updates
   - Moderation

4. **User Profiles**
   - Avatar uploads
   - Bio and social links
   - Post history

## Implementation Highlights

### Composable for Authentication

```typescript
// composables/useAuth.ts
export const useAuth = () => {
  const user = useState('user', () => null)
  const token = useCookie('auth_token')
  
  const login = async (credentials) => {
    const data = await $fetch('/api/auth/login', {
      method: 'POST',
      body: credentials
    })
    
    user.value = data.user
    token.value = data.token
  }
  
  const logout = () => {
    user.value = null
    token.value = null
  }
  
  return { user, login, logout }
}
```

### NestJS Controller

```typescript
// backend/src/posts/posts.controller.ts
@Controller('posts')
export class PostsController {
  @Get()
  async findAll(@Query() query: FindPostsDto) {
    return this.postsService.findAll(query)
  }
  
  @Post()
  @UseGuards(JwtAuthGuard)
  async create(
    @Body() dto: CreatePostDto,
    @CurrentUser() user: User
  ) {
    return this.postsService.create(dto, user.id)
  }
}
```

### Prisma Schema

```prisma
model Post {
  id          String   @id @default(cuid())
  title       String
  content     String
  published   Boolean  @default(false)
  
  authorId    String
  author      User     @relation(fields: [authorId], references: [id])
  
  comments    Comment[]
  tags        TagsOnPosts[]
  
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  @@index([authorId])
  @@index([published])
}
```

## Running the Example

```bash
# Setup database
docker-compose up -d postgres

# Backend setup
cd backend
npm install
npx prisma migrate dev
npm run start:dev

# Frontend setup
cd frontend
npm install
npm run dev
```

## Testing

```bash
# Frontend tests
cd frontend
npm run test        # Unit tests
npm run test:e2e    # E2E tests

# Backend tests
cd backend
npm run test        # Unit tests
npm run test:e2e    # E2E tests
```

## Lessons Learned

1. **Composables are powerful**: Centralizing auth, API calls, and state management in composables made the code much cleaner.

2. **Keep controllers thin**: Moving business logic to services made testing easier.

3. **Prisma relations**: Proper use of cascades and indexes significantly improved performance.

4. **Type sharing**: Sharing TypeScript types between frontend and backend reduced errors.

## Related Skills

- [Frontend Skills](../frontend/)
- [Backend Skills](../backend/)
- [Full-Stack Integration](../fullstack/)

---

This example demonstrates real-world application of the skills in this repository. Use it as a reference for your own projects!
