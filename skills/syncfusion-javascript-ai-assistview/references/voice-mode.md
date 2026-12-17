# Voice Mode

## Table of Contents
- [Overview](#overview)
- [Enabling Voice Mode](#enabling-voice-mode)
- [Speech Settings](#speech-settings)
- [Custom Speech Adapter](#custom-speech-adapter)
- [Starting and Stopping](#starting-and-stopping)
- [Tracking Voice Mode](#tracking-voice-mode)
- [Edge Cases and Restrictions](#edge-cases-and-restrictions)
- [Best Practices](#best-practices)
- [Summary](#summary)

This guide covers the live voice conversation of the AI AssistView: the assistant listens, sends what the user said after a pause, answers aloud, and listens again. For speech recognition and speech synthesis on their own, see [speech-to-text.md](speech-to-text.md) and [text-to-speech.md](text-to-speech.md).

---

## Overview

Voice mode is configured through the `voiceSettings` property. It uses the browser's Web Speech API (speech recognition and `speechSynthesis`) unless a custom `adapter` is supplied. It is started from a voice button in the prompt input, or with the `startVoiceMode` method.

---

## Enabling Voice Mode

Set `voiceSettings.enable` to `true` to show the voice mode button in the prompt input. It is `false` by default.

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

let aiAssistView: AIAssistView = new AIAssistView({
    voiceSettings: {
        enable: true
    }
});
aiAssistView.appendTo('#aiAssistView');
```

---

## Speech Settings

All options are children of `voiceSettings`.

| Property | Type | Default | Description |
|---|---|---|---|
| `enable` | `boolean` | `false` | Shows the voice mode button in the prompt input. |
| `language` | `string` | `''` | BCP 47 language of recognition and speech. Empty uses the browser language. |
| `speechRate` | `number` | `1` | Speech rate, from 0.1 to 10. |
| `speechPitch` | `number` | `1` | Speech pitch, from 0 to 2. |
| `voiceName` | `string` | `''` | Name of a `speechSynthesis` voice. Empty uses the default voice of the language. |
| `silenceTimeout` | `number` | `1200` | Pause in milliseconds after which the recognized speech is sent. |
| `allowBargeIn` | `boolean` | `false` | Speaking while the assistant talks interrupts it. Use with headphones. |
| `adapter` | `VoiceAdapter` | `null` | Custom speech adapter. When `null`, the browser's Web Speech API is used. |

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

let aiAssistView: AIAssistView = new AIAssistView({
    voiceSettings: {
        enable: true,
        language: 'en-US',
        speechRate: 1.1,
        speechPitch: 1,
        voiceName: '',
        silenceTimeout: 1500,
        allowBargeIn: false
    }
});
aiAssistView.appendTo('#aiAssistView');
```

---

## Custom Speech Adapter

`adapter` takes a `VoiceAdapter` object, for example to use a realtime speech service. The adapter defines `supported`, `listen`, `stopListening`, `speak` and `stopSpeaking`.

```typescript
import { AIAssistView, VoiceAdapter } from '@syncfusion/ej2-interactive-chat';

let adapter: VoiceAdapter = {
    supported: (): boolean => true,
    listen: (handlers): void => { /* start recording; call handlers.onPartial, handlers.onEnd or handlers.onError */ },
    stopListening: (): void => { /* stop recording */ },
    speak: (text: string, onEnd: () => void): void => { /* play the text, then call onEnd */ },
    stopSpeaking: (): void => { /* stop playback */ }
};

let aiAssistView: AIAssistView = new AIAssistView({
    voiceSettings: { enable: true, adapter: adapter }
});
aiAssistView.appendTo('#aiAssistView');
```

`listen` receives `VoiceListenHandlers`: `onPartial(text)` for recognized text, `onEnd()` when recognition stops, and `onError(code)` with `not-allowed`, `unsupported` or another recognizer code.

---

## Starting and Stopping

The `startVoiceMode` method starts a voice conversation, and the `stopVoiceMode` method ends it. Users can also start and stop it from the voice button.

```typescript
import { AIAssistView } from '@syncfusion/ej2-interactive-chat';

let aiAssistView: AIAssistView = new AIAssistView({
    voiceSettings: { enable: true }
});
aiAssistView.appendTo('#aiAssistView');

aiAssistView.startVoiceMode();
aiAssistView.stopVoiceMode();
```

`startVoiceMode` does nothing unless `voiceSettings.enable` is `true`. It switches the view to the chat view before it starts.

---

## Tracking Voice Mode

The `voiceModeChange` event fires when voice mode starts or ends.

| Event | Arguments | Description |
|---|---|---|
| `voiceModeChange` | `AssistEventArgs` with `payload.active` (`boolean`) | `true` when voice mode starts, `false` when it ends. |

```typescript
import { AIAssistView, AssistEventArgs } from '@syncfusion/ej2-interactive-chat';

let aiAssistView: AIAssistView = new AIAssistView({
    voiceSettings: { enable: true },
    voiceModeChange: (args: AssistEventArgs): void => {
        console.log('Voice mode active:', args.payload.active);
    }
});
aiAssistView.appendTo('#aiAssistView');
```

---

## Edge Cases and Restrictions

- Voice mode is off unless `voiceSettings.enable` is `true`. `startVoiceMode` has no effect when it is off.
- `stopVoiceMode` ends voice mode whether or not it was started by a button or by `startVoiceMode`.
- With `allowBargeIn` set to `true` and no headphones, speaker output can trigger the interruption.
- An empty `language` uses the browser language. The source comment says `en-US` is used only when the browser reports no language.
- Voice mode depends on the browser's speech support. Use `adapter.supported()` to check a custom adapter; without an adapter, check the Web Speech API in the browser.

---

## Best Practices

- Enable voice mode only when your users need it, and check the microphone permission in your application flow.
- Use `allowBargeIn` only with headphones.
- Set `silenceTimeout` to a value that suits the pace of your users; a short value sends partial sentences.
- Use `voiceModeChange` to update your own UI, such as a status indicator.
- Set `language` explicitly for a known audience, rather than relying on the browser language.

---

## Summary

**Key Concepts:**
- `voiceSettings.enable` (default `false`) shows the voice mode button
- Recognition and speech options: `language`, `speechRate`, `speechPitch`, `voiceName`, `silenceTimeout`, `allowBargeIn`, `adapter`
- `startVoiceMode()` and `stopVoiceMode()` control a conversation from code
- `voiceModeChange` reports `payload.active`
