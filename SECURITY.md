# Security Policy

GUIDoc (GWB) is a prototype desktop application for creating, viewing and sharing
GUI documents. This page explains how to report a security problem, what the
application does to protect you, and what it does not protect you from.

## Supported versions

GUIDoc is under development. Security fixes are made only to the latest version of
the code. Older builds are not updated.

## Reporting a vulnerability

**Please do not report security problems in public issues, discussions or pull requests.**

Report them privately through GitHub:

1. Open this repository's **Security** tab.
2. Select **Report a vulnerability**.
3. Fill in the form and submit it.

Please include:

- what an attacker could do
- the steps to reproduce the problem
- a small sample `.gdp` page or script, if one is involved
- the version or commit you used, and your Windows and Java versions

Remove passwords, API keys and personal information from anything you attach,
including logs and screenshots.

This is a small project, so response times vary. We will reply through the private
report, and we ask that you give us a reasonable time to fix the problem before you
publish details. We are happy to credit you unless you prefer otherwise.

## Current status: local development only

The server features are currently intended for use with a development server, such as
WAMP or LAMP, running on the same computer. Do not use them with important accounts,
reused passwords or sensitive files.

## How GUIDoc protects you

### Scripts in pages

- A script saved in a page does not run when the page is opened. It runs only after you
  select **Activate code** in the JavaScript editor.
- Scripts are checked before they run, and scripts that fail the check are rejected.
- Scripts run in a restricted engine with no access to Java classes. Built-in functions
  that load code, read files or close the application are removed.
- Scripts have a time limit.

These measures reduce risk but do not guarantee safety. A script that passes the check
is not necessarily harmless. **Activate only scripts that you trust.**

### Web content

JavaScript is turned off in the web pages and HTML content displayed inside GUIDoc.
Some websites will not work fully for this reason.

### Server connections

- Requests that carry your account details to a GUI Web server from the server window
  use HTTPS.
- A self-signed certificate is accepted only from this computer (`localhost`,
  `127.0.0.1` or `::1`). Any other server must have a valid, trusted certificate.

## Known limitations

- **Saved passwords:** saved account passwords are encrypted, and Windows protects the
  encryption key so that only your Windows account can use it. This does not protect them
  from someone using your Windows account, or from malicious software running in it.
- **Session cookies:** these are saved without encryption in `AppData\Local\GUIDoc`.
  Anyone who can read your Windows user files may be able to use them until they expire.
- **Protected pages:** page protection helps prevent accidental changes. It is not
  encryption or access control, so do not rely on it to keep content private.
- **Script time limit:** a script that exceeds its time limit is cancelled, but it may
  not stop immediately and could slow the application down.
- **Public folders:** files in an account's `public` folder on a GUI Web server can be
  read without signing in.
- **Starting programs:** GUIDoc can start Windows programs that you select. Some
  administrative tools are started with administrator rights, after Windows asks for
  permission.

## Claude AI feature

This feature is optional and needs your own Anthropic API key.

- The key is read from the `ANTHROPIC_API_KEY` environment variable. GUIDoc does not save it.
- When you use the feature, your instruction and an outline of the page, including its
  text, are sent to Anthropic. Do not use it on pages containing information you do not
  want to share.

## Staying safe

- Open pages only from people and places you trust. Pages can link to websites and media files.
- Read a script before you activate it.
- Use a different password for each GUI Web account.
- Keep GUIDoc, Java and Windows up to date.
- Check console output and logs for private information before you share them.

## What to report

Examples of problems we want to hear about:

- a script that runs without being activated, or that escapes the restricted engine
- a page that runs code or reads files when it is opened
- JavaScript running in web content displayed inside GUIDoc
- an untrusted certificate being accepted from another computer
- passwords, cookies or API keys being exposed
- access to another user's files or account

The following are normally not considered vulnerabilities:

- the known limitations listed above, unless you find a more serious effect
- attacks that need existing control of your Windows account
- problems in WAMP, LAMP, Windows or Java themselves, which should be reported to their
  maintainers

If you are not sure, please report it privately anyway.

