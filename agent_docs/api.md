# API Architecture

## Overview

Fastify-based REST API with automatic OpenAPI documentation.

## Base URL

- Development: `http://localhost:4000/api/v1`
- Production: `https://api.schoolos.app/api/v1`

## Route Structure

```
/api/v1/
├── /auth              # Authentication endpoints
├── /tenants           # Tenant management (super-admin)
├── /users             # User management
├── /students          # Student CRUD
├── /classes           # Class/section management
├── /attendance        # Attendance marking
├── /exams             # Examination management
├── /fees              # Fee management
├── /communication     # Notices, messages
├── /transport         # Transport management
├── /library           # Library management
├── /ai                # AI assistant endpoints
└── /webhooks          # External webhooks (Razorpay, etc.)
```

## Request/Response Format

### Success Response

```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "pagination": { "page": 1, "limit": 20, "total": 100 }
  }
}
```

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [{ "field": "email", "message": "Invalid email format" }]
  }
}
```

## Error Codes

| Code               | HTTP Status | Description                |
| ------------------ | ----------- | -------------------------- |
| `VALIDATION_ERROR` | 400         | Invalid request data       |
| `UNAUTHORIZED`     | 401         | Missing/invalid auth token |
| `FORBIDDEN`        | 403         | Insufficient permissions   |
| `NOT_FOUND`        | 404         | Resource not found         |
| `CONFLICT`         | 409         | Resource already exists    |
| `RATE_LIMITED`     | 429         | Too many requests          |
| `INTERNAL_ERROR`   | 500         | Server error               |

## Authentication

All routes except `/auth/*` require Bearer token:

```
Authorization: Bearer <jwt_token>
```

Tenant is extracted from:

1. JWT token (contains tenantId)
2. Subdomain header: `X-Tenant-Slug`

## Creating New Routes

```typescript
// apps/api/src/routes/students/index.ts
import { FastifyPluginAsync } from "fastify";
import { z } from "zod";

const studentRoutes: FastifyPluginAsync = async (fastify) => {
  // GET /students
  fastify.get("/", {
    schema: {
      querystring: z.object({
        classId: z.string().optional(),
        page: z.number().default(1),
        limit: z.number().default(20),
      }),
      response: {
        200: StudentListResponse,
      },
    },
    preHandler: [
      fastify.authenticate,
      fastify.authorize(["academic:student:read"]),
    ],
    handler: async (request, reply) => {
      const { tenantId } = request.user;
      const students = await studentService.list(tenantId, request.query);
      return reply.success(students);
    },
  });

  // POST /students
  fastify.post("/", {
    schema: {
      body: CreateStudentSchema,
      response: {
        201: StudentResponse,
      },
    },
    preHandler: [
      fastify.authenticate,
      fastify.authorize(["academic:student:write"]),
    ],
    handler: async (request, reply) => {
      const student = await studentService.create(
        request.user.tenantId,
        request.body,
      );
      return reply.status(201).success(student);
    },
  });
};
```

## Validation with Zod

```typescript
// packages/shared/src/schemas/student.ts
import { z } from "zod";

export const CreateStudentSchema = z.object({
  firstName: z.string().min(2).max(50),
  lastName: z.string().min(2).max(50),
  email: z.string().email(),
  dateOfBirth: z.string().datetime(),
  classId: z.string().regex(/^[a-f\d]{24}$/i),
  guardians: z.array(GuardianSchema).min(1),
});
```

## Rate Limiting

Per-tenant rate limits:

- Default: 100 requests/minute
- Auth endpoints: 10 requests/minute
- AI endpoints: 20 requests/minute

## API Documentation

OpenAPI docs auto-generated at `/api/docs`

Add descriptions to schemas:

```typescript
const schema = {
  description: "Create a new student record",
  tags: ["Students"],
  body: CreateStudentSchema,
  response: {
    201: { description: "Student created successfully" },
  },
};
```
