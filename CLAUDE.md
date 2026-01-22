# CLAUDE.md - AI Assistant Guide

## Project Overview

**AI-Powered Degree Progress Tracker for Students**

This project is a web application designed to help students track their academic progress toward degree completion. The system uses AI to provide intelligent recommendations, course planning, and graduation timeline predictions.

### Core Features (Planned)
- Student degree requirement tracking
- Course completion progress visualization
- AI-powered course recommendations
- Prerequisite validation and planning
- Graduation timeline predictions
- GPA tracking and analytics
- Multi-semester planning
- Integration with university course catalogs

### Project Status
🚀 **Initial Development Phase** - Repository is newly created and ready for initial implementation.

---

## Technology Stack

### Recommended Stack
Based on modern best practices for full-stack web applications:

#### Frontend
- **Framework**: React 18+ with TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS or Material-UI
- **State Management**: React Context API / Zustand / Redux Toolkit
- **Forms**: React Hook Form with Zod validation
- **Data Fetching**: React Query (TanStack Query)
- **Routing**: React Router v6
- **Charts/Visualization**: Recharts or Chart.js

#### Backend
- **Runtime**: Node.js 18+ with TypeScript
- **Framework**: Express.js or Fastify
- **API Design**: RESTful API or GraphQL (Apollo Server)
- **Database**: PostgreSQL with Prisma ORM
- **Authentication**: JWT with bcrypt or Passport.js
- **Validation**: Zod or Joi

#### AI/ML Integration
- **AI Service**: OpenAI API or Anthropic Claude API
- **Vector Database**: Pinecone or Chroma (for semantic search)
- **Embeddings**: OpenAI embeddings for course matching

#### DevOps & Tools
- **Package Manager**: npm or pnpm
- **Linting**: ESLint with TypeScript plugins
- **Formatting**: Prettier
- **Testing**: Vitest (unit) + Playwright (e2e)
- **Git Hooks**: Husky with lint-staged
- **CI/CD**: GitHub Actions
- **Containerization**: Docker + Docker Compose

---

## Proposed Project Structure

```
AI-powered-degree-progress-tracker-for-students/
├── .github/
│   └── workflows/          # GitHub Actions CI/CD
├── apps/
│   ├── backend/
│   │   ├── src/
│   │   │   ├── api/        # API routes/controllers
│   │   │   ├── services/   # Business logic
│   │   │   ├── models/     # Database models
│   │   │   ├── middleware/ # Express middleware
│   │   │   ├── utils/      # Utility functions
│   │   │   ├── config/     # Configuration
│   │   │   ├── types/      # TypeScript types
│   │   │   └── index.ts    # Entry point
│   │   ├── prisma/         # Prisma schema & migrations
│   │   ├── tests/          # Backend tests
│   │   ├── package.json
│   │   └── tsconfig.json
│   └── frontend/
│       ├── src/
│       │   ├── components/ # React components
│       │   ├── pages/      # Page components
│       │   ├── hooks/      # Custom hooks
│       │   ├── services/   # API client services
│       │   ├── store/      # State management
│       │   ├── utils/      # Utility functions
│       │   ├── types/      # TypeScript types
│       │   ├── styles/     # Global styles
│       │   ├── App.tsx
│       │   └── main.tsx
│       ├── public/         # Static assets
│       ├── tests/          # Frontend tests
│       ├── package.json
│       ├── tsconfig.json
│       ├── vite.config.ts
│       └── tailwind.config.js
├── packages/               # Shared packages (optional)
│   └── shared-types/       # Shared TypeScript types
├── docs/                   # Documentation
├── scripts/                # Build & deployment scripts
├── docker/                 # Docker configurations
├── .env.example            # Environment variables template
├── .gitignore
├── .prettierrc
├── .eslintrc.js
├── docker-compose.yml
├── package.json            # Root package.json (if monorepo)
├── README.md
└── CLAUDE.md              # This file
```

### Directory Conventions

