# HTML Minifiers Benchmarks

Updated: 2026-12-01

This benchmark measures how well different tools minify real-world HTML pages.
For every URL, the page is fetched and the same source HTML is passed to each minifier.
Each minifier is run with aggressive settings, including CSS/JS/SVG optimization when supported.
Results are reported as minification rate (percentage size reduction vs the original HTML).
Higher is better.

[html-minifier-terser]: https://www.npmjs.com/package/html-minifier-terser/v/7.2.0
[html-minifier-next]: https://www.npmjs.com/package/html-minifier-next/v/9.1.2
[htmlnano]: https://www.npmjs.com/package/htmlnano/v/3.7.0
[minify]: https://www.npmjs.com/package/@tdewolff/minify/v/2.24.8
[minify-html]: https://www.npmjs.com/package/@minify-html/node/v/0.18.1
[swc-html]: https://www.npmjs.com/package/@swc/html/v/1.16.22

| Website                                                         | Source (KB) | [html-minifier-terser] | [html-minifier-next] | [htmlnano] |  [minify] | [minify-html] | [swc-html] |
| --------------------------------------------------------------- | ----------: | ---------------------: | -------------------: | ---------: | --------: | ------------: | ---------: |
| [alistapart.com](https://alistapart.com/)                       |          65 |                   6.7% |                10.8% |  **35.0%** |     10.1% |          7.9% |      10.8% |
| [stackoverflow.blog](https://stackoverflow.blog/)               |         134 |                   4.0% |             **7.2%** |       7.1% |      4.6% |          5.0% |       5.6% |
| [developer.mozilla.org](https://developer.mozilla.org/en-US/)   |         119 |                  39.1% |                42.1% |  **47.0%** |     41.2% |         41.1% |      41.6% |
| [en.wikipedia.org](https://en.wikipedia.org/wiki/Main_Page)     |         256 |                   4.6% |                 7.7% |   **9.9%** |      5.9% |          5.9% |       6.2% |
| [html.spec.whatwg.org](https://html.spec.whatwg.org/multipage/) |         152 |                  -3.9% |                 0.3% |       0.2% |      0.3% |          0.2% |   **1.5%** |
| [edri.org](https://edri.org)                                    |          86 |                   6.7% |                13.7% |  **31.4%** |     11.3% |          7.1% |      11.9% |
| [lafrenchtech.gouv.fr](https://lafrenchtech.gouv.fr/)           |         186 |                  26.6% |                30.7% |  **68.0%** |     29.8% |         27.1% |      30.5% |
| [mastodon.social](https://mastodon.social/explore)              |          36 |                   4.3% |                 9.2% |       9.2% |      5.5% |          7.9% |   **9.3%** |
| [css-tricks.com](https://css-tricks.com)                        |         170 |                   9.9% |                14.0% |  **23.9%** |     12.5% |          9.9% |      13.9% |
| [w3.org](https://w3.org/)                                       |          48 |                  18.7% |            **24.3%** |      24.0% |     23.9% |         19.9% |      23.9% |
| [un.org](https://un.org/en/)                                    |         162 |                  13.4% |                22.4% |  **42.0%** |     19.0% |         14.3% |      16.6% |
| [github.com](https://github.com/)                               |         525 |                   1.7% |            **17.3%** |      17.2% |      4.7% |          4.1% |       4.4% |
| [apple.com](https://apple.com/)                                 |         248 |                   6.0% |            **10.0%** |       9.1% |      7.6% |          6.7% |       6.9% |
| [home.cern](https://home.cern)                                  |         294 |                   4.2% |                11.8% |  **25.2%** |      8.0% |          4.6% |      10.1% |
| [eff.org](https://eff.org)                                      |          54 |                   9.1% |            **16.5%** |      15.4% |     13.5% |         11.6% |      13.5% |
| [weather.com](https://weather.com)                              |         459 |                   0.5% |            **10.5%** |      10.0% |      8.3% |          0.8% |       8.2% |
| [leanpub.com](https://leanpub.com)                              |         529 |                   1.2% |                 8.5% |   **9.2%** |      5.0% |          1.8% |       5.5% |
| [bbc.co.uk](https://bbc.co.uk)                                  |         705 |                   0.8% |             **7.3%** |       6.7% |      4.6% |          1.2% |       6.5% |
| [faz.net](https://faz.net/aktuell/)                             |        1417 |                   3.9% |                 6.3% |  **16.9%** |      4.3% |          4.2% |       9.2% |
| [tc39.es](https://tc39.es/ecma262/)                             |        7643 |                   5.6% |             **7.9%** |       7.2% |      6.4% |          6.0% |       7.8% |
| **Avg. minify rate**                                            |             |               **8.2%** |            **13.9%** |  **20.7%** | **11.3%** |      **9.4%** |  **12.2%** |

New HTML minifiers are welcome!
Please submit a PR to add a new minifier to the benchmark, or open an issue to request it.

## Benchmark

Run the benchmark locally:

```bash
npm install --omit=dev
npm run benchmark
```

After that `README.md` will be updated with the new benchmark data.

> README.md is generated dynamically from README.template.md. So don't alter it.
