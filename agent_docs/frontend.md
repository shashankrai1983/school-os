# Frontend Architecture

## Overview

Next.js 14 with App Router, TypeScript, Tailwind CSS, and shadcn/ui components.

## Directory Structure

```
apps/web/
├── app/
│   ├── (auth)/           # Auth pages (login, register)
│   │   ├── login/
│   │   └── register/
│   ├── (dashboard)/      # Protected dashboard routes
│   │   ├── layout.tsx    # Dashboard layout with sidebar
│   │   ├── page.tsx      # Dashboard home
│   │   ├── students/
│   │   ├── attendance/
│   │   ├── fees/
│   │   └── settings/
│   ├── api/              # API routes (NextAuth, etc.)
│   ├── layout.tsx        # Root layout
│   └── globals.css
├── components/
│   ├── ui/               # shadcn components (imported)
│   ├── forms/            # Form components
│   ├── tables/           # Data tables
│   └── shared/           # Shared components
├── hooks/
│   ├── useAuth.ts
│   ├── useApi.ts
│   └── usePermission.ts
├── lib/
│   ├── api-client.ts     # API client setup
│   ├── auth.ts           # NextAuth config
│   └── utils.ts
└── types/
```

## Page Structure

```typescript
// app/(dashboard)/students/page.tsx
import { Metadata } from 'next';
import { StudentList } from '@/components/students/student-list';

export const metadata: Metadata = {
  title: 'Students | School OS'
};

export default async function StudentsPage({
  searchParams
}: {
  searchParams: { page?: string; search?: string }
}) {
  return (
    <div className="space-y-6">
      <div className="flex justify-between items-center">
        <h1 className="text-2xl font-bold">Students</h1>
        <AddStudentButton />
      </div>
      <StudentList searchParams={searchParams} />
    </div>
  );
}
```

## Component Patterns

### Server Components (Default)

```typescript
// Fetch data on server
async function StudentList({ classId }: { classId: string }) {
  const students = await api.students.list({ classId });
  return <StudentTable data={students} />;
}
```

### Client Components

```typescript
'use client';

// Interactive components
function AttendanceMarker({ students }: Props) {
  const [attendance, setAttendance] = useState<Record<string, boolean>>({});

  const handleMark = async () => {
    await api.attendance.mark(attendance);
  };

  return (/* UI */);
}
```

## API Client Usage

```typescript
// lib/api-client.ts
import { createApiClient } from "@school-os/shared";

export const api = createApiClient({
  baseUrl: process.env.NEXT_PUBLIC_API_URL,
  getToken: () => getSession().then((s) => s?.accessToken),
});

// Usage in components
const students = await api.students.list({ classId });
const student = await api.students.create(data);
```

## Form Handling

```typescript
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { CreateStudentSchema } from '@school-os/shared';

function StudentForm() {
  const form = useForm({
    resolver: zodResolver(CreateStudentSchema),
    defaultValues: { firstName: '', lastName: '', email: '' }
  });

  const onSubmit = async (data) => {
    await api.students.create(data);
    router.push('/students');
  };

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)}>
        <FormField name="firstName" control={form.control} render={/* ... */} />
        {/* ... */}
      </form>
    </Form>
  );
}
```

## Permission-Based UI

```typescript
'use client';

import { usePermission } from '@/hooks/usePermission';

function StudentActions({ student }) {
  const { can } = usePermission();

  return (
    <div>
      {can('academic:student:read') && <ViewButton />}
      {can('academic:student:write') && <EditButton />}
      {can('academic:student:delete') && <DeleteButton />}
    </div>
  );
}
```

## Data Tables

```typescript
import { DataTable } from '@/components/ui/data-table';
import { columns } from './columns';

function StudentTable({ data }) {
  return (
    <DataTable
      columns={columns}
      data={data}
      searchKey="name"
      pagination
    />
  );
}
```

## Theming

```typescript
// Tenant-specific theming via CSS variables
// app/layout.tsx
<html style={{
  '--primary': tenant.branding.primaryColor,
  '--secondary': tenant.branding.secondaryColor
}}>
```

## Loading States

```typescript
// app/(dashboard)/students/loading.tsx
import { Skeleton } from '@/components/ui/skeleton';

export default function Loading() {
  return (
    <div className="space-y-4">
      <Skeleton className="h-10 w-[200px]" />
      <Skeleton className="h-[400px] w-full" />
    </div>
  );
}
```

## Error Handling

```typescript
// app/(dashboard)/students/error.tsx
'use client';

export default function Error({
  error,
  reset
}: {
  error: Error;
  reset: () => void;
}) {
  return (
    <div className="text-center py-10">
      <h2>Something went wrong</h2>
      <Button onClick={reset}>Try again</Button>
    </div>
  );
}
```
