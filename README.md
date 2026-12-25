# HTML Minifiers Benchmarks

Updated: 2026-12-25

This benchmark measures how well different tools minify real-world HTML pages.
For every URL, the page is fetched and the same source HTML is passed to each minifier.
Each minifier is run with aggressive settings, including CSS/JS/SVG optimization when supported.
Results are reported as minification rate (percentage size reduction vs the original HTML).
Higher is better.

[html-minifier-terser]: https://www.npmjs.com/package/html-minifier-terser/v/7.2.0
[html-minifier-next]: https://www.npmjs.com/package/html-minifier-next/v/9.1.4
[htmlnano]: https://www.npmjs.com/package/htmlnano/v/3.8.0
[minify]: https://www.npmjs.com/package/@tdewolff/minify/v/2.24.8
[minify-html]: https://www.npmjs.com/package/@minify-html/node/v/0.18.1
[swc-html]: https://www.npmjs.com/package/@swc/html/v/1.16.32

| Website                                                         | Source (KB) | [html-minifier-terser] | [html-minifier-next] | [htmlnano] |  [minify] | [minify-html] | [swc-html] |
| --------------------------------------------------------------- | ----------: | ---------------------: | -------------------: | ---------: | --------: | ------------: | ---------: |
| [alistapart.com](https://alistapart.com/)                       |          67 |                   6.6% |                10.7% |  **35.8%** |      9.9% |          7.7% |      10.7% |
| [css-tricks.com](https://css-tricks.com)                        |          12 |                   7.6% |            **36.3%** |      31.9% |     17.6% |          7.9% |      23.9% |
| [lafrenchtech.gouv.fr](https://lafrenchtech.gouv.fr/)           |           1 |                   4.9% |            **12.0%** |       7.9% |      7.9% |          7.5% |       7.5% |
| [developer.mozilla.org](https://developer.mozilla.org/en-US/)   |         115 |                  39.3% |            **42.3%** |      41.7% |     41.5% |         41.5% |      42.0% |
| [stackoverflow.blog](https://stackoverflow.blog/)               |         137 |                   4.0% |             **7.1%** |       7.0% |      4.5% |          4.9% |       5.5% |
| [mastodon.social](https://mastodon.social/explore)              |          36 |                   4.3% |                 9.2% |       9.2% |      5.5% |          7.9% |   **9.3%** |
| [w3.org](https://w3.org/)                                       |          49 |                  18.2% |            **23.8%** |      23.4% |     23.4% |         19.4% |      23.4% |
| [en.wikipedia.org](https://en.wikipedia.org/wiki/Main_Page)     |         260 |                   4.6% |                 7.6% |   **9.7%** |      5.8% |          5.9% |       6.2% |
| [apple.com](https://apple.com/)                                 |         246 |                   6.2% |             **9.1%** |   **9.1%** |      7.6% |          6.7% |       7.0% |
| [edri.org](https://edri.org)                                    |          87 |                   6.6% |                13.6% |  **32.1%** |     11.1% |          7.1% |      11.8% |
| [html.spec.whatwg.org](https://html.spec.whatwg.org/multipage/) |         152 |                  -3.9% |                 0.3% |       0.2% |      0.3% |          0.2% |   **1.5%** |
| [un.org](https://un.org/en/)                                    |         161 |                  13.3% |                22.4% |  **42.3%** |     19.0% |         14.2% |      16.6% |
| [weather.com](https://weather.com)                              |         400 |                   0.6% |            **10.8%** |      10.2% |      8.7% |          0.9% |       8.7% |
| [eff.org](https://eff.org)                                      |          54 |                   9.2% |            **16.6%** |      15.4% |     13.6% |         11.7% |      13.5% |
| [github.com](https://github.com/)                               |         520 |                   1.7% |            **17.4%** |      17.3% |      4.7% |          4.1% |       4.4% |
| [home.cern](https://home.cern)                                  |         356 |                   3.4% |                 9.6% |  **21.5%** |      6.8% |          3.7% |       8.3% |
| [leanpub.com](https://leanpub.com)                              |         734 |                   1.2% |                 7.7% |   **8.1%** |      4.7% |          1.8% |       5.2% |
| [bbc.co.uk](https://bbc.co.uk)                                  |         687 |                   0.8% |             **7.3%** |       6.9% |      4.7% |          1.2% |       6.4% |
| [faz.net](https://faz.net/aktuell/)                             |        1444 |                   3.4% |                 5.2% |      15.3% |       N/A |          3.7% |       8.2% |
| [tc39.es](https://tc39.es/ecma262/)                             |        7647 |                   5.6% |             **7.9%** |       7.2% |      6.4% |          6.0% |       7.8% |
| **Avg. minify rate**                                            |             |               **7.1%** |            **14.3%** |  **17.7%** | **10.7%** |      **8.4%** |  **11.6%** |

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
