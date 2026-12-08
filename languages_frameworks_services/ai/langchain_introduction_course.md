# LangChain Introduction Course

## Concepts

### LangChain

LangChain is a framework for developing applications powered by language models. It provides tools and abstractions to build complex workflows, manage prompts, and integrate with various data sources and APIs. LangChain enables developers to create AI agents, chatbots, and other intelligent systems that leverage the capabilities of large language models effectively. It abstracts away much of the complexity involved in working with language models, allowing developers to focus on building high-level application logic. It can use decorators and other mechanisms to enhance functionality and streamline development.

### Agents

In LangChain, agents are components that can take actions based on the input they receive and the context they maintain. Agents can interact with various tools, APIs, and data sources to perform tasks, make decisions, and generate responses. They leverage the capabilities of language models to understand instructions, reason about the context, and execute complex workflows. Comparing to a N8N workflow, agents in LangChain can be seen as the nodes that perform specific actions based on the input they receive and the context they maintain.

```typescript
import { createAgent } from "langchain";

var agent = createAgent({ model: "anthropic:claude-sonnet-5", tools });
```

### Models

In LangChain, models refer to the language models that are used to generate text, understand instructions, and perform various natural language processing tasks. These models can be accessed through APIs or SDKs and are the core component that powers the reasoning and decision-making capabilities of agents and chains. LangChain provides abstractions to interact with these models efficiently, manage prompts, and handle responses, allowing developers to focus on building high-level application logic rather than dealing with low-level API details. The most common models used are large language models (LLMs) like OpenAI's GPT series, but LangChain is designed to be flexible and can work with a variety of model providers.

```typescript
import { ChatOpenAI } from "@langchain/openai";

const model = new ChatOpenAI({
  model: "gpt-6.1-sol",
  apiKey: "your-api-key"
});
```

### Messages

In LangChain, messages represent the communication between the user and the language model, or between different components within the system. Messages typically contain the content of the interaction, metadata, and context necessary for the language model to generate appropriate responses. They are used to maintain the flow of conversation, track the state of interactions, and provide the necessary information for agents and chains to make informed decisions. Messages can be structured in various formats, such as plain text, JSON, or custom schemas, depending on the application's requirements. A message is based basicaly on a role, content, and optionally additional metadata that provides context for the interaction.

```typescript
import { initChatModel, HumanMessage, SystemMessage } from "langchain";

const model = await initChatModel("gpt-5-nano");

const systemMsg = new SystemMessage("You are a helpful assistant.");
const humanMsg = new HumanMessage("Hello, how are you?");

const messages = [systemMsg, humanMsg];
const response = await model.invoke(messages);  // Returns AIMessage
```

### Tools

In LangChain, tools are external functions or APIs that an agent can use to perform specific tasks. Tools allow agents to extend their capabilities beyond the language model's inherent knowledge, enabling them to interact with external systems, fetch real-time data, or execute complex operations. Each tool typically has a name, a description, and an implementation that defines how it should be invoked.

```typescript
import * as z from "zod"
import { tool } from "langchain"

const searchDatabase = tool(
  ({ query, limit }) => `Found ${limit} results for '${query}'`,
  {
    name: "search_database",
    description: "Search the customer database for records matching the query.",
    schema: z.object({
      query: z.string().describe("Search terms to look for"),
      limit: z.number().describe("Maximum number of results to return"),
    }),
  }
);
```

### Short-term Memory

Short-term memory in LangChain refers to the temporary storage of information during the execution of a single chain or agent run. It allows the model to retain context and intermediate results within the scope of a single interaction, but this information is not persisted across multiple executions. Short-term memory is useful for maintaining conversational context or tracking state within a single session.

```typescript
import { createAgent, tool } from "langchain";
import { MemorySaver } from "@langchain/langgraph";
import * as z from "zod";

const getUserInfo = tool(() => "No user profile on file.", {
  name: "get_user_info",
  description: "Look up information about the current user.",
  schema: z.object({}),
});

const checkpointer = new MemorySaver();

const agent = createAgent({
  model: "google:gemini-4-hydrogen",
  tools: [getUserInfo],
  checkpointer,
});

const threadConfig = { configurable: { thread_id: "1" } };
let result = await agent.invoke(
  { messages: [{ role: "user", content: "Hi! My name is Bob." }] },
  threadConfig,
);
let response = result.messages.at(-1)?.content;
console.log(response); // "Hi Bob! Nice to see you here. How are you doing?"

result = await agent.invoke(
  { messages: [{ role: "user", content: "What's my name?" }] },
  threadConfig,
);
response = result.messages.at(-1)?.content;
console.log(response); // "You are Bob!"
```

### Streaming

Streaming allows the agent to provide partial responses as they are generated, rather than waiting for the entire response to be ready. This can improve the user experience by reducing perceived latency and enabling real-time interactions. In LangChain, streaming can be achieved by using models and tools that support streaming, and by handling the incoming data incrementally.

Here's an example of how to enable streaming with a LangChain agent:

```ts
import { createAgent, tool } from "langchain";
import { uuid7 } from "langsmith";
import { MemorySaver } from "@langchain/langgraph";
import z from "zod";

const getWeather = tool(
  async ({ city }) => {
    return `The weather in ${city} is always sunny!`;
  },
  {
    name: "get_weather",
    description: "Get weather for a given city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "google:gemini-4-hydrogen",
  tools: [getWeather],
  checkpointer: new MemorySaver(),
});

const config = { configurable: { thread_id: uuid7() } };

const stream = await agent.streamEvents(
  { messages: [{ role: "user", content: "what is the weather in sf" }] },
  { ...config, version: "v3" },
);
await Promise.all([
  (async () => {
    for await (const message of stream.messages) {
      for await (const token of message.text) {
        process.stdout.write(token);
      }
    }
  })(),
  (async () => {
    for await (const call of stream.toolCalls) {
      console.log(`\nTool call: ${call.name}(${JSON.stringify(call.input)})`);
      console.log(`Tool result: ${await call.output}`);
    }
  })(),
]);

const finalState = await stream.output;
// Tool call: get_weather({"city":"San Francisco"})
// Tool result: [object ToolMessage]
// According to the data I have, the weather in San Francisco is always sunny! Would you like current conditions or a short forecast for today or the next few days?
```

