# NestJS: Controller Design Patterns

> Best practices for designing REST API controllers in NestJS applications

## Purpose

This skill helps AI assistants create well-structured, maintainable NestJS controllers that follow best practices for API design, error handling, validation, and documentation.

## Context

Use this skill when:
- Creating new API endpoints
- Designing RESTful services
- Implementing CRUD operations
- Setting up request validation
- Adding API documentation with Swagger
- Structuring controller methods

## Examples

### Example 1: Basic CRUD Controller

```typescript
// src/users/users.controller.ts
import {
  Controller,
  Get,
  Post,
  Put,
  Delete,
  Body,
  Param,
  Query,
  HttpCode,
  HttpStatus,
  ParseIntPipe,
} from '@nestjs/common'
import { ApiTags, ApiOperation, ApiResponse } from '@nestjs/swagger'
import { UsersService } from './users.service'
import { CreateUserDto, UpdateUserDto, UserDto } from './dto'

@ApiTags('users')
@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get()
  @ApiOperation({ summary: 'Get all users' })
  @ApiResponse({ status: 200, description: 'Returns all users', type: [UserDto] })
  async findAll(
    @Query('page', ParseIntPipe) page: number = 1,
    @Query('limit', ParseIntPipe) limit: number = 10,
  ): Promise<UserDto[]> {
    return this.usersService.findAll({ page, limit })
  }

  @Get(':id')
  @ApiOperation({ summary: 'Get user by ID' })
  @ApiResponse({ status: 200, description: 'Returns the user', type: UserDto })
  @ApiResponse({ status: 404, description: 'User not found' })
  async findOne(@Param('id', ParseIntPipe) id: number): Promise<UserDto> {
    return this.usersService.findOne(id)
  }

  @Post()
  @HttpCode(HttpStatus.CREATED)
  @ApiOperation({ summary: 'Create a new user' })
  @ApiResponse({ status: 201, description: 'User created', type: UserDto })
  @ApiResponse({ status: 400, description: 'Invalid input' })
  async create(@Body() createUserDto: CreateUserDto): Promise<UserDto> {
    return this.usersService.create(createUserDto)
  }

  @Put(':id')
  @ApiOperation({ summary: 'Update user' })
  @ApiResponse({ status: 200, description: 'User updated', type: UserDto })
  @ApiResponse({ status: 404, description: 'User not found' })
  async update(
    @Param('id', ParseIntPipe) id: number,
    @Body() updateUserDto: UpdateUserDto,
  ): Promise<UserDto> {
    return this.usersService.update(id, updateUserDto)
  }

  @Delete(':id')
  @HttpCode(HttpStatus.NO_CONTENT)
  @ApiOperation({ summary: 'Delete user' })
  @ApiResponse({ status: 204, description: 'User deleted' })
  @ApiResponse({ status: 404, description: 'User not found' })
  async remove(@Param('id', ParseIntPipe) id: number): Promise<void> {
    return this.usersService.remove(id)
  }
}
```

### Example 2: Controller with Authentication and Authorization

```typescript
// src/posts/posts.controller.ts
import {
  Controller,
  Get,
  Post,
  Put,
  Delete,
  Body,
  Param,
  UseGuards,
  Request,
} from '@nestjs/common'
import { ApiBearerAuth, ApiTags } from '@nestjs/swagger'
import { JwtAuthGuard } from '../auth/guards/jwt-auth.guard'
import { RolesGuard } from '../auth/guards/roles.guard'
import { Roles } from '../auth/decorators/roles.decorator'
import { PostsService } from './posts.service'
import { CreatePostDto, UpdatePostDto } from './dto'

@ApiTags('posts')
@Controller('posts')
@UseGuards(JwtAuthGuard)
@ApiBearerAuth()
export class PostsController {
  constructor(private readonly postsService: PostsService) {}

  @Get()
  async findAll() {
    return this.postsService.findAll()
  }

  @Get('my-posts')
  async findMyPosts(@Request() req) {
    return this.postsService.findByUserId(req.user.id)
  }

  @Post()
  async create(@Body() createPostDto: CreatePostDto, @Request() req) {
    return this.postsService.create({
      ...createPostDto,
      authorId: req.user.id,
    })
  }

  @Put(':id')
  async update(
    @Param('id') id: number,
    @Body() updatePostDto: UpdatePostDto,
    @Request() req,
  ) {
    return this.postsService.update(id, updatePostDto, req.user.id)
  }

  @Delete(':id')
  @UseGuards(RolesGuard)
  @Roles('admin', 'moderator')
  async remove(@Param('id') id: number) {
    return this.postsService.remove(id)
  }
}
```

