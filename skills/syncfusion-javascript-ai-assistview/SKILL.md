---
name: syncfusion-javascript-ai-assistview
description: "Implement the Syncfusion JavaScript AI AssistView control. Use this skill when users mention AI assistant interfaces, AI chat UI, conversational AI, prompt-response interfaces, OpenAI, Gemini, Ollama, LiteLLM, MCP, chat toolbars, file attachments, speech-to-text, text-to-speech, custom AI views, prompt suggestions, markdown responses, chain of thoughts, reasoning, showReasoning, reasoningEffort, telemetry, response metrics, showResponseMetrics, token usage, generative UI, interactive tool cards, registerToolUI, connectors, skills, agent approval, tool activity, plan mode, checkpoints, split view, conversation history, citations, math equations, Mermaid diagrams, AI primitives, mentionSelect, response animation, responseAnimationTemplate, loading indicator, response template, custom response UI, or interactive AI assistant interfaces. Also use for AIAssistView, ej2-interactive-chat, AI chat control, or AI conversation UI."
metadata:
  author: "Syncfusion Inc"
  version: "36.1.28"
---

# Syncfusion JavaScript AI AssistView Component

## Overview

The AI AssistView is an interactive chat component designed for building AI-powered conversational interfaces with support for prompts, responses, suggestions, custom toolbars, file attachments, speech features, and AI service integrations.

The AI AssistView component provides:

- **Prompt-Response System**: Display conversations with user prompts and AI responses
- **AI Service Integration**: Built-in support for major AI providers (OpenAI, Gemini, Ollama, etc.)
- **Toolbar Customization**: Header, footer, prompt, and response toolbars with custom items
- **File Attachments**: Upload and attach files to prompts
- **Speech Features**: Speech-to-text input and text-to-speech output
- **Custom Views**: Multiple view modes (Assist, Custom) with templates
- **Templates**: Customize banner, prompt items, response items, suggestions, and footer
- **Markdown Support**: Automatic markdown-to-HTML conversion for responses
- **Streaming Responses**: Real-time response streaming for AI outputs
- **Chain of Thoughts**: Reasoning summary shown above the answer (`showReasoning`, `reasoning`, `reasoningEffort`) and tool calls shown as cards (`showToolCalls`)
- **Telemetry**: Response duration and token usage shown under each response with `showResponseMetrics`, fed by the `usage` and `timing` fields of `addPromptResponse`
- **Generative UI**: Render interactive tools and dynamic UI (cards, charts, forms, custom components) within AI responses via `blocks` and `registerToolUI`
- **Regenerate Responses**: Request alternative AI responses for an existing prompt via the built-in `e-assist-regenerate` toolbar item, with automatic previous/next navigation between saved responses (`regeneratedResponses`)
- **Connectors and Skills**: `@` in the prompt input picks connectors (`connectors`) and `/` picks skills (`skills`); the mentioned ids reach `promptRequest` through `args.mentions`
- **Response Animation**: Custom loading indicator or animation shown while an AI response is being generated, configured via the `responseAnimationTemplate` property (string or function returning HTML), and visible until `addPromptResponse` is called and any `Promise` returned by `promptRequest` resolves
- **Agent Controls**: Human-in-the-loop approval, tool activity display, multi-agent activity, agent, plan and ask modes, plans, checkpoints and tool-call controls, and auto and bypass modes
- **Conversations**: Conversation history, multiple-chat split view, storage (`conversationStorage`, `persistenceAdapter`), prompt history recall, and smart auto-scroll
- **Sources and Interaction**: Citations with `[n]` markers, quoting selected text, and answer feedback
- **Rich Content**: Math equations (KaTeX) and Mermaid diagrams through `libraryLoaders`
- **AI Primitives**: Standalone prompt input, tool call, approval card, agent activity, agent trace, agent selector, model selector, conversation manager, citation viewer and generative UI renderer
- **Voice, Files and Usage**: Voice mode, file preview, budgets and usage, and connectors and skills
- **Accessibility**: WCAG compliance with keyboard navigation and ARIA support