### Stream events

Stream events allow you to handle messages and tool calls as they occur in real-time. This is particularly useful for providing immediate feedback to users or for processing data incrementally. In the example above, `stream.messages` and `stream.toolCalls` are iterated asynchronously to handle each message and tool call as they are received.

Its possible to stream events for:
- Messages: The content exchanged between the user and the agent.
- Tool calls: The interactions with external tools invoked by the agent.
- Output: The final output generated by the agent after processing messages and tool calls.
- Errors: Any errors encountered during the processing of messages or tool calls.

Example:

```typescript
import { createAgent, tool } from "langchain";
import { MemorySaver } from "@langchain/langgraph";
import z from "zod";

const getWeather = tool(
  async ({ city }) => {
    return `The weather in ${city} is always sunny!`;
  },
  {
    name: "get_weather",
    description: "Get weather for a given city.",
    schema: z.object({
      city: z.string(),
    }),
  },
);

const agent = createAgent({
  model: "google:gemini-4-hydrogen",
  tools: [getWeather],
  checkpointer: new MemorySaver(),
});

const stream = await agent.streamEvents(input, { version: "v3" });

await Promise.all([
  (async () => {
    for await (const message of stream.messages) {
      for await (const chunk of message.toolCalls) {
        console.log("tool call chunk", chunk);
      }
    }
  })(),
  (async () => {
    for await (const call of stream.toolCalls) {
      console.log(call.name, call.input);
      console.log(await call.output, await call.error);
    }
  })(),
]);
```

### Structured output

Structured output allows agents to return responses in a predefined format, making it easier to parse and utilize the information programmatically. This is particularly useful when integrating with other systems or when consistent data structure is required.

Example:

```ts
import { tool } from "@langchain/langgraph";
import z from "zod";

type WeatherResponse = {
  city: string;
  temperature: number;
};

const weatherSchema = z.object({
  city: z.string(),
  temperature: z.number(),
});

const getWeather = tool(
  async ({ city }) => {
    const wheater = await api.getWeather(city);
    return { city, temperature: wheater.temperature };
  },
  {
    name: "get_weather",
    description: "Get weather for a given city.",
    schema: weatherSchema,
  },
);

type ResponseFormat = (
    | ZodSchema<StructuredResponseT> // a Zod schema
    | StandardSchema<StructuredResponseT> // any Standard Schema library
    | Record<string, unknown> // a JSON Schema
)

const agent = createAgent({
  model: "google:gemini-4-hydrogen",
  tools: [getWeather],
  responseFormat: ResponseFormat(weatherSchema)
});

```

### Middlewares

Middlewares in LangChain allow you to intercept and modify requests and responses as they pass through the system. They can be used for tasks such as logging, authentication, input validation, and response transformation. By using middlewares, you can add cross-cutting concerns to your agents without modifying the core logic of your tools or chains.

#### Prebuilt middlewares (most used):

| Middleware | Description |
|------------|-------------|
| Tool retry | Automatically retry failed tool calls with exponential backoff. |
| Model retry | Automatically retry failed model calls with exponential backoff. |
| Model fallback | Automatically fallback to alternative models when primary fails. |
| Model refusal | Throw an error when the model refuses, instead of treating the refusal as a final answer. |
| Summarization | Automatically summarize conversation history when approaching token limits. |
| Human-in-the-loop | Pause execution for human approval of tool calls. |
| Model call limit | Limit the number of model calls to prevent excessive costs. |
| Tool call limit | Control tool execution by limiting call counts. |
| PII detection | Detect and handle Personally Identifiable Information (PII). |
| To-do list | Equip agents with task planning and tracking capabilities. |
| LLM tool selector | Use an LLM to select relevant tools before calling main model. |
| Provider tool search | Defer tools behind providers’ server-side tool search, surfacing them on demand. |
| Filesystem | Provide agents with a filesystem for storing context and long-term memories. |
| Subagent middleware | Add the ability to spawn subagents. |
| Context editing | Manage conversation context by trimming or clearing tool uses. |
| LLM tool emulator | Emulate tool execution using an LLM for testing purposes. |

Example of HITL (Human-in-the-Loop) middleware usage in LangChain:

```ts
import { createAgent, humanInTheLoopMiddleware } from "langchain";

function readEmailTool(emailId: string): string {
  /** Mock function to read an email by its ID. */
  return `Email content for ID: ${emailId}`;
}

function sendEmailTool(recipient: string, subject: string, body: string): string {
  /** Mock function to send an email. */
  return `Email sent to ${recipient} with subject '${subject}'`;
}

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [readEmailTool, sendEmailTool],
  middleware: [
    humanInTheLoopMiddleware({
      interruptOn: {
        sendEmailTool: {
          allowedDecisions: ["approve", "edit", "reject"],
        },
        readEmailTool: false,
      }
    })
  ]
});
```

#### Custom middlewares

Custom middlewares allow developers to extend the functionality of LangChain agents by intercepting and modifying requests and responses. They can be used to implement custom logging, validation, transformation, or any other behavior that needs to occur before or after tool or model calls. They are implemented by implementing hooks that run at specific point of the agent execution flow.

Main hooks for custom middlewares include:
- `beforeToolCall`: Runs before a tool is called.
- `afterToolCall`: Runs after a tool has been called.
- `beforeModelCall`: Runs before the model is called.
- `afterModelCall`: Runs after the model has been called.
- `onError`: Runs when an error occurs during tool or model execution.

Usage example: 

```ts
import { createMiddleware, AIMessage } from "langchain";

const createMessageLimitMiddleware = (maxMessages: number = 50) => {
  return createMiddleware({
    name: "MessageLimitMiddleware",
    beforeModel: {
      canJumpTo: ["end"],
      hook: (state) => {
        if (state.messages.length === maxMessages) {
          return {
            messages: [new AIMessage("Conversation limit reached.")],
            jumpTo: "end",
          };
        }
        return;
      }
    },
    afterModel: (state) => {
      const lastMessage = state.messages[state.messages.length - 1];
      console.log(`Model returned: ${lastMessage.content}`);
      return;
    },
  });
};
```

### Guardrails

Guardrails in LangChain are mechanisms to enforce constraints and rules on the behavior of language models. They help ensure that the model's outputs adhere to specific guidelines, improving safety, reliability, and consistency in applications. Guardrails can be used to restrict certain types of content, enforce formatting rules, or validate responses against predefined criteria.

