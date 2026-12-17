# Video

The `videoExtension` registers the `video` block node and the `videoInline` inline node for embedding HTML5 and YouTube videos, with resizing, alignment, text wrapping, captions, and playback options.

## Table of Contents

- [Register the extension](#register-the-extension)
- [Node attributes](#node-attributes)
- [Configure video options](#configure-video-options)
- [Commands](#commands)
- [Keyboard shortcut](#keyboard-shortcut)
- [Input rules](#input-rules)
- [API references](#api-references)
  - [VideoOptions](#videooptions)
  - [VideoResizeOptions](#videoresizeoptions)
  - [InsertVideoPayload](#insertvideopayload)
  - [UpdateVideoPayload](#updatevideopayload)
  - [UpdateVideoPlaybackOptionsPayload](#updatevideoplaybackoptionspayload)
  - [Video types](#video-types)

## Register the extension

The video extension is not part of the basic preset.

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, videoExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [basicExtensions, videoExtension]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

## Node attributes

Both nodes share the same attributes.

| Attribute | Description |
|-----------|-------------|
| `src` | URL of the video source. Defaults to `''`. |
| `sourceType` | Source type, for example `html5` or `youtube`. Defaults to `html5`. |
| `start` | Start time in seconds. Defaults to `0`. |
| `title` | Title of the video. Defaults to `''`. |
| `width` | Width in pixels. Defaults to `null`. |
| `height` | Height in pixels. Defaults to `null`. |
| `display` | `block` or `inline`. Defaults to `block` for `video` and `inline` for `videoInline`. |
| `align` | `left`, `center`, `right`, or `none`. Defaults to `none`. |
| `wrap` | `left`, `right`, or `none`. Defaults to `none`. |
| `caption` | Whether a caption is shown. Defaults to `false`. |
| `controls` | Shows the player controls. Defaults to `true`. |
| `autoplay` | Starts playback automatically. Defaults to `false`. |
| `loop` | Loops playback. Defaults to `false`. |
| `muted` | Starts muted. Defaults to `false`. |
| `attributes` | Custom attributes stored as a string. Defaults to `''`. |

## Configure video options

| Option | Description | Default |
|--------|-------------|---------|
| `htmlAttributes` | Custom HTML attributes applied to the video element. | `{}` |
| `display` | Default display mode. | `'block'` |
| `align` | Default alignment. | `'none'` |
| `wrap` | Default text wrapping. | `'none'` |
| `preload` | Default preload behavior (`none`, `metadata`, or `auto`). | `'metadata'` |
| `sourceTypes` | Source types that can be inserted. | `['html5', 'youtube']` |
| `resize` | Resize behavior, or `false` to disable. See [VideoResizeOptions](#videoresizeoptions). | `{ enabled: true, alwaysPreserveAspectRatio: true }` |
| `addNodeView` | Returns node view UI contributions keyed by node name. | - |

Use `.configure()` to apply custom settings:

```html
<div id="editor"></div>
```

```ts
import { HeadlessEditor, basicExtensions, videoExtension } from '@syncfusion/ej2-headless-editor';

const editor = HeadlessEditor.create({
    extensions: [
        basicExtensions,
        videoExtension.configure({
            preload: 'none',
            resize: { enabled: true, minWidth: 200, directions: ['bottom-right'] }
        })
    ]
});
editor.mount(document.getElementById('editor') as HTMLElement);
```

Image resizing uses the same engine. See [image.md](image.md) for `ResizableNodeView`.

## Commands

Video commands operate on the selected video node, except `insertVideo`.

| Command | Description |
|---------|-------------|
| `insertVideo(payload)` | Inserts a video. Accepts an [`InsertVideoPayload`](#insertvideopayload) or an array of payloads. |
| `removeVideo()` | Removes the selected video. |
| `updateVideo({ src?, title?, attributes? })` | Updates the source, title, or custom attributes. |
| `setVideoDimension({ width?, height? })` | Sets the size in pixels. `null` clears a dimension. |
| `setVideoAlign({ align })` | Sets the alignment (`left`, `center`, `right`, `none`). |
| `setVideoWrap({ wrap })` | Sets text wrapping (`left`, `right`, `none`). |
| `setVideoDisplay({ display })` | Converts the video to `block` or `inline`. |
| `toggleVideoCaption({ caption? })` | Toggles the caption. Uses `Insert caption` when no text is given. |
| `updateVideoPlaybackOptions(payload)` | Updates playback options. Pass `null` to reset an option to its default. |

```ts
editor.commands.insertVideo({
    src: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',
    sourceType: 'youtube',
    width: 560
});

editor.commands.setVideoDimension({ width: 480, height: 270 });
editor.commands.updateVideoPlaybackOptions({ autoplay: true, muted: true });
```

## Keyboard shortcut

The extension defines no keyboard shortcuts.

## Input rules

The extension defines no input rules.

## API references

This section documents the video-related public API surface — extension options, command payloads, and other types specific to these nodes.

### VideoOptions

`VideoOptions` — options for the Video extension.

| Property | Type | Description |
|----------|------|-------------|
| `htmlAttributes` | `Record<string, string>` | HTML attributes applied to the video element. |
| `display` | `VideoDisplayMode` | Default display mode. |
| `align` | `VideoAlign` | Default alignment. |
| `wrap` | `VideoWrap` | Default text wrapping. |
| `resize` | `VideoResizeOptions \| false` | Resize configuration, or `false` to disable. |
| `preload` | `'none' \| 'metadata' \| 'auto'` | Default preload behavior. |
| `sourceTypes` | `ReadonlyArray<string>` | Source types that can be inserted. |
| `addNodeView` | `() => Record<string, VideoUINodeViewFactory>` | Returns node view UI factories keyed by node name. |

### VideoResizeOptions

`VideoResizeOptions` — resize behavior of the video node views.

| Property | Type | Description |
|----------|------|-------------|
| `enabled` | `boolean` | Enables resize handles. |
| `directions` | `Array<'top-left' \| 'top-right' \| 'bottom-left' \| 'bottom-right'>` | Directions to render handles for. |
| `minWidth` | `number` | Minimum width in pixels. |
| `minHeight` | `number` | Minimum height in pixels. |
| `alwaysPreserveAspectRatio` | `boolean` | Keeps the aspect ratio while resizing. |

### InsertVideoPayload

`InsertVideoPayload` — payload for `insertVideo`.

| Property | Type | Description |
|----------|------|-------------|
| `src` | `string` | Video source URL. Required. |
| `sourceType` | `string` | Source type, for example `html5` or `youtube`. Required. |
| `title` | `string` | Title. |
| `display` | `VideoDisplayMode` | Display mode. |
| `align` | `VideoAlign` | Alignment. |
| `wrap` | `VideoWrap` | Text wrapping. |
| `width` | `number` | Width in pixels. |
| `height` | `number` | Height in pixels. |
| `caption` | `string \| boolean` | Caption text, or `true` to enable a caption. |
| `controls` | `boolean` | Shows player controls. |
| `autoplay` | `boolean` | Starts playback automatically. |
| `loop` | `boolean` | Loops playback. |
| `muted` | `boolean` | Starts muted. |
| `start` | `number` | Start time in seconds. |
| `attributes` | `Record<string, string>` | Custom attributes. |

### UpdateVideoPayload

`UpdateVideoPayload` — payload for `updateVideo`.

| Property | Type | Description |
|----------|------|-------------|
| `src` | `string` | New source URL. |
| `title` | `string` | New title. |
| `attributes` | `Record<string, string>` | Custom attributes. |

### UpdateVideoPlaybackOptionsPayload

`UpdateVideoPlaybackOptionsPayload` — payload for `updateVideoPlaybackOptions`. Pass `null` to reset an option to its default.

| Property | Type | Description |
|----------|------|-------------|
| `controls` | `boolean \| null` | Shows player controls. |
| `autoplay` | `boolean \| null` | Starts playback automatically. |
| `loop` | `boolean \| null` | Loops playback. |
| `muted` | `boolean \| null` | Starts muted. |
| `start` | `number \| null` | Start time in seconds (YouTube). |

### Video types

| Type | Values |
|------|--------|
| `VideoDisplayMode` | `'block'`, `'inline'` |
| `VideoAlign` | `'left'`, `'center'`, `'right'`, `'none'` |
| `VideoWrap` | `'left'`, `'right'`, `'none'` |
| `VideoSourceType` | `'html5'`, `'youtube'`, `'vimeo'`, `'twitch'` |

Vimeo and Twitch sources render, but only `html5` and `youtube` are insertable by default.
