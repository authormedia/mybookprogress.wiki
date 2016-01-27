MyBookProgress includes a Style Pack system that allows you to modify how your progress bars look and feel and to distribute these stylings to other users.

## Anatomy of a Style Pack

MyBookProgress Style Packs will consist of three main files, accompanied by any extra resources such as images that are used in styling.

Let's look at these files individually:

### 1. The Stylesheet (style.css)

This is the CSS stylesheet which controls the presentation (visual design and layout) of the progress bar and supporting content when your style pack is active. This is the most important file in the Style Pack and is the only file that is **mandatory** to have to create a valid style pack.

In addition to CSS style information for your Style Pack, this stylesheet provides details about the Pack in the form of comments. The stylesheet **must** provide details about the Style Pack in their stylesheet comment  headers, and **no two Style Packs are allowed to have the same details** listed, as this will lead to problems in the Style Pack selector. If you make your own Style Pack by copying an existing one, make sure you change this information first.

### 2. The JavaScript (style.js)

If present, this JavaScript file will be included on the user's frontend pages when your style pack is active. This allows you to add any special affects to the progress bars upon loading that would not be possible with CSS alone. Note that this JavaScript will be included on pages that may have many progress bars or none at all, so take this into account when creating your logic.

**Important Guidelines:** Your Style Pack must not break completely in the absence of JavaScript. It must have a fallback display, without special effects, that is shown if JavaScript is not enabled. The JavaScript file is intended to be used only to allow unique effects which are not otherwise possible, and you should **not** use JavaScript to achieve effects which can be done via CSS. The excessive use of JavaScript can heavily impair page loading times and responsiveness.

### 3. A Preview Image (preview.jpg)

It is highly recommended that you include an image file that shows a preview of what your Style Pack looks like, which will be displayed on the Style Pack selector in the MyBookProgress Style tab. This image should be 300 pixels wide and 225 pixels high, and does not have to be a .jpg, any standard web image format will work.