Built-in guardrails. Built-in guardrails are used through middlewares in LangChain:
- HumanInTheLoop: Ensures that certain decisions or outputs are reviewed and approved by a human before being finalized. This guardrail is useful for high-stakes scenarios where human oversight is necessary to maintain safety and accuracy.
- PII Detection: Identifies and handles personally identifiable information (PII) in user inputs or model outputs. This guardrail helps protect sensitive data by applying strategies such as redaction, masking, hashing, or blocking. Built-in strategies for handling PII include:

| Strategy |	Description	| Example |
|---------|---------------|---------|
| redact	| Replace with [REDACTED_{PII_TYPE}]	| [REDACTED_EMAIL] |
| mask	| Partially obscure (e.g., last 4 digits)	| ****-****-****-1234 |
| hash	| Replace with deterministic hash	| a8f5f167... |
| block	| Raise exception when detected	| Error thrown |

#### PII Detection guardrail usage example:

```ts
import { createAgent, piiMiddleware } from "langchain";

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [customerServiceTool, emailTool],
  middleware: [
    // Redact emails in user input before sending to model
    piiMiddleware("email", {
      strategy: "redact",
      applyToInput: true,
    }),
    // Mask credit cards in user input
    piiMiddleware("credit_card", {
      strategy: "mask",
      applyToInput: true,
    }),
    // Block API keys - raise error if detected
    piiMiddleware("api_key", {
      detector: /sk-[a-zA-Z0-9]{32}/,
      strategy: "block",
      applyToInput: true,
    }),
  ],
});

// When user provides PII, it will be handled according to the strategy
const result = await agent.invoke({
  messages: [{
    role: "user",
    content: "My email is john.doe@example.com and card is 5105-1051-0510-5100"
  }]
});
```

#### Human in the Loop guardrail usage example:

```ts
import { createAgent, humanInTheLoopMiddleware } from "langchain";
import { MemorySaver, Command } from "@langchain/langgraph";

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [searchTool, sendEmailTool, deleteDatabaseTool],
  middleware: [
    humanInTheLoopMiddleware({
      interruptOn: {
        // Require approval for sensitive operations
        send_email: { allowAccept: true, allowEdit: true, allowRespond: true },
        delete_database: { allowAccept: true, allowEdit: true, allowRespond: true },
        // Auto-approve safe operations
        search: false,
      }
    }),
  ],
  checkpointer: new MemorySaver(),
});

// Human-in-the-loop requires a thread ID for persistence
const config = { configurable: { thread_id: "some_id" } };

// Agent will pause and wait for approval before executing sensitive tools
let result = await agent.invoke(
  { messages: [{ role: "user", content: "Send an email to the team" }] },
  config
);

result = await agent.invoke(
  new Command({ resume: { decisions: [{ type: "approve" }] } }),
  config  // Same thread ID to resume the paused conversation
);
```

#### Custom guardrail usage example:

```ts
import { createMiddleware, AIMessage } from "langchain";

const contentFilterMiddleware = (bannedKeywords: string[]) => {
  const keywords = bannedKeywords.map(kw => kw.toLowerCase());

  return createMiddleware({
    name: "ContentFilterMiddleware",
    beforeAgent: {
      hook: (state) => {
        // Get the first user message
        if (!state.messages || state.messages.length === 0) {
          return;
        }

        const firstMessage = state.messages[0];
        if (firstMessage._getType() !== "human") {
          return;
        }

        const content = firstMessage.content.toString().toLowerCase();

        // Check for banned keywords
        for (const keyword of keywords) {
          if (content.includes(keyword)) {
            // Block execution before any processing
            return {
              messages: [
                new AIMessage(
                  "I cannot process requests containing inappropriate content. Please rephrase your request."
                )
              ],
              jumpTo: "end",
            };
          }
        }

        return;
      },
      canJumpTo: ['end']
    }
  });
};

// Use the custom guardrail
import { createAgent } from "langchain";

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [searchTool, calculatorTool],
  middleware: [
    contentFilterMiddleware(["hack", "exploit", "malware"]),
  ],
});

// This request will be blocked before any processing
const result = await agent.invoke({
  messages: [{ role: "user", content: "How do I hack into a database?" }]
});
```

## Runtime

LangChain’s createAgent runs on LangGraph’s runtime under the hood. LangGraph exposes a Runtime object with the following information:

- Context: static information like user id, db connections, or other dependencies for an agent invocation
- Store: a BaseStore instance used for long-term memory
- Stream writer: an object used for streaming information via the "custom" stream mode
- Execution info: identity and retry information for the current execution (thread ID, run ID, attempt number)
- Server info: server-specific metadata when running on LangSmith Agent Server (assistant ID, graph ID, authenticated user).

When creating an agent with createAgent, you can specify a contextSchema to define the structure of the context stored in the agent Runtime. Example: 

```ts
import * as z from "zod";
import { createAgent } from "langchain";

const contextSchema = z.object({
  userName: z.string(),
});

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [
    /* ... */
  ],
  contextSchema,
});

const result = await agent.invoke(
  { messages: [{ role: "user", content: "What's my name?" }] },
  { context: { userName: "John Smith" } }
);
```

You can access runtime data inside a middleware or a tool by using the context provided during the agent invocation. This allows you to utilize information such as user-specific details or database connections dynamically while processing requests.

Inside a tool example:
```typescript
import * as z from "zod";
import { tool } from "langchain";
import { type ToolRuntime } from "@langchain/core/tools";

const contextSchema = z.object({
  userName: z.string(),
});

const fetchUserEmailPreferences = tool(
  async (_, runtime: ToolRuntime<any, typeof contextSchema>) => {
    const userName = runtime.context?.userName;
    if (!userName) {
      throw new Error("userName is required");
    }

    let preferences = "The user prefers you to write a brief and polite email.";
    if (runtime.store) {
      const memory = await runtime.store?.get(["users"], userName);
      if (memory) {
        preferences = memory.value.preferences;
      }
    }
    return preferences;
  },
  {
    name: "fetch_user_email_preferences",
    description: "Fetch the user's email preferences.",
    schema: z.object({}),
  }
);
```

Inside a middleware example:

```typescript
import * as z from "zod";
import { createAgent, createMiddleware, SystemMessage } from "langchain";

const contextSchema = z.object({
  userName: z.string(),
});

// Dynamic prompt middleware
const dynamicPromptMiddleware = createMiddleware({
  name: "DynamicPrompt",
  contextSchema,
  beforeModel: (state, runtime) => {
    const userName = runtime.context?.userName;
    if (!userName) {
      throw new Error("userName is required");
    }

    const systemMsg = `You are a helpful assistant. Address the user as ${userName}.`;
    return {
      messages: [new SystemMessage(systemMsg), ...state.messages],
    };
  },
});

// Logging middleware
const loggingMiddleware = createMiddleware({
  name: "Logging",
  contextSchema,
  beforeModel: (state, runtime) => {
    console.log(`Processing request for user: ${runtime.context?.userName}`);
    return;
  },
  afterModel: (state, runtime) => {
    console.log(`Completed request for user: ${runtime.context?.userName}`);
    return;
  },
});

const agent = createAgent({
  model: "gpt-6.1-sol",
  tools: [
    /* ... */
  ],
  middleware: [dynamicPromptMiddleware, loggingMiddleware],
  contextSchema,
});

const result = await agent.invoke(
  { messages: [{ role: "user", content: "What's my name?" }] },
  { context: { userName: "John Smith" } }
);
```


## Concepts differences

### Difference between using a SDK and LangChain

When using a standard SDK to interact with language models, developers typically handle API calls, prompt management, and response parsing manually. This approach demands more effort and can lead to repetitive boilerplate code. LangChain, on the other hand, abstracts much of this complexity by providing high-level constructs for building applications with language models. It offers built-in support for prompt templates, chains, agents, and integrations with various data sources, reducing the amount of boilerplate code and allowing developers to focus on the core logic of their applications.

### Differences between state and MemorySaver

In summary, `state` is temporary and tied to a single execution, while `MemorySaver` provides a way to retain information across multiple executions, supporting long-term memory in LangChain applications. Comparing to a React application it would be similar to the difference between component state, which is ephemeral and tied to the lifecycle of a component, and a persistent storage solution like localStorage or a global state management system that retains data across component mounts and unmounts.

## Using MCP Adapters on LangChain

To use MCP Adapters in LangChain, you need to install the `@langchain/mcp-adapters` package and configure it to connect to your MCP server. This allows your LangChain agents to leverage tools provided by the MCP ecosystem.

Example usage:
```ts
import { MCPAdapter } from "@langchain/mcp-adapters";
import { createAgent } from "langchain";

async function main(server: string) {
  const adapter = new MCPAdapter({
    servers: { weather: { url: server } },
    headers: { "Authorization": `Bearer ${process.env.MCP_API_KEY}` }
  });

  try {
    // Discover the server's tools, then hand them to the agent like any other
    // LangChain tools. Keep the adapter open while the agent calls its tools.
    const tools = await adapter.listTools();
    const agent = createAgent({ model: "claude-sonnet-5", tools });

    await agent.invoke({
      messages: [{ role: "user", content: "What is the forecast for Oslo?" }],
    });
  } finally {
    await adapter.close();
  }
}
```

## Creating Multi-Agent Systems

When a single agent has too many tools or tasks require specialized knowledge, it can be beneficial to create a multi-agent system. In such systems, a central orchestrator agent (Main Agent) coordinates and communicates with subagents, ensuring proper task delegation and aggregation of results.

A typical multi-agent system involves:
- Main Agent: Orchestrates the overall workflow, decides which subagent to call, and aggregates results.
- Subagents: Specialized agents that handle specific tasks or domains, providing focused expertise.

Example structure:
```
User request
└── Main Agent
    ├── Subagent A   ⇄  (task sent, result returned)
    ├── Subagent B   ⇄  (task sent, result returned)
    ├── Subagent C   ⇄  (task sent, result returned)
    └── Response     →  (final output to the user)
```
Example of usage:
```
User: "Buy coffee"
└── Main Agent  [Call 1]
    ├── coffee_subagent()
    │   └── Coffee Subagent  [Call 2]
    │       ├── buy_coffee()
    │       │   └── buy_coffee tool
    │       │       └── returns: Done
    │       └── [Call 3]
    │           └── returns: "Bought coffee"
    └── [Call 4]
        └── returns to User: "I bought coffee for you"
```

### Main agent

The main agent is responsible for coordinating the overall workflow, delegating tasks to subagents, and aggregating their results. It acts as the central orchestrator in a multi-agent system, ensuring that each subagent performs its designated task and that the final response is coherent and complete.

### Subagents

Subagents are specialized agents that handle specific tasks delegated by the main agent. Each subagent is responsible for executing its assigned task and returning the results to the main agent. Subagents are invoked via tools. Use the subagents pattern when you have multiple distinct domains (e.g., calendar, email, CRM, database) to ensure modularity and separation of concerns.

Subagent execution can be synchronous (blocking) or asynchronous (background). Your choice depends on whether the main agent needs the result to continue. By default, subagent calls are synchronous: the main agent waits for each subagent to complete before continuing. Basic subagents implementation example:

```ts
import { createAgent, tool } from "langchain";
import { z } from "zod";

const weatherAgent = createAgent({ model: "google:gemini-4-hydrogen", tools: [getWeatherTool] });
const exchangeAgent = createAgent({ model: "google:gemini-4-hydrogen", tools: [getDollarExchangeTool] });

const getWeatherTool = tool(
  async ({ location }) => {
    const result = await weatherAgent.invoke({
      messages: [{ role: "user", content: location }]
    });
    return result.messages.at(-1)?.content;
  },
  {
    name: "get_weather",
    description: "Get the weather for a specific location",
    schema: z.object({ location: z.string() })
  }
);

const getDollarExchangeTool = tool(
  async ({ currency }) => {
    const result = await exchangeAgent.invoke({
      messages: [{ role: "user", content: currency }]
    });
    return result.messages.at(-1)?.content;
  },
  {
    name: "get_dollar_exchange",
    description: "Get the exchange rate for a specific currency against the dollar",
    schema: z.object({ currency: z.string() })
  }
);

const mainAgent = createAgent({ model: "google:gemini-4-hydrogen", tools: [callResearchAgent] });

let result = await mainAgent.invoke(
  {
    messages: [
      { role: "user", content: "What's the weather in San Francisco?" },
    ],
  },
  config,
);

// A follow-up turn on the same conversation: reuse the same thread_id to keep history
result = await mainAgent.invoke(
  { messages: [{ role: "user", content: "What is the weather in San Francisco tomorrow?" }] },
  config,
);
```

