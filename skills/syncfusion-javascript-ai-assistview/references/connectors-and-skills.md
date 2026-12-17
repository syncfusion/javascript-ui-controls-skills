# Connectors and Skills

## Table of Contents
- [Overview](#overview)
- [Configuring Connectors](#configuring-connectors)
- [Configuring Skills](#configuring-skills)
- [Mentioning Connectors and Skills](#mentioning-connectors-and-skills)
- [Connecting Remote MCP Servers](#connecting-remote-mcp-servers)
- [Letting Users Add Their Own Servers](#letting-users-add-their-own-servers)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

This guide covers the connectors, skills and remote MCP servers that the assistant can use, and how users pick them in the prompt input.

---

## Overview

Connectors are groups of tools the assistant can use, such as a search service or a company system. Skills are reusable sets of instructions that users add to a prompt. Remote MCP servers provide tools over the Model Context Protocol.

In the prompt input, users type `@` to pick connectors and `/` to pick skills. They manage connectors and permissions in the Skills & connectors view.

---

## Configuring Connectors

The `connectors` property sets the connectors. Each connector is a `Connector` object.

| Property | Type | Description |
|---|---|---|
| `id` | `string` | Unique id. |
| `name` | `string` | Display name. |
| `description` | `string` | Optional description. |
| `status` | `'connected'` \| `'needs_auth'` \| `'error'` | Connection state. |
| `enabled` | `boolean` | Whether the connector is enabled. |
| `tools` | `ConnectorTool[]` | Tools the connector provides. Each tool has an `id` and an optional `description` and `effect`. |
| `serverUrl` | `string` | URL of a remote MCP server. Its tools are discovered when the model first uses it. |
| `authorization` | `string` | Bearer token for the MCP server. Kept in memory only. |
| `defaultPermission` | `ToolPermission` | Permission of tools that have none of their own. |
| `custom` | `boolean` | Set when the user added the connector in the Skills & connectors view. |

The default of `connectors` is an empty array. When it is empty, the connectors of the provider are used.

```typescript
import { AIAssistView, Connector } from '@syncfusion/ej2-interactive-chat';

let connectors: Connector[] = [
    {
        id: 'docs-search',
        name: 'Docs search',
        description: 'Searches the product documentation',
        status: 'connected',
        enabled: true,
        tools: [{ id: 'search', description: 'Search the docs' }]
    }
];

let aiAssistView: AIAssistView = new AIAssistView({
    connectors: connectors
});
aiAssistView.appendTo('#aiAssistView');
```

---

## Configuring Skills

The `skills` property sets the skills offered with `/` in the prompt input. The default is an empty array.

| Property | Type | Description |
|---|---|---|
| `id` | `string` | Unique id. |
| `name` | `string` | Display name shown after `/`. |
| `description` | `string` | Optional description. |
| `instructions` | `string` | Instructions added for the model when the skill is used. |

```typescript
import { AIAssistView, Skill } from '@syncfusion/ej2-interactive-chat';

let skills: Skill[] = [
    {
        id: 'summarize',
        name: 'Summarize',
        description: 'Summarizes the conversation',
        instructions: 'Summarize the conversation in five bullet points.'
    }
];

let aiAssistView: AIAssistView = new AIAssistView({
    skills: skills
});
aiAssistView.appendTo('#aiAssistView');
```

---

## Mentioning Connectors and Skills

Typing `@` in the prompt input opens the list of connectors. Typing `/` opens the list of skills. A selected skill adds its instructions to the prompt.

The `promptRequest` event passes the mentions of the prompt in `args.mentions`, as a list of the mentioned item ids. Use it to add context for the mentioned connectors or skills when you send the prompt to your AI service.

```typescript
import { AIAssistView, PromptRequestEventArgs } from '@syncfusion/ej2-interactive-chat';

let aiAssistView: AIAssistView = new AIAssistView({
    promptRequest: (args: PromptRequestEventArgs): void => {
        console.log('Mentions:', args.mentions);
    }
});
aiAssistView.appendTo('#aiAssistView');
```

The `promptPlaceholder` property sets the text shown in an empty prompt input. Its default is `'Ask anything...'`. Use it to tell users that `@` and `/` are available.

---

## Connecting Remote MCP Servers

The `mcpServers` property lists remote MCP servers that the model can use. The default is an empty array. Each server is an `McpServer` object.

| Property | Type | Description |
|---|---|---|
| `id` | `string` | Connector id (letters, digits, `_` and `-`). Also the MCP server label. |
| `name` | `string` | Display name. |
| `url` | `string` | Server URL. |
| `description` | `string` | Optional description. |
| `authorization` | `string` | OAuth access token or API key sent as a bearer token. |
| `headers` | `{ [key: string]: string }` | Extra headers for the server. |

When `mcpServers` is set, it replaces the `mcpServers` option of the provider. Providers that support MCP servers, such as the OpenAI provider, use this option.

```typescript
import { AIAssistView, McpServer } from '@syncfusion/ej2-interactive-chat';

let servers: McpServer[] = [
    {
        id: 'wiki',
        name: 'Wiki',
        url: 'https://mcp.example.com/mcp',
        description: 'Company wiki tools'
    }
];

let aiAssistView: AIAssistView = new AIAssistView({
    mcpServers: servers
});
aiAssistView.appendTo('#aiAssistView');
```

The `McpServer` type is exported from the provider module of the source; check the import path against your build before you use it.

---

## Letting Users Add Their Own Servers

When `allowCustomConnectors` is `true`, users can add their own remote MCP servers in the Skills & connectors view. Its default is `false`. The provider must support MCP for this option to work.

The `customConnectorAdd` event fires when a user adds a remote MCP server and the provider has no `connect` method. The connector is listed unless the event is canceled.

| Event | Arguments | Description |
|---|---|---|
| `customConnectorAdd` | `CustomConnectorAddEventArgs` with `connectorName`, `url`, `headers`, `cancel` | Fires when a user adds a remote MCP server. Set `cancel` to `true` to stop the connector from being listed. |

The `cancel` field is inherited from `BaseEventArgs`, and the source documents the `connectorName`, `url` and `headers` fields.

```typescript
import { AIAssistView, CustomConnectorAddEventArgs } from '@syncfusion/ej2-interactive-chat';

let aiAssistView: AIAssistView = new AIAssistView({
    allowCustomConnectors: true,
    customConnectorAdd: (args: CustomConnectorAddEventArgs): void => {
        if (!args.url || args.url.indexOf('https://') !== 0) {
            args.cancel = true;
        }
    }
});
aiAssistView.appendTo('#aiAssistView');
```

---

## Edge Cases and Restrictions

- `connectors` empty means the provider's connectors are used.
- `mcpServers`, when set, replaces the provider's `mcpServers` option.
- `allowCustomConnectors` has no effect with a provider that does not support MCP.
- `authorization` is kept in memory only and is not saved with the preferences.
- A connector with `capability` set is hidden while the selected model's provider does not support that capability.
- The `customConnectorAdd` event does not fire when the provider has a `connect` method.

---

## Best Practices

- Keep connector and skill ids short and stable; they are used in `promptRequest` mentions.
- Use `promptPlaceholder` to tell users how to use `@` and `/`.
- Validate custom server URLs in `customConnectorAdd` before you allow them.
- Pass tokens through your server, not in client-side configuration.
- Use `defaultPermission` to require approval for tools that you do not trust.

---

## Summary

**Key Concepts:**
- `connectors` (default `[]`) sets the tool groups; `@` in the prompt picks them
- `skills` (default `[]`) sets reusable instructions; `/` in the prompt picks them
- `mcpServers` (default `[]`) lists remote MCP servers and replaces the provider option
- `allowCustomConnectors` (default `false`) lets users add their own servers
- `customConnectorAdd` can cancel a user-added server
