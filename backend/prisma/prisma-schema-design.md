# Prisma: Schema Design Best Practices

> Comprehensive guide to designing efficient and maintainable Prisma schemas

## Purpose

This skill helps AI assistants create well-structured Prisma schemas that follow best practices for database design, relations, indexes, and scalability.

## Context

Use this skill when:
- Designing database models
- Setting up relationships between entities
- Optimizing queries with indexes
- Handling soft deletes and timestamps
- Implementing multi-tenancy
- Planning database migrations

## Examples

### Example 1: Basic Model with Common Fields

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  password  String
  role      Role     @default(USER)
  
  // Timestamps
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  // Relations
  posts     Post[]
  profile   Profile?
  
  @@index([email])
  @@map("users")
}

enum Role {
  USER
  ADMIN
  MODERATOR
}

model Profile {
  id        String   @id @default(cuid())
  bio       String?
  avatar    String?
  userId    String   @unique
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  @@map("profiles")
}
```

### Example 2: One-to-Many Relationship

```prisma
model Post {
  id          String   @id @default(cuid())
  title       String
  content     String
  published   Boolean  @default(false)
  publishedAt DateTime?
  
  // Author relationship
  authorId    String
  author      User     @relation(fields: [authorId], references: [id], onDelete: Cascade)
  
  // Comments relationship
  comments    Comment[]
  
  // Tags (many-to-many)
  tags        TagsOnPosts[]
  
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  @@index([authorId])
  @@index([published, publishedAt])
  @@map("posts")
}

model Comment {
  id        String   @id @default(cuid())
  content   String
  
  postId    String
  post      Post     @relation(fields: [postId], references: [id], onDelete: Cascade)
  
  authorId  String
  author    User     @relation(fields: [authorId], references: [id], onDelete: Cascade)
  
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  @@index([postId])
  @@index([authorId])
  @@map("comments")
}
```

### Example 3: Many-to-Many Relationship

```prisma
model Tag {
  id    String        @id @default(cuid())
  name  String        @unique
  slug  String        @unique
  posts TagsOnPosts[]
  
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  @@map("tags")
}

// Explicit many-to-many relation table
model TagsOnPosts {
  postId String
  tagId  String
  
  post   Post   @relation(fields: [postId], references: [id], onDelete: Cascade)
  tag    Tag    @relation(fields: [tagId], references: [id], onDelete: Cascade)
  
  assignedAt DateTime @default(now())
  
  @@id([postId, tagId])
  @@index([tagId])
  @@map("tags_on_posts")
}
```

### Example 4: Soft Deletes Pattern

```prisma
model Product {
  id          String    @id @default(cuid())
  name        String
  description String?
  price       Decimal   @db.Decimal(10, 2)
  stock       Int       @default(0)
  
  // Soft delete
  deletedAt   DateTime?
  
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
  
  @@index([deletedAt])
  @@map("products")
}
```

### Example 5: Composite Unique Constraints

```prisma
model Membership {
  id           String   @id @default(cuid())
  
  userId       String
  organizationId String
  role         String   @default("member")
  
  user         User         @relation(fields: [userId], references: [id], onDelete: Cascade)
  organization Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt
  
  // Ensure user can only have one membership per organization
  @@unique([userId, organizationId])
  @@index([organizationId])
  @@map("memberships")
}
```

## Best Practices

1. **Always include timestamps**: Add `createdAt` and `updatedAt` to track record changes
   ```prisma
   createdAt DateTime @default(now())
   updatedAt DateTime @updatedAt
   ```

2. **Use meaningful IDs**: Use `cuid()` or `uuid()` for distributed systems
   ```prisma
   id String @id @default(cuid())
   ```

3. **Add appropriate indexes**: Index foreign keys and frequently queried fields
   ```prisma
   @@index([userId])
   @@index([createdAt, status])
   ```

4. **Use cascade deletes carefully**: Set `onDelete` behavior explicitly
   ```prisma
   user User @relation(fields: [userId], references: [id], onDelete: Cascade)
   ```

5. **Map table names explicitly**: Use snake_case for database tables
   ```prisma
   @@map("user_profiles")
   ```

6. **Use enums for fixed values**: Define enums for status, role, and type fields
   ```prisma
   enum UserRole {
     USER
     ADMIN
     MODERATOR
   }
   ```

7. **Normalize your schema**: Avoid data duplication by properly relating models
   - Extract repeated data into separate models
   - Use relations instead of embedded data

8. **Use optional fields appropriately**: Mark fields as optional only when they can be null
   ```prisma
   bio       String?  // Optional
   email     String   // Required
   ```

## Common Pitfalls

### ❌ Pitfall 1: Missing indexes on foreign keys

```prisma
// Wrong - no index on foreign key
model Post {
  id       String @id @default(cuid())
  authorId String
  author   User   @relation(fields: [authorId], references: [id])
}
```

**Why this is wrong:** Queries filtering by `authorId` will be slow without an index.

**Solution:**
```prisma
// Correct - add index
model Post {
  id       String @id @default(cuid())
  authorId String
  author   User   @relation(fields: [authorId], references: [id])
  
  @@index([authorId])
}
```

### ❌ Pitfall 2: Not handling delete cascades

```prisma
// Wrong - unclear what happens on delete
model Comment {
  postId String
  post   Post   @relation(fields: [postId], references: [id])
}
```

**Solution:**
```prisma
// Correct - explicit cascade behavior
model Comment {
  postId String
  post   Post   @relation(fields: [postId], references: [id], onDelete: Cascade)
}
```

### ❌ Pitfall 3: Using many-to-many without explicit join table

```prisma
// Wrong for complex scenarios
model Post {
  tags Tag[]
}

