# Image crop

Crops one explicit integer-pixel rectangle within the oriented source. X/Y start at the top-left (0, 0); width/height must be positive. Shows a bounded selection preview and exact dimensions. Rejects empty or out-of-bounds rectangles without clamping or resizing.

## Usage, limits, and caveats

Choose **Load image preview**, then enter X, Y, width, and height in whole pixels. Coordinates refer to the oriented full-size image, not the thumbnail. X/Y begin at the top-left (0, 0). A full-frame or one-pixel rectangle works; empty or out-of-bounds rectangles fail without clamping.

Each input must fit **16 MiB**, **16,000,000 pixels**, and **8,192 pixels per side**. Output obeys the same pixel limits and a **32 MiB** encoded-byte cap. Processing runs in a worker with a **30-second deadline**. The selection preview shows the rectangle; the result preview shows a thumbnail of the encoded crop.

[File intake and browser requirements](https://github.com/thirschel/JellyBox/wiki/browser-files) · [Image limits, formats, and fidelity](https://github.com/thirschel/JellyBox/wiki/image-processing)

[All tools](https://github.com/thirschel/JellyBox/wiki/Tool-reference) · [Privacy and browser behavior](https://github.com/thirschel/JellyBox/wiki/privacy) · [Shared limits](https://github.com/thirschel/JellyBox/wiki/limits)
