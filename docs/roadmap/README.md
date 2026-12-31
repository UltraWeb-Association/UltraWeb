# UltraWeb Roadmap

This page describes where UltraWeb is going and in what order. It is a plan, not a promise:
there are no dates, and priorities may change as we learn from users and contributors.

UltraWeb is a working prototype. We are improving the existing code gradually, so that the
application keeps working at every step.

## Now: prepare for release

- Complete the in-app help system.
- Fix the faults listed under [Known problems](../json-format/README.md#known-problems).
- Encrypt saved session cookies.
- Make sure public installers cannot use the internet until the server features are ready.
- Upload the source code.
- Add example pages and templates.
- Publish a contributor guide.
- Begin alpha testing with 25 to 50 users.

## Next: strengthen the foundation

These steps are explained in the [Architecture](../architecture/README.md) page. Each one
makes the next one safer.

1. Add a logging system that never records passwords, cookies or API keys.
2. Add automated tests for loading and saving pages.
3. Separate the document core from the screen code.
4. Introduce dependency injection, one class at a time.
5. Improve the JSON format: add a version number and replace packed strings, while keeping
   existing pages readable.
6. Add plugin support.

## Features

### Printing

Print a page, or save it as a PDF. This needs a way to divide long pages into sheets of paper.

### Undo and redo

Let users reverse any change to a page, not only typing in a text box.

### Editing tools and templates

Improve the editors, dialogs and toolbars, and add templates for articles, newsletters,
outlines, hubs, blogs and charts.

### Accessibility and languages

Support screen readers and keyboard use, and make it possible to translate the application.

### Other operating systems

UltraWeb currently runs only on Windows. macOS and Linux need different file locations and a
different way to protect saved passwords.

## AI assistance

UltraWeb can already send a page outline to Claude and apply the small edits it returns. We
plan to build on that, starting with the features that are closest to ready:

1. **Check documents.** Suggest corrections to spelling and grammar, and point out weak
   reasoning. The user accepts or rejects each suggestion.
2. **Answer "how do I...?" questions,** using UltraWeb's own help pages.
3. **Help design layouts and templates.** This needs documented layout rules, and a way for
   the AI to check how the result looks.

AI features will stay optional, and users will be told what is sent to the AI provider.

## Safer and more capable scripts

- Run scripts in a separate process that can be stopped reliably and given a memory limit.
- Reject fewer harmless scripts.
- Let sandboxed scripts communicate with the server their page came from, with the user's
  permission.

Scripts in the general UltraWeb application will stay sandboxed.

## GUI Mail

GUI Mail is email whose messages are UltraWeb pages instead of plain text or HTML.

A first version could attach a page to an ordinary email. That works with existing email
addresses and needs no new server. A later version could use the UltraWeb Server.

Messages can come from anyone, so their scripts must stay sandboxed and never run
automatically. Images and media on other servers should load only with the reader's
permission.

## UltraWeb Server

A server for storing and sharing pages, with private, guest and public areas in each account.
Before it can be used on the internet it needs:

- encrypted connections using trusted certificates
- secure sign-in and account recovery
- permissions that are checked by the server, not only by the application
- an independent security review

## Applications and SaaS

Developers can build SaaS applications on UltraWeb by creating their own signed version or
using a version designed for them that connects only to their own servers, and for which they
take responsibility.

To make this easier, we plan to provide:

- script access to the page's own server, as described above
- plugin support
- a guide to building, signing and updating a customized version

## How to help

Good places to start:

- **Testers:** use the application and report what is confusing or broken.
- **Writers and designers:** create example pages, templates and help pages.
- **Programmers:** fix one of the known problems and add a test for it.

Please report security problems privately, using **Report a vulnerability** in this
repository's **Security** tab.

## Related documents

- [Architecture](../architecture/README.md)
- [JSON format](../json-format/README.md)
- [Sandbox](../sandbox/README.md)
- [Security](../../SECURITY.md)

