# JavaScript Markdown to HTML

- Showdown
  - Abandoned

- [Pagedown](http://code.google.com/p/pagedown/)
  - Maintained version of Showdown for Stack Overflow
  - No Markdown Extra features
  - No GitHub Flavored Markdown
  - Slowest markdown parser by far
  - Added [fenced code blocks](https://github.com/bootstraponline/js_markdown_tables/blob/master/pagedown/Markdown.Converter.js#L161) for GitHub syntax highlighting
  - Submitted [patch for table support](http://code.google.com/p/pagedown/issues/detail?id=22)
  - Submitted [h4-6 fix](http://code.google.com/p/pagedown/issues/detail?id=29)

- [Marked](https://github.com/chjj/marked)
  - No Markdown Extra features (for example tables)
  - [GitHub Flavored Markdown](https://github.com/suan/github-flavored-markdown-test/blob/master/README.md) features broken or missing

- [Sundown via Emscripten](https://github.com/bootstraponline/sundown)
 - Great when it works
 - More difficult to debug compared to hand written JavaScript
 - Requires [Typed Array](http://caniuse.com/typedarrays) support
 - Faster than pagedown/showdown

```javascript
// https://github.com/bootstraponline/livepreview_benchmark r41
emscript x 1.70 ops/sec ±4.02% (13 runs sampled)
pagedown x 0.27 ops/sec ±12.24% (6 runs sampled)
markdown deep x 4.54 ops/sec ±3.72% (28 runs sampled)
Fastest is markdown deep
Emscripten is 642% faster vs pagedown
Emscripten is 267% slower vs markdown deep
```

- [js markdown extra](https://github.com/tanakahisateru/js-markdown-extra)
  - "possibility of entering infinite loop by some user input"
  - Regex from PHP not ported properly

- [Markdown Deep](https://github.com/toptensoftware/markdowndeep)
  - Almost full PHP Markdown Extra support
  - No GitHub markdown
      - Fenced code blocks only support ~~~ and not ```
      - No support for language in fenced code blocks for highlighting
  - [Patches for missing gfm features in my fork](https://github.com/bootstraponline/markdowndeep)
  - Not maintained (~1 year no updates)
  - Most complete hand written JS markdown lib
  - Faster than emscripten & pagedown/showdown

# JavaScript HTML to Markdown
- [to-markdown](https://github.com/domchristie/to-markdown)
  - [No support](https://github.com/domchristie/to-markdown/issues/14) for GitHub Flavored Markdown
- [reMarked.js](https://github.com/leeoniya/reMarked.js)
  - Better support for GitHub Flavored Markdown

# Markdown References
- https://github.com/suan/github-flavored-markdown-test/blob/master/README.md
- http://github.github.com/github-flavored-markdown/sample_content.html
- http://michelf.com/projects/php-markdown/extra/