---

## Documentation and Navigation Guide

### Getting Started
📄 **Read:** [references/getting-started.md](references/getting-started.md)
- Package installation and dependencies (`@syncfusion/ej2-interactive-chat`)
- CSS imports and theme configuration
- Basic AI AssistView initialization
- First render with prompts and responses
- `promptRequest` event handling for AI integration
- Width, height, locale, and persistence configuration

### Assist View Configuration
📄 **Read:** [references/assist-view-configuration.md](references/assist-view-configuration.md)
- Setting prompt text and placeholder (`prompt`, `promptPlaceholder`)
- Prompt and response icon customization (`promptIconCss`, `assistantIcon`)
- Prompt-response collection (`prompts` property with `PromptModel[]`)
- Adding prompt suggestions (`promptSuggestions`, `promptSuggestionsHeader`)
- Show/hide clear button and header (`showClearButton`, `showHeader`)
- Enable scroll to bottom functionality (`enableScrollToBottom`)
- Markdown response rendering with built-in converter
- Response streaming (`enableStreaming`)
- Conversation storage (`conversationStorage`: `Memory`, `LocalStorage`, `Auto`) and `persistenceAdapter`

### AI Service Integrations
📄 **Read:** [references/ai-integrations.md](references/ai-integrations.md)
- OpenAI and Azure OpenAI integration with API setup
- Google Gemini integration and configuration
- Ollama LLM local model integration
- LiteLLM proxy service integration
- MCP Server integration for Model Context Protocol
- Custom AI service integration patterns
- `promptRequest` event best practices
- Error handling and response formatting

### Chain of Thoughts (Reasoning)
📄 **Read:** [references/chain-of-thoughts.md](references/chain-of-thoughts.md)
- Showing the reasoning summary above the answer with `showReasoning`
- Providing reasoning with `reasoning` and `reasoningDuration` (`reasoningDurationMs` in the `details` argument of `addPromptResponse`)
- Setting the reasoning effort of reasoning models with `reasoningEffort`
- Showing tool calls as cards with `showToolCalls`

### Telemetry (Response Metrics)
📄 **Read:** [references/telemetry.md](references/telemetry.md)
- Showing the response duration and token usage under each response with `showResponseMetrics`
- Reporting `usage` (`inputTokens`, `cachedInputTokens`, `outputTokens`, `reasoningTokens`, `toolCalls`, `estimated`) and `timing` (`durationMs`, `ttftMs`, `streamMs`, `waitMs`) in the `details` argument of `addPromptResponse`

### Generative UI
📄 **Read:** [references/generative-ui.md](references/generative-ui.md)
- Registering custom tools with `registerToolUI({ toolName, template, handler? })`
- Configuring tool templates (string or function) and interactivity handlers
- Adding `tool` blocks (`blockType: 'tool'`, `toolName`, `props`) to responses via `addPromptResponse`
- Mixing `text` and `tool` blocks in a single response
- Configuring an AI service's system prompt to return structured `blocks` JSON for generative UI
- Multi-step generative flows: capturing tool state and triggering follow-up responses with `executePrompt`

### Toolbar Configuration
📄 **Read:** [references/toolbar-configuration.md](references/toolbar-configuration.md)
- Header toolbar configuration (`toolbarSettings`)
- Footer toolbar setup (`footerToolbarSettings`, toolbar positioning: Inline/Bottom)
- Response toolbar items (`responseToolbarSettings`, like/dislike/copy/refresh)
- Prompt toolbar items (`promptToolbarSettings`)
- Custom toolbar items (text, icons, tooltips, alignment, templates)
- Toolbar item click events (`ToolbarItemClickedEventArgs`)
- Built-in toolbar items (send, attachment)
- Regenerating responses via the built-in `e-assist-regenerate` response toolbar item
- Pre-loading alternate responses with `regeneratedResponses` (`PromptModel`) and the automatic previous/next navigation UI