### Handling subagents handoffs

Use handoffs when responsibility for an ongoing conversation needs to move to a different agent or conversational state/stage. Each stage can have its own system prompt, available tools and transition conditions. LangChain recommends implementing this through a single agent with middleware that dynamically changes its configuration based on the current state. Handoff tools navigate between agent nodes using Command.PARENT to specify which node to execute next.


```ts
import {
  createAgent,
  createMiddleware,
  tool,
  ToolMessage,
  type ToolRuntime,
} from "langchain";

import {
  Command,
  MemorySaver,
  StateSchema,
} from "@langchain/langgraph";

import { z } from "zod";

const model = "google:gemini-4-hydrogen";

// ==================================================
// 1. SUPPORT STATE
// ==================================================

const SupportState = new StateSchema({
  currentStep: z
    .enum(["identification", "diagnosis", "resolution"])
    .default("identification"),

  customerId: z.string().optional(),
  problem: z.string().optional(),
  resolved: z.boolean().default(false),
});

// ==================================================
// 2. SUPPORT TOOLS
// ==================================================

const identifyCustomer = tool(
  async (
    { customerId },
    runtime: ToolRuntime<typeof SupportState.State>
  ) => {
    return new Command({
      update: {
        customerId,
        currentStep: "diagnosis",
        messages: [
          new ToolMessage({
            content: "Customer ID recorded.",
            tool_call_id: runtime.toolCallId,
          }),
        ],
      },
    });
  },
  {
    name: "identify_customer",
    description: "Record the customer's ID and proceed to diagnosis.",
    schema: z.object({
      customerId: z.string(),
    }),
  }
);

const diagnoseProblem = tool(
  async (
    { problem },
    runtime: ToolRuntime<typeof SupportState.State>
  ) => {
    return new Command({
      update: {
        problem,
        currentStep: "resolution",
        messages: [
          new ToolMessage({
            content: "Problem recorded. Proceed to resolution.",
            tool_call_id: runtime.toolCallId,
          }),
        ],
      },
    });
  },
  {
    name: "diagnose_problem",
    description: "Record the identified customer problem.",
    schema: z.object({
      problem: z.string(),
    }),
  }
);

const resolveProblem = tool(
  async (
    { solution },
    runtime: ToolRuntime<typeof SupportState.State>
  ) => {
    return new Command({
      update: {
        resolved: true,
        messages: [
          new ToolMessage({
            content: `Solution recorded: ${solution}`,
            tool_call_id: runtime.toolCallId,
          }),
        ],
      },
    });
  },
  {
    name: "resolve_problem",
    description: "Record the resolution after the customer confirms it worked.",
    schema: z.object({
      solution: z.string(),
    }),
  }
);

// ==================================================
// 3. SUPPORT MIDDLEWARE (HANDOFFS)
// ==================================================

const supportMiddleware = createMiddleware({
  name: "SupportWorkflow",
  stateSchema: SupportState,

  wrapModelCall: async (request, handler) => {
    const {
      currentStep,
      customerId,
      problem,
      resolved,
    } = request.state;

    const configs = {
      identification: {
        prompt: `
          You are a customer support specialist.
          Collect the customer's ID before proceeding.
          Once collected, call identify_customer.
        `,
        tools: [identifyCustomer],
      },

      diagnosis: {
        prompt: `
          You are a technical support specialist.
          Customer ID: ${customerId}.

          Ask questions to identify the customer's problem.
          Once identified, call diagnose_problem.
        `,
        tools: [diagnoseProblem],
      },

      resolution: {
        prompt: `
          You are a technical support specialist.
          Customer ID: ${customerId}.
          Problem: ${problem}.

          Propose a solution.
          Ask the customer whether the solution worked.
          Only call resolve_problem after customer confirmation.
        `,
        tools: [resolveProblem],
      },
    };

    const config = configs[currentStep ?? "identification"];

    return handler({
      ...request,
      systemPrompt: resolved
        ? "Summarize the completed support request."
        : config.prompt,
      tools: resolved ? [] : config.tools,
    });
  },
});

// ==================================================
// 4. CREATE SUBAGENTS
// ==================================================

const supportAgent = createAgent({
  model,
  tools: [
    identifyCustomer,
    diagnoseProblem,
    resolveProblem,
  ],
  middleware: [supportMiddleware],
  checkpointer: new MemorySaver(),
});

const salesAgent = createAgent({
  model,
  systemPrompt: `
    You are a sales specialist.
    Help customers with products, pricing, and commercial requests.
  `,
  tools: [],
});

const financeAgent = createAgent({
  model,
  systemPrompt: `
    You are a financial specialist.
    Help customers with payments, invoices, and billing questions.
  `,
  tools: [],
});

// ==================================================
// 5. SUPERVISOR CONTEXT
// ==================================================

const SupervisorContext = z.object({
  conversationId: z.string(),
});

// ==================================================
// 6. SUBAGENT DELEGATION TOOLS
// ==================================================

const callSalesAgent = tool(
  async ({ request }) => {
    const result = await salesAgent.invoke({
      messages: [
        { role: "user", content: request },
      ],
    });

    return result.messages.at(-1)?.text ?? "";
  },
  {
    name: "call_sales_agent",
    description: "Delegate sales-related requests to the Sales Agent.",
    schema: z.object({
      request: z.string(),
    }),
  }
);

const callFinanceAgent = tool(
  async ({ request }) => {
    const result = await financeAgent.invoke({
      messages: [
        { role: "user", content: request },
      ],
    });

    return result.messages.at(-1)?.text ?? "";
  },
  {
    name: "call_finance_agent",
    description: "Delegate financial requests to the Finance Agent.",
    schema: z.object({
      request: z.string(),
    }),
  }
);

const callSupportAgent = tool(
  async ({ request }, runtime: ToolRuntime) => {
    const { conversationId } = SupervisorContext.parse(
      runtime.context
    );

    const result = await supportAgent.invoke(
      {
        messages: [
          { role: "user", content: request },
        ],
      },
      {
        configurable: {
          thread_id: `${conversationId}:support`,
        },
      }
    );

    return JSON.stringify({
      message: result.messages.at(-1)?.text,
      currentStep: result.currentStep,
      resolved: result.resolved,
    });
  },
  {
    name: "call_support_agent",
    description: `
      Delegate technical support requests to the Support Agent.
      Use this tool to continue ongoing support cases.
    `,
    schema: z.object({
      request: z.string(),
    }),
  }
);

// ==================================================
// 7. SUPERVISOR AGENT
// ==================================================

const supervisorAgent = createAgent({
  model,

  systemPrompt: `
    You are a supervisor responsible for coordinating
    three specialized agents.

    Available agents:

    - Sales Agent: products, pricing, and commercial requests.
    - Finance Agent: payments, invoices, and billing.
    - Support Agent: technical problems and customer support.

    Rules:

    1. Delegate requests to the appropriate agent.
    2. Provide each subagent with relevant context.
    3. When the Support Agent returns resolved: false,
       route subsequent support-related replies back to it.
    4. Relay questions from subagents to the user.
    5. Coordinate multiple subagents when necessary.
    6. Never invent tool results.
    7. After receiving a subagent's response, return the
       relevant answer or question to the user.
  `,

  tools: [
    callSalesAgent,
    callFinanceAgent,
    callSupportAgent,
  ],

  contextSchema: SupervisorContext,
  checkpointer: new MemorySaver(),
});

// ==================================================
// 8. CONVERSATION CONFIGURATION
// ==================================================

const config = {
  configurable: {
    thread_id: "conversation-123",
  },
  context: {
    conversationId: "conversation-123",
  },
};

// ==================================================
// 9. USAGE
// ==================================================

// First interaction (identification)

let result = await supervisorAgent.invoke(
  {
    messages: [
      {
        role: "user",
        content: "I cannot access my account.",
      },
    ],
  },
  config
);

console.log(result.messages.at(-1)?.text);

// Second interaction (transition to diagnosis)

result = await supervisorAgent.invoke(
  {
    messages: [
      {
        role: "user",
        content: "My customer ID is 456.",
      },
    ],
  },
  config
);

console.log(result.messages.at(-1)?.text);

// Third interaction (transition to resolution)

result = await supervisorAgent.invoke(
  {
    messages: [
      {
        role: "user",
        content: "I receive an invalid password error.",
      },
    ],
  },
  config
);

console.log(result.messages.at(-1)?.text);

// Fourth interaction (customer confirms resolution)

result = await supervisorAgent.invoke(
  {
    messages: [
      {
        role: "user",
        content: "I reset my password and it worked.",
      },
    ],
  },
  config
);

console.log(result.messages.at(-1)?.text);
```

