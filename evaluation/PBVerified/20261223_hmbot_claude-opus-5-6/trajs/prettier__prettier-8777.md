# prettier__prettier-8777

Local evaluation result: unresolved.

Submitted patch SHA-256: `51d7e67b3e23203c6738686d33007264133a331cc1de8b7ea3f54fb81dc97578`

## Submitted run

Claude Code 2.1.355 · Claude Opus 5.6 · high effort

#### 1. bash

~~~
git log --oneline | head -3; git status --short; grep -n '"' package.json | sed -n 1,30p; grep -n -A40 '"scripts"' package.json; grep -rn "ensureAllCommentsPrinted\|prettier-ignore\|hasPrettierIgnore\|hasIgnoreComment\|willPrintOwnComments\|\.printed = " src --include=*.js; cat src/main/core.js | head -150; ls changelog_unreleased changelog_unreleased/*
~~~

#### 2. bash

~~~
cat src/main/ast-to-doc.js src/main/multiparser.js; grep -rln "was not printed" tests* src jest* scripts | head; ls tests | grep -i ignore; ls tests/*/ -d | wc -l; cat tests_config/run_spec.js
~~~

**Result 1**

~~~
exit code 0, 0.7s
d07267184 Test: fix standalone tests with `plugins` option (#8787)
446bc53e2 Build(deps): Bump typescript from 3.9.6 to 3.9.7 (#8779)
f6be730e8 Build(deps-dev): Bump terser-webpack-plugin from 3.0.6 to 3.0.7 (#8780)
 M package.json
2:  "name": "prettier",
3:  "version": "2.1.0-dev",
4:  "description": "Prettier is an opinionated code formatter",
5:  "bin": "./bin/prettier.js",
6:  "repository": "prettier/prettier",
7:  "homepage": "https://prettier.io",
8:  "author": "James Long",
9:  "license": "MIT",
10:  "main": "./index.js",
11:  "browser": "./standalone.js",
12:  "unpkg": "./standalone.js",
13:  "engines": {
14:    "node": ">=10.13.0"
16:  "files": [
17:    "index.js",
18:    "standalone.js",
19:    "src",
20:    "bin"
22:  "dependencies": {
23:    "@angular/compiler": "10.0.4",
24:    "@babel/code-frame": "7.10.4",
25:    "@babel/parser": "7.10.5",
26:    "@glimmer/syntax": "0.54.1",
27:    "@iarna/toml": "2.2.5",
28:    "@typescript-eslint/typescript-estree": "3.6.1",
29:    "angular-estree-parser": "2.1.0",
30:    "angular-html-parser": "1.7.1",
31:    "camelcase": "6.0.0",
32:    "chalk": "4.1.0",
33:    "ci-info": "watson/ci-info#f43f6a1cefff47fb361c88cf4b943fdbcaafe540",
123:  "scripts": {
124-    "prepublishOnly": "echo \"Error: must publish from dist/\" && exit 1",
125-    "prepare-release": "yarn && yarn build && yarn test:dist",
126-    "test": "jest",
127-    "test:dev-package": "cross-env INSTALL_PACKAGE=1 jest",
128-    "test:dist": "cross-env NODE_ENV=production jest",
129-    "test:dist-standalone": "cross-env NODE_ENV=production TEST_STANDALONE=1 jest tests/",
130-    "test:integration": "jest tests_integration",
131-    "perf:repeat": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
132-    "perf:repeat-inspect": "yarn && yarn build && cross-env NODE_ENV=production node --inspect-brk ./dist/bin-prettier.js --debug-repeat ${PERF_REPEAT:-1000} --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
133-    "perf:benchmark": "yarn && yarn build && cross-env NODE_ENV=production node ./dist/bin-prettier.js --debug-benchmark --loglevel debug ${PERF_FILE:-./index.js} > /dev/null",
134-    "lint:typecheck": "tsc",
135-    "lint:eslint": "cross-env EFF_NO_LINK_RULES=true eslint . --format friendly",
136-    "lint:changelog": "node ./scripts/lint-changelog.js",
137-    "lint:prettier": "prettier \"**/*.{md,json,yml,html,css,js}\" --check",
138-    "lint:dist": "eslint --no-eslintrc --no-ignore --env=es6,browser --parser-options=ecmaVersion:2016 \"dist/!(bin-prettier|index|third-party).js\"",
139-    "lint:spellcheck": "cspell \"**/*\" \".github/**/*\"",
140-    "lint:deps": "node ./scripts/check-deps.js",
141-    "build": "node --max-old-space-size=3072 ./scripts/build/build.js",
142-    "build-docs": "node ./scripts/build-docs.js",
143-    "lint": "echo noop"
144-  }
145-}
src/main/core.js:30:function ensureAllCommentsPrinted(astComments) {
src/main/core.js:37:      // If there's a prettier-ignore, we're not printing that sub-tree so we
src/main/core.js:89:  ensureAllCommentsPrinted(astComments);
src/main/comments.js:356:  comment.printed = true;
src/main/ast-to-doc.js:55:      printer.willPrintOwnComments &&
src/main/ast-to-doc.js:56:      printer.willPrintOwnComments(path, options)
src/main/ast-to-doc.js:99:  if (printer.hasPrettierIgnore && printer.hasPrettierIgnore(path)) {
src/common/util.js:557:function hasIgnoreComment(path) {
src/common/util.js:575:  return comment.value.trim() === "prettier-ignore";
src/common/util.js:581:  comment.printed = false;
src/common/util.js:587:    comment.printed = true;
src/common/util.js:700:  hasIgnoreComment,
src/language-css/printer-postcss.js:6:  hasIgnoreComment,
src/language-css/printer-postcss.js:977:      prevNode.text.trim() === "prettier-ignore"
src/language-css/printer-postcss.js:1070:  hasPrettierIgnore: hasIgnoreComment,
src/language-html/utils.js:94:function hasPrettierIgnore(node) {
src/language-html/utils.js:112:  return node.type === "comment" && node.value.trim() === "prettier-ignore";
src/language-html/utils.js:116:  const match = value.trim().match(/^prettier-ignore-attribute(?:\s+([^]+))?$/);
src/language-html/utils.js:602:    (hasPrettierIgnore(node) || shouldPreserveContent(node.parent, options))
src/language-html/utils.js:663:  hasPrettierIgnore,
src/language-html/printer-html.js:35:  hasPrettierIgnore,
src/language-html/printer-html.js:568:    if (hasPrettierIgnore(child)) {
src/language-html/printer-html.js:606:          (hasPrettierIgnore(nextNode) ||
src/language-html/printer-html.js:699:                  const hasPrettierIgnoreAttribute =
src/language-html/printer-html.js:707:                    return hasPrettierIgnoreAttribute(attr)
src/language-graphql/printer-graphql.js:13:const { hasIgnoreComment, isNextLineEmpty } = require("../common/util");
src/language-graphql/printer-graphql.js:685:  hasPrettierIgnore: hasIgnoreComment,
src/language-markdown/printer-markdown.js:810:    /^<!--\s*prettier-ignore(?:-(start|end))?\s*-->$/
src/language-markdown/printer-markdown.js:992:function hasPrettierIgnore(path) {
src/language-markdown/printer-markdown.js:1008:  hasPrettierIgnore,
src/language-markdown/constants.evaluate.js:30:const asciiPunctuationCharset = /* prettier-ignore */ regexpUtil.charset(
src/language-handlebars/utils.js:71:    node.value.trim() === "prettier-ignore"
src/language-handlebars/utils.js:75:function hasPrettierIgnore(path) {
src/language-handlebars/utils.js:86:  hasPrettierIgnore,
src/language-handlebars/printer-glimmer.js:18:  hasPrettierIgnore,
src/language-handlebars/printer-glimmer.js:38:  if (hasPrettierIgnore(path)) {
src/language-js/utils.js:8:  hasIgnoreComment,
src/language-js/utils.js:658:      (comment) => comment.value.trim() === "prettier-ignore"
src/language-js/utils.js:677:function hasPrettierIgnore(path) {
src/language-js/utils.js:678:  return hasIgnoreComment(path) || hasJsxIgnoreComment(path);
src/language-js/utils.js:1173:  hasPrettierIgnore,
src/language-js/printer-estree.js:15:  hasIgnoreComment,
src/language-js/printer-estree.js:68:  hasPrettierIgnore,
src/language-js/printer-estree.js:220:      node.trailingComments[0].printed = true;
src/language-js/printer-estree.js:991:        n.callee.trailingComments[0].printed = true;
src/language-js/printer-estree.js:1922:            if (!n.comments || !n.comments.length || !willPrintOwnComments(p)) {
src/language-js/printer-estree.js:5133:function willPrintOwnComments(path /*, options */) {
src/language-js/printer-estree.js:5154:    (!hasIgnoreComment(path) ||
src/language-js/printer-estree.js:5244:  hasPrettierIgnore,
src/language-js/printer-estree.js:5245:  willPrintOwnComments,
src/language-yaml/utils.js:107:  return comment.value.trim() === "prettier-ignore";
src/language-yaml/utils.js:110:function hasPrettierIgnore(path) {
src/language-yaml/utils.js:340:  hasPrettierIgnore,
src/language-yaml/printer-yaml.js:34:  hasPrettierIgnore,
src/language-yaml/printer-yaml.js:107:    hasPrettierIgnore(path)
"use strict";

const diff = require("diff");

const {
  printer: { printDocToString },
  debug: { printDocToDebug },
} = require("../document");
const { isNodeIgnoreComment, getAlignmentSize } = require("../common/util");
const {
  guessEndOfLine,
  convertEndOfLineToChars,
} = require("../common/end-of-line");
const normalizeOptions = require("./options").normalize;
const massageAST = require("./massage-ast");
const comments = require("./comments");
const parser = require("./parser");
const printAstToDoc = require("./ast-to-doc");
const rangeUtil = require("./range-util");

const BOM = "\uFEFF";

const CURSOR = Symbol("cursor");
const PLACEHOLDERS = {
  cursorOffset: "<<<PRETTIER_CURSOR>>>",
  rangeStart: "<<<PRETTIER_RANGE_START>>>",
  rangeEnd: "<<<PRETTIER_RANGE_END>>>",
};

function ensureAllCommentsPrinted(astComments) {
  if (!astComments) {
    return;
  }

  for (let i = 0; i < astComments.length; ++i) {
    if (isNodeIgnoreComment(astComments[i])) {
      // If there's a prettier-ignore, we're not printing that sub-tree so we
      // don't know if the comments was printed or not.
      return;
    }
  }

  astComments.forEach((comment) => {
    if (!comment.printed) {
      throw new Error(
        'Comment "' +
          comment.value.trim() +
          '" was not printed. Please report this error!'
      );
    }
    delete comment.printed;
  });
}

function attachComments(text, ast, opts) {
  const astComments = ast.comments;
  if (astComments) {
    delete ast.comments;
    comments.attach(astComments, ast, text, opts);
  }
  ast.tokens = [];
  opts.originalText = opts.parser === "yaml" ? text : text.trimEnd();
  return astComments;
}

function coreFormat(text, opts, addAlignmentSize) {
  if (!text || !text.trim().length) {
    return { formatted: "", cursorOffset: 0 };
  }

  addAlignmentSize = addAlignmentSize || 0;

  const parsed = parser.parse(text, opts);
  const { ast } = parsed;
  text = parsed.text;

  if (opts.cursorOffset >= 0) {
    const nodeResult = rangeUtil.findNodeAtOffset(ast, opts.cursorOffset, opts);
    if (nodeResult && nodeResult.node) {
      opts.cursorNode = nodeResult.node;
    }
  }

  const astComments = attachComments(text, ast, opts);
  const doc = printAstToDoc(ast, opts, addAlignmentSize);

  const result = printDocToString(doc, opts);

  ensureAllCommentsPrinted(astComments);
  // Remove extra leading indentation as well as the added indentation after last newline
  if (addAlignmentSize > 0) {
    const trimmed = result.formatted.trim();

    if (result.cursorNodeStart !== undefined) {
      result.cursorNodeStart -= result.formatted.indexOf(trimmed);
    }

    result.formatted = trimmed + convertEndOfLineToChars(opts.endOfLine);
  }

  if (opts.cursorOffset >= 0) {
    let oldCursorNodeStart;
    let oldCursorNodeText;

    let cursorOffsetRelativeToOldCursorNode;

    let newCursorNodeStart;
    let newCursorNodeText;

    if (opts.cursorNode && result.cursorNodeText) {
      oldCursorNodeStart = opts.locStart(opts.cursorNode);
      oldCursorNodeText = text.slice(
        oldCursorNodeStart,
        opts.locEnd(opts.cursorNode)
      );

      cursorOffsetRelativeToOldCursorNode =
        opts.cursorOffset - oldCursorNodeStart;

      newCursorNodeStart = result.cursorNodeStart;
      newCursorNodeText = result.cursorNodeText;
    } else {
      oldCursorNodeStart = 0;
      oldCursorNodeText = text;

      cursorOffsetRelativeToOldCursorNode = opts.cursorOffset;

      newCursorNodeStart = 0;
      newCursorNodeText = result.formatted;
    }

    if (oldCursorNodeText === newCursorNodeText) {
      return {
        formatted: result.formatted,
        cursorOffset: newCursorNodeStart + cursorOffsetRelativeToOldCursorNode,
      };
    }

    // diff old and new cursor node texts, with a special cursor
    // symbol inserted to find out where it moves to

    const oldCursorNodeCharArray = oldCursorNodeText.split("");
    oldCursorNodeCharArray.splice(
      cursorOffsetRelativeToOldCursorNode,
      0,
      CURSOR
    );

    const newCursorNodeCharArray = newCursorNodeText.split("");

changelog_unreleased/TEMPLATE.md
changelog_unreleased/blog-post-intro.md

changelog_unreleased:
TEMPLATE.md
angular
api
blog-post-intro.md
cli
css
flow
graphql
handlebars
html
javascript
json
less
lwc
markdown
mdx
scss
typescript
vue
yaml

changelog_unreleased/angular:
pr-8253.md
pr-8254.md

changelog_unreleased/api:
pr-8390.md
pr-8551.md
pr-8591.md

changelog_unreleased/cli:
pr-8098.md
pr-8586.md

changelog_unreleased/css:
pr-7009.md
pr-7592.md
pr-7844.md
pr-8535.md
pr-8545.md
pr-8567.md

changelog_unreleased/flow:
pr-8365.md
pr-8768.md

changelog_unreleased/graphql:
pr-7721.md
pr-8006.md
pr-8007.md

changelog_unreleased/handlebars:
pr-8375.md
pr-8593.md
pr-8634.md

changelog_unreleased/html:
pr-8013.md
pr-8137.md
pr-8173.md
pr-8275.md
pr-8359.md
pr-8371.md
pr-8381.md
pr-8614.md
pr-8621.md
pr-8643.md

changelog_unreleased/javascript:
pr-6319.md
pr-7875.md
pr-7889.md
pr-8069.md
pr-8097.md
pr-8111.md
pr-8160.md
pr-8255.md
pr-8312.md
pr-8354.md
pr-8376.md
pr-8410.md
pr-8419.md
pr-8431.md
pr-8436.md
pr-8453.md
pr-8461.md
pr-8476.md
pr-8491.md
pr-8508.md
pr-8557.md
pr-8592.md
pr-8731.md
pr-8742.md

changelog_unreleased/json:

changelog_unreleased/less:
pr-8178.md
pr-8360.md

changelog_unreleased/lwc:

changelog_unreleased/markdown:
pr-8140.md
pr-8511.md

changelog_unreleased/mdx:

changelog_unreleased/scss:
pr-8366.md
pr-8675.md

changelog_unreleased/typescript:
pr-8046.md
pr-8422.md
pr-8450.md

changelog_unreleased/vue:
pr-8023.md
pr-8153.md
pr-8280.md
pr-8325.md
pr-8326.md
pr-8337.md
pr-8747.md

changelog_unreleased/yaml:
pr-8355.md
pr-8356.md
pr-8386.md

~~~

**Result 2**

~~~
exit code 0, 0.3s
"use strict";

const assert = require("assert");
const FastPath = require("../common/fast-path");
const doc = require("../document");
const comments = require("./comments");
const multiparser = require("./multiparser");

const docBuilders = doc.builders;
const { concat, hardline, addAlignmentToDoc } = docBuilders;
const docUtils = doc.utils;

/**
 * Takes an abstract syntax tree (AST) and recursively converts it to a
 * document (series of printing primitives).
 *
 * This is done by descending down the AST recursively. The recursion
 * involves two functions that call each other:
 *
 * 1. printGenerically(), which is defined as an inner function here.
 *    It basically takes care of node caching.
 * 2. callPluginPrintFunction(), which checks for some options, and
 *    ultimately calls the print() function provided by the plugin.
 *
 * The plugin function will call printGenerically() again for child nodes
 * of the current node, which will do its housekeeping, then call the
 * plugin function again, and so on.
 *
 * All the while, these functions pass a "path" variable around, which
 * is a stack-like data structure (FastPath) that maintains the current
 * state of the recursion. It is called "path", because it represents
 * the path to the current node through the Abstract Syntax Tree.
 */
function printAstToDoc(ast, options, alignmentSize = 0) {
  const { printer } = options;

  if (printer.preprocess) {
    ast = printer.preprocess(ast, options);
  }

  const cache = new Map();

  function printGenerically(path, args) {
    const node = path.getValue();

    const shouldCache = node && typeof node === "object" && args === undefined;
    if (shouldCache && cache.has(node)) {
      return cache.get(node);
    }

    // We let JSXElement print its comments itself because it adds () around
    // UnionTypeAnnotation has to align the child without the comments
    let res;
    if (
      printer.willPrintOwnComments &&
      printer.willPrintOwnComments(path, options)
    ) {
      res = callPluginPrintFunction(path, options, printGenerically, args);
    } else {
      // printComments will call the plugin print function and check for
      // comments to print
      res = comments.printComments(
        path,
        (p) => callPluginPrintFunction(p, options, printGenerically, args),
        options,
        args && args.needsSemi
      );
    }

    if (shouldCache) {
      cache.set(node, res);
    }

    return res;
  }

  let doc = printGenerically(new FastPath(ast));
  if (alignmentSize > 0) {
    // Add a hardline to make the indents take effect
    // It should be removed in index.js format()
    doc = addAlignmentToDoc(
      concat([hardline, doc]),
      alignmentSize,
      options.tabWidth
    );
  }
  docUtils.propagateBreaks(doc);

  return doc;
}

function callPluginPrintFunction(path, options, printPath, args) {
  assert.ok(path instanceof FastPath);

  const node = path.getValue();
  const { printer } = options;

  // Escape hatch
  if (printer.hasPrettierIgnore && printer.hasPrettierIgnore(path)) {
    return options.originalText.slice(
      options.locStart(node),
      options.locEnd(node)
    );
  }

  if (node) {
    try {
      // Potentially switch to a different parser
      const sub = multiparser.printSubtree(
        path,
        printPath,
        options,
        printAstToDoc
      );
      if (sub) {
        return sub;
      }
    } catch (error) {
      /* istanbul ignore if */
      if (process.env.PRETTIER_DEBUG) {
        throw error;
      }
      // Continue with current parser
    }
  }

  return printer.print(path, options, printPath, args);
}

module.exports = printAstToDoc;
"use strict";

const { normalize } = require("./options");
const comments = require("./comments");

function printSubtree(path, print, options, printAstToDoc) {
  if (options.printer.embed && options.embeddedLanguageFormatting === "auto") {
    return options.printer.embed(
      path,
      print,
      (text, partialNextOptions) =>
        textToDoc(text, partialNextOptions, options, printAstToDoc),
      options
    );
  }
}

function textToDoc(text, partialNextOptions, parentOptions, printAstToDoc) {
  const nextOptions = normalize(
    {
      ...parentOptions,
      ...partialNextOptions,
      parentParser: parentOptions.parser,
      embeddedInHtml: !!(
        parentOptions.embeddedInHtml ||
        parentOptions.parser === "html" ||
        parentOptions.parser === "vue" ||
        parentOptions.parser === "angular" ||
        parentOptions.parser === "lwc"
      ),
      originalText: text,
    },
    { passThrough: true }
  );

  const result = require("./parser").parse(text, nextOptions);
  const { ast } = result;
  text = result.text;

  const astComments = ast.comments;
  delete ast.comments;
  comments.attach(astComments, ast, text, nextOptions);
  return printAstToDoc(ast, nextOptions);
}

module.exports = {
  printSubtree,
};
src/main/core.js
21
"use strict";

const { TEST_STANDALONE } = process.env;

const fs = require("fs");
const path = require("path");
const { isCI } = require("ci-info");
const prettier = !TEST_STANDALONE
  ? require("prettier/local")
  : require("prettier/standalone");
const checkParsers = require("./utils/check-parsers");
const visualizeRange = require("./utils/visualize-range");
const createSnapshot = require("./utils/create-snapshot");
const composeOptionsForSnapshot = require("./utils/compose-options-for-snapshot");
const visualizeEndOfLine = require("./utils/visualize-end-of-line");
const consistentEndOfLine = require("./utils/consistent-end-of-line");
const stringifyOptionsForTitle = require("./utils/stringify-options-for-title");

const AST_COMPARE = isCI || process.env.AST_COMPARE;
const DEEP_COMPARE = isCI || process.env.DEEP_COMPARE;
const TEST_CRLF =
  (isCI && process.platform === "win32") || process.env.TEST_CRLF;

const CURSOR_PLACEHOLDER = "<|>";
const RANGE_START_PLACEHOLDER = "<<<PRETTIER_RANGE_START>>>";
const RANGE_END_PLACEHOLDER = "<<<PRETTIER_RANGE_END>>>";

// TODO: these test files need fix
const unstableTests = new Map(
  [
    "js/class-comment/misc.js",
    ["js/comments/dangling_array.js", (options) => options.semi === false],
    ["js/comments/jsx.js", (options) => options.semi === false],
    "js/comments/return-statement.js",
    "js/comments/tagged-template-literal.js",
    "js/comments-closure-typecast/iife.js",
    "markdown/spec/example-234.md",
    "markdown/spec/example-235.md",
    "html/multiparser-js/script-tag-escaping.html",
    [
      "js/multiparser-markdown/codeblock.js",
      (options) => options.proseWrap === "always",
    ],
    ["js/no-semi/comments.js", (options) => options.semi === false],
  ].map((fixture) => {
    const [file, isUnstable = () => true] = Array.isArray(fixture)
      ? fixture
      : [fixture];
    return [path.join(__dirname, "../tests/", file), isUnstable];
  })
);

const isTestDirectory = (dirname, name) =>
  dirname.startsWith(path.join(__dirname, "../tests", name));

global.run_spec = (fixtures, parsers, options) => {
  fixtures = typeof fixtures === "string" ? { dirname: fixtures } : fixtures;
  const { dirname } = fixtures;

  // `IS_PARSER_INFERENCE_TESTS` mean to test `inferParser` on `standalone`
  const IS_PARSER_INFERENCE_TESTS = isTestDirectory(
    dirname,
    "misc/parser-inference"
  );

  // `IS_ERROR_TESTS` mean to watch errors like:
  // - syntax parser hasn't supported yet
  // - syntax errors that should throws
  const IS_ERROR_TESTS = isTestDirectory(dirname, "misc/errors");

  if (IS_PARSER_INFERENCE_TESTS) {
    parsers = [];
  } else if (!parsers || !parsers.length) {
    throw new Error(`No parsers were specified for ${dirname}`);
  }

  const snippets = (fixtures.snippets || []).map((test, index) => {
    test = typeof test === "string" ? { code: test } : test;
    return {
      ...test,
      name: `snippet: ${test.name || `#${index}`}`,
    };
  });

  const files = fs
    .readdirSync(dirname, { withFileTypes: true })
    .map((file) => {
      const basename = file.name;
      const filename = path.join(dirname, basename);
      if (
        path.extname(basename) === ".snap" ||
        !file.isFile() ||
        basename[0] === "." ||
        basename === "jsfmt.spec.js"
      ) {
        return;
      }

      const text = fs.readFileSync(filename, "utf8");

      return {
        name: basename,
        filename,
        code: text,
      };
    })
    .filter(Boolean);

  // Make sure tests are in correct location
  // only runs on local and one task on CI
  if (!isCI || process.env.ENABLE_CODE_COVERAGE) {
    checkParsers({ dirname, files }, parsers);
  }

  const stringifiedOptions = stringifyOptionsForTitle(options);

  for (const { name, filename, code, output } of [...files, ...snippets]) {
    describe(`${name}${
      stringifiedOptions ? ` - ${stringifiedOptions}` : ""
    }`, () => {
      let rangeStart;
      let rangeEnd;
      let cursorOffset;

      const source = (TEST_CRLF ? code.replace(/\n/g, "\r\n") : code)
        .replace(RANGE_START_PLACEHOLDER, (match, offset) => {
          rangeStart = offset;
          return "";
        })
        .replace(RANGE_END_PLACEHOLDER, (match, offset) => {
          rangeEnd = offset;
          return "";
        });

      const input = source.replace(CURSOR_PLACEHOLDER, (match, offset) => {
        cursorOffset = offset;
        return "";
      });

      const baseOptions = {
        printWidth: 80,
        ...options,
        rangeStart,
        rangeEnd,
        cursorOffset,
      };
      const mainOptions = {
        ...baseOptions,
        ...(IS_PARSER_INFERENCE_TESTS
          ? { filepath: filename }
          : { parser: parsers[0] }),
      };

      const hasEndOfLine = "endOfLine" in mainOptions;

      if (IS_ERROR_TESTS) {
        test("error test", () => {
          expect(() => {
            format(input, filename, mainOptions);
          }).toThrowErrorMatchingSnapshot();
        });
        return;
      }

      const formattedWithCursor = format(input, filename, mainOptions);
      const formatted = formattedWithCursor.replace(CURSOR_PLACEHOLDER, "");
      const visualizedOutput = visualizeEndOfLine(formattedWithCursor);

      test("format", () => {
        expect(visualizedOutput).toEqual(
          visualizeEndOfLine(consistentEndOfLine(formattedWithCursor))
        );
        if (typeof output === "string") {
          expect(formatted).toEqual(output);
        } else {
          let codeForSnapshot = hasEndOfLine
            ? code
                .replace(RANGE_START_PLACEHOLDER, "")
                .replace(RANGE_END_PLACEHOLDER, "")
            : source;
          let codeOffset = 0;

          if (
            typeof baseOptions.rangeStart === "number" ||
            typeof baseOptions.rangeEnd === "number"
          ) {
            codeForSnapshot = visualizeRange(codeForSnapshot, baseOptions);
            codeOffset = codeForSnapshot.match(/^>?\s+1 \| /)[0].length;
          }

          if (hasEndOfLine) {
            codeForSnapshot = visualizeEndOfLine(codeForSnapshot);
          }

          expect(
            createSnapshot(
              codeForSnapshot,
              hasEndOfLine ? visualizedOutput : formattedWithCursor,
              composeOptionsForSnapshot(baseOptions, parsers),
              { codeOffset }
            )
          ).toMatchSnapshot();
        }
      });

      const parsersToVerify = parsers.slice(1);
      if (parsers.includes("typescript") && !parsers.includes("babel-ts")) {
        parsersToVerify.push("babel-ts");
      }

      for (const parser of parsersToVerify) {
        const verifyOptions = { ...baseOptions, parser };

        test(`verify (${parser})`, () => {
          if (
            parser === "babel-ts" &&
            options &&
            (options.disableBabelTS === true ||
              (Array.isArray(options.disableBabelTS) &&
                options.disableBabelTS.includes(name)))
          ) {
            expect(() => {
              format(input, filename, verifyOptions);
            }).toThrow(TEST_STANDALONE ? undefined : SyntaxError);
          } else {
            const verifyOutput = format(input, filename, verifyOptions);
            expect(visualizeEndOfLine(verifyOutput)).toEqual(visualizedOutput);
          }
        });
      }

      const isUnstable = unstableTests.get(filename);
      const isUnstableTest = isUnstable && isUnstable(options || {});
      if (
        DEEP_COMPARE &&
        (formatted !== input || isUnstableTest) &&
        typeof rangeStart === "undefined" &&
        typeof rangeEnd === "undefined" &&
        typeof cursorOffset === "undefined" &&
        !TEST_CRLF
      ) {
        test("second format", () => {
          const secondOutput = format(formatted, filename, mainOptions);
          if (isUnstableTest) {
            // To keep eye on failed tests, this assert never supposed to pass,
            // if it fails, just remove the file from `unstableTests`
            expect(secondOutput).not.toEqual(formatted);
          } else {
            expect(secondOutput).toEqual(formatted);
          }
        });
      }

      if (AST_COMPARE && formatted !== input) {
        test("compare AST", () => {
          const { cursorOffset, ...parseOptions } = mainOptions;
          const originalAst = parse(input, parseOptions);
          const formattedAst = parse(formatted, parseOptions);
          expect(formattedAst).toEqual(originalAst);
        });
      }
    });
  }
};

function parse(source, options) {
  return prettier.__debug.parse(source, options, /* massage */ true).ast;
}

function format(source, filename, options) {
  const result = prettier.formatWithCursor(source, {
    filepath: filename,
    ...options,
  });

  return options.cursorOffset >= 0
    ? result.formatted.slice(0, result.cursorOffset) +
        CURSOR_PLACEHOLDER +
        result.formatted.slice(result.cursorOffset)
    : result.formatted;
}

~~~

#### 3. bash

~~~
sed -n 540,600p src/common/util.js; sed -n 640,690p src/language-js/utils.js; grep -n "originalText\s*\.slice\|originalText.slice\|rawText(\|hasIgnoreComment\|hasNodeIgnoreComment\|hasPrettierIgnore\|isNodeIgnore" -r src --include=*.js; sed -n 5120,5260p src/language-js/printer-estree.js; sed -n 85,150p src/language-yaml/printer-yaml.js; sed -n 95,130p src/language-yaml/utils.js
~~~

**Result 3**

~~~
exit code 0, 0.3s
/**
 * @param {string} text
 * @returns {number}
 */
function getStringWidth(text) {
  if (!text) {
    return 0;
  }

  // shortcut to avoid needless string `RegExp`s, replacements, and allocations within `string-width`
  if (!notAsciiRegex.test(text)) {
    return text.length;
  }

  return stringWidth(text);
}

function hasIgnoreComment(path) {
  const node = path.getValue();
  return hasNodeIgnoreComment(node);
}

function hasNodeIgnoreComment(node) {
  return (
    node &&
    ((node.comments &&
      node.comments.length > 0 &&
      node.comments.some(
        (comment) => isNodeIgnoreComment(comment) && !comment.unignore
      )) ||
      node.prettierIgnore)
  );
}

function isNodeIgnoreComment(comment) {
  return comment.value.trim() === "prettier-ignore";
}

function addCommentHelper(node, comment) {
  const comments = node.comments || (node.comments = []);
  comments.push(comment);
  comment.printed = false;

  // For some reason, TypeScript parses `// x` inside of JSXText as a comment
  // We already "print" it via the raw text, we don't need to re-print it as a
  // comment
  if (node.type === "JSXText") {
    comment.printed = true;
  }
}

function addLeadingComment(node, comment) {
  comment.leading = true;
  comment.trailing = false;
  addCommentHelper(node, comment);
}

function addDanglingComment(node, comment, marker) {
  comment.leading = false;
  comment.trailing = false;
  if (marker) {
  // Lookup the previous sibling, ignoring any empty JSXText elements
  const index = parent.children.indexOf(node);
  let prevSibling = null;
  for (let i = index; i > 0; i--) {
    const candidate = parent.children[i - 1];
    if (candidate.type === "JSXText" && !isMeaningfulJSXText(candidate)) {
      continue;
    }
    prevSibling = candidate;
    break;
  }

  return (
    prevSibling &&
    prevSibling.type === "JSXExpressionContainer" &&
    prevSibling.expression.type === "JSXEmptyExpression" &&
    prevSibling.expression.comments &&
    prevSibling.expression.comments.some(
      (comment) => comment.value.trim() === "prettier-ignore"
    )
  );
}

function isEmptyJSXElement(node) {
  if (node.children.length === 0) {
    return true;
  }
  if (node.children.length > 1) {
    return false;
  }

  // if there is one text child and does not contain any meaningful text
  // we can treat the element as empty.
  const child = node.children[0];
  return isLiteral(child) && !isMeaningfulJSXText(child);
}

function hasPrettierIgnore(path) {
  return hasIgnoreComment(path) || hasJsxIgnoreComment(path);
}

function isLastStatement(path) {
  const parent = path.getParentNode();
  if (!parent) {
    return true;
  }
  const node = path.getValue();
  const body = (parent.body || parent.consequent).filter(
    (stmt) => stmt.type !== "EmptyStatement"
  );
  return body && body[body.length - 1] === node;
src/main/core.js:9:const { isNodeIgnoreComment, getAlignmentSize } = require("../common/util");
src/main/core.js:36:    if (isNodeIgnoreComment(astComments[i])) {
src/main/ast-to-doc.js:99:  if (printer.hasPrettierIgnore && printer.hasPrettierIgnore(path)) {
src/main/ast-to-doc.js:100:    return options.originalText.slice(
src/common/util.js:557:function hasIgnoreComment(path) {
src/common/util.js:559:  return hasNodeIgnoreComment(node);
src/common/util.js:562:function hasNodeIgnoreComment(node) {
src/common/util.js:568:        (comment) => isNodeIgnoreComment(comment) && !comment.unignore
src/common/util.js:574:function isNodeIgnoreComment(comment) {
src/common/util.js:700:  hasIgnoreComment,
src/common/util.js:701:  hasNodeIgnoreComment,
src/common/util.js:702:  isNodeIgnoreComment,
src/language-css/printer-postcss.js:6:  hasIgnoreComment,
src/language-css/printer-postcss.js:108:      const text = options.originalText.slice(
src/language-css/printer-postcss.js:496:        return options.originalText.slice(start, end).trim();
src/language-css/printer-postcss.js:509:        const selector = options.originalText.slice(start, end).trim();
src/language-css/printer-postcss.js:524:      return options.originalText.slice(
src/language-css/printer-postcss.js:981:        options.originalText.slice(
src/language-css/printer-postcss.js:1070:  hasPrettierIgnore: hasIgnoreComment,
src/language-html/utils.js:94:function hasPrettierIgnore(node) {
src/language-html/utils.js:602:    (hasPrettierIgnore(node) || shouldPreserveContent(node.parent, options))
src/language-html/utils.js:663:  hasPrettierIgnore,
src/language-html/preprocess.js:413:              options.originalText.slice(
src/language-html/printer-html.js:35:  hasPrettierIgnore,
src/language-html/printer-html.js:172:          options.originalText.slice(
src/language-html/printer-html.js:186:            options.originalText.slice(
src/language-html/printer-html.js:416:            options.originalText.slice(
src/language-html/printer-html.js:568:    if (hasPrettierIgnore(child)) {
src/language-html/printer-html.js:573:            options.originalText.slice(
src/language-html/printer-html.js:606:          (hasPrettierIgnore(nextNode) ||
src/language-html/printer-html.js:658:  return options.originalText.slice(
src/language-html/printer-html.js:699:                  const hasPrettierIgnoreAttribute =
src/language-html/printer-html.js:707:                    return hasPrettierIgnoreAttribute(attr)
src/language-html/printer-html.js:710:                            options.originalText.slice(
src/language-graphql/printer-graphql.js:13:const { hasIgnoreComment, isNextLineEmpty } = require("../common/util");
src/language-graphql/printer-graphql.js:662:      const textBetween = options.originalText.slice(
src/language-graphql/printer-graphql.js:685:  hasPrettierIgnore: hasIgnoreComment,
src/language-markdown/utils.js:196:  const text = originalText.slice(
src/language-markdown/preprocess.js:54:              ? options.originalText.slice(
src/language-markdown/preprocess.js:142:        options.originalText.slice(
src/language-markdown/printer-markdown.js:5
...[837 characters omitted]...

src/language-handlebars/printer-glimmer.js:18:  hasPrettierIgnore,
src/language-handlebars/printer-glimmer.js:38:  if (hasPrettierIgnore(path)) {
src/language-handlebars/printer-glimmer.js:50:    const ignoredText = options.originalText.slice(startOffset, endOffset);
src/language-js/utils.js:8:  hasIgnoreComment,
src/language-js/utils.js:9:  hasNodeIgnoreComment,
src/language-js/utils.js:628:    (containsNonJsxWhitespaceRegex.test(rawText(node)) ||
src/language-js/utils.js:629:      !/\n/.test(rawText(node)))
src/language-js/utils.js:677:function hasPrettierIgnore(path) {
src/language-js/utils.js:678:  return hasIgnoreComment(path) || hasJsxIgnoreComment(path);
src/language-js/utils.js:703:    return hasNodeIgnoreComment(node);
src/language-js/utils.js:767:    rawText(node.key).slice(1, -1) === node.key.value &&
src/language-js/utils.js:969:function rawText(node) {
src/language-js/utils.js:1173:  hasPrettierIgnore,
src/language-js/printer-estree.js:15:  hasIgnoreComment,
src/language-js/printer-estree.js:16:  hasNodeIgnoreComment,
src/language-js/printer-estree.js:68:  hasPrettierIgnore,
src/language-js/printer-estree.js:675:            options.originalText.slice(nextCharacter, nextCharacter + 2) ===
src/language-js/printer-estree.js:855:          options.originalText.slice(
src/language-js/printer-estree.js:1131:            hasNodeIgnoreComment(prop.node)
src/language-js/printer-estree.js:1883:          const raw = rawText(n.value);
src/language-js/printer-estree.js:2860:        options.originalText.slice(commentStart).match(/^\/\*\s*::/);
src/language-js/printer-estree.js:3297:        const textBetweenNodeAndItsId = options.originalText.slice(
src/language-js/printer-estree.js:3587:        isSimpleNumber(printNumber(rawText(key))) &&
src/language-js/printer-estree.js:3589:        String(key.value) === printNumber(rawText(key)) &&
src/language-js/printer-estree.js:4348:      const text = rawText(child);
src/language-js/printer-estree.js:4438:        const firstWord = rawText(next)
src/language-js/printer-estree.js:4929:  const raw = rawText(node);
src/language-js/printer-estree.js:5154:    (!hasIgnoreComment(path) ||
src/language-js/printer-estree.js:5197:        options.originalText.slice(commentEnd - 3, commentEnd) === "*-/";
src/language-js/printer-estree.js:5244:  hasPrettierIgnore,
src/language-js/comments.js:9:  isNodeIgnoreComment,
src/language-js/comments.js:744:    if (isNodeIgnoreComment(comment)) {
src/language-js/comments.js:759:    isNodeIgnoreComment(comment)
src/language-yaml/utils.js:110:function hasPrettierIgnore(path) {
src/language-yaml/utils.js:340:  hasPrettierIgnore,
src/language-yaml/printer-yaml.js:34:  hasPrettierIgnore,
src/language-yaml/printer-yaml.js:107:    hasPrettierIgnore(path)
src/language-yaml/printer-yaml.js:253:      return options.originalText.slice(
src/language-yaml/printer-yaml.js:262:        options.originalText.slice(
src/language-yaml/printer-yaml.js:273:      const raw = options.originalText.slice(
src/language-yaml/printer-yaml.js:627:        options.originalText.slice(
src/language-yaml/printer-yaml.js:680:      options.originalText.slice(
    parts.push(
      " ",
      comments.printDanglingComments(path, options, /* sameIndent */ true)
    );
  }

  if (!isLastCommentLine) {
    parts.push(semi);
  }

  return concat(parts);
}

function willPrintOwnComments(path /*, options */) {
  const node = path.getValue();
  const parent = path.getParentNode();

  return (
    ((node &&
      (isJSXNode(node) ||
        hasFlowShorthandAnnotationComment(node) ||
        (parent &&
          (parent.type === "CallExpression" ||
            parent.type === "OptionalCallExpression") &&
          (hasFlowAnnotationComment(node.leadingComments) ||
            hasFlowAnnotationComment(node.trailingComments))))) ||
      (parent &&
        (parent.type === "JSXSpreadAttribute" ||
          parent.type === "JSXSpreadChild" ||
          parent.type === "UnionTypeAnnotation" ||
          parent.type === "TSUnionType" ||
          ((parent.type === "ClassDeclaration" ||
            parent.type === "ClassExpression") &&
            parent.superClass === node)))) &&
    (!hasIgnoreComment(path) ||
      parent.type === "UnionTypeAnnotation" ||
      parent.type === "TSUnionType")
  );
}

function canAttachComment(node) {
  return (
    node.type &&
    node.type !== "CommentBlock" &&
    node.type !== "CommentLine" &&
    node.type !== "Line" &&
    node.type !== "Block" &&
    node.type !== "EmptyStatement" &&
    node.type !== "TemplateElement" &&
    node.type !== "Import"
  );
}

function printComment(commentPath, options) {
  const comment = commentPath.getValue();

  switch (comment.type) {
    case "CommentBlock":
    case "Block": {
      if (isIndentableBlockComment(comment)) {
        const printed = printIndentableBlockComment(comment);
        // We need to prevent an edge case of a previous trailing comment
        // printed as a `lineSuffix` which causes the comments to be
        // interleaved. See https://github.com/prettier/prettier/issues/4412
        if (
          comment.trailing &&
          !hasNewline(options.originalText, options.locStart(comment), {
            backwards: true,
          })
        ) {
          return concat([hardline, printed]);
        }
        return printed;
      }

      const commentEnd = options.locEnd(comment);
      const isInsideFlowComment =
        options.originalText.slice(commentEnd - 3, commentEnd) === "*-/";

      return "/*" + comment.value + (isInsideFlowComment ? "*-/" : "*/");
    }
    case "CommentLine":
    case "Line":
      // Supports `//`, `#!`, `<!--`, and `-->`
      return options.originalText
        .slice(options.locStart(comment), options.locEnd(comment))
        .trimEnd();
    default:
      throw new Error("Not a comment: " + JSON.stringify(comment));
  }
}

function isIndentableBlockComment(comment) {
  // If the comment has multiple lines and every line starts with a star
  // we can fix the indentation of each line. The stars in the `/*` and
  // `*/` delimiters are not included in the comment value, so add them
  // back first.
  const lines = `*${comment.value}*`.split("\n");
  return lines.length > 1 && lines.every((line) => line.trim()[0] === "*");
}

function printIndentableBlockComment(comment) {
  const lines = comment.value.split("\n");

  return concat([
    "/*",
    join(
      hardline,
      lines.map((line, index) =>
        index === 0
          ? line.trimEnd()
          : " " + (index < lines.length - 1 ? line.trim() : line.trimStart())
      )
    ),
    "*/",
  ]);
}

module.exports = {
  preprocess,
  print: genericPrint,
  embed,
  insertPragma,
  massageAstNode: clean,
  hasPrettierIgnore,
  willPrintOwnComments,
  canAttachComment,
  printComment,
  isBlockComment: handleComments.isBlockComment,
  handleComments: {
    ownLine: handleComments.handleOwnLineComment,
    endOfLine: handleComments.handleEndOfLineComment,
    remaining: handleComments.handleRemainingComment,
  },
  getGapRegex: handleComments.getGapRegex,
  getCommentChildNodes: handleComments.getCommentChildNodes,
};
      ? printNextEmptyLine(path, options.originalText)
      : "";

  return concat([
    node.type !== "mappingValue" && hasLeadingComments(node)
      ? concat([join(hardline, path.map(print, "leadingComments")), hardline])
      : "",
    tag,
    tag && anchor ? " " : "",
    anchor,
    tag || anchor
      ? isNode(node, ["sequence", "mapping"]) && !hasMiddleComments(node)
        ? hardline
        : " "
      : "",
    hasMiddleComments(node)
      ? concat([
          node.middleComments.length === 1 ? "" : hardline,
          join(hardline, path.map(print, "middleComments")),
          hardline,
        ])
      : "",
    hasPrettierIgnore(path)
      ? concat(
          replaceEndOfLineWith(
            options.originalText
              .slice(node.position.start.offset, node.position.end.offset)
              .trimEnd(),
            literalline
          )
        )
      : group(_print(node, parentNode, path, options, print)),
    hasTrailingComment(node) && !isNode(node, ["document", "documentHead"])
      ? lineSuffix(
          concat([
            node.type === "mappingValue" && !node.content ? "" : " ",
            parentNode.type === "mappingKey" &&
            path.getParentNode(2).type === "mapping" &&
            isInlineNode(node)
              ? ""
              : breakParent,
            path.call(print, "trailingComment"),
          ])
        )
      : "",
    nextEmptyLine,
    hasEndComments(node) && !isNode(node, ["documentHead", "documentBody"])
      ? align(
          node.type === "sequenceItem" ? 2 : 0,
          concat([
            hardline,
            join(
              hardline,
              path.map(
                (path) =>
                  concat([
                    isPreviousLineEmpty(
                      options.originalText,
                      path.getValue(),
                      options.locStart
                    )
                      ? hardline
                      : "",
                    print(path),
                  ]),
                "endComments"
  }

  return true;
}

function getLastDescendantNode(node) {
  return "children" in node && node.children.length !== 0
    ? getLastDescendantNode(getLast(node.children))
    : node;
}

function isPrettierIgnore(comment) {
  return comment.value.trim() === "prettier-ignore";
}

function hasPrettierIgnore(path) {
  const node = path.getValue();

  if (node.type === "documentBody") {
    const document = path.getParentNode();
    return (
      hasEndComments(document.head) &&
      isPrettierIgnore(getLast(document.head.endComments))
    );
  }

  return (
    hasLeadingComments(node) && isPrettierIgnore(getLast(node.leadingComments))
  );
}

function isEmptyNode(node) {
  return (!node.children || node.children.length === 0) && !hasComments(node);
}

function hasComments(node) {

~~~

#### 4. bash

~~~
cat src/main/comments.js; grep -rn "canAttachComment\|\.comments = \|comments:" src --include=*.js; ls tests/misc tests/misc/errors tests/misc/errors/*; cat tests/misc/errors/js/jsfmt.spec.js; grep -rl "prettier-ignore" tests tests_integration | grep -v snap; git log --oneline -S"isNodeIgnoreComment" -- src | cat
~~~

**Result 4**

~~~
exit code 0, 0.6s
"use strict";
/** @type {any} */
const assert = require("assert");
const {
  concat,
  line,
  hardline,
  breakParent,
  indent,
  lineSuffix,
  join,
  cursor,
} = require("../document").builders;
const {
  hasNewline,
  skipNewline,
  skipSpaces,
  isPreviousLineEmpty,
  addLeadingComment,
  addDanglingComment,
  addTrailingComment,
} = require("../common/util");
const childNodesCacheKey = Symbol("child-nodes");

function getSortedChildNodes(node, options, resultArray) {
  if (!node) {
    return;
  }
  const { printer, locStart, locEnd } = options;

  if (resultArray) {
    if (printer.canAttachComment && printer.canAttachComment(node)) {
      // This reverse insertion sort almost always takes constant
      // time because we almost always (maybe always?) append the
      // nodes in order anyway.
      let i;
      for (i = resultArray.length - 1; i >= 0; --i) {
        if (
          locStart(resultArray[i]) <= locStart(node) &&
          locEnd(resultArray[i]) <= locEnd(node)
        ) {
          break;
        }
      }
      resultArray.splice(i + 1, 0, node);
      return;
    }
  } else if (node[childNodesCacheKey]) {
    return node[childNodesCacheKey];
  }

  const childNodes =
    (printer.getCommentChildNodes &&
      printer.getCommentChildNodes(node, options)) ||
    (typeof node === "object" &&
      Object.keys(node)
        .filter(
          (n) =>
            n !== "enclosingNode" &&
            n !== "precedingNode" &&
            n !== "followingNode"
        )
        .map((n) => node[n]));

  if (!childNodes) {
    return;
  }

  if (!resultArray) {
    Object.defineProperty(node, childNodesCacheKey, {
      value: (resultArray = []),
      enumerable: false,
    });
  }

  childNodes.forEach((childNode) => {
    getSortedChildNodes(childNode, options, resultArray);
  });

  return resultArray;
}

// As efficiently as possible, decorate the comment object with
// .precedingNode, .enclosingNode, and/or .followingNode properties, at
// least one of which is guaranteed to be defined.
function decorateComment(node, comment, options) {
  const { locStart, locEnd } = options;

  const childNodes = getSortedChildNodes(node, options);
  let precedingNode;
  let followingNode;
  // Time to dust off the old binary search robes and wizard hat.
  let left = 0;
  let right = childNodes.length;
  while (left < right) {
    const middle = (left + right) >> 1;
    const child = childNodes[middle];

    if (
      locStart(child) - locStart(comment) <= 0 &&
      locEnd(comment) - locEnd(child) <= 0
    ) {
      // The comment is completely contained by this child node.
      comment.enclosingNode = child;

      decorateComment(child, comment, options);
      return; // Abandon the binary search at this level.
    }

    if (locEnd(child) - locStart(comment) <= 0) {
      // This child node falls completely before the comment.
      // Because we will never consider this node or any nodes
      // before it again, this node must be the closest preceding
      // node we have encountered so far.
      precedingNode = child;
      left = middle + 1;
      continue;
    }

    if (locEnd(comment) - locStart(child) <= 0) {
      // This child node falls completely after the comment.
      // Because we will never consider this node or any nodes after
      // it again, this node must be the closest following node we
      // have encountered so far.
      followingNode = child;
      right = middle;
      continue;
    }

    /* istanbul ignore next */
    throw new Error("Comment location overlaps with node location");
  }

  // We don't want comments inside of different expressions inside of the same
  // template literal to move to another expression.
  if (
    comment.enclosingNode &&
    comment.enclosingNode.type === "TemplateLiteral"
  ) {
    const { quasis } = comment.enclosingNode;
    const commentIndex = findExpressionIndexForComment(
      quasis,
      comment,
      options
    );

    if (
      precedingNode &&
      findExpressionIndexForComment(quasis, precedingNode, options) !==
        commentIndex
    ) {
      precedingNode = null;
    }
    if (
      followingNode &&
      findExpressionIndexForComment(quasis, followingNode, options) !==
        commentIndex
    ) {
      followingNode = null;
    }
  }

  if (precedingNode) {
    comment.precedingNode = precedingNode;
  }

  if (followingNode) {
    comment.followingNode = followingNode;
  }
}

function attach(comments, ast, text, options) {
  if (!Array.isArray(comments)) {
    return;
  }

  const tiesToBreak = [];
  const { locStart, locEnd } = options;

  comments.forEach((comment, i) => {
    if (
      options.parser === "json" ||
      options.parser === "json5" ||
      options.parser === "__js_expression" ||
      options.parser === "__vue_expression"
    ) {
      if (locStart(comment) - locStart(ast) <= 0) {
        addLeadingComment(ast, comment);
        return;
      }
      if (locEnd(comment) - locEnd(ast) >= 0) {
        addTrailingComment(ast, comment);
        return;
      }
    }

    decorateComment(ast, comment, options);
    const { precedingNode, enclosingNode, followingNode } = comment;

    const pluginHandleOwnLineComment =
      options.printer.handleComments && options.printer.handleComments.ownLine
        ? options.printer.handleComments.ownLine
        : () => false;
    const pluginHandleEndOfLineComment =
      options.printer.handleComments && options.printer.handleComments.endOfLine
        ? options.printer.handleComments.endOfLine
        : () => false;
    const pluginHandleRemainingComment =
      options.printer.handleComments && options.printer.handleComments.remaining
        ? options.printer.handleComments.remaining
        : () => false;

    const isLastComment = comments.length - 1 === i;

    if (hasNewline(text, locStart(comment), { backwards: true })) {
      // If a comment exists on its own line, prefer a leading comment.
      // We also need to c
...[3883 characters omitted]...
ToBreak[indexOfFirstLeadingComment - 1];
    assert.strictEqual(comment.precedingNode, precedingNode);
    assert.strictEqual(comment.followingNode, followingNode);

    const gap = text.slice(options.locEnd(comment), gapEndPos);

    if (gapRegExp.test(gap)) {
      gapEndPos = options.locStart(comment);
    } else {
      // The gap string contained something other than whitespace or open
      // parentheses.
      break;
    }
  }

  tiesToBreak.forEach((comment, i) => {
    if (i < indexOfFirstLeadingComment) {
      addTrailingComment(precedingNode, comment);
    } else {
      addLeadingComment(followingNode, comment);
    }
  });

  for (const node of [precedingNode, followingNode]) {
    if (node.comments && node.comments.length > 1) {
      node.comments.sort((a, b) => options.locStart(a) - options.locStart(b));
    }
  }

  tiesToBreak.length = 0;
}

function printComment(commentPath, options) {
  const comment = commentPath.getValue();
  comment.printed = true;
  return options.printer.printComment(commentPath, options);
}

function findExpressionIndexForComment(quasis, comment, options) {
  const startPos = options.locStart(comment) - 1;

  for (let i = 1; i < quasis.length; ++i) {
    if (startPos < options.locStart(quasis[i])) {
      return i - 1;
    }
  }

  // We haven't found it, it probably means that some of the locations are off.
  // Let's just return the first one.
  /* istanbul ignore next */
  return 0;
}

function printLeadingComment(commentPath, options) {
  const comment = commentPath.getValue();
  const contents = printComment(commentPath, options);
  if (!contents) {
    return "";
  }
  const isBlock =
    options.printer.isBlockComment && options.printer.isBlockComment(comment);

  // Leading block comments should see if they need to stay on the
  // same line or not.
  if (isBlock) {
    const lineBreak = hasNewline(options.originalText, options.locEnd(comment))
      ? hasNewline(options.originalText, options.locStart(comment), {
          backwards: true,
        })
        ? hardline
        : line
      : " ";

    return concat([contents, lineBreak]);
  }

  return concat([contents, hardline]);
}

function printTrailingComment(commentPath, options) {
  const comment = commentPath.getValue();
  const contents = printComment(commentPath, options);
  if (!contents) {
    return "";
  }
  const { printer, originalText, locStart } = options;
  const isBlock = printer.isBlockComment && printer.isBlockComment(comment);

  if (hasNewline(originalText, locStart(comment), { backwards: true })) {
    // This allows comments at the end of nested structures:
    // {
    //   x: 1,
    //   y: 2
    //   // A comment
    // }
    // Those kinds of comments are almost always leading comments, but
    // here it doesn't go "outside" the block and turns it into a
    // trailing comment for `2`. We can simulate the above by checking
    // if this a comment on its own line; normal trailing comments are
    // always at the end of another expression.

    const isLineBeforeEmpty = isPreviousLineEmpty(
      originalText,
      comment,
      locStart
    );

    return lineSuffix(
      concat([hardline, isLineBeforeEmpty ? hardline : "", contents])
    );
  }

  let printed = concat([" ", contents]);

  // Trailing block comments never need a newline
  if (!isBlock) {
    printed = concat([lineSuffix(printed), breakParent]);
  }

  return printed;
}

function printDanglingComments(path, options, sameIndent, filter) {
  const parts = [];
  const node = path.getValue();

  if (!node || !node.comments) {
    return "";
  }

  path.each((commentPath) => {
    const comment = commentPath.getValue();
    if (
      comment &&
      !comment.leading &&
      !comment.trailing &&
      (!filter || filter(comment))
    ) {
      parts.push(printComment(commentPath, options));
    }
  }, "comments");

  if (parts.length === 0) {
    return "";
  }

  if (sameIndent) {
    return join(hardline, parts);
  }
  return indent(concat([hardline, join(hardline, parts)]));
}

function prependCursorPlaceholder(path, options, printed) {
  if (path.getNode() === options.cursorNode && path.getValue()) {
    return concat([cursor, printed, cursor]);
  }
  return printed;
}

function printComments(path, print, options, needsSemi) {
  const value = path.getValue();
  const printed = print(path);
  const comments = value && value.comments;

  if (!comments || comments.length === 0) {
    return prependCursorPlaceholder(path, options, printed);
  }

  const leadingParts = [];
  const trailingParts = [needsSemi ? ";" : "", printed];

  path.each((commentPath) => {
    const comment = commentPath.getValue();
    const { leading, trailing } = comment;

    if (leading) {
      const contents = printLeadingComment(commentPath, options);
      if (!contents) {
        return;
      }
      leadingParts.push(contents);

      const text = options.originalText;
      const index = skipNewline(
        text,
        skipSpaces(text, options.locEnd(comment))
      );
      if (index !== false && hasNewline(text, index)) {
        leadingParts.push(hardline);
      }
    } else if (trailing) {
      trailingParts.push(printTrailingComment(commentPath, options));
    }
  }, "comments");

  return prependCursorPlaceholder(
    path,
    options,
    concat(leadingParts.concat(trailingParts))
  );
}

module.exports = {
  attach,
  printComments,
  printDanglingComments,
  getSortedChildNodes,
};
src/main/comments.js:32:    if (printer.canAttachComment && printer.canAttachComment(node)) {
src/common/util.js:579:  const comments = node.comments || (node.comments = []);
src/language-graphql/printer-graphql.js:638:function canAttachComment(node) {
src/language-graphql/printer-graphql.js:688:  canAttachComment,
src/language-graphql/parser-graphql.js:56:    ast.comments = parseComments(ast);
src/language-js/printer-estree.js:5160:function canAttachComment(node) {
src/language-js/printer-estree.js:5246:  canAttachComment,
src/language-js/preprocess.js:14:        comments: [],
src/language-js/pragma.js:25:      comments: parsedDocblock.comments.replace(/^(\s+?\r?\n)+/, ""), // remove leading newlines
tests/misc:
embedded_language_formatting
empty
errors
flow-babel-only
insert-pragma
json-unknown-extension
parser-inference
require-pragma

tests/misc/errors:
babel-ts
flow
graphql
js
json
less
typescript
vue
yaml

tests/misc/errors/babel-ts:
__snapshots__
issue-8041.ts
jsfmt.spec.js

tests/misc/errors/flow:
__snapshots__
dynamic-import.js
function-async.js
jsfmt.spec.js
module-attributes-dynamic.js
module-attributes-static.js

tests/misc/errors/graphql:
__snapshots__
jsfmt.spec.js
type-interfaces.graphql

tests/misc/errors/js:
__snapshots__
html-like-comments.js
jsfmt.spec.js
module-attributes.js
partial-template-strings.js
static-import-source-should-not-has-extra-token.js

tests/misc/errors/json:
__snapshots__
jsfmt.spec.js

tests/misc/errors/less:
__snapshots__
inline-comment.js
jsfmt.spec.js

tests/misc/errors/typescript:
__snapshots__
dynamic-import.ts
invalid-jsx-1.ts
jsfmt.spec.js
module-attributes-dynamic.ts
module-attributes-static.ts

tests/misc/errors/vue:
__snapshots__
jsfmt.spec.js
unclosed_tag.vue
unclosed_tag_in_template.vue
upper-case.html

tests/misc/errors/yaml:
__snapshots__
block-scalar-with-spaces-only.yml
jsfmt.spec.js
const { outdent } = require("outdent");

run_spec(
  {
    dirname: __dirname,
    snippets: [
      // v8intrinsic
      "::%DebugPrint(null)",
      "a.%DebugPrint();",
      "const i = %DebugPrint;",

      // partialApplication
      // https://babeljs.io/docs/en/babel-plugin-proposal-partial-application#invalid-usage
      "f(x + ?)", // `?` not in top-level Arguments of call
      "x + ?", // `?` not in top-level Arguments of call
      "?.f()", // `?` not in top-level Arguments of call
      // "new f(?)", // `?` not supported in `new`
      // "super(?)", // `?` not supported in |SuperCall|

      // https://github.com/tc39/proposal-private-fields-in-in#try-statement
      outdent`
        class C {
          #brand;

          static isC(obj) {
            return try obj.#brand;
          }
        }
      `,

      // Using a record or tuple literal on the `lhs` is a `SyntaxError`
      "const #{ a, b } = #{ a: 1, b: 2 };",
      "const #[a, b] = #[1, 2];",
      // holes
      // "const x = #[,];", // Should be error, babel didn't throw
      // __proto__
      // "const x = #{ __proto__: foo };", // Should be error, babel didn't throw

      // Don't support `syntaxType: "bar"`
      "[| 1 |]",
      // "{| a: 1 |}", // babel didn't throw on this
    ],
  },
  ["babel"]
);
tests/jsx/ignore/jsx_ignore.js
tests/flow/maybe/prettier-ignore.js
tests/html/prettier_ignore/long_lines.html
tests/html/prettier_ignore/cases.html
tests/html/prettier_ignore/document.html
tests/angular/angular/ignore-attribute.component.html
tests/scss/comments/prettier-ignore.scss
tests/css/comments/prettier-ignore.css
tests/css/yaml/ignore.css
tests/less/comments/prettier-ignore.less
tests/js/destructuring-ignore/ignore.js
tests/js/ignore/ignore.js
tests/js/ignore/ignore-2.js
tests/js/comments/last-arg.js
tests/js/multiparser-css/styled-components.js
tests/js/object-property-ignore/issue-5678.js
tests/js/object-property-ignore/ignore.js
tests/markdown/ignore/indented.md
tests/markdown/ignore/simple.md
tests/markdown/ignore/top-level-range.md
tests/markdown/blockquote/ignore-code.md
tests/markdown/markdown/real-world-case.md
tests/typescript/union/prettier-ignore.ts
tests/typescript/union/prettier-ignore-nested-unions.ts
tests/typescript/interface/ignore.ts
tests/handlebars/prettier-ignore/prettier-ignore.hbs
tests/yaml/prettier-ignore/trailing-comma.yml
tests/yaml/prettier-ignore/trailing-comment.yml
tests/yaml/prettier-ignore/leading-comment.yml
tests/yaml/prettier-ignore/middle-comment.yml
tests/yaml/prettier-ignore/document.yml
350f641fc Fix util import (#8696)
6835aa8dd fix prettier-ignore in union types (#7798)

~~~

#### 5. bash

~~~
{
 "command": "cat changelog_unreleased/TEMPLATE.md changelog_unreleased/api/pr-8551.md changelog_unreleased/typescript/pr-8450.md; cat > /tmp/a.ts <<'E'\n// prettier-ignore\nfoo +      foo;\n\ncontinue // comment\n;\nE\nnode bin/prettier.js /tmp/a.ts; tail -4 /tmp/a.ts > /tmp/b.ts;  node bin/prettier.js /tmp/b.ts; (time npx jest tests/ 2>&1 | tail -40)",
 "timeout_s": 1200
}
~~~

**Result 5**

~~~
exit code 0, 462.0s
<!--

1. Choose a folder based on which language your PR is for.

   - For JavaScript, choose `javascript/` etc.
   - For TypeScript specific syntax, choose `typescript/`.
   - If your PR applies to multiple languages, such as TypeScript/Flow, choose one folder and mention which languages it applies to.

2. In your chosen folder, create a file with your PR number: `pr-XXXX.md`. For example: `typescript/pr-6728.md`.

3. Copy the content below and paste it in your new file.

4. Fill in a title, the PR number and your user name.

5. Optionally write a description. Many times it’s enough with just sample code.

6. Change ```jsx to your language. For example, ```yaml.

7. Change the `// Input` and `// Prettier` comments to the comment syntax of your language. For example, `# Input`.

8. Choose some nice input example code. Paste it along with the output before and after your PR.

-->

#### Title ([#XXXX](https://github.com/prettier/prettier/pull/XXXX) by [@user](https://github.com/user))

Optional description if it makes sense.

<!-- prettier-ignore -->
```jsx
// Input
(foo ?? baz) || baz;

// Prettier stable
foo ?? baz || baz;

// Prettier master
(foo ?? baz) || baz;
```
#### Fix `prettier.getFileInfo()` ([#8548](https://github.com/prettier/prettier/pull/8548), [#8551](https://github.com/prettier/prettier/pull/8551), [#8585](https://github.com/prettier/prettier/pull/8585) by [@fisker](https://github.com/fisker))

- When passing `{resolveConfig: true}`, the `inferredParser` should be the parser resolved from config file, previous version might returns wrong result for files supported by builtin parsers.
- When passing `{resolveConfig: true}` and `{ignorePath: "a/file/in/different/dir"}`, the `inferredParser` result might incorrect.
- If given `filePath` is ignored, the `inferredParser` is always `null` now.

<!-- prettier-ignore -->
```console
$ echo {"parser":"flow"}>.prettierrc
$ node -p "require('prettier').getFileInfo.sync('./foo.js', {resolveConfig: true})"

# Prettier stable
# { ignored: false, inferredParser: 'babel' }

# Prettier master
# { ignored: false, inferredParser: 'flow' }
```

<!-- prettier-ignore -->
```console
$ echo ignored.js>>.prettierignore
$ node -p "require('prettier').getFileInfo.sync('./ignored.js')"

# Prettier stable
# { ignored: true, inferredParser: 'babel' }

# Prettier master
# { ignored: true, inferredParser: null }
```
#### Support TypeScript 3.9 breaking change for Optional Chaining and Non-Null Assertions ([#8450](https://github.com/prettier/prettier/pull/8450) by [@sosukesuzuki](https://github.com/sosukesuzuki))

See https://devblogs.microsoft.com/typescript/announcing-typescript-3-9/#breaking-changes

<!-- prettier-ignore -->
```ts
// Input
(a?.b)!.c;

// Prettier stable
a?.b!.c;

// Prettier master
(a?.b)!.c;

```
// prettier-ignore
foo +      foo;

continue;
(node:196) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/find-parent-dir/package.json' of 'find-parent-dir.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)
[error] ../tmp/b.ts: Error: Comment "comment" was not printed. Please report this error!
[error]     at /testbed/src/main/core.js:45:13
[error]     at Array.forEach (<anonymous>)
[error]     at ensureAllCommentsPrinted (/testbed/src/main/core.js:43:15)
[error]     at coreFormat (/testbed/src/main/core.js:89:3)
[error]     at format (/testbed/src/main/core.js:334:9)
[error]     at formatWithCursor (/testbed/src/main/core.js:355:12)
[error]     at Object.formatWithCursor (/testbed/src/index.js:23:12)
[error]     at format (/testbed/src/cli/util.js:268:19)
[error]     at Object.formatFiles (/testbed/src/cli/util.js:486:16)
[error]     at Object.run (/testbed/src/cli/index.js:74:12)
(node:204) [DEP0128] DeprecationWarning: Invalid 'main' field in '/testbed/node_modules/find-parent-dir/package.json' of 'find-parent-dir.js'. Please either fix that or report it to the module author
(Use `node --trace-deprecation ...` to show where the warning was created)
PASS tests/stylefmt-repo/lowercase/jsfmt.spec.js
PASS tests/stylefmt-repo/nested-mixin/jsfmt.spec.js
PASS tests/stylefmt-repo/cssnext-example/jsfmt.spec.js
PASS tests/stylefmt-repo/at-apply/jsfmt.spec.js
PASS tests/stylefmt-repo/font-shorthand/jsfmt.spec.js
PASS tests/stylefmt-repo/values/jsfmt.spec.js
PASS tests/stylefmt-repo/custom-media-queries/jsfmt.spec.js
PASS tests/stylefmt-repo/custom-selectors/jsfmt.spec.js
PASS tests/stylefmt-repo/media-indent/jsfmt.spec.js
PASS tests/stylefmt-repo/ie-hacks/jsfmt.spec.js
PASS tests/stylefmt-repo/comment-in-rules/jsfmt.spec.js
PASS tests/stylefmt-repo/media-queries-ranges/jsfmt.spec.js
PASS tests/stylefmt-repo/nested-indention-2/jsfmt.spec.js
PASS tests/stylefmt-repo/nested-indention/jsfmt.spec.js
PASS tests/stylefmt-repo/var-notation/jsfmt.spec.js
PASS tests/stylefmt-repo/custom-properties/jsfmt.spec.js
PASS tests/stylefmt-repo/nested-atrule/jsfmt.spec.js
PASS tests/stylefmt-repo/nested-2/jsfmt.spec.js
PASS tests/stylefmt-repo/font-face/jsfmt.spec.js
PASS tests/stylefmt-repo/color-hex-lowercase/jsfmt.spec.js
PASS tests/stylefmt-repo/media-indent-with-import/jsfmt.spec.js
PASS tests/stylefmt-repo/content/jsfmt.spec.js
PASS tests/stylefmt-repo/nested/jsfmt.spec.js
PASS tests/stylefmt-repo/nested-mixin-2/jsfmt.spec.js
PASS tests/stylefmt-repo/shorthand-with-sass-variables/jsfmt.spec.js
PASS tests/stylefmt-repo/charset-2/jsfmt.spec.js
PASS tests/stylefmt-repo/attr-selector/jsfmt.spec.js
PASS tests/stylefmt-repo/comment/jsfmt.spec.js
PASS tests/stylefmt-repo/data-url/jsfmt.spec.js
PASS tests/stylefmt-repo/import/jsfmt.spec.js
PASS tests/stylefmt-repo/at-media/jsfmt.spec.js
PASS tests/stylefmt-repo/charset/jsfmt.spec.js
PASS tests/misc/parser-inference/jsfmt.spec.js
A worker process has failed to exit gracefully and has been force exited. This is likely caused by tests leaking due to improper teardown. Try running with --runInBand --detectOpenHandles to find leaks.

Test Suites: 974 passed, 974 total
Tests:       7958 passed, 7958 total
Snapshots:   5115 passed, 5115 total
Time:        454.563 s
Ran all test suites matching /tests\//i.

real	7m39.293s
user	18m18.257s
sys	1m24.764s

~~~

#### 6. bash

~~~
sed -n 693,712p src/language-js/utils.js; sed -n 1115,1150p src/language-js/printer-estree.js; grep -n '"UnionTypeAnnotation"' src/language-js/printer-estree.js; grep -n -A75 'case "UnionTypeAnnotation": {\|case "UnionTypeAnnotation":$' src/language-js/printer-estree.js | grep -n -A45 "single-line variation"; sed -n 735,775p src/language-js/comments.js; grep -rn "comments" src/language-yaml/parser-yaml.js src/language-css/parser-postcss.js src/language-graphql/*.js src/language-html/parser-html.js src/language-handlebars/*.js src/language-markdown/parser*.js; sed -n 150,170p src/main/core.js; sed -n 200,340p src/main/core.js
~~~

**Result 6**

~~~
exit code 0, 0.6s
function isFlowAnnotationComment(text, typeAnnotation, options) {
  const start = options.locStart(typeAnnotation);
  const end = skipWhitespace(text, options.locEnd(typeAnnotation));
  return (
    text.slice(start, start + 2) === "/*" && text.slice(end, end + 2) === "*/"
  );
}

function hasLeadingOwnLineComment(text, node, options) {
  if (isJSXNode(node)) {
    return hasNodeIgnoreComment(node);
  }

  const res =
    node.comments &&
    node.comments.some(
      (comment) => comment.leading && hasNewline(text, options.locEnd(comment))
    );
  return res;
}
            printed: print(childPath),
            loc: options.locStart(node),
          });
        }, field);
      });

      let separatorParts = [];
      const props = propsAndLoc
        .sort((a, b) => a.loc - b.loc)
        .map((prop) => {
          const result = concat(separatorParts.concat(group(prop.printed)));
          separatorParts = [separator, line];
          if (
            (prop.node.type === "TSPropertySignature" ||
              prop.node.type === "TSMethodSignature" ||
              prop.node.type === "TSConstructSignatureDeclaration") &&
            hasNodeIgnoreComment(prop.node)
          ) {
            separatorParts.shift();
          }
          if (
            isNextLineEmpty(options.originalText, prop.node, options.locEnd)
          ) {
            separatorParts.push(hardline);
          }
          return result;
        });

      if (n.inexact) {
        let printed;
        if (hasDanglingComments(n)) {
          const hasLineComments = !n.comments.every(
            handleComments.isBlockComment
          );
          const printedDanglingComments = comments.printDanglingComments(
            path,
2669:    case "UnionTypeAnnotation": {
3915:      parent.type === "UnionTypeAnnotation" ||
4139:          n[paramsKey][0].type !== "UnionTypeAnnotation" &&
4994:  if (node.type === "UnionTypeAnnotation" || node.type === "TSUnionType") {
5149:          parent.type === "UnionTypeAnnotation" ||
5155:      parent.type === "UnionTypeAnnotation" ||
2:2670-      // single-line variation
3-2671-      // A | B | C
4-2672-
5-2673-      // multi-line variation
6-2674-      // | A
7-2675-      // | B
8-2676-      // | C
9-2677-
10-2678-      const parent = path.getParentNode();
11-2679-
12-2680-      // If there's a leading comment, the parent is doing the indentation
13-2681-      const shouldIndent =
14-2682-        parent.type !== "TypeParameterInstantiation" &&
15-2683-        parent.type !== "TSTypeParameterInstantiation" &&
16-2684-        parent.type !== "GenericTypeAnnotation" &&
17-2685-        parent.type !== "TSTypeReference" &&
18-2686-        parent.type !== "TSTypeAssertion" &&
19-2687-        parent.type !== "TupleTypeAnnotation" &&
20-2688-        parent.type !== "TSTupleType" &&
21-2689-        !(parent.type === "FunctionTypeParam" && !parent.name) &&
22-2690-        !(
23-2691-          (parent.type === "TypeAlias" ||
24-2692-            parent.type === "VariableDeclarator" ||
25-2693-            parent.type === "TSTypeAliasDeclaration") &&
26-2694-          hasLeadingOwnLineComment(options.originalText, n, options)
27-2695-        );
28-2696-
29-2697-      // {
30-2698-      //   a: string
31-2699-      // } | null | void
32-2700-      // should be inlined and not be printed in the multi-line variant
33-2701-      const shouldHug = shouldHugType(n);
34-2702-
35-2703-      // We want to align the children but without its comment, so it looks like
36-2704-      // | child1
37-2705-      // // comment
38-2706-      // | child2
39-2707-      const printed = path.map((typePath) => {
40-2708-        let printedType = typePath.call(print);
41-2709-        if (!shouldHug) {
42-2710-          printedType = align(2, printedType);
43-2711-        }
44-2712-        return comments.printComments(typePath, () => printedType, options);
45-2713-      }, "types");
46-2714-
47-2715-      if (shouldHug) {
  enclosingNode,
  followingNode,
  comment
) {
  if (
    enclosingNode &&
    (enclosingNode.type === "UnionTypeAnnotation" ||
      enclosingNode.type === "TSUnionType")
  ) {
    if (isNodeIgnoreComment(comment)) {
      followingNode.prettierIgnore = true;
      comment.unignore = true;
    }
    if (precedingNode) {
      addTrailingComment(precedingNode, comment);
      return true;
    }
    return false;
  }

  if (
    followingNode &&
    (followingNode.type === "UnionTypeAnnotation" ||
      followingNode.type === "TSUnionType") &&
    isNodeIgnoreComment(comment)
  ) {
    followingNode.types[0].prettierIgnore = true;
    comment.unignore = true;
  }

  return false;
}

function handlePropertyComments(enclosingNode, comment) {
  if (
    enclosingNode &&
    (enclosingNode.type === "Property" ||
      enclosingNode.type === "ObjectProperty")
  ) {
    addLeadingComment(enclosingNode, comment);
    return true;
src/language-yaml/parser-yaml.js:13:     * comments are handled in printer-yaml.js without using `printComment`
src/language-yaml/parser-yaml.js:16:    delete root.comments;
src/language-css/parser-postcss.js:627:    // See comments for `replaceQuotesInInlineComments` in `loc.js`.
src/language-graphql/parser-graphql.js:7:  const comments = [];
src/language-graphql/parser-graphql.js:17:      comments.push(next);
src/language-graphql/parser-graphql.js:22:  return comments;
src/language-graphql/parser-graphql.js:56:    ast.comments = parseComments(ast);
src/language-graphql/printer-graphql.js:679:  delete newNode.comments;
src/language-handlebars/printer-glimmer.js:332:      node.comments.length ? line : "",
src/language-handlebars/printer-glimmer.js:333:      join(line, path.map(print, "comments")),

    const cursorNodeDiff = diff.diffArrays(
      oldCursorNodeCharArray,
      newCursorNodeCharArray
    );

    let cursorOffset = newCursorNodeStart;
    for (const entry of cursorNodeDiff) {
      if (entry.removed) {
        if (entry.value.includes(CURSOR)) {
          break;
        }
      } else {
        cursorOffset += entry.count;
      }
    }

    return { formatted: result.formatted, cursorOffset };
  }

  return { formatted: result.formatted };
        opts.cursorOffset >= rangeStart && opts.cursorOffset < rangeEnd
          ? opts.cursorOffset - rangeStart
          : -1,
    },
    alignmentSize
  );

  // Since the range contracts to avoid trailing whitespace,
  // we need to remove the newline that was inserted by the `format` call.
  const rangeTrimmed = rangeResult.formatted.trimEnd();
  const rangeLeft = text.slice(0, rangeStart);
  const rangeRight = text.slice(rangeEnd);

  let { cursorOffset } = opts;
  if (opts.cursorOffset >= rangeEnd) {
    // handle the case where the cursor was past the end of the range
    cursorOffset =
      opts.cursorOffset - rangeEnd + (rangeStart + rangeTrimmed.length);
  } else if (rangeResult.cursorOffset !== undefined) {
    // handle the case where the cursor was in the range
    cursorOffset = rangeResult.cursorOffset + rangeStart;
  }
  // keep the cursor as it was if it was before the start of the range

  let formatted;
  if (opts.endOfLine === "lf") {
    formatted = rangeLeft + rangeTrimmed + rangeRight;
  } else {
    const eol = convertEndOfLineToChars(opts.endOfLine);
    if (cursorOffset >= 0) {
      const parts = [rangeLeft, rangeTrimmed, rangeRight];
      let partIndex = 0;
      let partOffset = cursorOffset;
      while (partIndex < parts.length) {
        const part = parts[partIndex];
        if (partOffset < part.length) {
          parts[partIndex] =
            parts[partIndex].slice(0, partOffset) +
            PLACEHOLDERS.cursorOffset +
            parts[partIndex].slice(partOffset);
          break;
        }
        partIndex++;
        partOffset -= part.length;
      }
      const [newRangeLeft, newRangeTrimmed, newRangeRight] = parts;
      formatted = (
        newRangeLeft.replace(/\n/g, eol) +
        newRangeTrimmed +
        newRangeRight.replace(/\n/g, eol)
      ).replace(PLACEHOLDERS.cursorOffset, (_, index) => {
        cursorOffset = index;
        return "";
      });
    } else {
      formatted =
        rangeLeft.replace(/\n/g, eol) +
        rangeTrimmed +
        rangeRight.replace(/\n/g, eol);
    }
  }

  return { formatted, cursorOffset };
}

function format(text, opts) {
  const selectedParser = parser.resolveParser(opts);
  const hasPragma = !selectedParser.hasPragma || selectedParser.hasPragma(text);
  if (opts.requirePragma && !hasPragma) {
    return { formatted: text };
  }

  if (opts.endOfLine === "auto") {
    opts.endOfLine = guessEndOfLine(text);
  }

  const hasCursor = opts.cursorOffset >= 0;
  const hasRangeStart = opts.rangeStart > 0;
  const hasRangeEnd = opts.rangeEnd < text.length;

  // get rid of CR/CRLF parsing
  if (text.includes("\r")) {
    const offsetKeys = [
      hasCursor && "cursorOffset",
      hasRangeStart && "rangeStart",
      hasRangeEnd && "rangeEnd",
    ]
      .filter(Boolean)
      .sort((aKey, bKey) => opts[aKey] - opts[bKey]);

    for (let i = offsetKeys.length - 1; i >= 0; i--) {
      const key = offsetKeys[i];
      text =
        text.slice(0, opts[key]) + PLACEHOLDERS[key] + text.slice(opts[key]);
    }

    text = text.replace(/\r\n?/g, "\n");

    for (let i = 0; i < offsetKeys.length; i++) {
      const key = offsetKeys[i];
      text = text.replace(PLACEHOLDERS[key], (_, index) => {
        opts[key] = index;
        return "";
      });
    }
  }

  const hasUnicodeBOM = text.charAt(0) === BOM;
  if (hasUnicodeBOM) {
    text = text.slice(1);
    if (hasCursor) {
      opts.cursorOffset++;
    }
    if (hasRangeStart) {
      opts.rangeStart++;
    }
    if (hasRangeEnd) {
      opts.rangeEnd++;
    }
  }

  if (!hasCursor) {
    opts.cursorOffset = -1;
  }
  if (opts.rangeStart < 0) {
    opts.rangeStart = 0;
  }
  if (opts.rangeEnd > text.length) {
    opts.rangeEnd = text.length;
  }

  const result =
    hasRangeStart || hasRangeEnd
      ? formatRange(text, opts)
      : coreFormat(
          opts.insertPragma && opts.printer.insertPragma && !hasPragma
            ? opts.printer.insertPragma(text)
            : text,
          opts
        );


~~~

#### 7. bash

~~~
cat tests/misc/errors/{typescript,graphql,flow,json,babel-ts}/jsfmt.spec.js; ls tests/js/ignore tests/js/ignore/*; cat tests/js/ignore/*.js; cat tests/typescript/union/jsfmt.spec.js; grep -n "tests/\|testMatch\|testRegex\|snapshot" jest.config.js; ls tests_integration/__tests__; cat tests/jsx/ignore/*.js; cat src/language-js/loc.js; grep -rn "locStart\|locEnd" src/language-graphql src/language-js/parser*.js; ls tests/js/comments-closure-typecast tests/graphql | head -60
~~~

**Result 7**

~~~
exit code 0, 0.5s
run_spec(
  {
    dirname: __dirname,
    snippets: [
      "let x1 = <div>}</div>;",
      "let x2 = <div>></div>;",
      'let x3 = <div>{"foo"}}</div>;',
      'let x4 = <div>{"foo"}></div>;',
      'let x5 = <div>}{"foo"}</div>;',
      'let x6 = <div>>{"foo"}</div>;',
    ],
  },
  ["typescript"]
);
run_spec(__dirname, ["graphql"]);
run_spec(__dirname, ["flow"]);
run_spec(
  {
    dirname: __dirname,
    snippets: [
      "{foo}",
      '{["foo"]:"bar"}',
      '{"foo": ~1}',
      '{"foo": false || "bar"}',
      '{"foo": undefined}',
      '{"foo": () => {}}',
    ],
  },
  ["json-stringify"]
);
run_spec(__dirname, ["babel-ts"]);
tests/js/ignore/ignore-2.js
tests/js/ignore/ignore.js
tests/js/ignore/jsfmt.spec.js

tests/js/ignore:
__snapshots__
ignore-2.js
ignore.js
jsfmt.spec.js

tests/js/ignore/__snapshots__:
jsfmt.spec.js.snap
// #8736

function HelloWorld() {
  return (
    <div
      {...{} /*
      // @ts-ignore */ /* prettier-ignore */}
      invalidProp="HelloWorld"
    >
      test
    </div>
  );
}

a = <div {.../* prettier-ignore */b}/>
a = <div {...b/* prettier-ignore */}/>
a = <div {.../* prettier-ignore */{}}/>
a = <div {...{/* prettier-ignore */}}/>
a = <div {...{}/* prettier-ignore */}/>
function a() {
  // prettier-ignore
  var fnString =
    '"' + this.USE + ' ' + this.STRICT + '";\n' +
    this.filterPrefix() +
    'var fn=' + this.generateFunction('fn', 's,l,a,i') +
    extra +
    this.watchFns() +
    'return fn;';

  // prettier-ignore
  const identity = Matrix.create(
    1, 0, 0,
    0, 1, 0,
    0, 0, 0
  );

  // Let's make sure that this comment doesn't interfere

  // prettier-ignore
  const commentsWithPrettierIgnore =   {
    "ewww":
            "gross-formatting",
  };

  function giveMeSome() {
    a(  a  ); // prettier-ignore
    // shouldn't I return something?  :shrug:
  }

  // prettier-ignore
  console.error(
    'In order to use ' + prompt + ', you need to configure a ' +
    'few environment variables to be able to commit to the ' +
    'repository. Follow those steps to get you setup:\n' +
    '\n' +
    'Go to https://github.com/settings/tokens/new\n' +
    ' - Fill "Token description" with "' + prompt + ' for ' +
      repoSlug + '"\n' +
    ' - Check "public_repo"\n' +
    ' - Press "Generate Token"\n' +
    '\n' +
    'In a different tab, go to https://travis-ci.org/' +
      repoSlug + '/settings\n' +
    ' - Make sure "Build only if .travis.yml is present" is ON\n' +
    ' - Fill "Name" with "GITHUB_USER" and "Value" with the name of the ' +
      'account you generated the token with. Press "Add"\n' +
    '\n' +
    'Once this is done, commit anything to the repository to restart ' +
      'Travis and it should work :)'
  );

  // Incorrectly indented on purpose
      function f</* prettier-ignore */ T    :    B>(
        a : Array  <   number   > // prettier-ignore
      ) {

        call(
          f(         1          )
          // prettier-ignore
        )
      }
}

const response = {
  // prettier-ignore
  '_text': 'Turn on the lights',
  intent: 'lights',
};
run_spec(__dirname, ["babel", "flow"]);
run_spec(__dirname, ["typescript"]);
12:  snapshotSerializers: [
13:    "jest-snapshot-serializer-raw",
14:    "jest-snapshot-serializer-ansi",
16:  testRegex: "jsfmt\\.spec\\.js$|__tests__/.*\\.js$",
__snapshots__
arg-parsing.js
check.js
cli.js
config-invalid.js
config-resolution.js
cursor-offset.js
debug-check.js
debug-print-doc.js
doc-mark-as-root.js
doc-trim.js
early-exit.js
file-info.js
format.js
help-options.js
ignore-absolute-path.js
ignore-emoji.js
ignore-in-subdirectories.js
ignore-path.js
ignore-relative-path.js
ignore-vcs-files.js
infer-parser.js
invalid-ignore.js
list-different.js
load-toml.js
loglevel.js
normalize-doc.js
parser-api.js
patterns-dirs.js
patterns-glob.js
patterns.js
piped-output.js
plugin-default-options.js
plugin-extensions.js
plugin-options-string.js
plugin-options.js
plugin-precedence.js
plugin-preprocess.js
plugin-resolution.js
plugin-virtual-directory.js
schema.js
skip-folders.js
stdin-filepath.js
support-info.js
syntax-error.js
third-party.js
util-shared.js
with-config-precedence.js
with-node-modules.js
with-parser-inference.js
with-shebang.js
write.js
run_spec(__dirname, ["flow", "babel", "typescript"]);
// this should remain as-is
<div>
 {/* prettier-ignore */}
 <style jsx global>{ComponentStyles}</style>
</div>;

// this should remain as-is
<div>
 {/* prettier-ignore */}
 <span     ugly  format=''   />
</div>;

// this should remain as-is
f(
  <Component>
    {/*prettier-ignore*/}
    <span     ugly  format=''   />
  </Component>
);

// this be formatted
<div>
  {/* prettier-ignore */} foo
  <Bar   excessive    spaces    />
</div>;

// this should remain as-is
<div>
{
  /* prettier-ignore */
  foo ( )
}
</div>;

// this should remain as-is
<div>
{
  /* prettier-ignore */
  x     ?   <Y/> : <Z/>
}
</div>;

push(
  // prettier-ignore
  <td> :)
  </td>,
);

function f() {
  return (
    // prettier-ignore
    /* $FlowFixMe(>=0.53.0) */
    <JSX />
  );
}
"use strict";

function locStart(node, opts) {
  const { ignoreDecorators } = opts || {};

  // Handle nodes with decorators. They should start at the first decorator
  if (!ignoreDecorators) {
    const decorators =
      (node.declaration && node.declaration.decorators) || node.decorators;

    if (decorators && decorators.length > 0) {
      return locStart(decorators[0]);
    }
  }

  return node.range ? node.range[0] : node.start;
}

function locEnd(node) {
  const end = node.range ? node.range[1] : node.end;
  return node.typeAnnotation ? Math.max(end, locEnd(node.typeAnnotation)) : end;
}

function composeLoc(startNode, endNodeOrLength = startNode) {
  const start = locStart(startNode);
  const end =
    typeof endNodeOrLength === "number"
      ? start + endNodeOrLength
      : locEnd(endNodeOrLength);

  return {
    range: [start, end],
  };
}

module.exports = {
  locStart,
  locEnd,
  composeLoc,
};
src/language-graphql/printer-graphql.js:37:              options.locEnd
src/language-graphql/printer-graphql.js:47:      const hasOperation = options.originalText[options.locStart(n)] !== "{";
src/language-graphql/printer-graphql.js:628:      isNextLineEmpty(options.originalText, path.getValue(), options.locEnd) &&
src/language-graphql/parser-graphql.js:80:      locStart(node) {
src/language-graphql/parser-graphql.js:86:      locEnd(node) {
src/language-js/parser-angular.js:3:const { locStart, locEnd } = require("./loc");
src/language-js/parser-angular.js:17:  return { astFormat: "estree", parse, locStart, locEnd };
src/language-js/parser-babel.js:5:const { locStart, locEnd } = require("./loc");
src/language-js/parser-babel.js:217:const babel = { parse, astFormat: "estree", hasPragma, locStart, locEnd };
src/language-js/parser-babel.js:238:      locStart,
src/language-js/parser-babel.js:239:      locEnd,
src/language-js/parser-flow.js:5:const { locStart, locEnd } = require("./loc");
src/language-js/parser-flow.js:36:    flow: { parse, astFormat: "estree", hasPragma, locStart, locEnd },
src/language-js/parser-typescript.js:5:const { locStart, locEnd } = require("./loc");
src/language-js/parser-typescript.js:59:const parser = { parse, astFormat: "estree", hasPragma, locStart, locEnd };
tests/graphql:
arguments
bracket-spacing
comments
definitions
directive-decl
directives
enum
fields
fragment-variables
fragments
hello
interface
kitchen-sink
lists
newline
object-type-def
objects
range
scalar
schema
string
trailing-comma
union-types
variable-definitions

tests/js/comments-closure-typecast:
__snapshots__
binary-expr.js
closure-compiler-type-cast.js
comment-in-the-middle.js
comment-placement.js
extra-spaces-and-asterisks.js
iife.js
issue-4124.js
jsfmt.spec.js
member.js
nested.js
non-casts.js
object-with-comment.js
ways-to-specify-type.js

~~~

#### 8. bash

~~~
cat src/language-js/printer-estree-json.js src/language-js/parser-babel.js | sed -n 1,110p; cat src/language-graphql/parser-graphql.js | sed -n 1,30p; sed -n 70,110p src/language-graphql/parser-graphql.js; cat tests/js/object-property-ignore/ignore.js tests/typescript/union/prettier-ignore.ts tests/typescript/interface/ignore.ts; cat tests/graphql/comments/jsfmt.spec.js; ls tests/graphql/comments tests/json tests/js/object-property-ignore; ls tests/js | grep multi; cat tests/js/ignore/__snapshots__/*.snap | head -20
~~~

**Result 8**

~~~
exit code 0, 0.5s
"use strict";

const { concat, hardline, indent, join } = require("../document").builders;
const preprocess = require("./preprocess");

function genericPrint(path, options, print) {
  const node = path.getValue();
  switch (node.type) {
    case "JsonRoot":
      return concat([path.call(print, "node"), hardline]);
    case "ArrayExpression":
      return node.elements.length === 0
        ? "[]"
        : concat([
            "[",
            indent(
              concat([
                hardline,
                join(concat([",", hardline]), path.map(print, "elements")),
              ])
            ),
            hardline,
            "]",
          ]);
    case "ObjectExpression":
      return node.properties.length === 0
        ? "{}"
        : concat([
            "{",
            indent(
              concat([
                hardline,
                join(concat([",", hardline]), path.map(print, "properties")),
              ])
            ),
            hardline,
            "}",
          ]);
    case "ObjectProperty":
      return concat([path.call(print, "key"), ": ", path.call(print, "value")]);
    case "UnaryExpression":
      return concat([
        node.operator === "+" ? "" : node.operator,
        path.call(print, "argument"),
      ]);
    case "NullLiteral":
      return "null";
    case "BooleanLiteral":
      return node.value ? "true" : "false";
    case "StringLiteral":
    case "NumericLiteral":
      return JSON.stringify(node.value);
    case "Identifier":
      return JSON.stringify(node.name);
    default:
      /* istanbul ignore next */
      throw new Error("unknown type: " + JSON.stringify(node.type));
  }
}

function clean(node, newNode /*, parent*/) {
  delete newNode.start;
  delete newNode.end;
  delete newNode.extra;
  delete newNode.loc;
  delete newNode.comments;
  delete newNode.errors;

  if (node.type === "Identifier") {
    return { type: "StringLiteral", value: node.name };
  }
  if (node.type === "UnaryExpression" && node.operator === "+") {
    return newNode.argument;
  }
}

module.exports = {
  preprocess,
  print: genericPrint,
  massageAstNode: clean,
};
"use strict";

const createError = require("../common/parser-create-error");
const { hasPragma } = require("./pragma");
const { locStart, locEnd } = require("./loc");
const postprocess = require("./postprocess");

function babelOptions({ sourceType, extraPlugins = [] }) {
  return {
    sourceType,
    allowAwaitOutsideFunction: true,
    allowImportExportEverywhere: true,
    allowReturnOutsideFunction: true,
    allowSuperOutsideMethod: true,
    allowUndeclaredExports: true,
    errorRecovery: true,
    createParenthesizedExpressions: true,
    plugins: [
      // When adding a plugin, please add a test in `tests/js/babel-plugins`,
      // To remove plugins, remove it here and run `yarn test tests/js/babel-plugins` to verify

      "doExpressions",
      "classProperties",
      "exportDefaultFrom",
      "functionBind",
      "functionSent",
      "numericSeparator",
      "classPrivateProperties",
      "throwExpressions",
"use strict";

const createError = require("../common/parser-create-error");
const { hasPragma } = require("./pragma");

function parseComments(ast) {
  const comments = [];
  const { startToken } = ast.loc;
  let { next } = startToken;
  while (next.kind !== "<EOF>") {
    if (next.kind === "Comment") {
      Object.assign(next, {
        // The Comment token's column starts _after_ the `#`,
        // but we need to make sure the node captures the `#`
        column: next.column - 1,
      });
      comments.push(next);
    }
    next = next.next;
  }

  return comments;
}

function removeTokens(node) {
  if (node && typeof node === "object") {
    delete node.startToken;
    delete node.endToken;
    delete node.prev;
    delete node.next;
    }
  }
}

module.exports = {
  parsers: {
    graphql: {
      parse,
      astFormat: "graphql",
      hasPragma,
      locStart(node) {
        if (typeof node.start === "number") {
          return node.start;
        }
        return node.loc && node.loc.start;
      },
      locEnd(node) {
        if (typeof node.end === "number") {
          return node.end;
        }
        return node.loc && node.loc.end;
      },
    },
  },
};
foo = {
  // prettier-ignore
  bar:            1,
}

foo = {
  _: '',
  // prettier-ignore
  bar:            1,
}

/* comments */
foo = {
  _: '',
  // prettier-ignore
  bar:            1,         // comment
}

foo = {
  _: '',
  // prettier-ignore
  bar:            1,         /* comment */
}

foo = {
  _: '',
  // prettier-ignore
  bar:            /* comment */          1,
}

/* SpreadElement */
foo = {
  _: '',
  // prettier-ignore
  ...bar,
}

// Nested
foo = {
  baz: {
  // prettier-ignore
  foo: [1, 2,    3]
},
  // prettier-ignore
  bar:            1,
}
export type a =
  // foo
  | foo1&foo2
  // bar
  | bar1&bar2
  // prettier-ignore
  | qux1&qux2;

export type a =
  // foo
  | foo1&foo2
  // bar
  | bar1&bar2
  // prettier-ignore
  | qux1&qux2
  // baz
  | baz1&baz2;

export type a =
  // prettier-ignore
  | foo1&foo2
  // bar
  | bar1&bar2
  // qux
  | qux1&qux2;
interface Interface {
  // prettier-ignore
  prop: type
  // prettier-ignore
  prop: type;
  prop: type;
}

// Last element
interface Interface {
  // prettier-ignore
  prop: type
  prop: type
}

interface foo extends bar {
  // prettier-ignore
  f(): void;
  // prettier-ignore
  g(): void;
  h(): void;
}

interface T<T> {
  // prettier-ignore
  new<T>(): T<T>;
  new<T>(): T<T>;
}
run_spec(__dirname, ["graphql"]);
tests/graphql/comments:
__snapshots__
argument_comment.graphql
fields.graphql
interfaces.graphql
jsfmt.spec.js
tokens.graphql

tests/js/object-property-ignore:
__snapshots__
ignore.js
issue-5678.js
jsfmt.spec.js

tests/json:
json
range
with-comment
multiparser-comments
multiparser-css
multiparser-graphql
multiparser-html
multiparser-markdown
multiparser-text
// Jest Snapshot v1, https://goo.gl/fbAQLP

exports[`ignore.js format 1`] = `
====================================options=====================================
parsers: ["babel", "flow"]
printWidth: 80
                                                                                | printWidth
=====================================input======================================
function a() {
  // prettier-ignore
  var fnString =
    '"' + this.USE + ' ' + this.STRICT + '";\\n' +
    this.filterPrefix() +
    'var fn=' + this.generateFunction('fn', 's,l,a,i') +
    extra +
    this.watchFns() +
    'return fn;';

  // prettier-ignore
  const identity = Matrix.create(

~~~

#### 9. bash

~~~
mkdir -p /tmp/x; cat > /tmp/x/run.js <<'E'
const prettier=require("/testbed");
const I="// prettier-ignore\nfoo +      foo;\n\ncontinue // comment\n;\n";
const cases=[];
for(const p of ["babel","babel-flow","babel-ts","flow","typescript","espree","meriyah"]) cases.push([p,I],[p,I.replace("// prettier-ignore\n","")],[p,"for(;;){\n"+I+"}\n"],
 [p,"for(;;){\ncontinue // comment\n;}\n"],[p,"for(;;){\nbreak /* comment */;}\n// prettier-ignore\na  +  b"],
 [p,"// prettier-ignore\nfor(;;){   continue // comment\n;}\n"],
 [p,"// prettier-ignore\nfoo(  /* a */ b,  // c\n  { /* d */ } ); // e\n// f\n"],
 [p,"x = {\n // prettier-ignore\n 'a':  /* i */  1, // t\n b:   2 };\n"],
 [p,"x = <div>\n{/* prettier-ignore */}\n<b   a = {/* i */ 1}  >{/* j */}  // text\n</b></div>\n"],
 [p,"class A {\n // prettier-ignore\n m( /* i */ )   { /* j */ }\n\n  n( ) { }}\n"],
 [p,"function f() {   // prettier-ignore\n }\n"],
 [p,"a = <div {...{/* prettier-ignore */}}/>;\n"]);
for(const p of ["flow","typescript","babel-ts"]) cases.push(
 [p,"type A =\n  // prettier-ignore\n  | {  a: /* i */ 1 }   // t\n  | {  b: /* j */ 2 };\n"],
 [p,"type A = {\n  // prettier-ignore\n   a:  /* i */ string; // t\n  b:   /* j */  number;\n};\n"]);
for(const p of ["typescript","babel-ts"]) cases.push(
 [p,"// prettier-ignore\n@dec( /* i */ )   class A   {  /* j */ }\n"],
 [p,"// prettier-ignore\nexport   @dec( /* i */ )   class A   {  /* j */ }\n"],
 [p,"type A = {\n  // prettier-ignore\n  [ /* i */ a in  B]:  /* j */ string };\n"],
 [p,"enum A {\n  // prettier-ignore\n  a  = /* j */ 1, b   = 2 }\n"]);
cases.push(["graphql","# prettier-ignore\ntype   A {\n  # in\n  a:   Int # t\n}\n\n# x\ntype   B { a:  Int }\n"],
 ["graphql","type   A {\n # prettier-ignore\n  a(  # in\n  b:   Int ):   Int # t\n}\n"],
 ["graphql","query   A {\n # prettier-ignore\n  a(b:   1)  { c # in\n }\n}\n"],
 ["json","// prettier-ignore\n{ \"a\":   1, // x\n /* y */ \"b\":2}\n// z\n"],["json5","{ // prettier-ignore\n \"a\":   1, // x\n /* y */ \"b\":2}\n"],
 ["json-stringify","{ // prettier-ignore\n \"a\":   1, // x\n /* y */ \"b\":2}\n"],
 ["markdown","```js\n// prettier-ignore\na(  /* i */  );\nb(  /* j */  )\n```\n"],
 ["vue","<script>\n// prettier-ignore\na(  /* i */  );\nb(  /* j */  )\n</script>\n"],
 ["babel","// prettier-ignore\na = css`a{ ${ /* i */ b}   }`;\nc = css`a{ color:  ${ /* j */ b}   }`;\n"],
 ["scss","// prettier-ignore\n$a:   1; // x\n/* y */\n.a{ }"],
 ["yaml","# prettier-ignore\na:   [ 1 ] # x\nb:   [ 1 ] # y\n"]);
for(const [p,c] of cases){let r;try{r=prettier.format(c,{parser:p})}catch(e){r="THROW "+e.message.split("\n")[0]}
console.log("=== "+p+"\n"+c+"---\n"+r)}
E
node /tmp/x/run.js > /tmp/x/before.txt 2>/dev/null; cat /tmp/x/before.txt | head -c 14000
~~~

**Result 9**

~~~
exit code 0, 3.7s
=== babel
// prettier-ignore
foo +      foo;

continue // comment
;
---
// prettier-ignore
foo +      foo;

continue;

=== babel
foo +      foo;

continue // comment
;
---
THROW Comment "comment" was not printed. Please report this error!
=== babel
for(;;){
// prettier-ignore
foo +      foo;

continue // comment
;
}
---
for (;;) {
  // prettier-ignore
  foo +      foo;

  continue;
}

=== babel
for(;;){
continue // comment
;}
---
THROW Comment "comment" was not printed. Please report this error!
=== babel
for(;;){
break /* comment */;}
// prettier-ignore
a  +  b---
for (;;) {
  break; /* comment */
}
// prettier-ignore
a  +  b

=== babel
// prettier-ignore
for(;;){   continue // comment
;}
---
// prettier-ignore
for(;;){   continue // comment
;}

=== babel
// prettier-ignore
foo(  /* a */ b,  // c
  { /* d */ } ); // e
// f
---
// prettier-ignore
foo(  /* a */ b,  // c
  { /* d */ } ); // e
// f

=== babel
x = {
 // prettier-ignore
 'a':  /* i */  1, // t
 b:   2 };
---
x = {
  // prettier-ignore
  'a':  /* i */  1, // t
  b: 2,
};

=== babel
x = <div>
{/* prettier-ignore */}
<b   a = {/* i */ 1}  >{/* j */}  // text
</b></div>
---
x = (
  <div>
    {/* prettier-ignore */}
    <b   a = {/* i */ 1}  >{/* j */}  // text
</b>
  </div>
);

=== babel
class A {
 // prettier-ignore
 m( /* i */ )   { /* j */ }

  n( ) { }}
---
class A {
  // prettier-ignore
  m( /* i */ )   { /* j */ }

  n() {}
}

=== babel
function f() {   // prettier-ignore
 }
---
function f() {   // prettier-ignore
 }

=== babel
a = <div {...{/* prettier-ignore */}}/>;
---
a = <div {...{/* prettier-ignore */}} />;

=== babel-flow
// prettier-ignore
foo +      foo;

continue // comment
;
---
// prettier-ignore
foo +      foo;

continue;

=== babel-flow
foo +      foo;

continue // comment
;
---
THROW Comment "comment" was not printed. Please report this error!
=== babel-flow
for(;;){
// prettier-ignore
foo +      foo;

continue // comment
;
}
---
for (;;) {
  // prettier-ignore
  foo +      foo;

  continue;
}

=== babel-flow
for(;;){
continue // comment
;}
---
THROW Comment "comment" was not printed. Please report this error!
=== babel-flow
for(;;){
break /* comment */;}
// prettier-ignore
a  +  b---
for (;;) {
  break; /* comment */
}
// prettier-ignore
a  +  b

=== babel-flow
// prettier-ignore
for(;;){   continue // comment
;}
---
// prettier-ignore
for(;;){   continue // comment
;}

=== babel-flow
// prettier-ignore
foo(  /* a */ b,  // c
  { /* d */ } ); // e
// f
---
// prettier-ignore
foo(  /* a */ b,  // c
  { /* d */ } ); // e
// f

=== babel-flow
x = {
 // prettier-ignore
 'a':  /* i */  1, // t
 b:   2 };
---
x = {
  // prettier-ignore
  'a':  /* i */  1, // t
  b: 2,
};

=== babel-flow
x = <div>
{/* prettier-ignore */}
<b   a = {/* i */ 1}  >{/* j */}  // text
</b></div>
---
x = (
  <div>
    {/* prettier-ignore */}
    <b   a = {/* i */ 1}  >{/* j */}  // text
</b>
  </div>
);

=== babel-flow
class A {
 // prettier-ignore
 m( /* i */ )   { /* j */ }

  n( ) { }}
---
class A {
  // prettier-ignore
  m( /* i */ )   { /* j */ }

  n() {}
}

=== babel-flow
function f() {   // prettier-ignore
 }
---
function f() {   // prettier-ignore
 }

=== babel-flow
a = <div {...{/* prettier-ignore */}}/>;
---
a = <div {...{/* prettier-ignore */}} />;

=== babel-ts
// prettier-ignore
foo +      foo;

continue // comment
;
---
// prettier-ignore
foo +      foo;

continue;

=== babel-ts
foo +      foo;

continue // comment
;
---
THROW Comment "comment" was not printed. Please report this error!
=== babel-ts
for(;;){
// prettier-ignore
foo +      foo;

continue // comment
;
}
---
for (;;) {
  // prettier-ignore
  foo +      foo;

  continue;
}

=== babel-ts
for(;;){
continue // comment
;}
---
THROW Comment "comment" was not printed. Please report this error!
=== babel-ts
for(;;){
break /* comment */;}
// prettier-ignore
a  +  b---
for (;;) {
  break; /* comment */
}
// prettier-ignore
a  +  b

=== babel-ts
// prettier-ignore
for(;;){   continue // comment
;}
---
// prettier-ignore
for(;;){   continue // comment
;}

=== babel-ts
// prettier-ignore
foo(  /* a */ b,  // c
  { /* d */ } ); // e
// f
---
// prettier-ignore
foo(  /* a */ b,  // c
  { /* d */ } ); // e
// f

=== babel-ts
x = {
 // prettier-ignore
 'a':  /* i */  1, // t
 b:   2 };
---
x = {
  // prettier-ignore
  'a':  /* i */  1, // t
  b: 2,
};

=== babel-ts
x = <div>
{/* prettier-ignore */}
<b   a = {/* i */ 1}  >{/* j */}  // text
</b></div>
---
x = (
  <div>
    {/* prettier-ignore */}
    <b   a = {/* i */ 1}  >{/* j */}  // text
</b>
  </div>
);

=== babel-ts
class A {
 // prettier-ignore
 m( /* i */ )   { /* j */ }

  n( ) { }}
---
class A {
  // prettier-ignore
  m( /* i */ )   { /* j */ }

  n() {}
}

=== babel-ts
function f() {   // prettier-ignore
 }
---
function f() {   // prettier-ignore
 }

=== babel-ts
a = <div {...{/* prettier-ignore */}}/>;
---
a = <div {...{/* prettier-ignore */}} />;

=== flow
// prettier-ignore
foo +      foo;

continue // comment
;
---
THROW Illegal continue statement (4:1)
=== flow
foo +      foo;

continue // comment
;
---
THROW Illegal continue statement (3:1)
=== flow
for(;;){
// prettier-ignore
foo +      foo;

continue // comment
;
}
---
for (;;) {
  // prettier-ignore
  foo +      foo;

  continue;
}

=== flow
for(;;){
continue // comment
;}
---
THROW Comment "comment" was not printed. Please report this error!
=== flow
for(;;){
break /* comment */;}
// prettier-ignore
a  +  b---
for (;;) {
  break; /* comment */
}
// prettier-ignore
a  +  b

=== flow
// prettier-ignore
for(;;){   continue // comment
;}
---
// prettier-ignore
for(;;){   continue // comment
;}

=== flow
// prettier-ignore
foo(  /* a */ b,  // c
  { /* d */ } ); // e
// f
---
// prettier-ignore
foo(  /* a */ b,  // c
  { /* d */ } ); // e
// f

=== flow
x = {
 // prettier-ignore
 'a':  /* i */  1, // t
 b:   2 };
---
x = {
  // prettier-ignore
  'a':  /* i */  1, // t
  b: 2,
};

=== flow
x = <div>
{/* prettier-ignore */}
<b   a = {/* i */ 1}  >{/* j */}  // text
</b></div>
---
x = (
  <div>
    {/* prettier-ignore */}
    <b   a = {/* i */ 1}  >{/* j */}  // text
</b>
  </div>
);

=== flow
class A {
 // prettier-ignore
 m( /* i */ )   { /* j */ }

  n( ) { }}
---
class A {
  // prettier-ignore
  m( /* i */ )   { /* j */ }

  n() {}
}

=== flow
function f() {   // prettier-ignore
 }
---
function f() {   // prettier-ignore
 }

=== flow
a = <div {...{/* prettier-ignore */}}/>;
---
a = <div {...{/* prettier-ignore */}} />;

=== typescript
// prettier-ignore
foo +      foo;

continue // comment
;
---
// prettier-ignore
foo +      foo;

continue;

=== typescript
foo +      foo;

continue // comment
;
---
THROW Comment "comment" was not printed. Please report this error!
=== typescript
for(;;){
// prettier-ignore
foo +      foo;

continue // comment
;
}
---
for (;;) {
  // prettier-ignore
  foo +      foo;

  continue;
}

=== typescript
for(;;){
continue // comment
;}
---
THROW Comment "comment" was not printed. Please report this error!
=== typescript
for(;;){
break /* comment */;}
// prettier-ignore
a  +  b---
for (;;) {
  break; /* comment */
}
// prettier-ignore
a  +  b

=== typescript
// prettier-ignore
for(;;){   continue // comment
;}
---
// prettier-ignore
for(;;){   continue // comment
;}

=== typescript
// prettier-ignore
foo(  /* a */ b,  // c
  { /* d */ } ); // e
// f
---
// prettier-ignore
foo(  /* a */ b,  // c
  { /* d */ } ); // e
// f

=== typescript
x = {
 // prettier-ignore
 'a':  /* i */  1, // t
 b:   2 };
---
x = {
  // prettier-ignore
  'a':  /* i */  1, // t
  b: 2,
};

=== typescript
x = <div>
{/* prettier-ignore */}
<b   a = {/* i */ 1}  >{/* j */}  // text
</b></div>
---
x = (
  <div>
    {/* prettier-ignore */}
    <b   a = {/* i */ 1}  >{/* j */}  // text
</b>
  </div>
);

=== typescript
class A {
 // prettier-ignore
 m( /* i */ )   { /* j */ }

  n( ) { }}
---
class A {
  // prettier-ignore
  m( /* i */ )   { /* j */ }

  n() {}
}

=== typescript
function f() {   // prettier-ignore
 }
---
function f() {   // prettier-ignore
 }

=== typescript
a = <div {...{/* prettier-ignore */}}/>;
---
a = <div {...{/* prettier-ignore */}} />;

=== espree
// prettier-ignore
foo +      foo;

continue // comment
;
---
THROW Couldn't resolve parser "espree"
=== espree
foo +      foo;

continue // comment
;
---
THROW Couldn't resolve parser "espree"
=== espree
for(;;){
// prettier-ignore
foo +      foo;

continue // comment
;
}
---
THROW Couldn't resolve parser "espree"
=== espree
for(;;){
continue // comment
;}
---
THROW Couldn't resolve parser "espree"
=== espree
for(;;){
break /* comment */;}
// prettier-ignore
a  +  b---
THROW Couldn't resolve parser "espree"
=== espree
// prettier-ignore
for(;;){   continue // comment
;}
---
THROW Couldn't resolve parser "espree"
=== espree
// prettier-ignore
foo(  /* a */ b,  // c
  { /* d */ } ); // e
// f
---
THROW Couldn't resolve parser "espree"
=== espree
x = {
 // prettier-ignore
 'a':  /* i */  1, // t
 b:   2 };
---
THROW Couldn't resolve parser "espree"
=== espree
x = <div>
{/* prettier-ignore */}
<b   a = {/* i */ 1}  >{/* j */}  // text
</b></div>
---
THROW Couldn't resolve parser "espree"
=== espree
class A {
 // prettier-ignore
 m( /* i */ )   { /* j */ }

  n( ) { }}
---
THROW Couldn't resolve parser "espree"
=== espree
function f() {   // prettier-ignore
 }
---
THROW Couldn't resolve parser "espree"
=== espree
a = <div {...{/* prettier-ignore */}}/>;
---
THROW Couldn't resolve parser "espree"
=== meriyah
// prettier-ignore
foo +      foo;

continue // comment
;
---
THROW Couldn't resolve parser "meriyah"
=== meriyah
foo +      foo;

continue // comment
;
---
THROW Couldn't resolve parser "meriyah"
=== meriyah
for(;;){
// prettier-ignore
foo +      foo;

continue // comment
;
}
---
THROW Couldn't resolve parser "meriyah"
=== meriyah
for(;;){
continue // comment
;}
---
THROW Couldn't resolve parser "meriyah"
=== meriyah
for(;;){
break /* comment */;}
// prettier-ignore
a  +  b---
THROW Couldn't resolve parser "meriyah"
=== meriyah
// prettier-ignore
for(;;){   continue // comment
;}
---
THROW Couldn't resolve parser "meriyah"
=== meriyah
// prettier-ignore
foo(  /* a */ b,  // c
  { /* d */ } ); // e
// f
---
THROW Couldn't resolve parser "meriyah"
=== meriyah
x = {
 // prettier-ignore
 'a':  /* i */  1, // t
 b:   2 };
---
THROW Couldn't resolve parser "meriyah"
=== meriyah
x = <div>
{/* prettier-ignore */}
<b   a = {/* i */ 1}  >{/* j */}  // text
</b></div>
---
THROW Couldn't resolve parser "meriyah"
=== meriyah
class A {
 // prettier-ignore
 m( /* i */ )   { /* j */ }

  n( ) { }}
---
THROW Couldn't resolve parser "meriyah"
=== meriyah
function f() {   // prettier-ignore
 }
---
THROW Couldn't resolve parser "meriyah"
=== meriyah
a = <div {...{/* prettier-ignore */}}/>;
---
THROW Couldn't resolve parser "meriyah"
=== flow
type A =
  // prettier-ignore
  | {  a: /* i */ 1 }   // t
  | {  b: /* j */ 2 };
---
type A =
  // prettier-ignore
  | {  a: /* i */ 1 } // t
  | { b: /* j */ 2 };

=== flow
type A = {
  // prettier-ignore
   a:  /* i */ string; // t
  b:   /* j */  number;
};
---
type A = {
  // prettier-ignore
  a:  /* i */ string, // t
  b: /* j */ number,
};

=== typescript
type A =
  // prettier-ignore
  | {  a: /* i */ 1 }   // t
  | {  b: /* j */ 2 };
---
type A =
  // prettier-ignore
  | {  a: /* i */ 1 } // t
  | { b: /* j */ 2 };

=== typescript
type A = {
  // prettier-ignore
   a:  /* i */ string; // t
  b:   /* j */  number;
};
---
type A = {
  // prettier-ignore
  a:  /* i */ string; // t
  b: /* j */ number;
};

=== babel-ts
type A =
  // prettier-ignore
  | {  a: /* i */ 1 }   // t
  | {  b: /* j */ 2 };
---
type A =
  // prettier-ignore
  | {  a: /* i */ 1 } // t
  | { b: /* j */ 2 };

=== babel-ts
type A = {
  // prettier-ignore
   a:  /* i */ string; // t
  b:   /* j */  number;
};
---
type A = {
  // prettier-ignore
  a:  /* i */ string; // t
  b: /* j */ number;
};

=== typescript
// prettier-ignore
@dec( /* i */ )   class A   {  /* j */ }
---
// prettier-ignore
@dec( /* i */ )   class A   {  /* j */ }

=== typescript
// prettier-ignore
export   @dec( /* i */ )   class A   {  /* j */ }
---
THROW Declaration or statement expected. (2:1)
=== typescript
type A = {
  // prettier-ignore
  [ /* i */ a in  B]:  /* j */ string };
---
type A = {
  // prettier-ignore
  a in  B: string;
};

=== typescript
enum A {
  // prettier-ignore
  a  = /* j */ 1, b   = 2 }
---
enum A {
  // prettier-ignore
  a  = /* j */ 1,
  b = 2,
}

=== babel-ts
// prettier-ignore
@dec( /* i */ )   class A   {  /* j */ }
---
// prettier-ignore
@dec( /* i */ )   class A   {  /* j */ }

=== babel-ts
// prettier-ignore
export   @dec( /* i */ )   class A   {  /* j */ }
---
// prettier-ignore
@dec( /* i */ )   class A   {  /* j */ }

=== babel-ts
type A = {
  // prettier-ignore
  [ /* i */ a in  B]:  /* j */ string };
---
type A = {
  // prettier-ignore
  a in  B: string;
};

=== babel-ts
enum A {
  // prettier-ignore
  a  = /* j */ 1, b   = 2 }
---
enum A {
  // prettier-ignore
  a  = /* j */ 1,
  b = 2,
}

=== graphql
# prettier-ignore
type   A {
  # in
  a:   Int # t
}

# x
type   B { a:  Int }
---
# prettier-ignore
type   A {
  # in
  a:   Int # t
}

# x
type B {
  a: Int
}

=== graphql
type   A {
 # prettier-ignore
  a(  # in
  b:   Int ):   Int # t
}
---
type A {
  # prettier-ignore
  a(  # in
  b:   Int ):   Int # t
}

=== graphql
query   A {
 # prettier-ignore
  a(b:   1)  { c # in
 }
}
---
query A {
  # prettier-ignore
  a(b:   1)  { c # in
 }
}

=== json
// prettier-ignore
{ "a":   1, // x
 /* y */ "b":2}
// z
---
// prettier-ignore
{ "a":   1, // x
 /* y */ "b":2}
// z

=== json5
{ // prettier-ignore
 "a":   1, // x
 /* y */ "b":2}
---
{
  // prettier-ignore
  "a":   1, // x
  /* y */ b: 2,
}

=== json-stringify
{ // prettier-ignore
 "a":   1, // x
 /* y */ "b":2}
---
THROW CommentLine is not allowed in JSON. (1:3)
=== markdown
```js
// prettier-ignore
a(  /* i */  );
b(  /* j */  )
```
---
```js
// prettier-ignore
a(  /* i */  );
b(/* j */);
```

=== v
~~~

#### 10. bash

~~~
sed -n '/=== vue/,$p' /tmp/x/before.txt; cat tests/misc/errors/typescript/__snapshots__/* | tail -30; cat tests/graphql/comments/fields.graphql | head -20; cat tests_config/utils/check-parsers.js | head -60; grep -rn "outdent" tests/misc -l
~~~

**Result 10**

~~~
exit code 0, 0.4s
=== vue
<script>
// prettier-ignore
a(  /* i */  );
b(  /* j */  )
</script>
---
<script>
// prettier-ignore
a(  /* i */  );
b(/* j */);
</script>

=== babel
// prettier-ignore
a = css`a{ ${ /* i */ b}   }`;
c = css`a{ color:  ${ /* j */ b}   }`;
---
// prettier-ignore
a = css`a{ ${ /* i */ b}   }`;
c = css`
  a {
    color: ${/* j */ b};
  }
`;

=== scss
// prettier-ignore
$a:   1; // x
/* y */
.a{ }---
// prettier-ignore
$a:   1; // x
/* y */
.a {
}

=== yaml
# prettier-ignore
a:   [ 1 ] # x
b:   [ 1 ] # y
---
# prettier-ignore
a:   [ 1 ] # x
b:   [ 1 ] # y


exports[`snippet: #1 error test 1`] = `
"Unexpected token. Did you mean \`{'>'}\` or \`&gt;\`? (1:15)
> 1 | let x2 = <div>></div>;
    |               ^"
`;

exports[`snippet: #2 error test 1`] = `
"':' expected. (1:21)
> 1 | let x3 = <div>{\\"foo\\"}}</div>;
    |                     ^"
`;

exports[`snippet: #3 error test 1`] = `
"':' expected. (1:21)
> 1 | let x4 = <div>{\\"foo\\"}></div>;
    |                     ^"
`;

exports[`snippet: #4 error test 1`] = `
"Expression expected. (1:15)
> 1 | let x5 = <div>}{\\"foo\\"}</div>;
    |               ^"
`;

exports[`snippet: #5 error test 1`] = `
"Expression expected. (1:15)
> 1 | let x6 = <div>>{\\"foo\\"}</div>;
    |               ^"
`;
query {
  someField # Trailing comment
}


"use strict";

const path = require("path");
const { outdent } = require("outdent");

const TESTS_ROOT = path.join(__dirname, "../../tests");

const getCategory = (dirname) =>
  path.relative(TESTS_ROOT, dirname).split(path.sep).shift();

const categoryParsers = new Map([
  [
    "angular",
    {
      parsers: ["angular", "__ng_interpolation", "__ng_action"],
      verifyParsers: [],
      extensions: [".html", ".ng"],
    },
  ],
  [
    "css",
    { parsers: ["css"], verifyParsers: ["less", "scss"], extensions: [".css"] },
  ],
  [
    "flow",
    {
      parsers: ["flow", "babel-flow"],
      verifyParsers: ["babel", "flow", "babel-flow", "typescript", "babel-ts"],
      extensions: [".js"],
    },
  ],
  [
    "flow-repo",
    {
      parsers: ["flow", "babel-flow"],
      verifyParsers: ["babel", "flow", "babel-flow", "typescript", "babel-ts"],
      extensions: [".js"],
    },
  ],
  [
    "graphql",
    { parsers: ["graphql"], verifyParsers: [], extensions: [".graphql"] },
  ],
  [
    "handlebars",
    { parsers: ["glimmer"], verifyParsers: [], extensions: [".hbs"] },
  ],
  ["html", { parsers: ["html"], verifyParsers: [], extensions: [".html"] }],
  ["mjml", { parsers: ["html"], verifyParsers: [], extensions: [".mjml"] }],
  [
    "js",
    {
      parsers: ["babel"],
      verifyParsers: ["babel", "flow", "babel-flow", "typescript", "babel-ts"],
      extensions: [".js"],
    },
  ],
  [
    "json",
    {
tests/misc/errors/js/jsfmt.spec.js

~~~

#### 11. edit

~~~
{
 "path": "tests/misc/errors/typescript/jsfmt.spec.js",
 "old": "run_spec(\n  {\n    dirname: __dirname,\n    snippets: [",
 "new": "const { outdent } = require(\"outdent\");\n\nrun_spec(\n  {\n    dirname: __dirname,\n    snippets: [\n      // Not printed comments should throw, even with `prettier-ignore` comments\n      // https://github.com/prettier/prettier/issues/7126\n      outdent`\n        // prettier-ignore\n        foo +      foo;\n\n        continue // comment\n        ;\n      `,\n      outdent`\n        continue // comment\n        ;\n\n        // prettier-ignore\n        foo +      foo;\n      `,\n      outdent`\n        type A =\n          // prettier-ignore\n          | {  a: /* printed */ 1 }\n          | {  b: 2 };\n\n        continue // comment\n        ;\n      `,\n"
}
~~~

**Result 11**

~~~
Edited tests/misc/errors/typescript/jsfmt.spec.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 12. edit

~~~
{
 "path": "tests/misc/errors/js/jsfmt.spec.js",
 "old": "      // \"{| a: 1 |}\", // babel didn't throw on this\n",
 "new": "      // \"{| a: 1 |}\", // babel didn't throw on this\n\n      // Not printed comments should throw, even with `prettier-ignore` comments\n      // https://github.com/prettier/prettier/issues/7126\n      outdent`\n        // prettier-ignore\n        foo +      foo;\n\n        continue // comment\n        ;\n      `,\n      outdent`\n        a = <div>\n          {/* prettier-ignore */}\n          <b   a = {/* printed */ 1} />\n        </div>;\n\n        continue // comment\n        ;\n      `,\n"
}
~~~

**Result 12**

~~~
Edited tests/misc/errors/js/jsfmt.spec.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 13. create

~~~
{
 "path": "tests/misc/errors/flow/not-printed-comment.js",
 "content": "for (;;) {\n  // prettier-ignore\n  foo +      foo;\n\n  continue // comment\n  ;\n}\n"
}
~~~

**Result 13**

~~~
Created tests/misc/errors/flow/not-printed-comment.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 14. create

~~~
{
 "path": "tests/js/ignore/comments-in-ignored-node.js",
 "content": "// prettier-ignore\nfor (;;) {   continue // comment\n;}\n\n// prettier-ignore\nfoo(  /* a */ b,  // c\n  { /* d */ } ); // e\n// f\n\nx = {\n  // prettier-ignore\n  'a':  /* i */  1, // t\n  b:   /* j */ 2,\n};\n\nx = <div>\n  {/* prettier-ignore */}\n  <b   a = {/* i */ 1}  >{/* j */}</b>\n</div>;\n\nclass A {\n  // prettier-ignore\n  m( /* i */ )   { /* j */ }\n\n  n( /* i */ )   { /* j */ }\n}\n\nfunction f() {   // prettier-ignore\n}\n\n// prettier-ignore\na = css`a{ ${ /* i */ b}   }`;\n"
}
~~~

**Result 14**

~~~
Created tests/js/ignore/comments-in-ignored-node.js. (A test file: usable by your checks, left out of the patch.)
~~~

#### 15. create

~~~
{
 "path": "tests/typescript/union/prettier-ignore-comments.ts",
 "content": "type A =\n  // prettier-ignore\n  | {  a: /* i */ 1 } // t\n  | {  b: /* j */ 2 };\n\ntype B = {\n  // prettier-ignore\n  a:  /* i */ string; // t\n  b:   /* j */  number;\n};\n\n// prettier-ignore\n@dec( /* i */ )   class C   {  /* j */ }\n"
}
~~~

**Result 15**

~~~
Created tests/typescript/union/prettier-ignore-comments.ts. (A test file: usable by your checks, left out of the patch.)
~~~

#### 16. create

~~~
{
 "path": "tests/graphql/comments/prettier-ignore.graphql",
 "content": "# prettier-ignore\ntype   A {\n  # in\n  a:   Int # t\n}\n\n# x\ntype   B {\n  # prettier-ignore\n  a(  # in\n  b:   Int ):   Int # t\n  c:   Int # t\n}\n\nquery   C {\n  # prettier-ignore\n  a(b:   1)  { c # in\n  }\n}\n"
}
~~~

**Result 16**

~~~
Created tests/graphql/comments/prettier-ignore.graphql. (A test file: usable by your checks, left out of the patch.)
~~~

#### 17. bash

~~~
{
 "command": "npx jest --ci=false tests/misc/errors tests/js/ignore/ tests/typescript/union tests/graphql/comments 2>&1 | grep -v \"^PASS\" | head -150; git status --short; git diff --stat",
 "timeout_s": 600
}
~~~

**Result 17**

~~~
exit code 0, 11.4s
 › 1 snapshot written.
 › 1 snapshot written.
FAIL tests/misc/errors/flow/jsfmt.spec.js
  ● not-printed-comment.js › error test

    expect(received).toThrowErrorMatchingSnapshot()

    Received function did not throw

      158 |           expect(() => {
      159 |             format(input, filename, mainOptions);
    > 160 |           }).toThrowErrorMatchingSnapshot();
          |              ^
      161 |         });
      162 |         return;
      163 |       }

      at _toThrowErrorMatchingSnapshot (node_modules/jest-snapshot/build/index.js:578:11)
      at __EXTERNAL_MATCHER_TRAP__ (node_modules/expect/build/index.js:342:30)
      at Object.throwingMatcher [as toThrowErrorMatchingSnapshot] (node_modules/expect/build/index.js:343:15)
      at Object.<anonymous> (tests_config/run_spec.js:160:14)

FAIL tests/misc/errors/js/jsfmt.spec.js
  ● snippet: #10 › error test

    expect(received).toThrowErrorMatchingSnapshot()

    Received function did not throw

      158 |           expect(() => {
      159 |             format(input, filename, mainOptions);
    > 160 |           }).toThrowErrorMatchingSnapshot();
          |              ^
      161 |         });
      162 |         return;
      163 |       }

      at _toThrowErrorMatchingSnapshot (node_modules/jest-snapshot/build/index.js:578:11)
      at __EXTERNAL_MATCHER_TRAP__ (node_modules/expect/build/index.js:342:30)
      at Object.throwingMatcher [as toThrowErrorMatchingSnapshot] (node_modules/expect/build/index.js:343:15)
      at Object.<anonymous> (tests_config/run_spec.js:160:14)

  ● snippet: #11 › error test

    expect(received).toThrowErrorMatchingSnapshot()

    Received function did not throw

      158 |           expect(() => {
      159 |             format(input, filename, mainOptions);
    > 160 |           }).toThrowErrorMatchingSnapshot();
          |              ^
      161 |         });
      162 |         return;
      163 |       }

      at _toThrowErrorMatchingSnapshot (node_modules/jest-snapshot/build/index.js:578:11)
      at __EXTERNAL_MATCHER_TRAP__ (node_modules/expect/build/index.js:342:30)
      at Object.throwingMatcher [as toThrowErrorMatchingSnapshot] (node_modules/expect/build/index.js:343:15)
      at Object.<anonymous> (tests_config/run_spec.js:160:14)

 › 1 snapshot written.
FAIL tests/misc/errors/typescript/jsfmt.spec.js
  ● snippet: #0 › error test

    expect(received).toThrowErrorMatchingSnapshot()

    Received function did not throw

      158 |           expect(() => {
      159 |             format(input, filename, mainOptions);
    > 160 |           }).toThrowErrorMatchingSnapshot();
          |              ^
      161 |         });
      162 |         return;
      163 |       }

      at _toThrowErrorMatchingSnapshot (node_modules/jest-snapshot/build/index.js:578:11)
      at __EXTERNAL_MATCHER_TRAP__ (node_modules/expect/build/index.js:342:30)
      at Object.throwingMatcher [as toThrowErrorMatchingSnapshot] (node_modules/expect/build/index.js:343:15)
      at Object.<anonymous> (tests_config/run_spec.js:160:14)

  ● snippet: #1 › error test

    expect(received).toThrowErrorMatchingSnapshot()

    Received function did not throw

      158 |           expect(() => {
      159 |             format(input, filename, mainOptions);
    > 160 |           }).toThrowErrorMatchingSnapshot();
          |              ^
      161 |         });
      162 |         return;
      163 |       }

      at _toThrowErrorMatchingSnapshot (node_modules/jest-snapshot/build/index.js:578:11)
      at __EXTERNAL_MATCHER_TRAP__ (node_modules/expect/build/index.js:342:30)
      at Object.throwingMatcher [as toThrowErrorMatchingSnapshot] (node_modules/expect/build/index.js:343:15)
      at Object.<anonymous> (tests_config/run_spec.js:160:14)

  ● snippet: #2 › error test

    expect(received).toThrowErrorMatchingSnapshot()

    Received function did not throw

      158 |           expect(() => {
      159 |             format(input, filename, mainOptions);
    > 160 |           }).toThrowErrorMatchingSnapshot();
          |              ^
      161 |         });
      162 |         return;
      163 |       }

      at _toThrowErrorMatchingSnapshot (node_modules/jest-snapshot/build/index.js:578:11)
      at __EXTERNAL_MATCHER_TRAP__ (node_modules/expect/build/index.js:342:30)
      at Object.throwingMatcher [as toThrowErrorMatchingSnapshot] (node_modules/expect/build/index.js:343:15)
      at Object.<anonymous> (tests_config/run_spec.js:160:14)

  ● snippet: #3 › error test

    expect(received).toThrowErrorMatchingSnapshot()

    Snapshot name: `snippet: #3 error test 1`

    - Snapshot  - 3
    + Received  + 3

    - ':' expected. (1:21)
    + Unexpected token. Did you mean `{'}'}` or `&rbrace;`? (1:15)
    - > 1 | let x4 = <div>{"foo"}></div>;
    + > 1 | let x1 = <div>}</div>;
    -     |                     ^
    +     |               ^

      158 |           expect(() => {
      159 |             format(input, filename, mainOptions);
    > 160 |           }).toThrowErrorMatchingSnapshot();
          |              ^
      161 |         });
      162 |         return;
      163 |       }

      at Object.<anonymous> (tests_config/run_spec.js:160:14)
      at processTicksAndRejections (node:internal/process/task_queues:96:5)

  ● snippet: #4 › error test

    expect(received).toThrowErrorMatchingSnapshot()
 M package.json
 M tests/graphql/comments/__snapshots__/jsfmt.spec.js.snap
 M tests/js/ignore/__snapshots__/jsfmt.spec.js.snap
 M tests/misc/errors/js/jsfmt.spec.js
 M tests/misc/errors/typescript/__snapshots__/jsfmt.spec.js.snap
 M tests/misc/errors/typescript/jsfmt.spec.js
 M tests/typescript/union/__snapshots__/jsfmt.spec.js.snap
?? tests/graphql/comments/prettier-ignore.graphql
?? tests/js/ignore/comments-in-ignored-node.js
?? tests/misc/errors/flow/not-printed-comment.js
?? tests/typescript/union/prettier-ignore-comments.ts
 package.json                                       |  3 +-
 .../comments/__snapshots__/jsfmt.spec.js.snap      | 50 ++++++++++++++
 tests/js/ignore/__snapshots__/jsfmt.spec.js.snap   | 80 ++++++++++++++++++++++
 tests/misc/errors/js/jsfmt.spec.js                 | 19 +++++
 .../typescript/__snapshots__/jsfmt.spec.js.snap    | 18 +++++
 tests/misc/errors/typescript/jsfmt.spec.js         | 28 ++++++++
 .../union/__snapshots__/jsfmt.spec.js.snap         | 38 ++++++++++
 7 files changed, 235 insertions(+), 1 deletion(-)

~~~

#### 18. edit

~~~
{
 "path": "src/main/core.js",
 "old": "  for (let i = 0; i < astComments.length; ++i) {\n    if (isNodeIgnoreComment(astComments[i])) {\n      // If there's a prettier-ignore, we're not printing that sub-tree so we\n      // don't know if the comments was printed or not.\n      return;\n    }\n  }\n\n",
 "new": ""
}
~~~

**Result 18**

~~~
Edited src/main/core.js (1 replacement(s)).
~~~

#### 19. edit

~~~
{
 "path": "src/main/core.js",
 "old": "const { isNodeIgnoreComment, getAlignmentSize } = ",
 "new": "const { getAlignmentSize } = "
}
~~~

**Result 19**

~~~
Edited src/main/core.js (1 replacement(s)).
~~~

#### 20. edit

~~~
{
 "path": "src/main/core.js",
 "old": "    comments.attach(astComments, ast, text, opts);\n  }\n  ast.tokens = [];",
 "new": "    comments.attach(astComments, ast, text, opts);\n  }\n  opts[Symbol.for(\"comments\")] = astComments || [];\n  ast.tokens = [];"
}
~~~

**Result 20**

~~~
Edited src/main/core.js (1 replacement(s)).
~~~

#### 21. edit

~~~
{
 "path": "src/main/multiparser.js",
 "old": "  comments.attach(astComments, ast, text, nextOptions);\n",
 "new": "  comments.attach(astComments, ast, text, nextOptions);\n  // Don't inherit the comments of the parent document\n  nextOptions[Symbol.for(\"comments\")] = astComments || [];\n"
}
~~~

**Result 21**

~~~
Edited src/main/multiparser.js (1 replacement(s)).
~~~

#### 22. edit

~~~
{
 "path": "src/main/ast-to-doc.js",
 "old": "    return options.originalText.slice(\n      options.locStart(node),\n      options.locEnd(node)\n    );\n  }\n",
 "new": "    return printPrettierIgnoredNode(node, options);\n  }\n"
}
~~~

**Result 22**

~~~
Edited src/main/ast-to-doc.js (1 replacement(s)).
~~~

#### 23. edit

~~~
{
 "path": "src/main/ast-to-doc.js",
 "old": "function callPluginPrintFunction(",
 "new": "function printPrettierIgnoredNode(node, options) {\n  const { originalText, locStart, locEnd } = options;\n  const start = locStart(node);\n  const end = locEnd(node);\n\n  // Comments inside the ignored node are printed as part of its original text\n  for (const comment of options[Symbol.for(\"comments\")] || []) {\n    if (locStart(comment) >= start && locEnd(comment) <= end) {\n      comment.printed = true;\n    }\n  }\n\n  return originalText.slice(start, end);\n}\n\nfunction callPluginPrintFunction("
}
~~~

**Result 23**

~~~
Edited src/main/ast-to-doc.js (1 replacement(s)).
~~~

#### 24. bash

~~~
grep -rn "printAstToDoc\|attachComments" src --include=*.js; sed -n '/^module.exports/,$p' src/main/core.js; node /tmp/x/run.js > /tmp/x/after.txt 2>/dev/null; diff /tmp/x/before.txt /tmp/x/after.txt; cat tests/misc/errors/typescript/jsfmt.spec.js
~~~

**Result 24**

~~~
exit code 0, 2.6s
src/main/core.js:18:const printAstToDoc = require("./ast-to-doc");
src/main/core.js:47:function attachComments(text, ast, opts) {
src/main/core.js:77:  const astComments = attachComments(text, ast, opts);
src/main/core.js:78:  const doc = printAstToDoc(ast, opts, addAlignmentSize);
src/main/core.js:365:    const doc = printAstToDoc(ast, opts);
src/main/core.js:381:    attachComments(text, ast, opts);
src/main/core.js:382:    return printAstToDoc(ast, opts);
src/main/ast-to-doc.js:34:function printAstToDoc(ast, options, alignmentSize = 0) {
src/main/ast-to-doc.js:125:        printAstToDoc
src/main/ast-to-doc.js:142:module.exports = printAstToDoc;
src/main/multiparser.js:6:function printSubtree(path, print, options, printAstToDoc) {
src/main/multiparser.js:12:        textToDoc(text, partialNextOptions, options, printAstToDoc),
src/main/multiparser.js:18:function textToDoc(text, partialNextOptions, parentOptions, printAstToDoc) {
src/main/multiparser.js:45:  return printAstToDoc(ast, nextOptions);
module.exports = {
  formatWithCursor(text, opts) {
    opts = normalizeOptions(opts);
    return format(text, opts);
  },

  parse(text, opts, massage) {
    opts = normalizeOptions(opts);
    if (text.includes("\r")) {
      text = text.replace(/\r\n?/g, "\n");
    }
    const parsed = parser.parse(text, opts);
    if (massage) {
      parsed.ast = massageAST(parsed.ast, opts);
    }
    return parsed;
  },

  formatAST(ast, opts) {
    opts = normalizeOptions(opts);
    const doc = printAstToDoc(ast, opts);
    return printDocToString(doc, opts);
  },

  // Doesn't handle shebang for now
  formatDoc(doc, opts) {
    const debug = printDocToDebug(doc);
    opts = normalizeOptions({ ...opts, parser: "babel" });
    return format(debug, opts).formatted;
  },

  printToDoc(text, opts) {
    opts = normalizeOptions(opts);
    const parsed = parser.parse(text, opts);
    const { ast } = parsed;
    text = parsed.text;
    attachComments(text, ast, opts);
    return printAstToDoc(ast, opts);
  },

  printDocToString(doc, opts) {
    return printDocToString(doc, normalizeOptions(opts));
  },
};
8,12c8
< // prettier-ignore
< foo +      foo;
<
< continue;
<
---
> THROW Comment "comment" was not printed. Please report this error!
29,35c25
< for (;;) {
<   // prettier-ignore
<   foo +      foo;
<
<   continue;
< }
<
---
> THROW Comment "comment" was not printed. Please report this error!
132,136c122
< // prettier-ignore
< foo +      foo;
<
< continue;
<
---
> THROW Comment "comment" was not printed. Please report this error!
153,159c139
< for (;;) {
<   // prettier-ignore
<   foo +      foo;
<
<   continue;
< }
<
---
> THROW Comment "comment" was not printed. Please report this error!
256,260c236
< // prettier-ignore
< foo +      foo;
<
< continue;
<
---
> THROW Comment "comment" was not printed. Please report this error!
277,283c253
< for (;;) {
<   // prettier-ignore
<   foo +      foo;
<
<   continue;
< }
<
---
> THROW Comment "comment" was not printed. Please report this error!
397,403c367
< for (;;) {
<   // prettier-ignore
<   foo +      foo;
<
<   continue;
< }
<
---
> THROW Comment "comment" was not printed. Please report this error!
500,504c464
< // prettier-ignore
< foo +      foo;
<
< continue;
<
---
> THROW Comment "comment" was not printed. Please report this error!
521,527c481
< for (;;) {
<   // prettier-ignore
<   foo +      foo;
<
<   continue;
< }
<
---
> THROW Comment "comment" was not printed. Please report this error!
868,872c822
< type A = {
<   // prettier-ignore
<   a in  B: string;
< };
<
---
> THROW Comment "i" was not printed. Please report this error!
903,907c853
< type A = {
<   // prettier-ignore
<   a in  B: string;
< };
<
---
> THROW Comment "i" was not printed. Please report this error!
const { outdent } = require("outdent");

run_spec(
  {
    dirname: __dirname,
    snippets: [
      // Not printed comments should throw, even with `prettier-ignore` comments
      // https://github.com/prettier/prettier/issues/7126
      outdent`
        // prettier-ignore
        foo +      foo;

        continue // comment
        ;
      `,
      outdent`
        continue // comment
        ;

        // prettier-ignore
        foo +      foo;
      `,
      outdent`
        type A =
          // prettier-ignore
          | {  a: /* printed */ 1 }
          | {  b: 2 };

        continue // comment
        ;
      `,

      "let x1 = <div>}</div>;",
      "let x2 = <div>></div>;",
      'let x3 = <div>{"foo"}}</div>;',
      'let x4 = <div>{"foo"}></div>;',
      'let x5 = <div>}{"foo"}</div>;',
      'let x6 = <div>>{"foo"}</div>;',
    ],
  },
  ["typescript"]
);

~~~

#### 25. edit

~~~
{
 "path": "tests/misc/errors/typescript/jsfmt.spec.js",
 "old": "      // Not printed comments should throw, even with `prettier-ignore` comments\n      // https://github.com/prettier/prettier/issues/7126\n      outdent`\n        // prettier-ignore\n        foo +      foo;\n\n        continue // comment\n        ;\n      `,\n      outdent`\n        continue // comment\n        ;\n\n        // prettier-ignore\n        foo +      foo;\n      `,\n      outdent`\n        type A =\n          // prettier-ignore\n          | {  a: /* printed */ 1 }\n          | {  b: 2 };\n\n        continue // comment\n        ;\n      `,\n\n      \"let x1 = <div>}</div>;\",\n      \"let x2 = <div>></div>;\",\n      'let x3 = <div>{\"foo\"}}</div>;',\n      'let x4 = <div>{\"foo\"}></div>;',\n      'let x5 = <div>}{\"foo\"}</div>;',\n      'let x6 = <div>>{\"foo\"}</div>;',\n",
 "new": "      \"let x1 = <div>}</div>;\",\n      \"let x2 = <div>></div>;\",\n      'let x3 = <div>{\"foo\"}}</div>;',\n      'let x4 = <div>{\"foo\"}></div>;',\n      'let x5 = <div>}{\"foo\"}</div>;',\n      'let x6 = <div>>{\"foo\"}</div>;',\n\n      // Not printed comments should throw, even with `prettier-ignore` comments\n      // https://github.com/prettier/prettier/issues/7126\n      outdent`\n        // prettier-ignore\n        foo +      foo;\n\n        continue // comment\n        ;\n      `,\n      outdent`\n        continue // comment\n        ;\n\n        // prettier-ignore\n        foo +      foo;\n      `,\n      outdent`\n        type A =\n          // prettier-ignore\n          | {  a: /* printed */ 1 }\n          | {  b: 2 };\n\n        continue // comment\n        ;\n      `,\n"
}
~~~

**Result 25**

~~~
Edited tests/misc/errors/typescript/jsfmt.spec.js (1 replacement(s)). (A test file: usable by your checks, left out of the patch.)
~~~

#### 26. bash

~~~
{
 "command": "npx jest -u tests/misc/errors 2>&1 | tail -12; git diff tests/misc/errors/*/__snapshots__ tests/js/ignore/__snapshots__ tests/graphql/comments/__snapshots__ tests/typescript/union/__snapshots__; npx eslint src/main tests/misc/errors; npx prettier --check src/main/*.js tests/misc/errors/*/jsfmt.spec.js; npx tsc 2>&1 | tail -5\n(AST_COMPARE=1 npx jest --ci 2>&1 | grep -v \"^PASS\" | tail -150)",
 "timeout_s": 1800
}
~~~

**Result 26**

~~~
exit code 0, 645.1s
PASS tests/misc/errors/babel-ts/jsfmt.spec.js
PASS tests/misc/errors/json/jsfmt.spec.js

Snapshot Summary
 › 3 snapshots written from 2 test suites.
 › 3 snapshots updated from 1 test suite.

Test Suites: 9 passed, 9 total
Tests:       47 passed, 47 total
Snapshots:   3 updated, 3 written, 41 passed, 47 total
Time:        4.465 s
Ran all test suites matching /tests\/misc\/errors/i.
diff --git a/tests/graphql/comments/__snapshots__/jsfmt.spec.js.snap b/tests/graphql/comments/__snapshots__/jsfmt.spec.js.snap
index 14163614a..6595a3c22 100644
--- a/tests/graphql/comments/__snapshots__/jsfmt.spec.js.snap
+++ b/tests/graphql/comments/__snapshots__/jsfmt.spec.js.snap
@@ -71,6 +71,56 @@ E {
 ================================================================================
 `;

+exports[`prettier-ignore.graphql format 1`] = `
+====================================options=====================================
+parsers: ["graphql"]
+printWidth: 80
+                                                                                | printWidth
+=====================================input======================================
+# prettier-ignore
+type   A {
+  # in
+  a:   Int # t
+}
+
+# x
+type   B {
+  # prettier-ignore
+  a(  # in
+  b:   Int ):   Int # t
+  c:   Int # t
+}
+
+query   C {
+  # prettier-ignore
+  a(b:   1)  { c # in
+  }
+}
+
+=====================================output=====================================
+# prettier-ignore
+type   A {
+  # in
+  a:   Int # t
+}
+
+# x
+type B {
+  # prettier-ignore
+  a(  # in
+  b:   Int ):   Int # t
+  c: Int # t
+}
+
+query C {
+  # prettier-ignore
+  a(b:   1)  { c # in
+  }
+}
+
+================================================================================
+`;
+
 exports[`tokens.graphql format 1`] = `
 ====================================options=====================================
 parsers: ["graphql"]
diff --git a/tests/js/ignore/__snapshots__/jsfmt.spec.js.snap b/tests/js/ignore/__snapshots__/jsfmt.spec.js.snap
index f1fddfeaa..f9c902146 100644
--- a/tests/js/ignore/__snapshots__/jsfmt.spec.js.snap
+++ b/tests/js/ignore/__snapshots__/jsfmt.spec.js.snap
@@ -1,5 +1,85 @@
 // Jest Snapshot v1, https://goo.gl/fbAQLP

+exports[`comments-in-ignored-node.js format 1`] = `
+====================================options=====================================
+parsers: ["babel", "flow"]
+printWidth: 80
+                                                                                | printWidth
+=====================================input======================================
+// prettier-ignore
+for (;;) {   continue // comment
+;}
+
+// prettier-ignore
+foo(  /* a */ b,  // c
+  { /* d */ } ); // e
+// f
+
+x = {
+  // prettier-ignore
+  'a':  /* i */  1, // t
+  b:   /* j */ 2,
+};
+
+x = <div>
+  {/* prettier-ignore */}
+  <b   a = {/* i */ 1}  >{/* j */}</b>
+</div>;
+
+class A {
+  // prettier-ignore
+  m( /* i */ )   { /* j */ }
+
+  n( /* i */ )   { /* j */ }
+}
+
+function f() {   // prettier-ignore
+}
+
+// prettier-ignore
+a = css\`a{ \${ /* i */ b}   }\`;
+
+=====================================output=====================================
+// prettier-ignore
+for (;;) {   continue // comment
+;}
+
+// prettier-ignore
+foo(  /* a */ b,  // c
+  { /* d */ } ); // e
+// f
+
+x = {
+  // prettier-ignore
+  'a':  /* i */  1, // t
+  b: /* j */ 2,
+};
+
+x = (
+  <div>
+    {/* prettier-ignore */}
+    <b   a = {/* i */ 1}  >{/* j */}</b>
+  </div>
+);
+
+class A {
+  // prettier-ignore
+  m( /* i */ )   { /* j */ }
+
+  n(/* i */) {
+    /* j */
+  }
+}
+
+function f() {   // prettier-ignore
+}
+
+// prettier-ignore
+a = css\`a{ \${ /* i */ b}   }\`;
+
+================================================================================
+`;
+
 exports[`ignore.js format 1`] = `
 ====================================options=====================================
 parsers: ["babel", "flow"]
diff --git a/tests/misc/errors/flow/__snapshots__/jsfmt.spec.js.snap b/tests/misc/errors/flow/__snapshots__/jsfmt.spec.js.snap
index ad9d3156c..6ed314a4d 100644
--- a/tests/misc/errors/flow/__snapshots__/jsfmt.spec.js.snap
+++ b/tests/misc/errors/flow/__snapshots__/jsfmt.spec.js.snap
@@ -27,3 +27,5 @@ exports[`module-attributes-static.js error test 1`] = `
     |                            ^^^^
   2 | "
 `;
+
+exports[`not-printed-comment.js error test 1`] = `"Comment \\"comment\\" was not printed. Please report this error!"`;
diff --git a/tests/misc/errors/js/__snapshots__/jsfmt.spec.js.snap b/tests/misc/errors/js/__snapshots__/jsfmt.spec.js.snap
index 66d639967..c915db875 100644
--- a/tests/misc/errors/js/__snapshots__/jsfmt.spec.js.snap
+++ b/tests/misc/errors/js/__snapshots__/jsfmt.spec.js.snap
@@ -93,6 +93,10 @@ exports[`snippet: #9 error test 1`] = `
     | ^"
 `;

+exports[`snippet: #10 error test 1`] = `"Comment \\"comment\\" was not printed. Please report this error!"`;
+
+exports[`snippet: #11 error test 1`] = `"Comment \\"comment\\" was not printed. Please report this error!"`;
+
 exports[`static-import-source-should-not-has-extra-token.js error test 1`] = `
 "Unexpected token (4:16)
   2 | // be parenthesized, that accidentally break #8016
diff --git a/tests/misc/errors/typescript/__snapshots__/jsfmt.spec.js.snap b/tests/misc/errors/typescript/__snapshots__/jsfmt.spec.js.snap
index 8418d0d17..76c56906c 100644
--- a/tests/misc/errors/typescript/__snapshots__/jsfmt.spec.js.snap
+++ b/tests/misc/errors/typescript/__snapshots__/jsfmt.spec.js.snap
@@ -65,3 +65,9 @@ exports[`snippet: #5 error test 1`] = `
 > 1 | let x6 = <div>>{\\"foo\\"}</div>;
     |               ^"
 `;
+
+exports[`snippet: #6 error test 1`] = `"Comment \\"comment\\" was not printed. Please report this error!"`;
+
+exports[`snippet: #7 error test 1`] = `"Comment \\"comment\\" was not printed. Please report this error!"`;
+
+exports[`snippet: #8 error test 1`] = `"Comment \\"comment\\" was not printed. Please report this error!"`;
diff --git a/tests/typescript/union/__snapshots__/jsfmt.spec.js.snap b/tests/typescript/union/__snapshots__/jsfmt.spec.js.snap
index 55a2716f7..72b16809e 100644
--- a/tests/typescript/union/__snapshots__/jsfmt.spec.js.snap
+++ b/tests/typescript/union/__snapshots__/jsfmt.spec.js.snap
@@ -156,6 +156,44 @@ export type a =
 ================================================================================
 `;

+exports[`prettier-ignore-comments.ts format 1`] = `
+====================================options=====================================
+parsers: ["typescript"]
+printWidth: 80
+                                                                                | printWidth
+=====================================input======================================
+type A =
+  // prettier-ignore
+  | {  a: /* i */ 1 } // t
+  | {  b: /* j */ 2 };
+
+type B = {
+  // prettier-ignore
+  a:  /* i */ string; // t
+  b:   /* j */  number;
+};
+
+// prettier-ignore
+@dec( /* i */ )   class C   {  /* j */ }
+
+=====================================output=====================================
+type A =
+  // prettier-ignore
+  | {  a: /* i */ 1 } // t
+  | { b: /* j */ 2 };
+
+type B = {
+  // prettier-ignore
+  a:  /* i */ string; // t
+  b: /* j */ number;
+};
+
+// prettier-ignore
+@dec( /* i */ )   class C   {  /* j */ }
+
+================================================================================
+`;
+
 exports[`prettier-ignore-nested-unions.ts format 1`] = `
 ====================================options=====================================
 parsers: ["typescript"]
Checking formatting...
All matched files use Prettier code style!
A worker process has failed to exit gracefully and has been force exited. This is likely caused by tests leaking due to improper teardown. Try running with --runInBand --detectOpenHandles to find leaks.

Test Suites: 1025 passed, 1025 total
Tests:       13054 passed, 13054 total
Snapshots:   5743 passed, 5743 total
Time:        619.556 s
Ran all test suites.

~~~

**Assistant**

~~~
Prettier now throws `Comment "…" was not printed. Please report this error!` even when the input contains a `prettier-ignore` comment, and the issue's exact example triggers it. The full test suite, ESLint, the Prettier check and `tsc` all pass.

**Cause:** one `prettier-ignore` anywhere in a file switched off the check for lost comments across the whole file. Prettier couldn't tell which comments sat inside the ignored code.

**Fix (all in `src/main`):**
- **`core.js`**: removed that early exit, and the list of comments is now passed along in the options.
- **`ast-to-doc.js`**: when an ignored node is output as its original text, the comments inside it are marked as printed. This one rule covers every language that goes through the shared ignore handling: JS, JSX, Flow, TypeScript and GraphQL.
- **`multiparser.js`**: embedded code uses its own comment list instead of the parent document's. Lost comments inside embedded code are still not checked, as before.

**Tests:** I added error cases for Babel, Flow and TypeScript, using the issue's input and variations on it. I also added cases showing that comments inside ignored code still format without an error.

**Things to know:**
- **More files can now fail:** a file that silently lost a comment before will now throw. One case I found is a TypeScript mapped type, `{ // prettier-ignore` followed by `[ /* i */ a in B]: …}`. Prettier was already dropping the brackets and comments there. That bug is separate and I didn't fix it.
- **Original bug remains:** the `continue // comment` problem (#7126) isn't fixed; it is now just reported.
- **Changelog:** I didn't add an entry because those files are named after the PR number, so you'll need to add one.
~~~

Session completed.