### Custom Views
📄 **Read:** [references/custom-views.md](references/custom-views.md)
- Adding custom views (`views` property with `AssistViewModel[]`)
- View types: Assist vs Custom (`AssistViewType` enum)
- Setting view name and icon (`name`, `iconCss`)
- View templates (`viewTemplate` for custom content)
- Active view management (`activeView` property)
- Switching between views programmatically

### Templates
📄 **Read:** [references/templates.md](references/templates.md)
- Banner template for welcome messages (`bannerTemplate`)
- Prompt item template customization (`promptItemTemplate`)
- Response item template formatting (`responseItemTemplate`)
- Prompt suggestion item template (`promptSuggestionItemTemplate`)
- Footer template for custom input areas (`footerTemplate`)
- Template context and data binding
- Template customization examples

### File Attachments
📄 **Read:** [references/file-attachments.md](references/file-attachments.md)
- Enabling attachments (`enableAttachments`)
- Attachment settings (`attachmentSettings` with allowed types, size limits, max count)
- Upload configuration (saveUrl, removeUrl)
- Attached files in prompts (`PromptModel.attachedFiles`)
- Attachment events (beforeUpload, success, failure, removed)
- File preview and click handling
- Custom attachment templates (attachmentTemplate)

### Speech to Text
📄 **Read:** [references/speech-to-text.md](references/speech-to-text.md)
- Speech-to-text configuration (`speechToTextSettings`)
- Browser speech recognition setup
- Language and locale settings
- Button and tooltip customization
- Interim results and transcript handling
- Microphone permissions and error handling

### Text to Speech
📄 **Read:** [references/text-to-speech.md](references/text-to-speech.md)
- Enabling built-in Text-to-Speech via the `e-assist-audio` response toolbar item
- Speech synthesis configuration (`textToSpeechSettings`)
- Customizing `language`, `speechPitch`, `speechRate`, `volume`, `voice`, and `inputText`
- Reading AI responses aloud using the browser's `SpeechSynthesisUtterance` interface
- Browser compatibility and feature detection

### Appearance Customization
📄 **Read:** [references/appearance.md](references/appearance.md)
- CSS class customization (`cssClass`)
- Width and height configuration
- RTL support (`enableRtl`)
- Theme customization with Syncfusion themes
- Custom styling examples
- Responsive design patterns

### Methods and Events
📄 **Read:** [references/methods-and-events.md](references/methods-and-events.md)
- Methods: `addPromptResponse()` (with optional `ResponseDetails` third argument), `executePrompt()`, `scrollToBottom()`, `refresh()`
- Events: `created`, `promptRequest`, `promptChanged`, `stopRespondingClick`
- Attachment events: `beforeAttachmentUpload`, `attachmentUploadSuccess`, `attachmentUploadFailure`, `attachmentRemoving` (pre-removal hook), `attachmentRemoved`, `attachmentClick`
- Event args interfaces and usage patterns
- Method usage examples



### Human-in-the-Loop Approval
📄 **Read:** [references/human-in-the-loop-approval.md](references/human-in-the-loop-approval.md)
- Approval of tool calls before they run, with the permission flow and approval events

### Tool Activity Display
📄 **Read:** [references/tool-activity-display.md](references/tool-activity-display.md)
- Showing tool calls and their results in responses (`showToolCalls`)

### Multi-Agent Activity
📄 **Read:** [references/multi-agent-activity.md](references/multi-agent-activity.md)
- Displaying sub-agent work through `subAgents` and the agent activity view

### Agent, Plan, and Ask Modes
📄 **Read:** [references/agent-plan-ask-modes.md](references/agent-plan-ask-modes.md)
- Choosing agent, plan and ask modes and their settings (`agentModeSettings`)