- **apps/**: Contains the main applications (frontend & backend)
- **packages/**: Shared code/libraries used by multiple apps
- **tests/**: Test files should be co-located with source files or in dedicated test directories
- **docs/**: Architecture decisions, API documentation, user guides

---

## Development Setup

### Initial Setup Steps

1. **Initialize Frontend Application**
   ```bash
   npm create vite@latest apps/frontend -- --template react-ts
   cd apps/frontend
   npm install
   ```

2. **Initialize Backend Application**
   ```bash
   mkdir -p apps/backend/src
   cd apps/backend
   npm init -y
   npm install express cors dotenv
   npm install -D typescript @types/node @types/express ts-node nodemon
   npx tsc --init
   ```

3. **Install Prisma (Database ORM)**
   ```bash
   cd apps/backend
   npm install prisma @prisma/client
   npx prisma init
   ```

4. **Setup Environment Variables**
   - Copy `.env.example` to `.env`
   - Configure database credentials, API keys, etc.

5. **Setup Development Tools**
   ```bash
   npm install -D eslint prettier husky lint-staged
   npx husky install
   ```

### Running the Application

```bash
# Frontend (from apps/frontend)
npm run dev              # Start dev server (usually http://localhost:5173)

# Backend (from apps/backend)
npm run dev              # Start with nodemon/ts-node
npm run build            # Compile TypeScript
npm start                # Run compiled code

# Database
npx prisma migrate dev   # Run migrations
npx prisma studio        # Open Prisma Studio GUI

# Docker (from root)
docker-compose up        # Start all services
```

---

## Coding Standards and Conventions

### TypeScript Guidelines

1. **Always use TypeScript** - No JavaScript files in src/
2. **Strict Mode**: Enable `strict: true` in tsconfig.json
3. **Type Safety**: Avoid `any` type unless absolutely necessary; use `unknown` instead
4. **Interfaces vs Types**:
   - Use `interface` for object shapes that may be extended
   - Use `type` for unions, intersections, and mapped types
5. **Explicit Return Types**: Always specify return types for functions

### Naming Conventions

- **Files**:
  - Components: `PascalCase.tsx` (e.g., `CourseCard.tsx`)
  - Utilities: `camelCase.ts` (e.g., `calculateGPA.ts`)
  - Hooks: `useCamelCase.ts` (e.g., `useCourseData.ts`)
- **Variables**: `camelCase`
- **Constants**: `UPPER_SNAKE_CASE`
- **Classes/Components**: `PascalCase`
- **Interfaces/Types**: `PascalCase` with descriptive names (avoid `I` prefix)
- **Enums**: `PascalCase` for name, `UPPER_SNAKE_CASE` for values

### Code Organization

1. **Component Structure** (React):
   ```tsx
   // 1. Imports (external, then internal)
   import { useState } from 'react';
   import { CourseCard } from './CourseCard';

   // 2. Types/Interfaces
   interface CourseListProps {
     courses: Course[];
   }

   // 3. Component
   export function CourseList({ courses }: CourseListProps) {
     // 3a. Hooks
     const [filter, setFilter] = useState('');

     // 3b. Derived state
     const filteredCourses = courses.filter(...);

     // 3c. Event handlers
     const handleFilterChange = (value: string) => {
       setFilter(value);
     };

     // 3d. Effects
     useEffect(() => { ... }, []);

     // 3e. Render
     return ( ... );
   }
   ```

2. **Backend Route Structure**:
   ```typescript
   // routes/courses.ts
   import { Router } from 'express';
   import * as courseController from '../controllers/courseController';
   import { authenticate } from '../middleware/auth';

   const router = Router();

   router.get('/courses', authenticate, courseController.getCourses);
   router.post('/courses', authenticate, courseController.createCourse);

   export default router;
   ```

3. **Separate Concerns**:
   - Controllers: Handle HTTP requests/responses
   - Services: Business logic and data manipulation
   - Models: Database schemas and queries
   - Utilities: Pure functions with no side effects

### Error Handling

1. **Backend**: Use try-catch blocks and centralized error middleware
   ```typescript
   // middleware/errorHandler.ts
   export const errorHandler = (err, req, res, next) => {
     console.error(err.stack);
     res.status(err.status || 500).json({
       error: {
         message: err.message,
         ...(process.env.NODE_ENV === 'development' && { stack: err.stack })
       }
     });
   };
   ```

2. **Frontend**: Use error boundaries and proper error states
   ```tsx
   const { data, error, isLoading } = useQuery('courses', fetchCourses);

   if (isLoading) return <Loading />;
   if (error) return <ErrorMessage error={error} />;
   ```

### Security Best Practices

1. **Never commit secrets** - Use environment variables
2. **Validate all inputs** - Use Zod or Joi schemas
3. **Sanitize user data** - Prevent XSS and SQL injection
4. **Use parameterized queries** - Prisma handles this automatically
5. **Implement rate limiting** - Prevent abuse
6. **Use HTTPS** - In production
7. **Hash passwords** - Use bcrypt with proper salt rounds
8. **Implement CORS properly** - Restrict origins in production

---

## Git Workflow

### Branch Strategy

- **main**: Production-ready code (protected)
- **develop**: Integration branch for features
- **feature/**: Feature branches (e.g., `feature/course-recommendations`)
- **bugfix/**: Bug fix branches (e.g., `bugfix/gpa-calculation`)
- **claude/**: AI assistant working branches (auto-generated)

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, semicolons, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Build process or auxiliary tool changes

**Examples**:
```
feat(courses): add AI-powered course recommendation engine
fix(gpa): correct GPA calculation for pass/fail courses
docs(readme): update installation instructions
refactor(auth): simplify JWT token validation
```

### Pull Request Guidelines

1. **Title**: Clear and descriptive
2. **Description**:
   - What changes were made
   - Why they were made
   - How to test them
3. **Link Issues**: Reference related issues (#123)
4. **Request Reviews**: Tag relevant reviewers
5. **Pass CI Checks**: Ensure all tests pass

---

## Testing Strategy

### Testing Pyramid

1. **Unit Tests** (70%): Test individual functions/components
   - Use Vitest for both frontend and backend
   - Test utilities, services, and pure functions
   - Aim for 80%+ code coverage

2. **Integration Tests** (20%): Test component interactions
   - API endpoint tests
   - Database interaction tests
   - React component integration tests

3. **E2E Tests** (10%): Test critical user flows
   - Use Playwright
   - Test registration, login, course tracking, etc.

### Testing Conventions

- **File naming**: `*.test.ts` or `*.spec.ts`
- **Location**: Co-locate with source files or in `__tests__` directories
- **Describe blocks**: Organize tests by feature/component
- **Test naming**: Use descriptive "should..." statements

```typescript
describe('calculateGPA', () => {
  it('should calculate correct GPA for letter grades', () => {
    const courses = [
      { grade: 'A', credits: 3 },
      { grade: 'B', credits: 4 }
    ];
    expect(calculateGPA(courses)).toBe(3.57);
  });

  it('should handle empty course array', () => {
    expect(calculateGPA([])).toBe(0);
  });
});
```

---

## AI Assistant Guidelines

### General Principles

1. **Understand Before Changing**: Always read existing code before modifying
2. **Consistency**: Follow existing patterns in the codebase
3. **Simplicity**: Avoid over-engineering; implement what's needed
4. **Security**: Prioritize security in all implementations
5. **Testing**: Write tests for new features and bug fixes
6. **Documentation**: Update docs when changing behavior

### Working with This Repository

#### Before Making Changes

1. **Explore the codebase**: Use Task tool with Explore agent for broad understanding
2. **Read relevant files**: Use Read tool for specific files
3. **Check existing patterns**: Look for similar implementations
4. **Verify requirements**: Ask clarifying questions if needed

#### When Implementing Features

1. **Plan the work**: Use TodoWrite to break down the task
2. **Start with types**: Define TypeScript interfaces/types first
3. **Implement incrementally**: Build and test in small steps
4. **Update tests**: Ensure test coverage for new code
5. **Commit logically**: Make atomic commits with clear messages

#### When Fixing Bugs

1. **Reproduce the issue**: Understand the problem first
2. **Write a failing test**: Capture the bug in a test
3. **Fix the bug**: Make minimal changes
4. **Verify the fix**: Ensure the test passes
5. **Check for regressions**: Run full test suite

#### Database Changes

When working with Prisma:

1. **Edit schema**: Modify `prisma/schema.prisma`
2. **Create migration**: `npx prisma migrate dev --name descriptive_name`
3. **Generate client**: `npx prisma generate` (usually automatic)
4. **Update types**: TypeScript types are auto-generated
5. **Seed if needed**: Update `prisma/seed.ts` if applicable

#### AI Feature Implementation

When implementing AI-powered features:

1. **API Key Security**: Always use environment variables
2. **Error Handling**: Implement proper error handling and fallbacks
3. **Rate Limiting**: Be mindful of API rate limits
4. **Cost Management**: Log and monitor API usage
5. **User Privacy**: Never send sensitive data to AI APIs without consent
6. **Prompt Engineering**: Store prompts in configuration files, not hardcoded
7. **Caching**: Cache AI responses when appropriate

Example:
```typescript
// services/aiRecommendations.ts
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic({
  apiKey: process.env.ANTHROPIC_API_KEY
});

export async function getCourseRecommendations(
  studentData: StudentProfile,
  degreeRequirements: DegreeRequirements
): Promise<CourseRecommendation[]> {
  try {
    const prompt = buildRecommendationPrompt(studentData, degreeRequirements);

    const response = await client.messages.create({
      model: 'claude-3-5-sonnet-20241022',
      max_tokens: 1024,
      messages: [{ role: 'user', content: prompt }]
    });

    return parseRecommendations(response.content);
  } catch (error) {
    console.error('AI recommendation error:', error);
    throw new Error('Failed to generate recommendations');
  }
}
```

### Common Tasks

#### Adding a New API Endpoint

1. Create controller in `apps/backend/src/controllers/`
2. Add route in `apps/backend/src/routes/`
3. Update OpenAPI/Swagger docs if applicable
4. Write integration tests
5. Update frontend API client

#### Adding a New Page/Component

1. Create component in `apps/frontend/src/components/` or `pages/`
2. Add route in React Router configuration
3. Create associated hooks in `hooks/` if needed
4. Add navigation link if applicable
5. Write component tests

#### Adding a New Database Model

1. Update `prisma/schema.prisma`
2. Run `npx prisma migrate dev --name add_model_name`
3. Create service layer functions
4. Update TypeScript types (auto-generated by Prisma)
5. Add seed data if needed

---

## Development Checklist

### For New Features

- [ ] Feature is clearly defined and understood
- [ ] Database schema changes are planned (if needed)
- [ ] TypeScript types/interfaces are defined
- [ ] Backend API endpoints are implemented
- [ ] Frontend components are created
- [ ] State management is implemented
- [ ] Error handling is comprehensive
- [ ] Loading and empty states are handled
- [ ] Input validation is implemented
- [ ] Unit tests are written
- [ ] Integration tests are written
- [ ] E2E tests for critical paths
- [ ] Code is linted and formatted
- [ ] Documentation is updated
- [ ] Environment variables are documented
- [ ] Commits follow conventional commits
- [ ] PR is created with clear description

### For Bug Fixes

- [ ] Bug is reproduced and understood
- [ ] Root cause is identified
- [ ] Test case captures the bug
- [ ] Fix is implemented
- [ ] Test passes
- [ ] No regressions introduced
- [ ] Related documentation updated
- [ ] Commit message references issue number

---

## Environment Variables

### Backend (.env)

```bash
# Server
NODE_ENV=development
PORT=3000
API_URL=http://localhost:3000

# Database
DATABASE_URL="postgresql://user:password@localhost:5432/degree_tracker"

# Authentication
JWT_SECRET=your_jwt_secret_here
JWT_EXPIRES_IN=7d

# AI Services
ANTHROPIC_API_KEY=your_anthropic_key
OPENAI_API_KEY=your_openai_key

# Email (if applicable)
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your_email
SMTP_PASSWORD=your_password

# Security
CORS_ORIGIN=http://localhost:5173
RATE_LIMIT_WINDOW=15m
RATE_LIMIT_MAX_REQUESTS=100
```

### Frontend (.env)

```bash
VITE_API_BASE_URL=http://localhost:3000/api
VITE_APP_NAME="AI Degree Progress Tracker"
VITE_ENABLE_ANALYTICS=false
```

---

## Performance Considerations

1. **Database Queries**:
   - Use indexes on frequently queried fields
   - Implement pagination for large datasets
   - Use `select` to only fetch needed fields with Prisma

2. **Frontend**:
   - Lazy load routes and components
   - Implement virtual scrolling for long lists
   - Memoize expensive computations
   - Use React Query for caching

3. **API**:
   - Implement response caching where appropriate
   - Use compression middleware
   - Optimize payload sizes

---

## Deployment

### Production Checklist

- [ ] Environment variables are set
- [ ] Database migrations are run
- [ ] Build process completes successfully
- [ ] All tests pass
- [ ] Security headers are configured
- [ ] HTTPS is enabled
- [ ] CORS is properly configured
- [ ] Rate limiting is enabled
- [ ] Logging is configured
- [ ] Error tracking is set up (e.g., Sentry)
- [ ] Health check endpoint is implemented
- [ ] Database backups are configured
- [ ] API keys are rotated and secured

### Deployment Platforms (Recommendations)

- **Frontend**: Vercel, Netlify, or AWS S3 + CloudFront
- **Backend**: Railway, Render, AWS ECS, or DigitalOcean App Platform
- **Database**: Railway, Supabase, PlanetScale, or AWS RDS
- **Docker**: Any container orchestration platform (Kubernetes, ECS, etc.)

---

## Resources and Documentation

### External Documentation

- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Prisma Documentation](https://www.prisma.io/docs)
- [Vite Guide](https://vitejs.dev/guide/)
- [Anthropic Claude API](https://docs.anthropic.com/)
- [Express.js Documentation](https://expressjs.com/)

### Project-Specific Documentation

- `docs/architecture.md`: System architecture overview
- `docs/api.md`: API endpoint documentation
- `docs/database.md`: Database schema and relationships
- `docs/deployment.md`: Deployment procedures
- `apps/backend/README.md`: Backend setup and development
- `apps/frontend/README.md`: Frontend setup and development

---

## Troubleshooting

### Common Issues

1. **TypeScript Errors After Prisma Changes**
   ```bash
   npx prisma generate
   ```

2. **Database Connection Issues**
   - Verify DATABASE_URL in .env
   - Ensure PostgreSQL is running
   - Check firewall/network settings

3. **Frontend Build Failures**
   - Clear node_modules and reinstall: `rm -rf node_modules && npm install`
   - Check for TypeScript errors: `npm run type-check`

4. **CORS Errors**
   - Verify CORS_ORIGIN environment variable
   - Check backend CORS middleware configuration

---

## Contact and Support

For questions or issues:
- Create an issue in the GitHub repository
- Check existing documentation in `docs/`
- Review this CLAUDE.md file for guidelines

---

## Changelog

### 2026-01-22 - Initial Creation
- Created comprehensive CLAUDE.md for new repository
- Defined project structure and technology stack
- Established coding standards and conventions
- Documented AI assistant guidelines
- Set up development workflows

---

**Last Updated**: 2026-01-22
**Version**: 1.0.0
**Maintainer**: Repository contributors
