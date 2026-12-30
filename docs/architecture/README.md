# UltraWeb Architecture

This page is for programmers who want to understand, test or improve UltraWeb. It covers
how the application works today, its known weaknesses, and how we plan to improve it.

UltraWeb is a **working prototype**. We intend to improve the existing code gradually
rather than rewrite it.

> **Names:** the application is called UltraWeb or GUIDoc (the final name is pending). In
> the source code you will also see `gwb`, for "GUI web browser". All three are the same
> application.

> **Source code:** this page refers to classes and packages in the application source,
> which has not been uploaded to this repository yet.

## At a glance

| | |
|---|---|
| Type | Desktop application |
| Language | Java 17 |
| User interface | JavaFX 17 |
| Build | Maven |
| Document format | JSON, in `.gdp` files, read and written with Gson |
| Scripting | JavaScript, run by Nashorn in a sandbox |
| Tests | JUnit 5 |
| Platform | Windows only, for now |
| Size | About 53,000 lines in 15 packages |

## The main idea

A document, called a **page**, exists in three forms:

```mermaid
flowchart LR
    A["JSON text<br/>(.gdp file)"] <--> B["Document tree<br/>TreeNode&lt;PojoNode&gt;"]
    B <--> C["JavaFX nodes<br/>(what the user sees)"]
```

1. **JSON text** is how a page is stored and sent.
2. **The document tree** is a plain Java copy of the page. Each `PojoNode` describes one
   element, and each `TreeNode` holds a `PojoNode` and its children.
3. **JavaFX nodes** are the live elements on the screen.

If you understand these three forms, you understand most of the application. The
conversions between them are in the `storage` package, mainly in `Converter`,
`ConverterHelper` and `ConverterMain`.

### What a page looks like

This shortened example is a vertical box containing one image:

```json
{
  "pojonode": {
    "title": "",
    "nodeType": "Branch",
    "name": "javafx.scene.layout.VBox",
    "inlineStyle": "-fx-padding: 10; -fx-spacing: 10;",
    "nonCssItems": ""
  },
  "children": [
    {
      "pojonode": {
        "nodeType": "Leaf",
        "name": "javafx.scene.image.ImageView",
        "nonCssItems": "widthKV350.0SEPpreserveRatioKVtrueSEP",
        "userData": "support/picture.png"
      },
      "children": []
    }
  ]
}
```

- A `Branch` can have children. A `Leaf` cannot.
- `name` is the JavaFX class to create.
- `inlineStyle` holds JavaFX CSS.
- `nonCssItems` holds properties that JavaFX CSS cannot express.
- `userData` holds extra information, such as a media address, a link or a script.

See [JSON format](../json-format/README.md) for the format itself.

## Packages

All packages are under `org`.

| Package | Purpose |
|---|---|
| `guiweb.gwb` | Starts the application |
| `userinterface` | Main window, menus, address bar, templates and projects |
| `pagetree` | The tree panel that shows the structure of the current page |
| `nodeeditors` | Editors for common properties such as layout, text, color, effects and links |
| `nodemanagers` | Specialized editors for complex elements such as charts, grids, lists, canvases and rich text |
| `nodepairing` | Links each element on the page to its item in the tree panel |
| `eventfilters` | Handles mouse and keyboard input for the whole page |
| `storage` | Page conversion, files, autosave and the server client |
| `nashornsandbox` | Checks and runs JavaScript stored in pages |
| `search` | Find and replace across a page |
| `spellcheck` | Spell checking |
| `documentation` | The help system, which is itself made of UltraWeb pages |
| `security` | Encryption of saved account passwords |
| `controls` | Reusable controls, currently a password field |
| `utilities` | Tabs, node viewers, dialogs, drag and drop, the Claude client and other helpers |

## What happens when...

### A page is opened

1. The JSON is read from a file or downloaded from a server.
2. `Converter.convertJsonToPojoTree()` turns it into a document tree.
3. `ConverterMain.displayPage()` prepares the display, and the tree is turned into JavaFX
   nodes by `Converter.convertPojoTreeToFxGraph()`.
4. Each JavaFX node is paired with an item in the tree panel, so selecting one selects the
   other.
5. Any scripts are checked and marked *Accepted* or *Rejected*. **They are not run.**

### A page is edited

1. `MouseEventProcessor` finds the element that was clicked, marks it and selects its item
   in the tree panel.
2. The node editors, or a node manager, change the live JavaFX node directly.

The JavaFX nodes are therefore the "real" document during editing. The document tree is
rebuilt from them when it is needed.

### A page is saved

1. `ConverterMain.convertNodeToJson()` converts the page. For a normal page it calls
   `Converter.convertFxPaneToJson()`, which walks the JavaFX nodes, builds a new document
   tree and turns it into JSON.
2. The JSON is written to the page's file. `AutoSave` does this every 15 seconds for local
   pages, but not for pages opened from a web server.

### A script is activated

1. The user selects **Activate code**.
2. The script is checked again, and stopped if it fails.
3. It runs on a background thread, in an engine with no access to Java classes and with a
   time limit.
4. It can use only the elements listed for it. Each one is wrapped in a `SandboxNode`, which
   offers a small set of safe operations.

See [Sandbox](../sandbox/README.md) for details.

### Claude edits a page

