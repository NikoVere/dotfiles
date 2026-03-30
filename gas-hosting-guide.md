# Hosting HTML Artifacts on Google Apps Script
## A practical guide to building, iterating, and deploying with Claude + clasp

---

## Overview

This guide covers the full workflow for taking an HTML artifact built with Claude and turning it into a live, hosted web app using Google Apps Script (GAS). It covers:

- Project structure
- Integrating API keys securely via JSON and `PropertiesService`
- Using `clasp` inside Claude Code for fast local iteration
- Deploying and sharing your web app

---

## 1. Project Structure

A typical GAS web app project looks like this:

```
my-app/
├── .clasp.json          # Links your local folder to the GAS project
├── appsscript.json      # Project manifest (runtime, scopes, etc.)
├── Code.gs              # Server-side logic (doGet, API calls, etc.)
├── index.html           # Your HTML artifact (UI)
└── config.json          # Optional: local dev config (never deploy secrets here)
```

### `appsscript.json` — the manifest

```json
{
  "timeZone": "Australia/Sydney",
  "dependencies": {},
  "exceptionLogging": "STACKDRIVER",
  "runtimeVersion": "V8",
  "webapp": {
    "executeAs": "USER_DEPLOYING",
    "access": "ANYONE_ANONYMOUS"
  }
}
```

- **`executeAs`**: `USER_DEPLOYING` means the app runs as you (useful when you need Drive/Sheets access). Use `USER_ACCESSING` if users need their own permissions.
- **`access`**: `ANYONE_ANONYMOUS` makes it publicly accessible without a Google login. Change to `ANYONE` to require a Google account, or `DOMAIN` to restrict to your org.

### `Code.gs` — server side

```javascript
function doGet(e) {
  return HtmlService.createHtmlOutputFromFile('index')
    .setTitle('My App')
    .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
}
```

`doGet` is the entry point — it's called whenever someone hits your web app URL. It serves your `index.html` file.

### `index.html` — your artifact

This is the HTML file Claude generated. Drop it in as-is. If it has inline `<script>` and `<style>` blocks, that's fine — GAS serves it all.

> **Note:** GAS strips `<html>`, `<head>`, and `<body>` tags when using `createHtmlOutputFromFile`. If your artifact has complex `<head>` meta tags, use `createTemplateFromFile` or include them directly in your content area.

---

## 2. API Key Integration

There are two patterns used here, depending on the context.

### Pattern A: `PropertiesService` (recommended for deployed apps)

Store secrets server-side in GAS Script Properties — they never touch the client.

**Set them once** (run this manually in the GAS editor or via `clasp run`):

```javascript
function setApiKeys() {
  const props = PropertiesService.getScriptProperties();
  props.setProperties({
    'OPENAI_API_KEY': 'sk-...',
    'ANOTHER_KEY': 'value'
  });
}
```

**Read them in your server-side code:**

```javascript
function callExternalApi(prompt) {
  const apiKey = PropertiesService.getScriptProperties().getProperty('OPENAI_API_KEY');

  const response = UrlFetchApp.fetch('https://api.openai.com/v1/chat/completions', {
    method: 'post',
    headers: {
      'Authorization': `Bearer ${apiKey}`,
      'Content-Type': 'application/json'
    },
    payload: JSON.stringify({
      model: 'gpt-4o',
      messages: [{ role: 'user', content: prompt }]
    })
  });

  return JSON.parse(response.getContentText());
}
```

**Call it from your HTML via `google.script.run`:**

```html
<script>
  function sendPrompt() {
    const prompt = document.getElementById('input').value;
    google.script.run
      .withSuccessHandler(displayResult)
      .withFailureHandler(handleError)
      .callExternalApi(prompt);
  }
</script>
```

The API key never leaves the server. The client calls a GAS function, GAS makes the external request, and the result comes back.

### Pattern B: `config.json` (for local dev / non-secret config)

For non-sensitive configuration (feature flags, model names, endpoint URLs), a `config.json` in your project is clean and easy to update with clasp.

```json
{
  "model": "gpt-4o",
  "systemPrompt": "You are a helpful assistant.",
  "maxTokens": 1000
}
```

Read it server-side:

```javascript
// GAS doesn't natively parse JSON files, so store config as a .js file
// or embed it as a variable in Code.gs, or use Properties for it too.
const CONFIG = {
  model: 'gpt-4o',
  systemPrompt: 'You are a helpful assistant.',
  maxTokens: 1000
};
```

