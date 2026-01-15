# Testing Strategy

## Overview

Comprehensive testing with Vitest (unit/integration) and Playwright (E2E).

## Test Structure

```
apps/
├── web/
│   └── __tests__/
│       ├── components/    # Component tests
│       └── e2e/           # Playwright E2E tests
├── api/
│   └── __tests__/
│       ├── routes/        # API route tests
│       └── services/      # Service unit tests
packages/
└── {package}/
    └── __tests__/         # Package unit tests
```

## Commands

```bash
pnpm test              # Run all tests
pnpm test:unit         # Unit tests only
pnpm test:integration  # Integration tests
pnpm test:e2e          # E2E tests (Playwright)
pnpm test:coverage     # Generate coverage report
pnpm test:watch        # Watch mode
```

## Unit Tests (Vitest)

```typescript
// packages/database/__tests__/student.service.test.ts
import { describe, it, expect, beforeEach, vi } from "vitest";
import { StudentService } from "../src/services/student.service";

describe("StudentService", () => {
  let service: StudentService;

  beforeEach(() => {
    service = new StudentService();
  });

  describe("create", () => {
    it("should create a student with valid data", async () => {
      const data = {
        firstName: "John",
        lastName: "Doe",
        email: "john@test.com",
      };

      const student = await service.create("tenant-1", data);

      expect(student).toMatchObject(data);
      expect(student._id).toBeDefined();
    });

    it("should throw on duplicate email", async () => {
      // First create
      await service.create("tenant-1", { email: "test@test.com" });

      // Duplicate should throw
      await expect(
        service.create("tenant-1", { email: "test@test.com" }),
      ).rejects.toThrow("Email already exists");
    });
  });
});
```

## API Route Tests

```typescript
// apps/api/__tests__/routes/students.test.ts
import { describe, it, expect, beforeAll, afterAll } from "vitest";
import { createTestServer, createTestUser } from "../helpers";

describe("GET /api/v1/students", () => {
  let server: FastifyInstance;
  let authToken: string;

  beforeAll(async () => {
    server = await createTestServer();
    authToken = await createTestUser({ role: "teacher" });
  });

  afterAll(async () => {
    await server.close();
  });

  it("should return students list", async () => {
    const response = await server.inject({
      method: "GET",
      url: "/api/v1/students",
      headers: { Authorization: `Bearer ${authToken}` },
    });

    expect(response.statusCode).toBe(200);
    expect(response.json().success).toBe(true);
    expect(response.json().data).toBeInstanceOf(Array);
  });

  it("should require authentication", async () => {
    const response = await server.inject({
      method: "GET",
      url: "/api/v1/students",
    });

    expect(response.statusCode).toBe(401);
  });
});
```

## Component Tests

```typescript
// apps/web/__tests__/components/student-form.test.tsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import { StudentForm } from '@/components/students/student-form';

describe('StudentForm', () => {
  it('should submit valid form data', async () => {
    const onSubmit = vi.fn();
    render(<StudentForm onSubmit={onSubmit} />);

    fireEvent.change(screen.getByLabelText(/first name/i), {
      target: { value: 'John' }
    });
    fireEvent.change(screen.getByLabelText(/last name/i), {
      target: { value: 'Doe' }
    });
    fireEvent.click(screen.getByRole('button', { name: /submit/i }));

    await waitFor(() => {
      expect(onSubmit).toHaveBeenCalledWith({
        firstName: 'John',
        lastName: 'Doe'
      });
    });
  });

  it('should show validation errors', async () => {
    render(<StudentForm onSubmit={vi.fn()} />);

    fireEvent.click(screen.getByRole('button', { name: /submit/i }));

    await waitFor(() => {
      expect(screen.getByText(/first name is required/i)).toBeInTheDocument();
    });
  });
});
```

## E2E Tests (Playwright)

```typescript
// apps/web/__tests__/e2e/attendance.spec.ts
import { test, expect } from "@playwright/test";

test.describe("Attendance Marking", () => {
  test.beforeEach(async ({ page }) => {
    await page.goto("/login");
    await page.fill('[name="email"]', "teacher@test.com");
    await page.fill('[name="password"]', "password123");
    await page.click('button[type="submit"]');
    await page.waitForURL("/dashboard");
  });

  test("should mark attendance for class", async ({ page }) => {
    await page.goto("/attendance");
    await page.selectOption('[data-testid="class-select"]', "class-1");

    // Mark present for first student
    await page.click('[data-testid="student-1-present"]');

    // Submit
    await page.click('[data-testid="submit-attendance"]');

    await expect(page.getByText("Attendance saved")).toBeVisible();
  });
});
```

## Test Database

```typescript
// Use in-memory MongoDB for tests
import { MongoMemoryServer } from "mongodb-memory-server";

let mongod: MongoMemoryServer;

beforeAll(async () => {
  mongod = await MongoMemoryServer.create();
  await mongoose.connect(mongod.getUri());
});

afterAll(async () => {
  await mongoose.disconnect();
  await mongod.stop();
});

beforeEach(async () => {
  // Clear all collections
  const collections = mongoose.connection.collections;
  for (const key in collections) {
    await collections[key].deleteMany({});
  }
});
```

## Mocking

```typescript
// Mock external services
vi.mock("@/lib/razorpay", () => ({
  createPaymentLink: vi.fn().mockResolvedValue({
    id: "pay_123",
    short_url: "https://rzp.io/test",
  }),
}));

// Mock AI service
vi.mock("@school-os/ai-sdk", () => ({
  AssistantAgent: vi.fn().mockImplementation(() => ({
    chat: vi.fn().mockResolvedValue({ response: "Test response" }),
  })),
}));
```

## Coverage Requirements

- Minimum 80% coverage for new code
- Critical paths (auth, payments) require 95%
- Run `pnpm test:coverage` before PR