### Plans, Checkpoints, and Tool-Call Controls
📄 **Read:** [references/plans-checkpoints-tool-controls.md](references/plans-checkpoints-tool-controls.md)
- Plan review, checkpoints and controls over tool calls

### Auto and Bypass Modes
📄 **Read:** [references/auto-bypass-modes.md](references/auto-bypass-modes.md)
- Automatic approval and bypass permission modes, with their restrictions

### Conversation History
📄 **Read:** [references/conversation-history.md](references/conversation-history.md)
- Showing the history panel (`showConversationHistory`, `conversationHistory`)
- Managing conversations, branching and the conversation events

### Multiple-Chat Split View
📄 **Read:** [references/split-view.md](references/split-view.md)
- Comparing up to six conversations side by side in panes

### Sources and Citations
📄 **Read:** [references/sources-and-citations.md](references/sources-and-citations.md)
- `[n]` citation markers, `showCitations` and link confirmation

### Quote Selected Text
📄 **Read:** [references/quote-selected-text.md](references/quote-selected-text.md)
- Quoting a selected part of a response into the prompt

### Prompt History Recall
📄 **Read:** [references/prompt-history-recall.md](references/prompt-history-recall.md)
- Recalling earlier prompts from the prompt input

### Answer Feedback
📄 **Read:** [references/answer-feedback.md](references/answer-feedback.md)
- Collecting feedback on responses (`responseFeedback`)

### Smart Auto-Scroll
📄 **Read:** [references/smart-auto-scroll.md](references/smart-auto-scroll.md)
- Scroll-to-bottom behaviour during streaming and the scroll-to-bottom button

### Math Equations
📄 **Read:** [references/math-equations.md](references/math-equations.md)
- Math delimiters and the `libraryLoaders.katex` option

### Mermaid Diagrams
📄 **Read:** [references/mermaid-diagrams.md](references/mermaid-diagrams.md)
- Fenced Mermaid blocks and the `libraryLoaders.mermaid` option

### Voice Mode
📄 **Read:** [references/voice-mode.md](references/voice-mode.md)
- Voice conversations with speech input and output

### File Preview
📄 **Read:** [references/file-preview.md](references/file-preview.md)
- Previewing attached files and their supported formats

### Accessibility
📄 **Read:** [references/accessibility.md](references/accessibility.md)
- Keyboard, screen reader and compliance notes

### Budgets and Usage
📄 **Read:** [references/budgets-and-usage.md](references/budgets-and-usage.md)
- Usage budgets and the budget warning

### Connectors and Skills
📄 **Read:** [references/connectors-and-skills.md](references/connectors-and-skills.md)
- Connecting external tools and skills to the assistant

---

## AI Primitives

The AI primitives are standalone building blocks used to compose AI interfaces. Each one is created with `new XPrimitive(options, host)` and removed with `destroy()`.

- 📄 **Read:** [references/primitives/prompt-input.md](references/primitives/prompt-input.md) — Prompt input with attachments, context items and dictation
- 📄 **Read:** [references/primitives/tool-call.md](references/primitives/tool-call.md) — Tool call card with status and redaction
- 📄 **Read:** [references/primitives/approval-card.md](references/primitives/approval-card.md) — Approval card for tool actions
- 📄 **Read:** [references/primitives/agent-activity.md](references/primitives/agent-activity.md) — Agent activity panel with pause and review
- 📄 **Read:** [references/primitives/agent-trace.md](references/primitives/agent-trace.md) — Trace of agent spans with filtering
- 📄 **Read:** [references/primitives/agent-selector.md](references/primitives/agent-selector.md) — Agent selector list
- 📄 **Read:** [references/primitives/model-selector.md](references/primitives/model-selector.md) — Model selector
- 📄 **Read:** [references/primitives/conversation-manager.md](references/primitives/conversation-manager.md) — Conversation manager
- 📄 **Read:** [references/primitives/citation-viewer.md](references/primitives/citation-viewer.md) — Citation viewer
- 📄 **Read:** [references/primitives/generative-ui-renderer.md](references/primitives/generative-ui-renderer.md) — Generative UI renderer (no UG page; documented from source)