> **Best practice**: Use `PropertiesService` for secrets, hardcoded constants or Properties for config. Never put API keys in files that get pushed with `clasp push`.

---

## 3. Setting Up clasp

`clasp` (Command Line Apps Script) lets you develop GAS locally and push/pull from your terminal — including inside Claude Code.

### Install

```bash
npm install -g @google/clasp
```

### Authenticate

```bash
clasp login
```

This opens a browser window. Log in with the Google account that owns your GAS project.

### Link to an existing GAS project

Go to your GAS project → Project Settings → Script ID. Then:

```bash
mkdir my-app && cd my-app
clasp clone <SCRIPT_ID>
```

This pulls down all existing files and creates `.clasp.json`:

```json
{
  "scriptId": "YOUR_SCRIPT_ID_HERE",
  "rootDir": "./"
}
```

### Or create a new project

```bash
clasp create --title "My App" --type webapp
```

### Push and pull

```bash
clasp push      # Upload local files → GAS
clasp pull      # Download GAS files → local
clasp open      # Open the GAS editor in browser
```

---

## 4. Iterating Quickly with Claude Code

The workflow that makes this fast:

1. **Have Claude generate or modify your `index.html`** directly in the project folder
2. **`clasp push`** from the Claude Code terminal to upload instantly
3. **Open the GAS editor** (`clasp open`) to check logs or run setup functions
4. **Hit your deployed URL** to see the live result

### Watch mode (auto-push on save)

```bash
clasp push --watch
```

Leave this running in a terminal panel. Every time Claude saves a file, it automatically pushes to GAS.

### Typical iteration loop

```
Claude edits index.html / Code.gs
        ↓
clasp push (or auto via --watch)
        ↓
Refresh web app URL
        ↓
Feedback → back to Claude
```

This loop is usually under 10 seconds.

### Checking logs

```bash
clasp logs
```

Or use `console.log()` in `Code.gs` and view in GAS editor → Executions.

---

## 5. Deploying as a Web App

### First deploy

In the GAS editor: **Deploy → New deployment → Web app**

- Description: add a version note (e.g. "v1 - initial")
- Execute as: Me (or User accessing)
- Who has access: Anyone (or Anyone with Google account)

Copy the deployment URL — this is your stable public link.

### Updating an existing deployment

After pushing changes with `clasp push`, you need to create a **new version** for users to see changes:

**Deploy → Manage deployments → Edit → New version → Deploy**

Or use the GAS editor shortcut: Deploy → New deployment (and archive the old one if you want to keep the same URL pattern).

> **Tip**: During development, use **"Test deployments"** (the `/dev` URL). This always serves the latest saved version without needing to redeploy. Share the stable deployment URL only when you're ready.

The dev URL pattern: `https://script.google.com/macros/s/SCRIPT_ID/dev`

---

## 6. Quick Reference

| Task | Command |
|------|---------|
| Install clasp | `npm install -g @google/clasp` |
| Login | `clasp login` |
| Clone existing project | `clasp clone <SCRIPT_ID>` |
| Create new project | `clasp create --title "Name" --type webapp` |
| Push changes | `clasp push` |
| Push and watch | `clasp push --watch` |
| Pull from GAS | `clasp pull` |
| Open in browser | `clasp open` |
| View logs | `clasp logs` |
| Set API key (run once) | Run `setApiKeys()` in GAS editor |
| Get property in code | `PropertiesService.getScriptProperties().getProperty('KEY')` |
| Call server from HTML | `google.script.run.withSuccessHandler(fn).myFunction(args)` |

---

## 7. Common Gotchas

- **HTML artifact uses `fetch()`** — GAS sandboxing blocks client-side `fetch` to external APIs. Route all external API calls through `Code.gs` using `UrlFetchApp`, and call from HTML via `google.script.run`.
- **CORS issues** — same reason. GAS web apps can't make client-side cross-origin requests. Always proxy through the server side.
- **`clasp push` overwrites** — it replaces all GAS files with your local copies. If you edited something in the GAS editor directly, `clasp pull` first or you'll lose it.
- **Deployment URL vs dev URL** — the stable deployment URL only updates when you create a new version. During development, always use the `/dev` URL.
- **Script Properties scope** — properties set in `setScriptProperties` are per-project, not per-user. Use `getUserProperties()` if you need per-user state.
- **5-minute execution limit** — GAS functions time out at 6 minutes. For long AI responses, consider streaming responses or breaking work into smaller chunks.