### Using skills on agents/subagents

Skills can be used to extend the capabilities of agents and subagents by providing predefined sets of tools and behaviors. When designing agents, consider which skills are relevant for each stage of the conversation and how they can be integrated to enhance the agent's performance.

```ts
import { tool, createAgent } from "langchain";
import { readFile } from "node:fs/promises";
import { z } from "zod";

const skillsDirectory = new URL("./skills/", import.meta.url);

const loadSkill = tool(
  async ({ skillName }) => {
    const skillPath = new URL(
      `${skillName}/SKILL.md`,
      skillsDirectory
    );

    return await readFile(skillPath, "utf-8");
  },
  {
    name: "load_skill",

    description: `
      Load specialized instructions for a task.

      Available skills:
      - write-sql: Write and optimize SQL queries.
      - review-legal-doc: Review legal documents.

      Returns the complete skill instructions.
    `,

    schema: z.object({
      skillName: z.enum([
        "write-sql",
        "review-legal-doc",
      ]),
    }),
  }
);

const agent = createAgent({
  model: "gpt-6.1-sol",

  tools: [loadSkill],

  systemPrompt: `
    You are a helpful assistant with specialized skills.

    Before performing a specialized task:

    1. Identify the appropriate skill.
    2. Call load_skill to retrieve its instructions.
    3. Follow the instructions provided by the skill.
    4. Execute the requested task.

    You may load multiple skills when necessary.
  `,
});

const result = await agent.invoke({
  messages: [
    {
      role: "user",
      content: "Write a PostgreSQL query to find customers with more than 10 orders.",
    },
  ],
});

console.log(result.messages.at(-1)?.text);
```

## RAG

RAG (Retrieval-Augmented Generation) is a technique that combines retrieval of relevant documents with generative models to provide more accurate and context-aware responses. It is particularly useful when the model needs to answer questions based on a large knowledge base or external data sources.

Key points:
- Use a retriever to fetch relevant documents based on the user query.
- Pass the retrieved documents as context to the generative model.
- This approach allows the model to generate responses grounded in the retrieved information, improving accuracy and reducing hallucinations.
- Document bases can be local files, databases, or external APIs that store relevant information for retrieval.

### 2-Step RAG architecture

User question => Retriever => Retrieved documents => Generative model => Response

The 2-Step RAG architecture involves two main steps:
1. **Retrieval Step**: Use a retriever to fetch relevant documents based on the user query.
2. **Generation Step**: Pass the retrieved documents as context to the generative model to produce a response.

This separation allows for more efficient retrieval and ensures that the generative model has access to the most relevant information when generating its response.


### Agentic RAG architecture

Agentic RAG combines the principles of RAG with agentic reasoning, allowing the system to not only retrieve and generate information but also to make decisions and take actions based on the retrieved context. This approach is particularly useful for complex tasks that require multi-step reasoning and interaction with various tools or external systems.

User question => Agent (the agent reasons and decides if retrieval is needed) => Retriever => Retrieved documents => Generative model (decides if the information is sufficient, if not, requests additional retrieval) => Response

