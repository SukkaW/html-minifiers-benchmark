# HTML Minifiers Benchmarks

Updated: 2026-12-16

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
[swc-html]: https://www.npmjs.com/package/@swc/html/v/1.16.31

| Website                                                         | Source (KB) | [html-minifier-terser] | [html-minifier-next] | [htmlnano] |  [minify] | [minify-html] | [swc-html] |
| --------------------------------------------------------------- | ----------: | ---------------------: | -------------------: | ---------: | --------: | ------------: | ---------: |
| [alistapart.com](https://alistapart.com/)                       |          67 |                   6.6% |                10.7% |  **35.8%** |      9.9% |          7.7% |      10.7% |
| [developer.mozilla.org](https://developer.mozilla.org/en-US/)   |         120 |                  39.3% |            **42.2%** |      41.6% |     41.4% |         41.3% |      41.8% |
| [css-tricks.com](https://css-tricks.com)                        |         170 |                   9.9% |                14.1% |  **23.9%** |     12.5% |         10.0% |      13.9% |
| [leanpub.com](https://leanpub.com)                              |         621 |                   1.1% |                 7.8% |   **8.3%** |      4.7% |          1.8% |       5.0% |
| [w3.org](https://w3.org/)                                       |          49 |                  18.2% |            **23.7%** |      23.4% |     23.3% |         19.4% |      23.3% |
| [mastodon.social](https://mastodon.social/explore)              |          36 |                   4.3% |                 9.2% |       9.2% |      5.5% |          7.9% |   **9.3%** |
| [stackoverflow.blog](https://stackoverflow.blog/)               |         135 |                   4.0% |             **7.1%** |       7.0% |      4.5% |          4.8% |       5.5% |
| [github.com](https://github.com/)                               |         525 |                   1.7% |            **17.3%** |      17.2% |      4.7% |          4.1% |       4.4% |
| [edri.org](https://edri.org)                                    |          87 |                   6.6% |                13.6% |  **32.1%** |     11.1% |          7.1% |      11.8% |
| [en.wikipedia.org](https://en.wikipedia.org/wiki/Main_Page)     |         261 |                   4.6% |                 7.6% |   **9.8%** |      5.8% |          5.9% |       6.2% |
| [eff.org](https://eff.org)                                      |          53 |                   9.3% |            **16.8%** |      15.6% |     13.9% |         11.9% |      13.8% |
| [apple.com](https://apple.com/)                                 |         247 |                   6.0% |                 9.0% |   **9.2%** |      7.7% |          6.8% |       7.0% |
| [html.spec.whatwg.org](https://html.spec.whatwg.org/multipage/) |         152 |                  -3.9% |                 0.3% |       0.2% |      0.3% |          0.2% |   **1.5%** |
| [lafrenchtech.gouv.fr](https://lafrenchtech.gouv.fr/)           |         187 |                  26.5% |                30.7% |  **67.7%** |     29.8% |         27.0% |      30.5% |
| [home.cern](https://home.cern)                                  |         355 |                   3.4% |                 9.7% |  **21.6%** |      6.8% |          3.7% |       8.3% |
| [weather.com](https://weather.com)                              |         414 |                   0.5% |            **10.8%** |      10.2% |      8.6% |          0.8% |       8.5% |
| [un.org](https://un.org/en/)                                    |         163 |                  13.4% |                22.4% |  **42.0%** |     19.0% |         14.3% |      16.6% |
| [bbc.co.uk](https://bbc.co.uk)                                  |         804 |                   0.8% |             **7.2%** |       6.7% |      4.8% |          1.2% |       6.4% |
| [faz.net](https://faz.net/aktuell/)                             |        1451 |                   3.4% |                 5.1% |      15.3% |       N/A |          3.7% |       8.2% |
| [tc39.es](https://tc39.es/ecma262/)                             |        7643 |                   5.6% |             **7.9%** |       7.2% |      6.4% |          6.0% |       7.8% |
| **Avg. minify rate**                                            |             |               **8.3%** |            **14.1%** |  **20.5%** | **11.6%** |      **9.6%** |  **12.2%** |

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
