# Image compress

Re-encodes at the original oriented dimensions. Quality 1-100 applies to JPEG / WebP only. PNG is a re-encode with no guaranteed saving; converting PNG to JPEG / WebP requires an explicit format choice. Reports actual original and output byte sizes, including larger-output and no-reduction outcomes. Reports the encoded result rather than substituting the original file.

## Usage, limits, and caveats

Choose JPEG/WebP quality from **1-100**, or re-encode PNG without a lossy-quality setting. Choose another format if you want to convert as well as re-encode.

Each input must fit **16 MiB**, **16,000,000 pixels**, and **8,192 pixels per side**. Encoded output must fit **32 MiB**. Processing runs in a worker with a **30-second deadline**. Compare the reported byte sizes before downloading: the output may be larger, and PNG re-encoding offers no guaranteed saving. Jellybox reports the encoded result rather than substituting the original file.

[File intake and browser requirements](https://github.com/thirschel/JellyBox/wiki/browser-files) · [Image limits, formats, and fidelity](https://github.com/thirschel/JellyBox/wiki/image-processing)

[All tools](https://github.com/thirschel/JellyBox/wiki/Tool-reference) · [Privacy and browser behavior](https://github.com/thirschel/JellyBox/wiki/privacy) · [Shared limits](https://github.com/thirschel/JellyBox/wiki/limits)
