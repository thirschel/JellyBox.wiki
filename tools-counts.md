# Text counts

Whitespace-separated words, Unicode code points, UTF-8 bytes, and CR/LF/CRLF-delimited lines. Empty text has zero lines; a final line break adds an empty line. Code points are not visual graphemes.

## Usage, limits, and caveats

Input accepts **2,000,000 UTF-16 code units**. Words follow JavaScript `\S+` whitespace boundaries. The character count measures code points, so combining marks and joined emoji can count as several characters. Unpaired Unicode surrogates fail.

The report contains words, characters, bytes, and lines. Use [Unicode code-point inspector](https://github.com/thirschel/JellyBox/wiki/tools-code-points) to inspect individual characters.

[All tools](https://github.com/thirschel/JellyBox/wiki/Tool-reference) · [Privacy and browser behavior](https://github.com/thirschel/JellyBox/wiki/privacy) · [Shared limits](https://github.com/thirschel/JellyBox/wiki/limits)