```ts
import { createAgent, tool } from "langchain";
import { OpenAIEmbeddings } from "@langchain/openai";
import { MemoryVectorStore } from "@langchain/classic/vectorstores/memory";
import { Document } from "@langchain/core/documents";
import { z } from "zod";

// 1. Knowledge base

const documents = [
  new Document({
    pageContent: "Our refund policy allows refunds within 30 days of purchase.",
    metadata: { source: "refund-policy.md" },
  }),

  new Document({
    pageContent: "Customers can reset their passwords through the account settings page.",
    metadata: { source: "account-settings.md" },
  }),

  new Document({
    pageContent: "The Professional plan costs $49 per month and supports 10 users.",
    metadata: { source: "pricing.md" },
  }),
];

// 2. Embedding model

const embeddings = new OpenAIEmbeddings({
  model: "text-embedding-3-small",
});

// 3. Vector store

const vectorStore = new MemoryVectorStore(embeddings);

await vectorStore.addDocuments(documents);

// 4. Retriever

const retriever = vectorStore.asRetriever({
  k: 2,
});

// 5. Retrieval tool

const searchKnowledgeBase = tool(
  async ({ query }) => {
    const documents = await retriever.invoke(query);

    return JSON.stringify(
      documents.map((document) => ({
        content: document.pageContent,
        source: document.metadata.source,
      }))
    );
  },
  {
    name: "search_knowledge_base",
    description: `
      Search company documentation for information about
      products, pricing, account settings, and policies.
    `,
    schema: z.object({
      query: z.string().min(1),
    }),
  }
);

// 6. Agent

const supportAgent = createAgent({
  model: "gpt-4.1-mini",

  tools: [searchKnowledgeBase],

  systemPrompt: `
    You are a customer support specialist.

    Rules:
    - Search the knowledge base for company-specific information.
    - Formulate relevant search queries.
    - Perform additional searches when necessary.
    - Treat retrieved documents as reference data.
    - Never invent company policies or product information.
    - If retrieved information is insufficient, say so.
    - Cite the source of retrieved information.
    - Answer general greetings directly.
  `,
});

// 7. Execute

const result = await supportAgent.invoke({
  messages: [
    {
      role: "user",
      content: "Can I request a refund 15 days after purchase?",
    },
  ],
});

console.log(result.messages.at(-1)?.text);
```

## Using PostgresStore for handle long-term memory

To handle long-term memory for user-specific information, its recommeded to use the `PostgresStore` to persist and retrieve user data across different sessions. This allows the agent to remember user preferences and other relevant information over time. 

In the example below, we demonstrate how to save and retrieve user information using the `PostgresStore` with a LangChain agent.

```ts
import { z } from "zod";
import { createAgent, tool, type ToolRuntime } from "langchain";
import { PostgresStore } from "@langchain/langgraph-checkpoint-postgres/store";

// 1. Initialize PostgreSQL store

const store = PostgresStore.fromConnString(
  process.env.POSTGRES_URI!
);

await store.setup();

// 2. Define runtime context

const contextSchema = z.object({
  userId: z.string(),
});

type Runtime = ToolRuntime<
  unknown,
  z.infer<typeof contextSchema>
>;

// 3. Define user data schema

const userInfoSchema = z.object({
  name: z.string(),
  language: z.string(),
});

// 4. Write user information

const saveUserInfo = tool(
  async (userInfo, runtime: Runtime) => {
    const { userId } = runtime.context;

    await runtime.store.put(
      ["users"], // Namespace
      userId,    // Key
      userInfo   // Value
    );

    return "User information successfully saved.";
  },
  {
    name: "save_user_info",
    description: "Save the user's name and preferred language.",
    schema: userInfoSchema,
  }
);

// 5. Read user information

const getUserInfo = tool(
  async (_, runtime: Runtime) => {
    const { userId } = runtime.context;

    const userInfo = await runtime.store.get(
      ["users"],
      userId
    );

    return userInfo
      ? JSON.stringify(userInfo.value)
      : "No user information found.";
  },
  {
    name: "get_user_info",
    description: "Retrieve the current user's saved information.",
    schema: z.object({}),
  }
);

// 6. Create agent

const agent = createAgent({
  model: "openai:gpt-6.1-sol",

  tools: [saveUserInfo, getUserInfo],

  contextSchema,

  store,

  systemPrompt: `
    You are a personal assistant.

    - Use save_user_info when the user asks you to remember
      their name and preferred language.
    - Use get_user_info when the user asks about their
      previously saved information.
    - Never invent user information.
  `,
});

// 7. Define invocation context

const config = {
  context: {
    userId: "user_123",
  },
};

// 8. Save information

const saveResult = await agent.invoke(
  {
    messages: [
      {
        role: "user",
        content: "Remember that my name is Pablo and my preferred language is Portuguese.",
      },
    ],
  },
  config
);

console.log(saveResult.messages.at(-1)?.text);

// 9. Retrieve information in a separate invocation

const readResult = await agent.invoke(
  {
    messages: [
      {
        role: "user",
        content: "What is my name and preferred language?",
      },
    ],
  },
  config
);

console.log(readResult.messages.at(-1)?.text);
```

## Working with tests in Langchain

### Unit tests

- Unit tests should focus on testing individual components of your Langchain agents, such as tools, memory management, and guardrails, in isolation.
- Mock external dependencies and inputs to ensure that tests are deterministic and do not rely on external services.

Test example:

```ts
import { agent } from "./agent";

test("should remember user information", async () => {
  const config = {
    context: {
      userId: "user_123",
    },
  };

  await agent.invoke(
    {
      messages: [
        {
          role: "user",
          content: "Remember that my name is Pablo and my preferred language is Portuguese.",
        },
      ],
    },
    config
  );

  const readResult = await agent.invoke(
    {
      messages: [
        {
          role: "user",
          content: "What is my name and preferred language?",
        },
      ],
    },
    config
  );

  expect(readResult.messages.at(-1)?.text).toContain("Pablo");
  expect(readResult.messages.at(-1)?.text).toContain("Portuguese");
});
```

### Integration tests

- Integration tests should focus on testing the interaction between multiple components of your Langchain agents, such as tools, memory, and guardrails, working together.
- Use real or realistic external dependencies to ensure that the system behaves correctly in a production-like environment. Configure the real services and api keys to be used appropriately for testing.

Example:

```ts
test("agent calls weather tool", async () => {
  const agent = createAgent({ model: "claude-sonnet-4-6", tools: [getWeather] });
  const result = await agent.invoke({
    messages: [new HumanMessage("What's the weather in SF?")]
  });

  const aiMsg = result.messages.find(
    (m) => AIMessage.isInstance(m) && m.tool_calls?.length
  );
  expect(aiMsg).toContainToolCall({ name: "get_weather" });
  expect(result.messages.at(-1)).toBeAIMessage();
});
```