---

## Quick Start

### Basic AI AssistView

```typescript
import { AIAssistView, PromptRequestEventArgs } from '@syncfusion/ej2-interactive-chat';
import { enableRipple } from '@syncfusion/ej2-base';

enableRipple(true);

// Initialize AI AssistView
const aiAssistView: AIAssistView = new AIAssistView({
    promptSuggestions: [
        'How do I get started?',
        'What are the key features?'
    ],
    promptRequest: (args: PromptRequestEventArgs) => {
        // Handle prompt request - integrate with AI service here
        setTimeout(() => {
            const response = 'This is the AI response to: ' + args.prompt;
            aiAssistView.addPromptResponse(response);
        }, 1000);
    }
});

// Render to DOM
aiAssistView.appendTo('#aiAssistView');
```

### HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>AI AssistView</title>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    
    <!-- Syncfusion CSS -->
    <link href="https://cdn.syncfusion.com/ej2/32.1.19/fluent2.css" rel="stylesheet" />
</head>
<body>
    <div id='container' style="height: 400px; width: 700px;">
        <div id="aiAssistView"></div>
    </div>
</body>
</html>
```

### CSS Imports

```css
@import "../../node_modules/@syncfusion/ej2-fluent2-theme/styles/ai-assistview/index.css";
```

---

## Common Patterns

### Pattern 1: OpenAI Integration

```typescript
const aiAssistView: AIAssistView = new AIAssistView({
    promptSuggestions: ['Explain AI', 'Code example', 'Best practices'],
    promptRequest: async (args: PromptRequestEventArgs) => {
        try {
            const response = await fetch('https://api.openai.com/v1/chat/completions', {
                method: 'POST',
                headers: {
                    'Content-Type': 'application/json',
                    'Authorization': `Bearer ${OPENAI_API_KEY}`
                },
                body: JSON.stringify({
                    model: 'gpt-4',
                    messages: [{ role: 'user', content: args.prompt }]
                })
            });
            
            const data = await response.json();
            const aiResponse = data.choices[0].message.content;
            aiAssistView.addPromptResponse(aiResponse);
        } catch (error) {
            aiAssistView.addPromptResponse('Error: ' + error.message);
        }
    }
});
```

### Pattern 2: Markdown Responses with Streaming

```typescript
const aiAssistView: AIAssistView = new AIAssistView({
    enableStreaming: true,
    promptRequest: (args: PromptRequestEventArgs) => {
        // Simulate streaming response
        const markdownResponse = `# Response\n\nThis is **bold** and *italic* text.\n\n- Item 1\n- Item 2\n\`\`\`javascript\nconst x = 10;\n\`\`\``;
        
        let index = 0;
        const interval = setInterval(() => {
            if (index < markdownResponse.length) {
                const chunk = markdownResponse.slice(0, index + 5);
                aiAssistView.addPromptResponse(chunk, false);
                index += 5;
            } else {
                clearInterval(interval);
                aiAssistView.addPromptResponse(markdownResponse, true);
            }
        }, 50);
    }
});
```

### Pattern 3: Custom Toolbar with Actions

```typescript
const aiAssistView: AIAssistView = new AIAssistView({
    responseToolbarSettings: {
        items: [
            { type: 'Button', iconCss: 'e-icons e-copy', tooltip: 'Copy' },
            { type: 'Button', iconCss: 'e-icons e-assist-like', tooltip: 'Like' },
            { type: 'Button', iconCss: 'e-icons e-assist-dislike', tooltip: 'Dislike' }
        ],
        itemClicked: (args: ToolbarItemClickedEventArgs) => {
            if (args.item.iconCss.includes('copy')) {
                // Copy response to clipboard
                const responseText = aiAssistView.prompts[args.dataIndex].response;
                navigator.clipboard.writeText(responseText);
            } else if (args.item.iconCss.includes('like')) {
                console.log('User liked the response');
            }
        }
    }
});
```

### Pattern 4: Chain of Thoughts (Streaming Reasoning)

```typescript
import { AIAssistView, PromptRequestEventArgs } from '@syncfusion/ej2-interactive-chat';

