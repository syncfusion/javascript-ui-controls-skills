# Audio

The `audioExtension` registers the `audio` block node and the `audioInline` inline node for embedding audio players, with alignment, text wrapping, captions, and playback options.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Node attributes](#node-attributes)
- [Configure audio options](#configure-audio-options)
- [Commands](#commands)
- [Keyboard shortcut](#keyboard-shortcut)
- [Input rules](#input-rules)
- [API references](#api-references)
  - [AudioOptions](#audiooptions)
  - [InsertAudioPayload](#insertaudiopayload)
  - [UpdateAudioPayload](#updateaudiopayload)
  - [UpdateAudioPlaybackOptionsPayload](#updateaudioplaybackoptionspayload)
  - [AudioStorage](#audiostorage)
  - [AudioUIContribution](#audiouicontribution)
  - [Audio types](#audio-types)

## Register the extension

The audio extension is not part of the basic preset.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, audioExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, audioExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Node attributes

Both nodes share the same attributes.

| Attribute | Description |
|-----------|-------------|
| `src` | URL of the audio source. Defaults to `''`. |
| `title` | Title of the audio. Defaults to `''`. |
| `start` | Start time in seconds. Defaults to `0`. |
| `display` | `block` or `inline`. Defaults to `block` for `audio` and `inline` for `audioInline`. |
| `align` | `left`, `center`, `right`, or `none`. Defaults to `none`. |
| `wrap` | `left`, `right`, or `none`. Defaults to `none`. |
| `caption` | Whether a caption is shown. Defaults to `false`. |
| `controls` | Shows the player controls. Defaults to `true`. |
| `autoplay` | Starts playback automatically. Defaults to `false`. |
| `loop` | Loops playback. Defaults to `false`. |
| `muted` | Starts muted. Defaults to `false`. |
| `preload` | `none`, `metadata`, or `auto`. Defaults to `metadata`. |

## Configure audio options

| Option | Description | Default |
|--------|-------------|---------|
| `allowBase64` | Allows `data:audio/*;base64` sources. | `true` |
| `saveFormat` | How local files are stored: `'blob'` (blob URL) or `'base64'` (data URL, only when `allowBase64` is `true`). | `'blob'` |
| `display` | Default display mode. | `'block'` |
| `align` | Default alignment. | `'none'` |
| `wrap` | Default text wrapping. | `'none'` |
| `preload` | Default preload behavior. | `'metadata'` |
| `addNodeView` | Returns node view UI contributions keyed by node name. Only the `audio` key (block audio) is used. | - |

Use `.configure()` to apply custom settings:

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, audioExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        audioExtension.configure({
            allowBase64: false,
            preload: 'none'
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Commands

Audio commands operate on the selected audio node, except `insertAudio`.

| Command | Description |
|---------|-------------|
| `insertAudio(payload)` | Inserts an audio node. Accepts an [`InsertAudioPayload`](#insertaudiopayload) or an array of payloads. Not executable when a source is rejected or the array is empty. |
| `removeAudio()` | Removes the selected audio. |
| `updateAudio({ src?, title? })` | Updates the source or title. A `#t=` fragment in `src` sets `start`. |
| `setAudioAlign({ align })` | Sets the alignment (`left`, `center`, `right`, `none`). Clears `wrap`. |
| `setAudioWrap({ wrap })` | Sets text wrapping (`left`, `right`, `none`). Clears `align` when `wrap` is not `none`. |
| `setAudioDisplay({ display })` | Converts the audio to `block` or `inline`. |
| `toggleAudioCaption({ caption? })` | Toggles the caption. Inline audio is promoted to block first. |
| `updateAudioPlaybackOptions(payload)` | Updates playback options. Pass `null` to reset an option to its default. |

```ts
editor.commands.insertAudio({ src: 'https://example.com/podcast.mp3', title: 'Episode 1' });

editor.commands.setAudioAlign({ align: 'center' });
editor.commands.toggleAudioCaption({ caption: 'Episode 1' });
editor.commands.updateAudioPlaybackOptions({ loop: true, preload: null });
```

## Keyboard shortcut

The extension defines no keyboard shortcuts. Pressing <kbd>Enter</kbd> without modifiers inside a block audio caption is handled by the extension's plugin.

## Input rules

The extension defines no input rules.

## API references

This section documents the audio-related public API surface — extension options, command payloads, and other types specific to these nodes.

### AudioOptions

`AudioOptions` — options for the Audio extension.

| Property | Type | Description |
|----------|------|-------------|
| `allowBase64` | `boolean` | Allows base64 data URLs as sources. |
| `saveFormat` | `AudioSaveFormatType` | Storage format for local files. |
| `display` | `AudioDisplayMode` | Default display mode. |
| `align` | `AudioAlign` | Default alignment. |
| `wrap` | `AudioWrap` | Default text wrapping. |
| `preload` | `AudioPreload` | Default preload behavior. |
| `addNodeView` | `() => Record<string, AudioUINodeViewFactory>` | Returns node view UI factories keyed by node name. |

### InsertAudioPayload

`InsertAudioPayload` — payload for `insertAudio`.

| Property | Type | Description |
|----------|------|-------------|
| `src` | `string` | Audio source URL. Required. |
| `title` | `string` | Title. |
| `display` | `AudioDisplayMode` | Display mode. |
| `align` | `AudioAlign` | Alignment. |
| `wrap` | `AudioWrap` | Text wrapping. |
| `caption` | `string` | Caption text. |
| `controls` | `boolean` | Shows player controls. |
| `autoplay` | `boolean` | Starts playback automatically. |
| `loop` | `boolean` | Loops playback. |
| `muted` | `boolean` | Starts muted. |
| `preload` | `AudioPreload` | Preload behavior. |
| `start` | `number` | Start time in seconds. |

### UpdateAudioPayload

`UpdateAudioPayload` — payload for `updateAudio`.

| Property | Type | Description |
|----------|------|-------------|
| `src` | `string` | New source URL. |
| `title` | `string` | New title. |

### UpdateAudioPlaybackOptionsPayload

`UpdateAudioPlaybackOptionsPayload` — payload for `updateAudioPlaybackOptions`. Pass `null` to reset an option to its default.

| Property | Type | Description |
|----------|------|-------------|
| `controls` | `boolean \| null` | Shows player controls. |
| `autoplay` | `boolean \| null` | Starts playback automatically. |
| `loop` | `boolean \| null` | Loops playback. |
| `muted` | `boolean \| null` | Starts muted. |
| `preload` | `AudioPreload \| null` | Preload behavior. |
| `start` | `number \| null` | Start time in seconds. |

### AudioStorage

`AudioStorage` — runtime storage read as `editor.storage.audio`.

| Property | Type | Description |
|----------|------|-------------|
| `allowBase64` | `boolean` | Whether base64 sources are allowed. |
| `saveFormat` | `AudioSaveFormatType` | The effective save format. `'base64'` only when `allowBase64` is `true`; otherwise `'blob'`. |

### AudioUIContribution

`AudioUIContribution` — UI element returned by an `AudioUINodeViewFactory`, which receives `(attrs, view, getPos)`.

| Property | Type | Description |
|----------|------|-------------|
| `dom` | `HTMLElement` | Element added to the node view. |
| `placement` | `'top-right'` | Optional placement of the element. |
| `onUploadState` | `(state: UploadState) => void` | Optional callback for upload progress updates. |

### Audio types

| Type | Values |
|------|--------|
| `AudioSaveFormatType` | `'blob'`, `'base64'` |
| `AudioDisplayMode` | `'block'`, `'inline'` |
| `AudioAlign` | `'left'`, `'center'`, `'right'`, `'none'` |
| `AudioWrap` | `'left'`, `'right'`, `'none'` |
| `AudioPreload` | `'none'`, `'metadata'`, `'auto'` |

The payload types `SetAudioAlignPayload`, `SetAudioWrapPayload`, `SetAudioDisplayPayload`, and `AudioCaptionPayload` carry the single property shown in the [Commands](#commands) table.
