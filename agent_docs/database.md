# Database Architecture

## Overview

MongoDB with schema-per-tenant isolation. Each tenant gets a separate database.

## Connection Pattern

```typescript
// packages/database/src/connection.ts
const getConnection = (tenantId: string) => {
  return mongoose.connection.useDb(`school_${tenantId}`);
};
```

## Core Collections

### Tenant (Platform-level)

```typescript
{
  _id: ObjectId,
  name: string,
  slug: string,              // Unique subdomain identifier
  settings: {
    timezone: string,
    locale: string,
    currency: string,
    academicYearStart: number  // Month (1-12)
  },
  subscription: {
    plan: string,
    modules: string[],
    studentLimit: number,
    validUntil: Date
  },
  branding: {
    logo: string,
    primaryColor: string,
    secondaryColor: string
  },
  status: 'active' | 'suspended' | 'trial',
  createdAt: Date,
  updatedAt: Date
}
```

### User (Per-tenant)

```typescript
{
  _id: ObjectId,
  email: string,
  passwordHash: string,
  role: UserRole,
  profile: {
    firstName: string,
    lastName: string,
    phone: string,
    avatar: string
  },
  permissions: string[],      // Override permissions
  isActive: boolean,
  lastLogin: Date,
  createdAt: Date,
  updatedAt: Date
}
```

### Student (Per-tenant)

```typescript
{
  _id: ObjectId,
  admissionNo: string,
  user: ObjectId,             // Reference to User
  class: ObjectId,
  section: ObjectId,
  rollNo: number,
  dateOfBirth: Date,
  gender: string,
  bloodGroup: string,
  address: Address,
  guardians: Guardian[],
  medicalInfo: MedicalInfo,
  previousSchool: PreviousSchool,
  documents: Document[],
  status: 'active' | 'alumni' | 'transferred',
  admissionDate: Date,
  createdAt: Date,
  updatedAt: Date
}
```

## Indexes

Always create indexes for:

- Frequently queried fields
- Foreign key references
- Unique constraints
- Text search fields

```typescript
// Example: Student indexes
StudentSchema.index({ admissionNo: 1 }, { unique: true });
StudentSchema.index({ class: 1, section: 1 });
StudentSchema.index({ "guardians.phone": 1 });
StudentSchema.index({ firstName: "text", lastName: "text" });
```

## Query Patterns

### Always Include Tenant Context

```typescript
// WRONG - Never do this
const students = await Student.find({ class: classId });

// CORRECT - Always use tenant connection
const db = getConnection(tenantId);
const Student = db.model("Student", StudentSchema);
const students = await Student.find({ class: classId });
```

### Pagination

```typescript
const paginate = async (model, query, options) => {
  const { page = 1, limit = 20, sort = { createdAt: -1 } } = options;
  const skip = (page - 1) * limit;

  const [data, total] = await Promise.all([
    model.find(query).sort(sort).skip(skip).limit(limit),
    model.countDocuments(query),
  ]);

  return {
    data,
    pagination: {
      page,
      limit,
      total,
      pages: Math.ceil(total / limit),
    },
  };
};
```

## Redis Usage

- Session storage: `session:{sessionId}`
- Rate limiting: `ratelimit:{tenantId}:{endpoint}`
- Cache: `cache:{tenantId}:{key}`
- Pub/Sub: Real-time notifications

```typescript
// Cache pattern
const cacheKey = `cache:${tenantId}:students:${classId}`;
let students = await redis.get(cacheKey);
if (!students) {
  students = await fetchStudents(classId);
  await redis.setex(cacheKey, 300, JSON.stringify(students)); // 5 min TTL
}
```

## Migrations

Use `migrate-mongo` for schema migrations:

```bash
pnpm db:migrate:create <name>  # Create migration
pnpm db:migrate:up             # Run pending migrations
pnpm db:migrate:down           # Rollback last migration
pnpm db:migrate:status         # Check migration status
```