const aiAssistView: AIAssistView = new AIAssistView({
    showReasoning: true,
    showToolCalls: true,
    reasoningEffort: 'medium',
    promptRequest: (args: PromptRequestEventArgs) => {
        setTimeout(() => {
            aiAssistView.addPromptResponse('Ship the bug fix first, then refactor behind tests.', true, {
                reasoning: '- The bug fix is small and blocks users.\n- A refactor carries more risk before the fix is verified.',
                reasoningDurationMs: 3200
            });
        }, 1000);
    }
});
aiAssistView.appendTo('#aiAssistView');
```

### Pattern 5: Generative UI (Interactive Tool Cards)

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const aiAssistView: AIAssistView = new AIAssistView({
    promptRequest: onPromptRequest
});

// Register a tool BEFORE it's referenced in any response; toolName must be unique
aiAssistView.registerToolUI({
    toolName: 'weather-card',
    template: (props: any) => `
        <div class="e-card">
            <div class="e-card-header-title">${props.location}</div>
            <div class="e-card-sub-title">${props.temperature}</div>
        </div>
    `
});

function onPromptRequest(args: any) {
    setTimeout(() => {
        // Mix text and tool blocks in a single response
        aiAssistView.addPromptResponse({
            blocks: [
                { blockType: 'text', content: 'Here is the forecast:' },
                { blockType: 'tool', toolName: 'weather-card', props: { location: 'New York', temperature: '1°C / -4°C' } }
            ]
        });
    }, 1000);
}

aiAssistView.appendTo('#aiAssistView');
```

### Pattern 6: File Attachments

```typescript
const aiAssistView: AIAssistView = new AIAssistView({
    enableAttachments: true,
    attachmentSettings: {
        allowedFileTypes: '.pdf,.docx,.txt,.jpg,.png',
        maxFileSize: 5242880, // 5MB
        maximumCount: 3,
        saveUrl: 'https://your-api.com/upload',
        removeUrl: 'https://your-api.com/remove'
    },
    promptRequest: (args: PromptRequestEventArgs) => {
        console.log('Attached files:', args.attachedFiles);
        // Process prompt with attached files
        aiAssistView.addPromptResponse('Received your prompt with attachments');
    }
});
```

### Pattern 7: Regenerate Responses

```typescript
import { AIAssistView, PromptRequestEventArgs, PromptModel } from '@syncfusion/ej2-interactive-chat';

let promptsData: PromptModel[] = [
    { prompt: "What is AI?", response: "AI stands for Artificial Intelligence..." }
];

const regenerateResponses: string[] = [
    "AI, or Artificial Intelligence, refers to the simulation of human intelligence in machines.",
    "Artificial Intelligence is the development of computer systems that perform human-like tasks."
];

const aiAssistView: AIAssistView = new AIAssistView({
    prompts: promptsData,
    responseToolbarSettings: {
        // e-assist-regenerate enables the built-in regenerate button
        items: [
            { type: 'Button', iconCss: 'e-icons e-assist-copy', tooltip: 'Copy' },
            { type: 'Button', iconCss: 'e-icons e-assist-regenerate', tooltip: 'Regenerate' }
        ]
    },
    promptRequest: (args: PromptRequestEventArgs) => {
        // Regenerate re-fires promptRequest with the existing prompt text
        setTimeout(() => {
            const response = regenerateResponses[Math.floor(Math.random() * regenerateResponses.length)];
            aiAssistView.addPromptResponse(response);
        }, 1000);
    }
});
```

