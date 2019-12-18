## Naming the markdown file:

The GitHub Wiki will use the name of the markdown file as the title of the page. Ensure that you have capitalized the filename in the correct places to reflect how you would want the title presented. e.g.

Filename `This-is-a-Guide.md` will result in the title `This is a Guide`.

Ensure that you do NOT create a duplicate filename of an existing file when naming your markdown file. A GitHub MediaWiki entry will resolve from the `/wiki` root irrespective of the file being in a nested directory therefore the name of a file can only exist once.

Do NOT use the following characters in your filenames: `\ / : * ? " < > |`

## Adding a Link:

[[Link Text|Guest-Additions.md]]

## Anchor Linking

You can anchor link to any titles, but the title must be in lowercase when being linked. Characters such as a colon must be omitted.

_Example:_

The link to the anchor:

`[Link to Anchor](#this-is-an-anchor)`

The anchor that is being linked to:

`## This is an Anchor:`

If you title is a numbered item, you would include the number from the title and then add a hyphen where the space character would be.

**Example:**

The link to the anchor:

`[Link to Numbered Anchor](#1-this-is-a-numbered-anchor)`

The anchor that is being linked to:

`## 1. This is a Numbered Anchor:`

## Adding an Image:

**Wiki format:**

Add your image to the Wiki folder, then you can link it within double square brackets:

`[[new-image.png]]`

The `alt` code is added by appending `|alt=` to the end of the filename e.g.

`[[new-image.png|alt=New Image]]`

**Markdown format:**

Add your image to the Wiki folder, then you can link to it using the markdown format e.g.

`![New Image](new-image.png)`

or

`![New image](./new-image.png)`