1. `OmniDocPatcher` turns the document tree into a short text outline, in which every
   element has a location such as `root/child 3/child 6`.
2. `ClaudeClient` sends the outline and an instruction to Claude.
3. Claude replies with a **list of small edits**, not a new document.
4. Every edit is checked before any is applied. If one is invalid, the page is left unchanged.
5. The application, not the AI, chooses each new element's type and position, and takes its
   style from the user's templates.

## Why this design suits AI

A page is a tree of typed, named elements, much like the syntax tree a compiler builds from
source code. Software can examine it and make precise changes without guessing at the
meaning of a picture or a block of markup.

The edit-list design described above builds on this. It keeps changes small, checkable and
under the application's control, and we want future AI features to follow the same pattern:

1. **Checking documents:** suggest corrections to spelling and grammar, and point out weak
   reasoning. Users should be able to accept or reject each suggestion.
2. **Answering "how do I...?" questions:** using UltraWeb's own help pages as the source.
3. **Helping to design layouts and templates:** this is the hardest, because the AI needs
   documented layout rules and a way to check how the result looks.

These do not necessarily require training a new AI model. Good documentation, rules and
examples given to an existing model are a simpler place to start.

AI features send page text to an outside provider. They must stay optional, and users must
be told what is sent.

## Known limitations

We list these openly because they are the best places to contribute.

| Limitation | Why it matters |
|---|---|
| **Packages depend on each other in circles.** For example, `storage` uses `userinterface`, and `userinterface` uses `storage`. | A page cannot be loaded or saved without involving the screen code. This holds back testing, plugins and any use of the document code on a server. |
| **Shared, changeable state.** There are about 20 singleton classes and 180 changeable `public static` fields, 42 of them in `UserInterface`. | Any class can change them, so problems are hard to trace and classes are hard to test on their own. |
| **Large classes.** Several have around 2,000 lines or more. | They do too many jobs, which makes changes risky. |
| **Few automated tests.** The sandbox is tested well, but most of the application is not. | It is hard to know whether a change broke something. |
| **No logging system.** The code uses about 260 print statements. | Problems on users' computers are hard to diagnose. |
| **Packed strings in the JSON,** such as `widthKV350.0SEP`. | They need special code to read, and are harder for other tools and AI to use. |
| **No plugin support.** | Every new feature must be added to the application itself. |
| **Windows only.** File locations and password protection rely on Windows. | It cannot yet be used on macOS or Linux. |

Printing is also not supported yet. It is a missing feature rather than a design problem, so
it belongs in the [roadmap](../roadmap/README.md).

## Where we are heading

The goal is a small **core** that knows about documents but nothing about the screen.
Everything else depends on the core, and the core depends on nothing else in the
application.

```mermaid
flowchart TD
    UI["User interface<br/>editors, menus, page display"] --> Core
    Storage["Storage<br/>files and autosave"] --> Core
    Script["Scripting<br/>sandbox"] --> Core
    Server["Server client"] --> Core
    AI["AI features"] --> Core
    Core["Core<br/>document tree, JSON format, editing rules"]
```

### Order of work

Each step makes the next one safer, and the application should keep working throughout.

1. **Add logging.** Replace print statements with a logging system. Passwords, cookies and
   API keys must never be logged.
2. **Add tests for loading and saving.** Open a page, save it, and check that nothing was
   lost. These tests protect every later step.
3. **Separate the core.** Move the document tree and JSON code away from screen code, and
   break the circular dependencies.
4. **Introduce dependency injection gradually.** Give each class what it needs through its
   constructor, instead of having it reach for singletons and static fields. No framework is
   needed, and it can be done one class at a time.
5. **Replace packed strings with ordinary JSON fields.** Add a format version number, and
   keep existing pages readable.
6. **Add plugin support,** once there are stable interfaces for plugins to use.
7. **Build a first version of GUI Mail.** GUI Mail is email whose messages are UltraWeb
      pages instead of plain text or HTML. It can reuse the document core, the editors and the
      JSON format, and could be built as one of the first plugins. Messages can come from
      anyone, so their scripts must stay sandboxed and never run automatically, and images or
      media stored on other servers should load only with the reader's permission.

## Building applications and SaaS on UltraWeb

Developers can build SaaS applications on UltraWeb by creating their own signed version that
connects only to their own servers, and for which they take responsibility.

The general UltraWeb application keeps scripts sandboxed, because it can open pages written
by anyone. A planned extension would let sandboxed scripts communicate with the server their
page came from, with the user's permission.

## Contributing

- Prefer small changes that do one thing.
- Add a test when you fix a bug or change how something works.
- Do not add new singletons or changeable `public static` fields.
- Do not make storage or document code depend on `userinterface`.
- Create web content only through `SafeWebNodes`, which turns off JavaScript in it.
- Open server connections only through `ServerTrust`, which controls which certificates are
  accepted.
- Run the tests before you submit a change. You need JDK 17 and Maven:

  ```
  mvn test
  ```

Please report security problems privately, using **Report a vulnerability** in this
repository's **Security** tab, and not in a public issue.

## Related documents

- [JSON format](../json-format/README.md)
- [Sandbox](../sandbox/README.md)
- [Roadmap](../roadmap/README.md)
- [Security](../security/README.md)

