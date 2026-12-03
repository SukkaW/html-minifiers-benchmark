# HTML Minifiers Benchmarks

Updated: 2026-12-03

This benchmark measures how well different tools minify real-world HTML pages.
For every URL, the page is fetched and the same source HTML is passed to each minifier.
Each minifier is run with aggressive settings, including CSS/JS/SVG optimization when supported.
Results are reported as minification rate (percentage size reduction vs the original HTML).
Higher is better.

[html-minifier-terser]: https://www.npmjs.com/package/html-minifier-terser/v/7.2.0
[html-minifier-next]: https://www.npmjs.com/package/html-minifier-next/v/9.1.3
[htmlnano]: https://www.npmjs.com/package/htmlnano/v/3.7.0
[minify]: https://www.npmjs.com/package/@tdewolff/minify/v/2.24.8
[minify-html]: https://www.npmjs.com/package/@minify-html/node/v/0.18.1
[swc-html]: https://www.npmjs.com/package/@swc/html/v/1.16.22

| Website                                                         | Source (KB) | [html-minifier-terser] | [html-minifier-next] | [htmlnano] |  [minify] | [minify-html] | [swc-html] |
| --------------------------------------------------------------- | ----------: | ---------------------: | -------------------: | ---------: | --------: | ------------: | ---------: |
| [alistapart.com](https://alistapart.com/)                       |          65 |                   6.7% |                10.8% |  **35.0%** |     10.1% |          7.9% |      10.8% |
| [developer.mozilla.org](https://developer.mozilla.org/en-US/)   |         119 |                  39.3% |                42.3% |  **47.2%** |     41.4% |         41.3% |      41.8% |
| [css-tricks.com](https://css-tricks.com)                        |         170 |                  10.0% |                14.1% |  **24.3%** |     12.6% |         10.0% |      13.9% |
| [en.wikipedia.org](https://en.wikipedia.org/wiki/Main_Page)     |         254 |                   4.6% |                 7.7% |  **10.0%** |      5.9% |          6.0% |       6.2% |
| [edri.org](https://edri.org)                                    |          86 |                   6.7% |                13.7% |  **31.4%** |     11.3% |          7.1% |      11.9% |
| [github.com](https://github.com/)                               |         525 |                   1.7% |            **17.3%** |      17.2% |      4.7% |          4.1% |       4.4% |
| [leanpub.com](https://leanpub.com)                              |         524 |                   1.2% |                 8.5% |   **9.2%** |      4.9% |          1.8% |       5.5% |
| [html.spec.whatwg.org](https://html.spec.whatwg.org/multipage/) |         152 |                  -3.9% |                 0.3% |       0.2% |      0.3% |          0.2% |   **1.5%** |
| [mastodon.social](https://mastodon.social/explore)              |          36 |                   4.3% |                 9.2% |       9.2% |      5.5% |          7.9% |   **9.3%** |
| [eff.org](https://eff.org)                                      |          54 |                   9.1% |            **16.6%** |      15.5% |     13.6% |         11.6% |      13.6% |
| [stackoverflow.blog](https://stackoverflow.blog/)               |         135 |                   4.0% |             **7.2%** |       7.1% |      4.6% |          4.9% |       5.6% |
| [home.cern](https://home.cern)                                  |         357 |                   3.5% |                 9.7% |  **21.7%** |      6.9% |          3.8% |       8.4% |
| [apple.com](https://apple.com/)                                 |         118 |                   4.2% |             **8.1%** |       8.0% |      5.8% |          4.7% |       5.3% |
| [w3.org](https://w3.org/)                                       |          48 |                  18.7% |            **24.3%** |      24.0% |     23.9% |         19.9% |      23.9% |
| [weather.com](https://weather.com)                              |         458 |                   0.5% |            **10.3%** |       9.8% |      8.4% |          0.7% |       8.3% |
| [bbc.co.uk](https://bbc.co.uk)                                  |         725 |                   0.8% |             **7.0%** |       6.6% |      4.7% |          1.2% |       6.2% |
| [un.org](https://un.org/en/)                                    |         163 |                  13.4% |                22.4% |  **42.0%** |     19.0% |         14.3% |      16.6% |
| [faz.net](https://faz.net/aktuell/)                             |        1414 |                   3.9% |                 6.2% |  **16.8%** |      4.3% |          4.2% |       9.2% |
| [tc39.es](https://tc39.es/ecma262/)                             |        7643 |                   5.6% |             **7.9%** |       7.2% |      6.4% |          6.0% |       7.8% |
| [lafrenchtech.gouv.fr](https://lafrenchtech.gouv.fr/)           |         187 |                  26.5% |                30.7% |  **67.7%** |     29.8% |         27.0% |      30.5% |
| **Avg. minify rate**                                            |             |               **8.0%** |            **13.7%** |  **20.5%** | **11.2%** |      **9.2%** |  **12.0%** |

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