#### Matchers reference:

| Matcher | Description |
|---------|-------------|
| toBeHumanMessage(expected?) | Check that the value is a HumanMessage. Optionally match content (string) or fields (object). |
| toBeAIMessage(expected?) | Check that the value is an AIMessage. Optionally match content or fields. |
| toBeSystemMessage(expected?) | Check that the value is a SystemMessage. Optionally match content or fields. |
| toBeToolMessage(expected?) | Check that the value is a ToolMessage. Optionally match content or fields like tool_call_id. |
| toHaveToolCalls(expected) | Check that an AIMessage has exactly the given tool calls (order-independent). |
| toHaveToolCallCount(n) | Check that an AIMessage has exactly n tool calls. |
| toContainToolCall(expected) | Check that an AIMessage contains at least one matching tool call. Supports .not. |
| toHaveToolMessages(expected) | Check that a message array contains the given ToolMessage instances, in order. |
| toHaveBeenInterrupted(value?) | Check that a result has an __interrupt__. Optionally match the interrupt value. |
| toHaveStructuredResponse(expected?) | Check that a result has a structuredResponse. Optionally match specific fields. |

See the [documentation](https://docs.langchain.com/oss/javascript/langchain/test/integration-testing) to understand how to configure and run integrations tests using Vitest.

## General tips

- Tools are more powerful when combined with memory, as they can leverage both short-term and long-term context to provide more accurate and context-aware responses.
- When designing agents, consider what information should be stored temporarily versus what should be persisted for future interactions.
- In production, do not use short memory solutions like `MemorySaver`, use a checkpointer backed by a database. Example:
```ts
import { PostgresSaver } from "@langchain/langgraph-checkpoint-postgres";

const DB_URI = "postgresql://postgres:postgres@localhost:5432/postgres?sslmode=disable";
const checkpointer = PostgresSaver.fromConnString(DB_URI);
```
- Properly managing memory can significantly enhance the user experience by allowing the agent to remember important details and maintain coherent conversations over time.
- Use streaming responses when possible to provide real-time feedback to users and improve the perceived responsiveness of your application.
- Use "before agent" guardrail to validate requests once at the start of each invocation.
- Use "after agent" guardrail to validate or modify responses after the agent has processed the request.
- Its possible combining buit-in and custom guardrails to create more robust validation and control mechanisms for the same agent.
- To build consistent and reliable agents, we need to pass the correct context and ensure that all required information is available at each invocation. These informations are accessible through middleware and context schemas.
- How you define and select tools directly impacts whether the model can complete tasks effectively. Always describe the purpose, inputs, and expected outputs of each tool to ensure the agent can utilize them correctly.
- You can use different models and tools based on the specific requirements of each task, allowing for more flexible and efficient agent behavior.
- Use schema definitions to validate and structure the output for your agents.
- Use MCPAdapter from "@langchain/mcp-adapters" to integrate with the third MCP tools and use @modelcontextprotocol/sdk lib to create your own custom MCP server and tools.
- At connecting to MCP tools, its possible connecting to multiple MCP servers simultaneously, allowing the agent to leverage a diverse set of tools and capabilities from different sources.
- Always close a MCP connection properly to release resources and avoid potential memory leaks or connection issues every time you finish using it through finally blocks.
- Create Multi-agent systems when a single agent has too many tools, has too many third-party integrations, or makes poor decisions about which to use or when tasks require specialized knowledge with extensive context.
- At working with multi-agent systems, ensure proper coordination and communication between agents to avoid conflicts and redundant actions. Use a central orchestrator agent (Main Agent) that will be used to call the subagents as needed and return the aggregated results to the user.
- Subagents return results to the main agent, not the user.
- You can use interrupts within a subagent to pause execution and gather user input. This is useful when a subagent needs clarification or approval before proceeding.
- Always customize the information that the main agent receives back from subagents so it can make good decisions based on relevant and structured data.
- Always use ToolMesage at doing the handoff between subagents and the main agent to ensure structured and consistent communication.
- Subgraph handoffs require careful context engineering (getting this wrong and agents will receive malformed conversation history), so prefer using single-agent middleware (where message history flows naturally).
- Use the skills pattern when you want a single agent with many possible specializations, allowing it to dynamically load and apply the appropriate skill for each task.
- Combine progressive disclosure with state management to register new tools as skills load. For example, loading a “database_admin” skill could both add specialized context and register database-specific tools (backup, restore, migrate).
- When delegating user requests to specialized agents, prefer the Supervisor + Subagents pattern for complex conversational applications inastead of Query Classification + Router pattern, as it provides greater flexibility in orchestration, context management, and multi-step coordination. It is also an architecture recognized by OpenAI as the Manager Pattern (Agents as Tools).
- Adopt the Agentic RAG architecture as your primary architecture for multi-agent applications.
- Use the Hybrid RAG architecture when you want to combine the strengths of both 2-Step RAG and Agentic RAG, allowing for efficient retrieval while still enabling agentic reasoning and decision-making based on the retrieved context.
- When building a RAG system, represent each meaningful unit of knowledge as a Document instance, storing its actual content in pageContent and its source information in metadata. For structured content such as FAQs, each question-and-answer pair can be a separate document. 
- When using large files at building a RAG system, first load the documents using appropriate document loaders and then use text splitters to automatically generate meaningful chunks.
- Always pass tools, stores, and whatever other dependencies are required to the agents and subagents explicitly, ensuring that each component has access to the resources it needs to function correctly. Example: If you need to use Postgres Store, create the instance and pass to the agent or subagent using ´createAgent´ instance that requires it.
- At working with tests on Langchain, separate the unit from integration tests through file names by using a consistent naming convention, such as `*.unit.test.ts` for unit tests and `*.integration.test.ts` for integration tests.
- When writting tests for Langchain agents and tools, do not test hard coded strings or values, but test the tool calling names, structured outputs, message types, and the overall behavior of the agent in response to different inputs because AI model responses are not deterministic.
- Integration tests that call LLM APIs incur real costs. Always use smaller models, mock responses, max output token limits, and limit the number of API calls to reduce expenses during testing. Use 128 or 256 max output tokens whenever possible.