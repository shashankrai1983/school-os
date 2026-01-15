# AI Agents Architecture

## Overview

Central AI service using Claude Agent SDK with specialized agents for different capabilities.

## Architecture

```
packages/ai-sdk/
├── agents/
│   ├── base.agent.ts         # Base agent class
│   ├── assistant.agent.ts    # Help & queries
│   ├── analytics.agent.ts    # Predictions & insights
│   ├── content.agent.ts      # Document generation
│   └── automation.agent.ts   # Workflow automation
├── tools/
│   ├── database.tools.ts     # Read/write database
│   ├── notification.tools.ts # Send alerts
│   ├── calendar.tools.ts     # Schedule operations
│   └── document.tools.ts     # Generate documents
├── orchestrator.ts           # Multi-agent coordination
└── index.ts
```

## Agent Types

### Assistant Agent

- Query answering (school info, policies, schedules)
- Action execution (mark attendance, send notices)
- Navigation help
- Context: user role, current page, recent activity

### Analytics Agent

- Performance prediction
- Dropout risk assessment
- Attendance pattern analysis
- Fee collection forecasting

### Content Agent

- Report card insights
- Lesson plan generation
- Notice drafting
- Newsletter content

### Automation Agent

- Timetable optimization
- Smart notification timing
- Approval routing
- Reminder scheduling

## Tool Definition Pattern

```typescript
// packages/ai-sdk/src/tools/database.tools.ts
import { Tool } from "@anthropic-ai/sdk";

export const getStudentTool: Tool = {
  name: "get_student",
  description: "Retrieve student information by ID or admission number",
  input_schema: {
    type: "object",
    properties: {
      studentId: {
        type: "string",
        description: "Student ID or admission number",
      },
      fields: {
        type: "array",
        items: { type: "string" },
        description: "Specific fields to retrieve",
      },
    },
    required: ["studentId"],
  },
};

export async function executeGetStudent(
  tenantId: string,
  params: { studentId: string; fields?: string[] },
) {
  // Implementation with tenant context
  const db = getConnection(tenantId);
  const student = await db.model("Student").findById(params.studentId);
  return student;
}
```

## Creating an Agent

```typescript
// packages/ai-sdk/src/agents/assistant.agent.ts
import Anthropic from "@anthropic-ai/sdk";
import { AgentContext, AgentResponse } from "../types";

export class AssistantAgent {
  private client: Anthropic;
  private tools: Tool[];

  constructor() {
    this.client = new Anthropic();
    this.tools = [
      getStudentTool,
      markAttendanceTool,
      sendNoticeTool,
      // ...
    ];
  }

  async chat(context: AgentContext, message: string): Promise<AgentResponse> {
    const systemPrompt = this.buildSystemPrompt(context);

    const response = await this.client.messages.create({
      model: "claude-sonnet-4-20250514",
      max_tokens: 4096,
      system: systemPrompt,
      tools: this.tools,
      messages: [...context.history, { role: "user", content: message }],
    });

    return this.processResponse(response, context);
  }

  private buildSystemPrompt(context: AgentContext): string {
    return `You are the School OS AI Assistant for ${context.tenantName}.

Current user: ${context.user.name} (${context.user.role})
Current page: ${context.currentPage}
Date/Time: ${new Date().toISOString()}

You can help with:
- Answering questions about the school
- Looking up student/class information
- Marking attendance
- Sending notices
- Generating reports

Always verify permissions before taking actions.
Be concise and helpful.`;
  }
}
```

## Tool Execution Flow

1. Agent receives user message
2. Agent decides which tool(s) to use
3. Tool execution checked against user permissions
4. Tool executed with tenant context
5. Result returned to agent
6. Agent formulates response

```typescript
// Tool execution with permission check
async function executeTool(
  toolName: string,
  params: any,
  context: AgentContext,
): Promise<ToolResult> {
  const tool = tools[toolName];

  // Check permission
  if (tool.requiredPermission) {
    if (!context.user.permissions.includes(tool.requiredPermission)) {
      return {
        success: false,
        error: `Permission denied: ${tool.requiredPermission}`,
      };
    }
  }

  // Execute with tenant context
  return await tool.execute(context.tenantId, params);
}
```

## Confirmation for Critical Actions

```typescript
// Actions requiring user confirmation
const CONFIRMATION_REQUIRED = [
  "send_notice",
  "mark_attendance",
  "update_grades",
  "process_payment",
  "delete_record",
];

// In agent response
if (CONFIRMATION_REQUIRED.includes(toolCall.name)) {
  return {
    type: "confirmation_required",
    action: toolCall.name,
    params: toolCall.params,
    message: `Confirm: ${describeAction(toolCall)}`,
  };
}
```

## Rate Limiting & Cost Control

```typescript
// Per-tenant AI usage limits
const AI_LIMITS = {
  requests_per_day: 1000,
  tokens_per_day: 100000,
  concurrent_requests: 5,
};

// Track usage in Redis
await redis.incr(`ai:usage:${tenantId}:requests:${today}`);
await redis.incrby(`ai:usage:${tenantId}:tokens:${today}`, tokensUsed);
```

## Error Handling

```typescript
try {
  const response = await agent.chat(context, message);
  return response;
} catch (error) {
  if (error.status === 429) {
    return { error: "AI service is busy. Please try again." };
  }
  if (error.status === 400) {
    return { error: "Unable to process request. Please rephrase." };
  }
  logger.error("AI agent error", { error, context });
  return { error: "An error occurred. Please try again." };
}
```