### Example 3: Controller with Custom Decorators

```typescript
// src/auth/decorators/current-user.decorator.ts
import { createParamDecorator, ExecutionContext } from '@nestjs/common'

export const CurrentUser = createParamDecorator(
  (data: unknown, ctx: ExecutionContext) => {
    const request = ctx.switchToHttp().getRequest()
    return request.user
  },
)

// src/profile/profile.controller.ts
import { Controller, Get, Put, Body, UseGuards } from '@nestjs/common'
import { JwtAuthGuard } from '../auth/guards/jwt-auth.guard'
import { CurrentUser } from '../auth/decorators/current-user.decorator'
import { ProfileService } from './profile.service'
import { UpdateProfileDto } from './dto'
import { User } from '../users/entities/user.entity'

@Controller('profile')
@UseGuards(JwtAuthGuard)
export class ProfileController {
  constructor(private readonly profileService: ProfileService) {}

  @Get()
  async getProfile(@CurrentUser() user: User) {
    return this.profileService.findOne(user.id)
  }

  @Put()
  async updateProfile(
    @CurrentUser() user: User,
    @Body() updateProfileDto: UpdateProfileDto,
  ) {
    return this.profileService.update(user.id, updateProfileDto)
  }
}
```

## Best Practices

1. **Use DTOs for Request/Response**: Always define Data Transfer Objects for type safety and validation
   ```typescript
   @Post()
   async create(@Body() createUserDto: CreateUserDto): Promise<UserDto> {
     return this.usersService.create(createUserDto)
   }
   ```

2. **Apply appropriate HTTP status codes**: Use semantic HTTP status codes
   - `200 OK` - Successful GET, PUT
   - `201 Created` - Successful POST
   - `204 No Content` - Successful DELETE
   - `400 Bad Request` - Validation errors
   - `404 Not Found` - Resource doesn't exist
   - `401 Unauthorized` - Authentication required
   - `403 Forbidden` - Insufficient permissions

3. **Document with Swagger decorators**: Make your API self-documenting
   ```typescript
   @ApiTags('users')
   @ApiOperation({ summary: 'Create user' })
   @ApiResponse({ status: 201, description: 'User created' })
   ```

4. **Keep controllers thin**: Controllers should only handle HTTP concerns, delegate business logic to services
   ```typescript
   // ✅ Good - controller delegates to service
   @Get(':id')
   async findOne(@Param('id') id: number) {
     return this.usersService.findOne(id)
   }
   
   // ❌ Bad - business logic in controller
   @Get(':id')
   async findOne(@Param('id') id: number) {
     const user = await this.prisma.user.findUnique({ where: { id } })
     if (!user) throw new NotFoundException()
     delete user.password
     return user
   }
   ```

5. **Use Guards for authentication and authorization**: Apply guards at controller or route level
   ```typescript
   @Controller('admin')
   @UseGuards(JwtAuthGuard, RolesGuard)
   @Roles('admin')
   export class AdminController { }
   ```

6. **Validate input with Pipes**: Use built-in or custom pipes for validation
   ```typescript
   @Get(':id')
   async findOne(@Param('id', ParseIntPipe) id: number) {
     return this.service.findOne(id)
   }
   ```

## Common Pitfalls

### ❌ Pitfall 1: Putting business logic in controllers