### Pattern 8: Text to Speech (Read Aloud)

```typescript
import { AIAssistView, PromptRequestEventArgs, PromptModel } from '@syncfusion/ej2-interactive-chat';

const promptsData: PromptModel[] = [
    { prompt: "What is AI?", response: "AI stands for Artificial Intelligence..." }
];

const aiAssistView: AIAssistView = new AIAssistView({
    prompts: promptsData,
    responseToolbarSettings: {
        // e-assist-audio enables the built-in Read Aloud button
        items: [
            { type: 'Button', iconCss: 'e-icons e-assist-audio', tooltip: 'Read Aloud' },
            { type: 'Button', iconCss: 'e-icons e-assist-like', tooltip: 'Like' }
        ]
    },
    textToSpeechSettings: {
        language: 'en-US',
        speechPitch: 1,
        speechRate: 1,
        volume: 1
    },
    promptRequest: (args: PromptRequestEventArgs) => {
        setTimeout(() => {
            aiAssistView.addPromptResponse('This response can be read aloud via the toolbar.');
        }, 1000);
    }
});
```

### Pattern 9: Response Metrics (Duration and Token Usage)

The values come from your application, passed in the `details` argument of `addPromptResponse`. See [telemetry.md](references/telemetry.md).

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

const aiAssistView: AIAssistView = new AIAssistView({
    showResponseMetrics: true,
    promptRequest: () => {
        setTimeout(() => {
            aiAssistView.addPromptResponse('Response metrics show how long this answer took and how many tokens it used.', true, {
                usage: { inputTokens: 120, cachedInputTokens: 0, outputTokens: 48, reasoningTokens: 0 },
                timing: { durationMs: 1250, ttftMs: 320, streamMs: 930 }
            });
        }, 1000);
    }
});

aiAssistView.appendTo('#aiAssistView');
```

### Pattern 11: Connectors and Skills in the Prompt

The `@` menu lists `connectors` and the `/` menu lists `skills`. The `promptRequest` event receives the ids of the mentioned items in `args.mentions`. See [connectors-and-skills.md](references/connectors-and-skills.md).

```typescript
import { AIAssistView, Connector, PromptRequestEventArgs, Skill } from '@syncfusion/ej2-interactive-chat';

const connectors: Connector[] = [
    { id: 'docs-search', name: 'Docs search', description: 'Searches the product documentation', status: 'connected', enabled: true, tools: [] }
];

const skills: Skill[] = [
    { id: 'summarize', name: 'Summarize', description: 'Summarizes the conversation', instructions: 'Summarize the conversation in five bullet points.' }
];

const aiAssistView: AIAssistView = new AIAssistView({
    connectors: connectors,
    skills: skills,
    promptPlaceholder: "Type '@' for connectors or '/' for skills...",
    promptRequest: (args: PromptRequestEventArgs): void => {
        console.log('Mentioned:', args.mentions);
    }
});

aiAssistView.appendTo('#aiAssistView');
```

### Pattern 13: Response Animation Template (Loading Indicator)

```typescript
import { AIAssistView, PromptRequestEventArgs } from '@syncfusion/ej2-interactive-chat';
import { enableRipple } from '@syncfusion/ej2-base';

enableRipple(true);

const aiAssistView: AIAssistView = new AIAssistView({
    responseAnimationTemplate: responseAnimationContent,
    // Returning a Promise keeps the animation visible until the response is added
    promptRequest: (args: PromptRequestEventArgs) => {
        return new Promise<void>((resolve: () => void) => {
            setTimeout(() => {
                const defaultResponse = 'For real-time prompt processing, connect the AIAssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services.';
                aiAssistView.addPromptResponse(defaultResponse);
                resolve();
            }, 2000);
        });
    }
});

