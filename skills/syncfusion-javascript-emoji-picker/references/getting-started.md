# Getting started in Syncfusion JavaScript Emoji Picker

The Syncfusion JavaScript Emoji Picker renders a button. The button opens a popup with a palette of emojis and characters. This guide explains how to set up the control in a Vite project, in the TypeScript form or the ES module form, and in an ES5 page that uses global script tags.

## Table of contents

- [Prerequisites](#prerequisites)
- [Create a TypeScript application](#create-a-typescript-application)
- [Create an ES module (JavaScript) application](#create-an-es-module-javascript-application)
- [Install the Emoji Picker package](#install-the-emoji-picker-package)
- [Add the theme CSS](#add-the-theme-css)
- [Add the Emoji Picker in the TypeScript form](#add-the-emoji-picker-in-the-typescript-form)
- [Add the Emoji Picker in the ES module form](#add-the-emoji-picker-in-the-es-module-form)
- [Run the application](#run-the-application)
- [Use the ES5 form with script tags](#use-the-es5-form-with-script-tags)
- [Built-in emoji set or custom items](#built-in-emoji-set-or-custom-items)
- [Register a license key](#register-a-license-key)
- [API references](#api-references)

## Prerequisites

- Node.js `24.13.0` or higher, which includes npm.
- This guide uses Vite as the bundler and development server.
- Install the Syncfusion packages. Syncfusion JavaScript controls are published on the [npm registry](https://www.npmjs.com/~syncfusionorg).

## Create a TypeScript application

Run the following command to create a TypeScript project.

```bash
npm create vite@latest my-app -- --template vanilla-ts
```

When the prompt asks to install and start the app, select **No**. The Syncfusion packages are not installed yet. Then go to the project folder and install the base dependencies.

```bash
cd my-app
npm install
```

## Create an ES module (JavaScript) application

To use plain JavaScript modules instead, run the following command.

```bash
npm create vite@latest my-app -- --template vanilla
```

The `vanilla` template uses `.js` files. The `import` statements are the same ES module syntax as in the TypeScript form. Only the type annotations are left out.

## Install the Emoji Picker package

Install the Emoji Picker package from npm. Both the TypeScript form and the ES module form use this package.

```bash
npm install @syncfusion/ej2-emoji-picker
```

The package name is `@syncfusion/ej2-emoji-picker`. Import every name from this package. The package provides `EmojiPicker` and the TypeScript types for its items, events, and event arguments.

## Add the theme CSS

Install a theme package. The examples use the Fluent 2 theme, which the Syncfusion JavaScript documentation uses for the Emoji Picker.

```bash
npm install @syncfusion/ej2-fluent2-theme
```

Remove the default styles that Vite adds, and then add the Emoji Picker styles to `src/style.css`:

```css
@import '../node_modules/@syncfusion/ej2-fluent2-theme/styles/emoji-picker/index.css';
```

The `emoji-picker/index.css` file loads the styles that the Emoji Picker needs. Other Syncfusion themes are available from the theme packages. For theme options, see the Syncfusion theme documentation.

## Add the Emoji Picker in the TypeScript form

Create the HTML page at the project root, `index.html`. The page needs a container element for the Emoji Picker.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Syncfusion JavaScript Emoji Picker</title>
</head>
<body>
  <div id="emoji-picker"></div>
  <script type="module" src="/src/main.ts"></script>
</body>
</html>
```

Replace the content of `src/main.ts` with the following code. The file imports the style file, the `EmojiPicker` class, and renders the control.

```ts
import './style.css';
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

// Initializes the Emoji Picker control.
const emojiPicker: EmojiPicker = new EmojiPicker();

// Renders the Emoji Picker button in the container element.
emojiPicker.appendTo('#emoji-picker');
```

The `EmojiPicker` class is used as a value here, so it is a normal import. Type-only names, such as `EmojiPickerItemModel` and the event argument interfaces, must use `import type` in TypeScript code. Other reference pages show this.

## Add the Emoji Picker in the ES module form

In the ES module form, the same code runs without type annotations. Use the `vanilla` template from the previous section. Replace the content of `src/main.js` with the following code.

```js
import './style.css';
import { EmojiPicker } from '@syncfusion/ej2-emoji-picker';

// Initializes the Emoji Picker control.
const emojiPicker = new EmojiPicker();

// Renders the Emoji Picker button in the container element.
emojiPicker.appendTo('#emoji-picker');
```

In `index.html`, change the script source to `/src/main.js`:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Syncfusion JavaScript Emoji Picker</title>
</head>
<body>
  <div id="emoji-picker"></div>
  <script type="module" src="/src/main.js"></script>
</body>
</html>
```

## Run the application

Start the development server with the following command.

```bash
npm run dev
```

Open the address that Vite shows. The page renders the Emoji Picker button. Select the button to open the palette.

## Use the ES5 form with script tags

The ES5 form does not use a bundler. It loads the scripts from the Syncfusion CDN and creates the control with the global `ej.emojipicker` namespace. Use this form only for pages that cannot use ES modules.

The following page loads the dependencies, the Emoji Picker script, and the Fluent 2 styles. The version in the URLs is the version used in the Syncfusion documentation. Replace it with the version that matches your installed packages.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Essential JS 2 - Emoji Picker</title>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
    <link href="https://cdn.syncfusion.com/ej2/36.1.1/fluent2.css" rel="stylesheet" />
    <script src="https://cdn.syncfusion.com/ej2/36.1.1/dist/ej2.min.js" type="text/javascript"></script>
    <script src="https://cdn.syncfusion.com/ej2/36.1.1/ej2-emoji-picker/dist/global/ej2-emoji-picker.min.js" type="text/javascript"></script>
</head>
<body>
    <div id="container">
        <div id="emoji-picker"></div>
    </div>
    <script src="index.js" type="text/javascript"></script>
</body>
</html>
```

The script in `index.js` creates the control with the global namespace.

```js
// Initializes the Emoji Picker control.
var emojiPicker = new ej.emojipicker.EmojiPicker();

// Renders the Emoji Picker button in the container element.
emojiPicker.appendTo('#emoji-picker');
```

## Built-in emoji set or custom items

The Emoji Picker uses its built-in emoji set when the `items` property is not set. To show your own items, set `items` to a list of objects with `value`, `name`, `keywords`, and `groupBy` fields. See [Emoji items and categories](emoji-items.md).

| Setup | Result |
|---|---|
| No `items` value | The built-in emoji set is shown in seven categories. |
| `items` with `groupBy` values | Each `groupBy` value is one category. |
| `items` without `groupBy` values | The items are shown in one flat grid. |

## Register a license key

Syncfusion JavaScript controls require a valid license key. Register the key before you create the control.

```js
ej.base.registerLicense('YOUR_LICENSE_KEY_HERE');
```

In the TypeScript and ES module forms, import the registration function from `@syncfusion/ej2-base` and call it before the control is created.

```ts
import { registerLicense } from '@syncfusion/ej2-base';

registerLicense('YOUR_LICENSE_KEY_HERE');
```

For more information, see the Syncfusion licensing documentation.

## API references

- `EmojiPicker` - the control class. See [api-reference.md](api-reference.md).
- `EmojiPickerItemModel` - the item type. See [emoji-items.md](emoji-items.md).
