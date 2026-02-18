# Contributing to Web Development Skills

Thank you for your interest in contributing to this repository! This guide will help you create and submit high-quality skills for AI/LLM assistants.

## 🎯 What Makes a Good Skill?

A good skill should:
- Be focused on a specific technology or pattern
- Provide clear, actionable examples
- Include best practices and common pitfalls
- Be tested with Claude Code or similar AI assistants
- Follow the established format and conventions

## 📝 Skill Template

Use the template provided in `templates/skill-template.md` as a starting point. Every skill should include:

1. **Title and Overview**: Clear description of what the skill covers
2. **Purpose**: What problem this skill solves
3. **Context**: When and how to use this skill
4. **Examples**: Real-world code snippets
5. **Best Practices**: Recommended patterns and approaches
6. **Common Pitfalls**: What to avoid
7. **References**: Links to official documentation

## 🗂️ Where to Place Your Skill

Choose the appropriate directory based on the technology:

- `frontend/nuxt/` - Nuxt 4 specific patterns
- `frontend/nuxt-ui/` - Nuxt UI components and usage
- `frontend/tailwind/` - Tailwind CSS patterns
- `frontend/general/` - General frontend concepts
- `backend/nestjs/` - NestJS patterns and architecture
- `backend/prisma/` - Prisma ORM and database patterns
- `backend/postgresql/` - PostgreSQL specific skills
- `backend/general/` - General backend concepts
- `fullstack/` - Cross-cutting concerns
- `testing/` - Testing strategies and patterns
- `deployment/` - DevOps and deployment skills

## 📋 Contribution Process

1. **Fork the repository**
   ```bash
   git clone https://github.com/superstoffer/web-development-skills.git
   cd web-development-skills
   ```

2. **Create a new branch**
   ```bash
   git checkout -b add-skill-name
   ```

3. **Create your skill file**
   - Use the template from `templates/skill-template.md`
   - Follow the naming convention: `technology-specific-topic.md`
   - Place it in the appropriate directory

4. **Test with an AI assistant**
   - Try using your skill with Claude Code or similar tools
   - Ensure it produces the expected results
   - Refine based on the AI's responses

5. **Commit your changes**
   ```bash
   git add .
   git commit -m "Add skill: [skill-name]"
   ```

6. **Push and create a Pull Request**
   ```bash
   git push origin add-skill-name
   ```
   - Open a PR on GitHub
   - Provide a clear description of the skill
   - Explain how it was tested

## ✅ Review Criteria

Pull requests will be reviewed based on:

- **Clarity**: Is the skill easy to understand?
- **Accuracy**: Is the technical information correct?
- **Completeness**: Does it include all required sections?
- **Examples**: Are code examples clear and functional?
- **Formatting**: Does it follow markdown conventions?
- **Relevance**: Does it fit within the repository's scope?

## 🎨 Formatting Guidelines

### Markdown Style
- Use proper heading hierarchy (##, ###, ####)
- Include code blocks with language hints (```typescript, ```bash, etc.)
- Use bullet points for lists
- Add blank lines between sections

### Code Examples
- Keep examples concise but complete
- Include necessary imports
- Add comments for complex logic
- Use TypeScript where applicable
- Follow the tech stack's conventions

### Language
- Use clear, professional language
- Write in present tense
- Be concise but thorough
- Avoid jargon without explanation

## 🔍 Example Skill Structure

```markdown
# Nuxt 4: Composables Pattern

## Purpose
This skill helps AI assistants understand and implement Vue composables in Nuxt 4 applications following best practices.

## Context
Use this when creating reusable logic, managing state, or abstracting common functionality in Nuxt 4 applications.

## Examples

### Basic Composable
\`\`\`typescript
// composables/useCounter.ts
export const useCounter = () => {
  const count = ref(0)
  const increment = () => count.value++
  const decrement = () => count.value--
  
  return { count, increment, decrement }
}
\`\`\`

[More examples...]

## Best Practices
- Name composables with the `use` prefix
- Place composables in the `composables/` directory
- Return reactive values and functions as an object
- Keep composables focused and single-purpose

## Common Pitfalls
- Forgetting to make values reactive
- Not handling cleanup in lifecycle hooks
- Creating composables that are too generic

## References
- [Nuxt Composables Documentation](https://nuxt.com/docs/guide/directory-structure/composables)
```

## 🐛 Reporting Issues

Found a problem with an existing skill?

1. Open an issue on GitHub
2. Include:
   - Which skill has the problem
   - What the issue is
   - Expected vs actual behavior
   - Steps to reproduce (if applicable)

## 💡 Suggesting Improvements

Have ideas for new skills or improvements?

1. Open an issue with the "enhancement" label
2. Describe the skill or improvement
3. Explain why it would be valuable
4. Provide examples if possible

## 📜 Code of Conduct

- Be respectful and constructive
- Focus on the content, not the person
- Help others learn and improve
- Follow GitHub's community guidelines

## 🙏 Thank You!

Your contributions help improve AI-assisted development for the entire community. Every skill added makes it easier for developers to build better applications faster.

---

Questions? Open an issue or start a discussion!
