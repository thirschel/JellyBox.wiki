# Image resize

Static PNG, JPEG, or WebP fitted inside explicit maximum width and height, preserving aspect ratio with integer pixel rounding. No enlargement by default; optional enlargement still obeys output limits. Re-encodes to the source format unless another format is explicitly chosen.

## Usage, limits, and caveats

Enter a maximum width and height in pixels. Jellybox fits the oriented source inside that box and rounds dimensions to whole pixels without changing the aspect ratio. Leave enlargement off to avoid upscaling.

Choose PNG, JPEG, or WebP output, or keep the source format. Each input must fit **16 MiB**, **16,000,000 pixels**, and **8,192 pixels per side**; output dimensions obey the same pixel limits. Encoded output must fit **32 MiB**. Processing runs in a worker with a **30-second deadline**. Re-encoding can change metadata, colors, and file size.

[File intake and browser requirements](https://github.com/thirschel/JellyBox/wiki/browser-files) · [Image limits, formats, and fidelity](https://github.com/thirschel/JellyBox/wiki/image-processing)

[All tools](https://github.com/thirschel/JellyBox/wiki/Tool-reference) · [Privacy and browser behavior](https://github.com/thirschel/JellyBox/wiki/privacy) · [Shared limits](https://github.com/thirschel/JellyBox/wiki/limits)
