# Third-party notices

The code written for this project is released under the MIT licence (see `LICENSE`). This file covers the parts
that come from others.

## Neroxis Map Generator

`server/NeroxisGen_1.8.8.jar` is the 1.8.8 release of the
[Neroxis Map Generator](https://github.com/FAForever/Neroxis-Map-Generator)
([release page](https://github.com/FAForever/Neroxis-Map-Generator/releases/tag/1.8.8)). It is redistributed here
so that the service runs without a separate download. The jar also bundles third-party libraries; their licences
and notices are inside the jar, in `META-INF/`.

```text
MIT License

Copyright (c) 2020 Peter Ziegler

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Font

The page title uses the Righteous font from Google Fonts, licensed under the SIL Open Font License. Next.js
(`@next/font/google`) downloads it at build time and serves it with the app; no font file is stored in this
repository.

## Libraries

The npm and Python packages are installed from `package-lock.json` and `server/requirements.txt`, and each keeps
its own licence.

## The game

*Supreme Commander: Forged Alliance* is a trademark of its respective owners. This is a fan project, not affiliated
with or endorsed by them. The generated maps are created by the Neroxis generator; no game files are included.