model Tag {
  posts Post[]
}
```

**Why this can be wrong:** You lose the ability to store metadata about the relationship.

**Solution:**
```prisma
// Better - explicit join table with metadata
model Post {
  tags TagsOnPosts[]
}

model Tag {
  posts TagsOnPosts[]
}

model TagsOnPosts {
  postId     String
  tagId      String
  assignedAt DateTime @default(now())
  assignedBy String?
  
  post Post @relation(fields: [postId], references: [id], onDelete: Cascade)
  tag  Tag  @relation(fields: [tagId], references: [id], onDelete: Cascade)
  
  @@id([postId, tagId])
}
```

### ❌ Pitfall 4: Missing unique constraints

```prisma
// Wrong - allows duplicate emails
model User {
  email String
}
```

**Solution:**
```prisma
// Correct - enforce uniqueness
model User {
  email String @unique
}
```

## Advanced Usage

### JSON Fields for Flexible Data

```prisma
model Settings {
  id           String @id @default(cuid())
  userId       String @unique
  preferences  Json   // Store flexible JSON data
  
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
}
```

### Full-Text Search

```prisma
model Article {
  id      String @id @default(cuid())
  title   String
  content String
  
  // PostgreSQL full-text search
  @@index([title, content], type: Fulltext)
}
```

### Multi-Tenancy Pattern

```prisma
model Organization {
  id   String @id @default(cuid())
  name String
  
  users    User[]
  projects Project[]
}

model Project {
  id             String       @id @default(cuid())
  name           String
  organizationId String
  organization   Organization @relation(fields: [organizationId], references: [id], onDelete: Cascade)
  
  @@index([organizationId])
}
```

### Audit Trail Pattern

```prisma
model AuditLog {
  id        String   @id @default(cuid())
  action    String   // CREATE, UPDATE, DELETE
  entityType String
  entityId  String
  changes   Json     // Store before/after values
  
  userId    String
  user      User     @relation(fields: [userId], references: [id])
  
  createdAt DateTime @default(now())
  
  @@index([entityType, entityId])
  @@index([userId])
  @@index([createdAt])
}
```

## Migration Best Practices

```bash
# Create a migration
npx prisma migrate dev --name add_user_profile

# Apply migrations in production
npx prisma migrate deploy

# Reset database (development only)
npx prisma migrate reset

# Generate Prisma Client
npx prisma generate
```

## References

- [Prisma Schema Reference](https://www.prisma.io/docs/reference/api-reference/prisma-schema-reference)
- [Prisma Relations](https://www.prisma.io/docs/concepts/components/prisma-schema/relations)
- [Prisma Migrations](https://www.prisma.io/docs/concepts/components/prisma-migrate)
- [Database Best Practices](https://www.prisma.io/docs/guides/database/developing-with-prisma-migrate)

## Related Skills

- [prisma-queries-optimization.md](./prisma-queries-optimization.md) - Query optimization patterns
- [prisma-seeding.md](./prisma-seeding.md) - Database seeding strategies
- [postgresql-indexes.md](../postgresql/postgresql-indexes.md) - PostgreSQL indexing

---

**Tags**: #prisma #database #schema #orm #postgresql
**Difficulty**: Intermediate
**Last Updated**: 2024-02-18