aiAssistView.appendTo('#aiAssistView');

function responseAnimationContent() {
    return `<div class="assistview-loading-status">
                <div class="assistview-grid-icon">
                    <span></span><span></span><span></span>
                    <span></span><span></span><span></span>
                    <span></span><span></span><span></span>
                </div>
                <span class="assistview-loading-label">Generating</span>
            </div>`;
}
```

### Pattern 14: Toolbar Item Alignment

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';
import { enableRipple } from '@syncfusion/ej2-base';

enableRipple(true);

// Use the `align` property on a toolbar item to position it within the toolbar
// (supported values: 'Left', 'Center', 'Right'; default is 'Left').
const aiAssistView: AIAssistView = new AIAssistView({
    toolbarSettings: {
        items: [ { iconCss: 'e-icons e-refresh', align: 'Right' } ],
    },
    promptRequest: () => {
        setTimeout(() => {
            aiAssistView.addPromptResponse('For real-time prompt processing, connect the AIAssistView component to your preferred AI service, such as OpenAI or Azure Cognitive Services.');
        }, 1000);
    }
});

aiAssistView.appendTo('#aiAssistView');
```

---

## Key Properties Quick Reference

| Property | Type | Description |
|----------|------|-------------|
| `prompts` | `PromptModel[]` | Collection of prompt-response pairs |
| `promptSuggestions` | `string[]` | Array of suggested prompts |
| `promptRequest` | `Event` | Event triggered when user submits a prompt |
| `enableStreaming` | `boolean` | Enable response streaming |
| `enableAttachments` | `boolean` | Enable file attachment functionality |
| `views` | `AssistViewModel[]` | Custom view configurations |
| `toolbarSettings` | `ToolbarSettingsModel` | Header toolbar configuration |
| `footerToolbarSettings` | `FooterToolbarSettingsModel` | Footer toolbar configuration |
| `responseToolbarSettings` | `ResponseToolbarSettingsModel` | Response toolbar configuration |
| `promptToolbarSettings` | `PromptToolbarSettingsModel` | Prompt toolbar configuration |
| `bannerTemplate` | `string \| Function` | Custom banner template |
| `promptItemTemplate` | `string \| Function` | Custom prompt item template |
| `responseItemTemplate` | `string \| Function` | Custom response item template |
| `responseAnimationTemplate` | `string \| Function` | Custom loading indicator or animation shown while a response is being generated; visible until `addPromptResponse` is called and any `Promise` returned by `promptRequest` resolves |
| `speechToTextSettings` | `SpeechToTextSettingsModel` | Speech-to-text configuration |
| `textToSpeechSettings` | `TextToSpeechSettingsModel` | Text-to-speech configuration (`language`, `speechPitch`, `speechRate`, `volume`, `voice`, `inputText`) |
| `showReasoning` | `boolean` | Shows the reasoning summary above the answer (default `true`) |
| `reasoningEffort` | `string` | Reasoning effort of reasoning models: `minimal`, `low`, `medium` or `high` (default `null`) |
| `showToolCalls` | `boolean` | Shows tool calls as cards in the response (default `true`) |
| `showResponseMetrics` | `boolean` | Shows the response duration and token usage under each response (default `true`) |
| `registerToolUI` | `Method` | Registers a generative UI tool (`toolName`, `template`, optional `handler`) so it can be rendered via a `tool` block |
| `addPromptResponse(response, isFinalUpdate?, details?)` | `Method` | Adds a response; the optional `ResponseDetails` argument supplies `reasoning`, `reasoningDurationMs`, `sources`, `suggestions`, `usage` (`inputTokens`, `cachedInputTokens`, `outputTokens`, `reasoningTokens`, `toolCalls`), `timing`, and `status` |
| `mentionSelect` | `Event` | Triggered when a user selects an item from the mention suggestion popup (event args expose the selected `itemData`) |