```typescript
// Wrong - business logic in controller
@Post()
async create(@Body() dto: CreateUserDto) {
  const existingUser = await this.prisma.user.findUnique({
    where: { email: dto.email }
  })
  
  if (existingUser) {
    throw new ConflictException('User already exists')
  }
  
  const hashedPassword = await bcrypt.hash(dto.password, 10)
  
  return this.prisma.user.create({
    data: { ...dto, password: hashedPassword }
  })
}
```

**Why this is wrong:** Controllers should only handle HTTP concerns. Business logic belongs in services.

**Solution:**
```typescript
// Correct - delegate to service
@Post()
async create(@Body() dto: CreateUserDto) {
  return this.usersService.create(dto)
}

// Service handles business logic
// users.service.ts
async create(dto: CreateUserDto) {
  const existingUser = await this.prisma.user.findUnique({
    where: { email: dto.email }
  })
  
  if (existingUser) {
    throw new ConflictException('User already exists')
  }
  
  const hashedPassword = await bcrypt.hash(dto.password, 10)
  
  return this.prisma.user.create({
    data: { ...dto, password: hashedPassword }
  })
}
```

### ❌ Pitfall 2: Not using proper HTTP methods

```typescript
// Wrong - using POST for everything
@Post('get-users')
async getUsers() { }

@Post('delete-user')
async deleteUser(@Body() dto: { id: number }) { }
```

**Solution:**
```typescript
// Correct - use appropriate HTTP methods
@Get('users')
async getUsers() { }

@Delete('users/:id')
async deleteUser(@Param('id') id: number) { }
```

### ❌ Pitfall 3: Missing validation

```typescript
// Wrong - no validation
@Post()
async create(@Body() data: any) {
  return this.service.create(data)
}
```

**Solution:**
```typescript
// Correct - use DTO with validation
import { IsString, IsEmail, MinLength } from 'class-validator'

export class CreateUserDto {
  @IsString()
  @MinLength(3)
  name: string

  @IsEmail()
  email: string

  @IsString()
  @MinLength(8)
  password: string
}

@Post()
async create(@Body() dto: CreateUserDto) {
  return this.service.create(dto)
}
```

## Advanced Usage

### Versioning APIs

```typescript
// src/users/v1/users.controller.ts
@Controller({ path: 'users', version: '1' })
export class UsersV1Controller {
  @Get()
  findAll() {
    return 'This is version 1'
  }
}

// src/users/v2/users.controller.ts
@Controller({ path: 'users', version: '2' })
export class UsersV2Controller {
  @Get()
  findAll() {
    return 'This is version 2'
  }
}
```

### Interceptors for Response Transformation

```typescript
// src/common/interceptors/transform.interceptor.ts
import { Injectable, NestInterceptor, ExecutionContext, CallHandler } from '@nestjs/common'
import { Observable } from 'rxjs'
import { map } from 'rxjs/operators'

@Injectable()
export class TransformInterceptor<T> implements NestInterceptor<T, any> {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    return next.handle().pipe(
      map(data => ({
        success: true,
        data,
        timestamp: new Date().toISOString(),
      })),
    )
  }
}

// Usage
@Controller('users')
@UseInterceptors(TransformInterceptor)
export class UsersController { }
```

## References

- [NestJS Controllers Documentation](https://docs.nestjs.com/controllers)
- [NestJS OpenAPI (Swagger)](https://docs.nestjs.com/openapi/introduction)
- [Class Validator](https://github.com/typestack/class-validator)
- [Class Transformer](https://github.com/typestack/class-transformer)

## Related Skills

- [nestjs-services-patterns.md](./nestjs-services-patterns.md) - Service layer design
- [nestjs-dto-validation.md](./nestjs-dto-validation.md) - DTO and validation patterns
- [nestjs-guards-auth.md](./nestjs-guards-auth.md) - Authentication and authorization

---

**Tags**: #nestjs #controllers #rest-api #backend
**Difficulty**: Beginner to Intermediate
**Last Updated**: 2024-02-18
