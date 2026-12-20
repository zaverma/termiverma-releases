# Third-party licenses

Termiverma uses third-party libraries and tools including Tauri, React,
xterm.js, and Rust crates. Their licenses remain applicable independently
of the proprietary license covering Termiverma's original code.

The generated `THIRD_PARTY_NOTICES.txt` contains the locked dependency inventory,
upstream license/notice texts and public source locations for npm production
packages and the all-target Cargo production/build dependency graph. Both files
are included as application resources and in the release kit. The generator
records canonical license terms explicitly when a published crate omits a
license file; it does not invent upstream copyright statements.

Regenerate after dependency changes with:

```sh
python3 scripts/generate_third_party_notices.py
```

The inventory documents the included third-party material; it is not a legal
certification or a change to the license of Termiverma's original code.

The terminal state transfer addon `@xterm/addon-serialize` 0.13.0 uses the MIT
license. Its dependency entry and MIT terms are included in the generated
`THIRD_PARTY_NOTICES.txt` alongside the other xterm.js packages.

## @xterm/addon-search 0.15.0

MIT License. The following notice accompanies the terminal search addon:

Copyright (c) 2017, The xterm.js authors (https://github.com/xtermjs/xterm.js)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
