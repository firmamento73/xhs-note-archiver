---
name: userscript-verification
description: Verify, lint, and smoke-test xhs-note-archiver.user.js in Node.js using global ESLint and JSDOM without adding package.json or node_modules to the repository.
---
# Userscript Verification (XHS Note Archiver)

`xhs-note-archiver` is intentionally maintained as a standalone, zero-dependency Tampermonkey userscript (`xhs-note-archiver.user.js`). Do **not** add a `package.json` or commit `node_modules/` unless explicitly requested.

## Architecture Constraints

- **Zero site API requests**: Never fetch or paginate `xiaohongshu.com` APIs (to avoid `300013` rate limiting). Read note data and loaded comments strictly from `window.__INITIAL_STATE__`.
- **Static CDN only**: Only fetch images via `GM_xmlhttpRequest` / `GM_download` against `xhscdn.com` (declared in `@connect xhscdn.com`).
- **Storage fallback**: Preserve Chrome/Edge File System Access API (`showDirectoryPicker` + IndexedDB handle persistence) alongside the Firefox fallback (`GM_download` + `<a download>`).

## Verification Commands

Global packages (`eslint`, `jsdom`, `globals`, `fake-indexeddb`) are preinstalled via `.agents/environment.json` and exposed through `NODE_PATH`.

### 1. Syntax Check

```bash
node --check xhs-note-archiver.user.js
```

### 2. ESLint Check (Browser + Tampermonkey Globals)

```bash
node -e '
const assert = require("assert");
const { ESLint } = require("eslint");
const globals = require("globals");
(async () => {
  const eslint = new ESLint({
    overrideConfigFile: true,
    overrideConfig: [{
      languageOptions: {
        ecmaVersion: 2022,
        sourceType: "script",
        globals: {
          ...globals.browser,
          unsafeWindow: "readonly",
          GM_xmlhttpRequest: "readonly",
          GM_download: "readonly",
        },
      },
      rules: {
        "no-undef": "error",
        "no-unused-vars": ["warn", { args: "none", caughtErrors: "none" }],
      },
    }],
  });
  const [res] = await eslint.lintFiles(["xhs-note-archiver.user.js"]);
  assert.strictEqual(res.errorCount, 0, JSON.stringify(res.messages));
  console.log("ESLint OK:", res.errorCount, "errors,", res.warningCount, "warnings");
})();
'
```

### 3. Headless JSDOM Smoke Test

Run `xhs-note-archiver.user.js` inside a mocked `JSDOM` window (`https://www.xiaohongshu.com/explore/<24-hex-id>`) with `window.__INITIAL_STATE__`, `showDirectoryPicker`, and `GM_xmlhttpRequest` stubbed to verify UI button rendering, comment filtering, `.txt` output formatting, and image saving. Remember to exit explicitly (`process.exit(0)`) because the script registers a 2-second `setInterval` to refresh loaded comment counts.
