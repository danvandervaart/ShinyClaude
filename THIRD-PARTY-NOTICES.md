# Third-party notices

ShinyClaude ships the components below inside its VSIX. The JavaScript and CSS files are embedded in `ShinyClaude.dll` and unpacked to a temp folder for the chat window (`Resources/webui/` in the source tree). Each one stays under its own licence.

When you update a bundled library, update its version here too.

## Code

| Component | Version | Files | Licence |
|---|---|---|---|
| [marked](https://github.com/markedjs/marked) | 15.0.12 | `marked.min.js` | MIT |
| [DOMPurify](https://github.com/cure53/DOMPurify) | 3.2.6 | `purify.min.js` | Apache-2.0 or MPL-2.0 (dual), used under MPL-2.0 |
| [highlight.js](https://github.com/highlightjs/highlight.js) | 11.11.1 | `highlight.min.js`, `highlight.css` (its VS 2015 theme) | BSD-3-Clause |
| [xterm.js](https://github.com/xtermjs/xterm.js) (`@xterm/xterm`) | 6.x * | `xterm.js`, `xterm.css` | MIT |
| [xterm.js fit addon](https://github.com/xtermjs/xterm.js/tree/master/addons/addon-fit) (`@xterm/addon-fit`) | matches xterm.js | `xtermfit.js` | MIT |
| [KaTeX](https://github.com/KaTeX/KaTeX) | 0.19.1 | `katex.min.js`, `katex.min.css` (font paths flattened, woff2 only), `KaTeX_*.woff2` (its fonts) | MIT |
| [Mermaid](https://github.com/mermaid-js/mermaid) | 12.4.1 | `mermaid.min.js` (its single-file IIFE build, which bundles its dependencies; see below) | MIT |
| [Microsoft Edge WebView2 SDK](https://www.nuget.org/packages/Microsoft.Web.WebView2) | 1.0.3967.48 | `Microsoft.Web.WebView2.Core.dll`, `.Wpf.dll`, `.WinForms.dll`, `WebView2Loader.dll` | BSD-3-Clause (Microsoft) |
| [GitHub Copilot SDK](https://github.com/github/copilot-sdk) (`GitHub.Copilot.SDK`) | 1.0.34 | `CopilotBridge/GitHub.Copilot.SDK.dll` | MIT |
| [Microsoft.Extensions.AI.Abstractions](https://www.nuget.org/packages/Microsoft.Extensions.AI.Abstractions) | 10.11.0 | `CopilotBridge/Microsoft.Extensions.AI.Abstractions.dll` | MIT (Microsoft) |
| [Microsoft.Extensions.Logging.Abstractions](https://www.nuget.org/packages/Microsoft.Extensions.Logging.Abstractions) | 10.0.14 | `CopilotBridge/Microsoft.Extensions.Logging.Abstractions.dll` | MIT (Microsoft) |
| [Microsoft.Extensions.DependencyInjection.Abstractions](https://www.nuget.org/packages/Microsoft.Extensions.DependencyInjection.Abstractions) | 10.0.14 | `CopilotBridge/Microsoft.Extensions.DependencyInjection.Abstractions.dll` | MIT (Microsoft) |

\* The bundled `xterm.js` build has had its version banner stripped. Its option set (`overviewRuler.width`, `reflowCursorLine`, `scrollOnEraseInDisplay`) matches the 6.x line. Record the exact version here the next time it's replaced.

DOMPurify source for the bundled version: <https://github.com/cure53/DOMPurify/tree/3.2.6>. The minified file keeps its own `@license` banner.

### MIT licence (marked, xterm.js, xterm.js fit addon, KaTeX, Mermaid)

- marked: Copyright (c) 2018+, MarkedJS (https://github.com/markedjs/). Copyright (c) 2011-2018, Christopher Jeffrey (https://github.com/chjj/).
- xterm.js and the fit addon: Copyright (c) 2017-2019, The xterm.js authors (https://github.com/xtermjs/xterm.js). Copyright (c) 2014-2016, SourceLair Private Company (https://www.sourcelair.com). Copyright (c) 2012-2013, Christopher Jeffrey (https://github.com/chjj/).
- KaTeX and its fonts: Copyright (c) 2013-2020 Khan Academy and other contributors (https://github.com/KaTeX/KaTeX).
- Mermaid: Copyright (c) 2014 - 2022 Knut Sveidqvist (https://github.com/mermaid-js/mermaid). Its bundle `mermaid.min.js` includes these packages under their own licences (MIT unless named): @braintree/sanitize-url, @iconify/utils, @mermaid-js/parser, @upsetjs/venn.js, chevrotain (Apache-2.0), cytoscape, cytoscape-cose-bilkent, cytoscape-fcose, d3 and d3-sankey (ISC and BSD-3-Clause), dagre-d3-es, dayjs, DOMPurify (Apache-2.0 or MPL-2.0), elkjs (EPL-2.0), es-toolkit, KaTeX, khroma, marked, roughjs, stylis, ts-dedent. The minified file keeps their licence banners; full texts are in each package's repository, for the versions Mermaid 12.4.1 depends on.

```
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
```

### BSD-3-Clause licence (highlight.js)

Copyright (c) 2006, Ivan Sagalaev. Copyright (c) 2006-2024, Josh Goebel and other contributors. All rights reserved.

```
Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its
   contributors may be used to endorse or promote products derived from
   this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### BSD-3-Clause licence (Microsoft Edge WebView2 SDK)

Copyright (C) Microsoft Corporation. All rights reserved.

```
Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * The name of Microsoft Corporation, or the names of its contributors
may not be used to endorse or promote products derived from this
software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

The WebView2 package's own `NOTICE.txt` lists the open-source material inside Microsoft's binaries. Microsoft makes that source available at <https://3rdpartysource.microsoft.com>.

### GitHub Copilot (the Copilot engine)

The `CopilotBridge/` folder holds ShinyClaude's GitHub Copilot engine, with the libraries listed above, each under the MIT licence (GitHub, Inc. for the Copilot SDK; Microsoft Corporation and the .NET Foundation for Microsoft.Extensions). The MIT licence text is the one above.

The GitHub Copilot runtime itself is **not** in the VSIX. The first time a tab runs on GitHub Copilot, the bridge downloads the release archive of the runtime version its SDK speaks from <https://github.com/github/copilot-cli/releases>, checks it against that release's SHA256SUMS.txt, and unpacks it into `%LocalAppData%\ShinyClaude\copilot-runtime`. It's GitHub's software, under GitHub's own terms, and using it needs a GitHub Copilot plan. Copilot tabs send your prompts and code to GitHub under those terms, not to Anthropic.

## Media

- **Firefly sound clips** (`sfx-*.mp3`: alarm, armed, badidea, believe, betrayal, brain, bugs, bunk, chain, cheerful, fault, guns, heroes, heroics, idiot, kneecaps, landing, leaf, lost, man, math, mighty, misbehave, nopower, pompous, runship, praying, pretty, realme, shiny, shiny2, something, spaceship, steak, theme). Short dialogue excerpts from the TV series *Firefly* and the film *Serenity*, and the show's theme, taken from moviesoundclips.net's Firefly and Serenity pages; betrayal and mighty are the sound of clips from getyarn.io, converted to MP3; pompous and runship were supplied by the publisher. *Firefly* and *Serenity* are © 20th Century Studios and Universal Pictures; these clips are not covered by any open-source licence. The publisher states he is authorised to use them in this extension. Don't redistribute them separately or reuse them in other projects without your own permission.
- **Dive klaxon** (`sfx-klaxon.ogg`). US Navy World War II dive klaxon recording, public domain (a work of the US federal government), from Wikimedia Commons.
- **Logo and ship art** (`ShinyClaude.png`, `serenity.png`, `Resources/ShinyClaude_*.png`). The extension's own artwork. The ship is a cartoon of *Serenity* from *Firefly*; `serenity.png` is cut out of the logo.
- **Flyby ship** (`serenity-flyby.png`). A render of *Serenity* from *Firefly*, cut out of a promotional image with its caption removed. © 20th Century Studios; not covered by any open-source licence. The publisher states he is authorised to use original *Firefly* artwork in this extension.
- **Jayne's hat** (`jayne-hat.png`). A photo of a replica of Jayne Cobb's knitted hat from *Firefly*, with the background removed. Not covered by any open-source licence. The publisher states he is authorised to use original *Firefly* artwork in this extension.
- **Crew portraits** (`crew-*.jpg`, the crew files). The cast's promotional portraits from *Firefly* (Nathan Fillion, Gina Torres, Alan Tudyk, Morena Baccarin, Adam Baldwin, Jewel Staite, Sean Maher, Summer Glau and Ron Glass in character) and a still of *Serenity*, taken from the Firefly wiki (firefly.fandom.com) and cropped. © 20th Century Studios; not covered by any open-source licence. The publisher states he is authorised to use original *Firefly* artwork in this extension. The files' text is the extension's own; the quoted lines are from the series and the film.
- **Menu icons** (`Resources/MenuIcons/MenuIcons_16.png`). The extension's own artwork: the ship is cut out of the logo, and the restart ring and the doctor's bag are drawn by `make-menu-icons.py`.

ShinyClaude is not affiliated with or endorsed by 20th Century Studios or Universal Pictures.
