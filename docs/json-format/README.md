# UltraWeb JSON Format

This page describes how an UltraWeb page is stored as JSON. It is for programmers, and for
AI tools, that need to read, create or change UltraWeb pages.

> **This format is not final.** It describes what the application reads and writes today.
> There is no version number in the file yet, and parts of the format will change. See
> [Planned changes](#planned-changes).

## Files

| Extension | Contents |
|---|---|
| `.gdp` | A page ("GUI document page"). This is the format described here. |
| `.stncl` | A stencil: a page used as a set of ready-made elements |
| `.nbl` | A NodeBar list: a list of saved elements |

Files are plain JSON. The application uses the Gson library to read and write them.

Because of how Gson works:

- fields that have no value are left out
- unknown fields are ignored when a page is read, and are **lost** when it is next saved

## A minimal page

```json
{
  "pojonode": {
    "title": "My page",
    "nodeType": "Branch",
    "name": "javafx.scene.layout.VBox",
    "inlineStyle": "-fx-padding: 10; -fx-spacing: 10; -fx-pref-width: 500;",
    "effectsTransforms": "effect:SEPtransforms:",
    "nonCssItems": "",
    "layoutXY": "0.0,0.0"
  },
  "children": [
    {
      "pojonode": {
        "nodeType": "Leaf",
        "name": "javafx.scene.control.Label",
        "inlineStyle": "-fx-font-size: 18;",
        "effectsTransforms": "effect:SEPtransforms:",
        "nonCssItems": "",
        "text": "Hello",
        "layoutXY": "10.0,10.0"
      },
      "children": []
    }
  ]
}
```

## Structure

A page is a tree. Every item in the tree has two parts:

| Field | Type | Meaning |
|---|---|---|
| `pojonode` | object | Describes one element |
| `children` | array | The items inside it, in display order. Use `[]` if there are none. |

The first item is the page itself. It is normally a layout such as a `VBox`.

## Element fields

Every value in `pojonode` is a string, except `subNodeAndStyles`.

| Field | Meaning |
|---|---|
| `nodeType` | `Branch` if the element can contain others, or `Leaf` if it cannot. Capital letters matter. |
| `name` | The JavaFX class to create. See [Element types](#element-types). |
| `id` | Optional name for the element. It must be unique in the page. Links and scripts use it. |
| `title` | The page title. Used only on the first item. |
| `text` | The text shown. Some types store other content here. |
| `inlineStyle` | JavaFX CSS. See [Styles](#styles). |
| `subNodeAndStyles` | Styles for the inner parts of text controls. |
| `nonCssItems` | Properties that JavaFX CSS cannot set. See [Packed strings](#packed-strings). |
| `effectsTransforms` | Visual effects and transforms. See [Packed strings](#packed-strings). |
| `layoutXY` | Position as `"x,y"`. Most layouts calculate positions themselves, so this matters mainly inside a `Pane`. |
| `userData` | Extra data. The meaning depends on the type. See [userData](#userdata). |

Some older pages also contain the fields `subNodeStyles` and `columnrow`. Do not use
them in new pages. `subNodeStyles` is the old format of `subNodeAndStyles`. The application still
reads it, and saves it in the new format. `columnrow` is ignored.

When you create an element, always include `nodeType`, `name`, `inlineStyle`,
`effectsTransforms` and `nonCssItems`, even if a value is empty as in the example above.

## Element types

The application looks only at the last part of `name`, such as `VBox`, but always writes the
full JavaFX class name. The exception is `RichTextArea`, which is written without a package.

Use only the types listed here. The application refuses to open a page that contains any other
type, because showing the page without that element could cause it to be lost.

### Branch types

| Type | Package | Notes |
|---|---|---|
| `VBox` | `javafx.scene.layout` | Stacks its children vertically |
| `HBox` | `javafx.scene.layout` | Places its children side by side |
| `Pane` | `javafx.scene.layout` | Places its children using `layoutXY` |
| `FlowPane` | `javafx.scene.layout` | Wraps its children onto new lines |
| `TextFlow` | `javafx.scene.text` | A paragraph. Its children are normally `Text` elements. |
| `ScrollPane` | `javafx.scene.control` | Has one child, which is the content that scrolls. The child should be a Branch. |
| `RichTextArea` | *(none)* | Rich text editor. `text` holds its content as JSON inside a string. |

### Leaf types

| Type | Package | `text` | `userData` |
|---|---|---|---|
| `Text` | `javafx.scene.text` | The text | A link |
| `Label` | `javafx.scene.control` | The text | A link |
| `Button` | `javafx.scene.control` | The text | A link |
| `TextField` | `javafx.scene.control` | The text | |
| `TextArea` | `javafx.scene.control` | The text | Links within the text |
| `HTMLEditor` | `javafx.scene.web` | HTML | |
| `ImageView` | `javafx.scene.image` | | Address of the image |
| `MediaView` | `javafx.scene.media` | | Address of the video or audio |
| `WebView` | `javafx.scene.web` | | Web addresses |
| `Line` | `javafx.scene.shape` | | Coordinates |
| `CubicCurve` | `javafx.scene.shape` | | Coordinates |
| `Canvas` | `javafx.scene.canvas` | | Unfinished. See [Known problems](#known-problems). |

`ListView` and `GridPane` were removed. A page that contains either one is not opened. Build lists
as described next.

## Lists

A list is not a separate type. It is built from ordinary elements:

- a `VBox` for the whole list, usually starting with a `Text` title
- one `HBox` for each entry, containing a marker and then a `TextFlow`

The marker decides the kind of list:

| List | Marker |
|---|---|
| Ordered | A `Text` with a number, such as `1.` |
| Unordered | A `Text` with a symbol, such as `★` |
| Text | A `Text` with a subject or term |
| Image | An `ImageView` |

The `TextFlow` can hold several `Text` elements with different styles and links. A
`WrappingWidth` on a text marker keeps the entries lined up. This is one entry of an ordered
list:

```json
{
  "pojonode": {
    "nodeType": "Branch",
    "name": "javafx.scene.layout.HBox",
    "inlineStyle": "-fx-alignment: top-left; -fx-spacing: 10;",
    "effectsTransforms": "effect:SEPtransforms:",
    "nonCssItems": ""
  },
  "children": [
    {
      "pojonode": {
        "nodeType": "Leaf",
        "name": "javafx.scene.text.Text",
        "inlineStyle": "-fx-font-size: 16;",
        "effectsTransforms": "effect:SEPtransforms:",
        "nonCssItems": "WrappingWidthKV25.0SEP",
        "text": "1."
      },
      "children": []
    },
    {
      "pojonode": {
        "nodeType": "Branch",
        "name": "javafx.scene.text.TextFlow",
        "inlineStyle": "",
        "effectsTransforms": "effect:SEPtransforms:",
        "nonCssItems": "LineSpacingKV0.0SEP"
      },
      "children": [
        {
          "pojonode": {
            "nodeType": "Leaf",
            "name": "javafx.scene.text.Text",
            "inlineStyle": "-fx-font-size: 16;",
            "effectsTransforms": "effect:SEPtransforms:",
            "nonCssItems": "",
            "text": "The first entry."
          },
          "children": []
        }
      ]
    }
  ]
}
```

## Styles

`inlineStyle` holds ordinary
[JavaFX CSS](https://openjfx.io/javadoc/17/javafx.graphics/javafx/scene/doc-files/cssref.html),
which is similar to web CSS but uses names that start with `-fx-`:

```text
-fx-font-size: 18; -fx-font-weight: bold; -fx-background-color: #e6e6e6;
```

Text color is `-fx-fill` for a `Text` element, but `-fx-text-fill` for a `Label` or `Button`.

`subNodeAndStyles` styles the inner parts of a `TextField` or `TextArea`:

```json
"subNodeAndStyles": [
  { "selector": ".text", "style": "-fx-fill: #008080;" },
  { "selector": ".content", "style": "-fx-background-color: white;" }
]
```

A `TextArea` can also use these selectors:

- `.viewport`
- `.scroll-pane`
- `.scroll-bar:vertical`
- `.scroll-bar > .thumb`
- `.scroll-bar > .increment-button > .increment-arrow`
- `.scroll-bar > .decrement-button > .decrement-arrow`

Prompt text is saved elsewhere: the text as `promptText` in `nonCssItems`, and its color as
`-fx-prompt-text-fill` in `inlineStyle`.

## userData

### Links

A link on a `Text`, `Label` or `Button` is a JSON object stored inside a string, so its
quotation marks are escaped:

```json
"userData": "{\"pagePath\":\"Help\\\\Start.gdp\",\"nodeId\":\"\",\"pageContainerId\":\"\",\"showInNodeViewer\":false,\"createNewTab\":true}"
```

| Field | Meaning |
|---|---|
| `pagePath` | The page to open |
| `nodeId` | Optional. The element to scroll to in that page. |
| `pageContainerId` | Optional. The layout in which to show the page. |
| `showInNodeViewer` | `true` to open the page in a separate window |
| `createNewTab` | `true` to open the page in a new tab |

A `TextArea` can hold several links. They are stored as one object, in which each key is the
position of the link in the text and each value is a link as described above. A TextArea link
is visually identifiable as text between square brackets, [a link], and square brackets 
cannot be typed by users.

### Images and media

The address is one of these:

- **A web address,** such as `https://example.com/picture.png`
- **A path inside the user's `Documents\GUIDoc` folder,** written with backslashes, such as
  `Help\Support\picture.png`. In JSON each backslash is written twice.

Do not use forward slashes in the second form. The application would drop the first folder
name from the path.

Some pages use a full address such as `file:/C:/Users/name/picture.png`. It works only on the
computer where the page was made, so avoid it in pages you share.

### Scripts

A script is stored on the layout that contains the elements it uses:

```json
"userData": "{\"nodeList\":[{\"nodeId\":\"btn1\",\"nodeType\":\"Button\"}],\"javaScript\":\"btn1.onAction(function(){ btn1.setText('Clicked'); });\"}"
```

- `nodeList` names the elements that the script may use. Each needs an `id`.
- `javaScript` is the script.

Scripts never run when a page is opened. See [Sandbox](../sandbox/README.md).

### Other types

| Type | Format |
|---|---|
| `Line` | `startX,startY,endX,endY` |
| `CubicCurve` | `startX,startY,controlX1,controlY1,controlX2,controlY2,endX,endY` |
| `WebView` | A web address. The browser element adds its history, separated by `SK_1` and `HE_1`. |

## Packed strings

Two fields hold several values packed into one string.

### nonCssItems

Each property is written as a name, then `KV`, then a value, then `SEP`:

```text
widthKV350.0SEPpreserveRatioKVtrueSEP
```

means `width` = 350 and `preserveRatio` = true.

| Name | Used by | Value |
|---|---|---|
| `width`, `height` | `ImageView`, `MediaView` | Size to fit |
| `preserveRatio` | `ImageView`, `MediaView` | `true` or `false` |
| `rotate` | `ImageView`, `MediaView` | Angle in degrees |
| `WrappingWidth` | `Text` | Width at which text wraps |
| `LineSpacing` | `TextFlow` | Space between lines |
| `promptText` | `TextField`, `TextArea` | Hint shown when empty |
| `margin` | Elements inside a layout that supports margins | `top, right, bottom, left` |
| `shape` | Layouts and controls | `circle`, `oval`, `triangle1`, `triangle2`, `rhombus`, `hexagram` or `pGram` |
| `editorIsVisible` | `HTMLEditor` | `true` or `false` |

Names are case-sensitive. Values must not contain `KV` or `SEP`.

A page downloaded from a server may also contain a marker showing that it is protected.
Leave it unchanged. It is not a security feature.

### effectsTransforms

One optional effect, then `SEP`, then any transforms separated by `!`:

```text
effect:GaussianBlur(5.0)SEPtransforms:Rotate(45.0,0.0,0.0)!Translate(10.0,20.0)
```

With no effect and no transforms, it is `effect:SEPtransforms:`.

| Effect | Values |
|---|---|
| `BoxBlur` | width, height, iterations |
| `MotionBlur` | radius, angle |
| `GaussianBlur` | radius |
| `Bloom` | threshold |
| `DropShadow`, `InnerShadow`, `Reflection`, `Lighting` | Several values. See `getEffectsTransforms()` in `ConverterHelper`. |

| Transform | Values |
|---|---|
| `Rotate` | angle, pivotX, pivotY |
| `Translate` | x, y |
| `Shear` | x, y |

## Rules for programs and AI tools

1. Keep every field you do not understand exactly as you found it.
2. Give an `id` only to elements that need one, and never use the same `id` twice.
3. Do not put children inside a `Leaf`.
4. Prefer small changes to an existing page over rewriting the whole page.
5. Treat pages from other people as untrusted. They can contain links, media addresses and
   scripts.
6. Open the result in UltraWeb and check it before you share it.

## Known problems

These are faults in the current application, not rules of the format.

- **Drawings on a `Canvas` are not saved.** Only an empty canvas is restored.
- **An image or video loses its margin** when it is saved with a `height`.
- **A spotlight in a `Lighting` effect loses one of its settings** (the X position it points at)
  when a page is loaded.

## Planned changes

- Add a format version number.
- Replace packed strings with ordinary JSON fields.
- Store links and scripts as normal JSON instead of JSON inside strings.
- Give each kind of data its own field, instead of sharing `userData`.
- Publish a JSON Schema, so that other tools can check a page automatically.

Pages in the current format must remain readable after these changes.

## Related documents

- [Architecture](../architecture/README.md)
- [Sandbox](../sandbox/README.md)
- [Roadmap](../roadmap/README.md)

