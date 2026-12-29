# JavaScript Sandbox

In the WebView and HTMLEditor JavaScript is disabled which may result in strange page layouts.

All other JavaScript is only accessed via the nashorn engine which is sandboxed. Despite this, no JavaScript can be executed unless the user actually attempts to execute at which time it is always tested and if the test fails users will receive a message indentifying why it failed. The "Page" menu also contains a "JavaScript" item that can be checked or unchecked. When unchecked and the user attempts to execute code the attempt will be aborted.

UltraWeb documents can contain JavaScript. The sandbox is designed to restrict what those scripts can do.

> **Alpha software:** the sandbox reduces risk but does not make untrusted scripts safe. Only activate scripts you trust.

## How it works

1. **Opening a document** checks its scripts and marks them Accepted or Rejected. It does not run them.
2. **Choosing "Activate code"** checks the script again, then runs it in a restricted Nashorn engine.
3. **Button clicks** run the script's handlers on a background thread.

"Accepted" means no known problems were found. It does not mean the script is safe.

## What scripts can do

- Use only the nodes in their container's node list, through `id()`, `getText()`, `setText()`, `setVisible()`, `setDisable()` and `onAction()` (buttons only).
- Use basic ES5 JavaScript, such as `var`, anonymous functions, `if`, simple loops, `Math`, `Date`, array literals and `JSON.stringify`.

## What is restricted

**Disabled in the engine**
- Java classes, packages and reflection
- `load`, `loadWithNewGlobal`, `quit`, `exit`, `eval` and `print`

**Rejected by the script checker**
- Direct use of the features above, `.constructor`, `setTimeout` and `setInterval`
- Common endless-loop patterns, nested `for` loops and `new Array(...)`
- Common ways of disguising code, such as `\x` escapes and `String.fromCharCode`

**Limits**
- Scripts can be up to 50 KB.
- A script or button handler is reported as timed out after 500 ms.

## Known limitations

### Security
- **Timed-out scripts may keep running.** They can still change the page after the timeout message. An endless loop such as `while(1){}` can use processor time until the app closes.
- **There is no memory limit.** A script may use enough memory to slow or crash the app, so save your work before activating one.
- **The script checker can be bypassed.** It looks for known text patterns, and disguised code can get past it. The engine restrictions are the main protection.
- **Scripts run inside the app's own process.** A flaw in the engine or sandbox could therefore affect the whole app.
- **There has been no independent security audit.**

### Compatibility
- `let`, arrow functions and other newer syntax are not supported. They may pass the check and then fail when run.
- Some harmless code is rejected: named functions, `function ()` with a space before the parenthesis, `.split`, `.replace`, `JSON.parse`, `Object.keys` and `Array.isArray`.

## Planned improvements

- Run scripts in a separate process that can be stopped reliably and given a memory limit.
- Reduce false rejections of harmless code.
